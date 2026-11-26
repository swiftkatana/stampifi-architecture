# Key engineering decisions and trade-offs
<sub>[Stampifi architecture](../README.md) › Design doc 7 of 7</sub>

Each entry says what was chosen, what it was weighed against, and the cost that was accepted.

### 1. Modular monolith, not microservices
**Chose:** one NestJS codebase with about 50 modules (auth, cards, stamp requests, wallet, billing, notifications and others), one database, and several process roles.
**Over:** separate services per domain.
**Why:** one engineer, one deploy, and transactions that span domains. Approving a stamp touches the card, the visit, rewards and billing usage in one serializable transaction. With services, that would be a saga.
**Cost:** module boundaries are enforced by convention and review, not by the network. The split into process roles (API, scheduler, billing worker) keeps the door open to pulling a module out later.

### 2. First-party sessions on top of Firebase phone auth
**Chose:** Firebase only for SMS verification, exchanged once for Stampifi's own tokens.
**Over:** using Firebase ID tokens as API credentials.
**Why:** instant revocation, role-aware sessions, and no lock-in for anything after sign-in.
**Cost:** owning token rotation, reuse detection and the session store.

### 3. A human confirms every stamp
**Chose:** a staff tap on **Send** for every stamp, whatever the customer presents (QR, NFC or a Wallet pass). The store's own QR code only creates a request.
**Over:** self-service stamping from a printed code.
**Why:** a printed code gets photographed and shared within a day. A human in the loop costs one tap and removes the easiest way to fake stamps.
**Cost:** a little friction at the counter. The tablet flow is built so that tap is the only one.

### 4. Correctness at the database, not in application locks
**Chose:** serializable isolation, row locks and idempotency keys on stamp approval and billing events.
**Over:** in-memory locks or "check, then write".
**Why:** two API replicas, retries on flaky café Wi-Fi, and double-taps all end in the same place: the database. The guarantee has to live there.
**How:** idempotency keys are unique constraints in PostgreSQL, not entries in a cache, so they survive a restart and a failover. A serialization conflict is retried automatically; any other error is not.
**Cost:** serialization retries under contention, which is rare at the scale of one shop counter.

### 5. Side effects after commit, ledgers instead of deletes
**Chose:** push notifications and wallet updates are written to an outbox in the same transaction as the stamp, and a worker delivers them with retries. Live socket events go out after commit as best effort; the phone and tablet re-sync from a snapshot when they reconnect. Undo writes a reversal entry.
**Why:** a customer must never see a stamp that was rolled back, and billing usage has to be explainable after an undo.
**Cost:** outbox tables, a delivery worker and more rows to keep. A crash between commit and a socket event can drop that one live update, which the reconnect snapshot repairs.

### 6. Self-hosted production with a written cloud exit
**Chose:** Docker Compose on self-managed hosts behind Cloudflare Tunnel, with a warm standby and lease-based failover.
**Over:** a managed cloud from day one.
**Why:** near-zero fixed cost before revenue, with no public ports. Two API replicas run from the start, so the code is already horizontal-safe.
**Cost:** I run the hosts, backups and failover myself. That is mitigated by rehearsed restores and by Terraform for the AWS target, written and validated in CI but not applied.

### 7. One scheduler process owns all timed work
**Chose:** cron jobs (reward expiry, revocation drains, retention purges) register only in a dedicated scheduler process.
**Over:** schedules inside every API instance.
**Why:** with N replicas, an in-process cron runs N times. Moving the jobs out fixes that by construction, not with distributed locks.
**Cost:** one more process to monitor.

### 8. Self-hosted, code-signed OTA updates
**Chose:** a backend-served update manifest, signed, for production builds.
**Over:** only the hosted update service.
**Why:** control over rollout and rollback, and a signature the app verifies, so a compromised channel can't ship code.
**Cost:** owning manifest signing and the key-rotation process.

### 9. Realtime first, push as the fallback
**Chose:** Socket.IO (fan-out across replicas through Redis) for the counter, with an Expo push always created for when the app is closed.
**Why:** staff and customers see the stamp land in under a second, and nobody misses one because their app was in the background.
**Cost:** two delivery paths to keep consistent, so they share one event source after commit.

### 10. Translations are a build gate
**Chose:** CI fails on any key missing in any of the six languages.
**Why:** a missing key shows the raw key to a customer, which in Hebrew or Thai looks like a broken app.
**Cost:** every string change ships in all six languages at once.

---

[← Internationalisation](06-i18n.md) · [Overview](../README.md)
