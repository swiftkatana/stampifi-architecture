# Stampifi: architecture overview

**A digital stamp-card loyalty app for cafés and small shops, designed, built and run by one engineer.**
It replaces the paper "buy 9, get the 10th free" card. Customers collect stamps on their phone or in Apple/Google Wallet, staff stamp them from a tablet at the counter, and owners set up their shop in a few minutes.

| Android | iOS | Source code | This repo |
|---|---|---|---|
| Approved for production on Google Play | In App Store review | Private | The design doc: how it is built and why |

<p align="center">
  <img src="assets/tour/02-cards.png" width="210" alt="Cards list: every card with its progress and the stamps left">
  &nbsp;
  <img src="assets/tour/03-card-progress.png" width="210" alt="One card: Harbor Coffee, 4 of 8 stamps, 4 more to a free croissant">
  &nbsp;
  <img src="assets/tour/05-onboarding.png" width="210" alt="Onboarding: scan or tap, stamped in seconds">
</p>
<p align="center"><b><a href="docs/00-product-tour.md">Product tour</a></b> (all screens, phone and tablet) · <b><a href="deck/stampifi-deck.pdf">Pitch deck</a></b> (9 slides, PDF)</p>

## Start here

| Time you have | Read |
|---|---|
| 30 seconds | The [pitch deck](deck/stampifi-deck.pdf), or the [product tour](docs/00-product-tour.md) |
| 1 minute | [System at a glance](#system-at-a-glance) and [If you only read one thing](#if-you-only-read-one-thing) |
| 5 minutes | [Check-in: from scan to stamp](docs/01-check-in.md), then [Key decisions](docs/07-decisions.md) |
| 15 minutes | All seven [design docs](#design-docs) |

## If you only read one thing

Four trade-offs that shaped the system:

1. **Correctness lives in the database.** Stamp approval runs in a serializable transaction with an idempotency key, so two tablets, a double-tap or a retry on café Wi-Fi all end as one stamp. [Decision 4](docs/07-decisions.md#4-correctness-at-the-database-not-in-application-locks)
2. **Side effects through a transactional outbox; undo is a ledger entry.** A customer is never told about a stamp that was rolled back, a crash cannot lose the notice of one that was not, and billing usage stays explainable after an undo. [Decision 5](docs/07-decisions.md#5-side-effects-after-commit-ledgers-instead-of-deletes)
3. **A modular monolith with process roles.** One codebase and one database for one engineer, split into API, scheduler and billing-worker processes so replicas never duplicate a cron. [Decisions 1 and 7](docs/07-decisions.md#1-modular-monolith-not-microservices)
4. **Self-hosted, with failover and a written cloud exit.** Near-zero fixed cost, no public inbound ports, lease-based failover, and Terraform for AWS validated in CI but not applied. [Decision 6](docs/07-decisions.md#6-self-hosted-production-with-a-written-cloud-exit)

## Who uses it

| Seat | Device and moment | What they need |
|---|---|---|
| **Customer** | Their phone, in the queue | See progress and get stamped in seconds. A reward should be unmistakable. |
| **Staff** | The shop's tablet at the counter, during a rush | Scan, enter the item count, tap Send. No typing, no training. |
| **Owner** | Phone or tablet, after closing | Onboard the shop, design the card, invite staff, see what is working, and manage the plan. |
| **Admin** | Internal | Review merchants, handle support, run campaigns. |

## System at a glance

```mermaid
flowchart LR
  subgraph Clients
    C["Customer app<br/>React Native / Expo"]
    T["Staff tablet<br/>same app, merchant mode"]
    W["Apple / Google<br/>Wallet pass"]
  end

  CF["Cloudflare<br/>TLS + tunnel"]

  subgraph Backend["NestJS modular monolith: one image, several roles"]
    LB["Load balancer"]
    API["API replicas<br/>HTTP + WebSocket"]
    SCH["Scheduler<br/>owns every cron job"]
    BW["Billing worker"]
  end

  subgraph Data
    PG[("PostgreSQL")]
    RD[("Redis<br/>cache, rate limits,<br/>socket fan-out")]
  end

  subgraph External["Third-party services"]
    FB["Firebase<br/>phone auth"]
    GP["Google Places"]
    PD["Paddle<br/>subscriptions"]
    WAL["APNs /<br/>Google Wallet API"]
    EX["Expo push"]
  end

  C & T --> CF
  W -. pass updates .-> CF
  PD -. webhooks .-> CF
  CF --> LB --> API
  API & SCH & BW --> PG
  API & SCH --> RD
  API --> FB & GP & PD
  API & SCH --> WAL & EX

  classDef client stroke:#2f81f7,stroke-width:2px
  classDef edge stroke:#f0883e,stroke-width:2px
  classDef core stroke:#a371f7,stroke-width:2px
  classDef data stroke:#3fb950,stroke-width:2px
  classDef ext stroke:#8b949e,stroke-width:1px,stroke-dasharray:4 3
  class C,T,W client
  class CF edge
  class LB,API,SCH,BW core
  class PG,RD data
  class FB,GP,PD,WAL,EX ext
```

There is one codebase and one database, deployed as a few process roles. The API replicas serve HTTP and WebSocket traffic. One scheduler process owns every timed job, so adding replicas never duplicates a cron. Billing runs in its own worker, so slow payment-provider reconciliation never holds an API thread. Errors from the app and the backend go to Sentry.

## Stack

| Layer | Choice |
|---|---|
| Mobile | React Native + Expo, TypeScript, React Navigation, Redux Toolkit, i18next, NFC, expo-updates (OTA) |
| Backend | NestJS, TypeScript, TypeORM, PostgreSQL, Redis, Socket.IO |
| Identity | Firebase phone auth, plus Google and Apple sign-in, exchanged for first-party sessions |
| Payments | Paddle subscriptions for merchants |
| Wallet | Apple PassKit (signed .pkpass and the pass web service) and the Google Wallet REST API |
| Ops | Docker Compose, nginx, Cloudflare Tunnel, warm-standby failover, Sentry, scheduled off-site backups |
| Testing | Jest unit suites in both repos, integration suites against real PostgreSQL and Redis, contract tests for provider payloads, Detox and Maestro end-to-end |

## Design docs

| # | Doc | What it covers |
|---|---|---|
| 0 | [Product tour](docs/00-product-tour.md) | The app's screens, phone and tablet, before any architecture |
| 1 | [Check-in: from scan to stamp](docs/01-check-in.md) | The five-second counter flow, and why a retried tap can never double-stamp |
| 2 | [Authentication and sessions](docs/02-auth.md) | Firebase phone sign-in exchanged for first-party sessions, roles and ownership checks |
| 3 | [Wallet pass lifecycle](docs/03-wallet.md) | Apple and Google Wallet passes that stay correct after every stamp and revocation |
| 4 | [Billing and entitlements](docs/04-billing.md) | Paddle subscriptions, webhooks as the only source of truth, plans as data |
| 5 | [Deployment and operations](docs/05-deployment.md) | No inbound ports, warm standby with lease-based failover, rehearsed restores |
| 6 | [Internationalisation and RTL](docs/06-i18n.md) | Six languages, two right-to-left, and translations as a build gate |
| 7 | [Key engineering decisions and trade-offs](docs/07-decisions.md) | Ten decisions: what was chosen, over what, and what it cost |

## What this repo deliberately leaves out

These pages are public, so they stay at the level of concepts. There is no source code, configuration, schema, infrastructure address, threshold, or security mechanism detail that would help someone abuse the system. Anti-fraud and security controls are not described here.
