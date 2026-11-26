# Deployment and operations
<sub>[Stampifi architecture](../README.md) › Design doc 5 of 7</sub>

Stampifi is early-stage and run by one engineer. The infrastructure goal is a small setup with a low fixed cost that still survives losing a host: no public inbound ports, automatic failover, real backups, and alerting that reaches a phone. It also needs a clear path to a managed cloud once revenue justifies one.

## Production topology

```mermaid
flowchart TB
  Internet(("Clients")) --> CF["Cloudflare<br/>TLS, tunnel"]

  subgraph Primary["Primary host: Docker Compose"]
    T1["Tunnel connector<br/>outbound only"] --> LB["nginx load balancer"]
    LB --> A1["API replica"]
    LB --> A2["API replica"]
    SCH["Scheduler"]
    BW["Billing worker"]
    MIG["One-shot migration job"]
    PG1[("PostgreSQL primary")]
    R1[("Redis")]
    A1 & A2 & SCH & BW --> PG1
    A1 & A2 & SCH --> R1
  end

  subgraph Standby["Warm standby host"]
    T2["Tunnel connector<br/>idle until promoted"]
    PG2[("PostgreSQL replica")]
    WD["Watchdog + lease"]
  end

  CF --> T1
  CF -.-> T2
  PG1 -- "streaming replication" --> PG2
  WD -. "health + lease" .-> Primary
  Primary -- "scheduled backups" --> OFF[("Off-site backup copy")]

  classDef edge stroke:#f0883e,stroke-width:2px
  classDef core stroke:#a371f7,stroke-width:2px
  classDef data stroke:#3fb950,stroke-width:2px
  classDef standby stroke:#8b949e,stroke-width:1px,stroke-dasharray:4 3
  class CF,T1 edge
  class LB,A1,A2,SCH,BW,MIG core
  class PG1,R1,OFF data
  class T2,PG2,WD standby
```

- **No inbound ports.** The hosts only dial out to Cloudflare. There is no public IP to scan, and TLS ends at the edge.
- **Process roles from one image.** The API replicas, scheduler, billing worker and migration job are the same build started in different modes. Migrations run as a one-shot job before the API starts, never on app boot from several replicas at once.
- **Horizontal-safe by design.** Two API replicas run behind the load balancer from day one. That forced the shared-state questions early: rate limits and WebSocket fan-out go through Redis, and cron jobs run only in the scheduler.

## Failover

```mermaid
sequenceDiagram
  participant P as Primary
  participant L as Lease
  participant S as Standby watchdog

  loop lease renewal
    P->>L: Renew lease
    S->>L: Check lease
  end
  Note over P: Primary goes down
  S->>L: Lease expired
  S->>S: Promote replica, start the stack
  S->>S: Bring its tunnel connector online
  Note over S: Traffic now lands on the standby
```

The lease is held in a store outside both hosts, and taking it over is a compare-and-set after it expires, so only one host can hold it. The watchdog also stops the losing side's workers. Promotion is automatic. Failing back is a deliberate, runbook-driven step.

The honest limit, at this stage:
- **Replication is asynchronous.** A failover can lose the most recent writes that had not reached the standby yet. Synchronous replication would cost write latency on every stamp, which is not worth it yet.

## Observability and recovery

- **Sentry** on the backend and the mobile app, with release tracking so a regression maps to a build.
- **Health checks** keep liveness ("is the process up?") separate from readiness ("can it reach Postgres and Redis?"). Each consumer can check the one it needs.
- **Operational notifications** go to a chat channel: failover events, billing anomalies and admin review queues.
- **Backups** run on a schedule, with an off-site copy and a freshness check that alerts if the newest backup is too old. Restores are **rehearsed**, because a backup that has never been restored is a hope, not a backup.
- **Audit log** with tamper evidence: hash-chained checkpoints make an edited or deleted row detectable.

## Delivery

- **CI** on both repos runs the unit and integration suites, dependency security scans, contract tests for external payloads, security gates, and a locale-parity check that fails the build if a translation key is missing in any language.
- **Mobile releases.** Store builds are produced locally rather than on a paid cloud build service. JavaScript-only fixes ship over the air through a **self-hosted, code-signed update manifest**, so a fix reaches users in minutes without a store review. Native changes go through the stores.
- **Cloud path.** Terraform for an AWS target (managed database, containers, queue and scheduler) is written and validated in CI but not applied. The move is a planned step for when traffic or revenue justifies the fixed cost.

---

[← Billing](04-billing.md) · [Overview](../README.md) · [Internationalisation →](06-i18n.md)
