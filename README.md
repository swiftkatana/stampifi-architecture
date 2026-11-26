# Stampifi: architecture overview

Stampifi is a digital stamp-card loyalty app for cafés and small shops. It replaces the paper "buy 9, get the 10th free" card. Customers collect stamps on their phone or in Apple/Google Wallet. Staff stamp them at the counter from a tablet, and owners set up their shop in a few minutes.

This repository is a design overview of the production system. **The source code is private.** These pages show how the system is built and why, at the level of a design doc. There is no code here.

- Status (Nov 2026): the Android app is approved for production on Google Play, and iOS is in App Store review.
- Built and operated by one engineer: product, mobile, backend, infrastructure and on-call.
- Site: [stampifi.app](https://stampifi.app)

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
    W["Apple / Google Wallet pass"]
  end

  subgraph Edge
    CF["Cloudflare<br/>tunnel + TLS"]
  end

  subgraph Backend["Backend: NestJS modular monolith"]
    LB["Load balancer"]
    API1["API replica"]
    API2["API replica"]
    SCH["Scheduler process<br/>cron jobs, run once"]
    BW["Billing worker<br/>process"]
  end

  subgraph Data
    PG[("PostgreSQL")]
    RD[("Redis<br/>cache, rate limits,<br/>socket fan-out")]
  end

  subgraph External["Third-party services"]
    FB["Firebase<br/>phone auth"]
    GP["Google Places"]
    PD["Paddle<br/>subscriptions"]
    AP["APNs / Google Wallet API"]
    EX["Expo push"]
    SE["Sentry"]
  end

  C & T --> CF --> LB --> API1 & API2
  W -. pass updates .-> CF
  API1 & API2 & SCH & BW --> PG
  API1 & API2 & SCH --> RD
  API1 --> FB & GP & PD
  SCH --> AP & EX
  API1 & API2 --> AP & EX
  PD -. webhooks .-> CF
  API1 & C -. errors .-> SE
```

There is one codebase and one database, deployed as a few process roles. The API replicas serve HTTP and WebSocket traffic. One scheduler process owns every timed job, so adding replicas never duplicates a cron. Billing runs in its own worker, so slow payment-provider reconciliation never holds an API thread.

## Stack

| Layer | Choice |
|---|---|
| Mobile | React Native + Expo, TypeScript, React Navigation, Redux Toolkit, i18next, NFC, expo-updates (OTA) |
| Backend | NestJS, TypeScript, TypeORM, PostgreSQL, Redis, Socket.IO |
| Identity | Firebase phone auth, plus Google and Apple sign-in, exchanged for first-party sessions |
| Payments | Paddle subscriptions for merchants |
| Wallet | Apple PassKit (signed .pkpass and the pass web service) and the Google Wallet REST API |
| Ops | Docker Compose, nginx, Cloudflare Tunnel, warm-standby failover, Sentry, scheduled off-site backups |
| Testing | Jest across both repos (about 1,300 backend and 2,400 mobile test files), real-Postgres/Redis integration suites, Detox and Maestro end-to-end |

## Design docs

1. [Check-in: from scan to stamp](docs/01-check-in.md)
2. [Authentication and sessions](docs/02-auth.md)
3. [Wallet pass lifecycle](docs/03-wallet.md)
4. [Billing and entitlements](docs/04-billing.md)
5. [Deployment and operations](docs/05-deployment.md)
6. [Internationalisation and RTL](docs/06-i18n.md)
7. [Key engineering decisions and trade-offs](docs/07-decisions.md)

## What this repo deliberately leaves out

These pages are public, so they stay at the level of concepts. There is no source code, configuration, schema, infrastructure address, threshold, or security mechanism detail that would help someone abuse the system. Anti-fraud and security controls are not described here.
