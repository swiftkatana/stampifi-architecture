# Check-in: from scan to stamp
<sub>[Stampifi architecture](../README.md) › Design doc 1 of 7</sub>

Getting a stamp is the moment the whole product exists for. It happens at a busy counter, with a queue, in under five seconds. It is also the only place where value is created, so it is the main target for abuse. The design keeps the happy path to one scan and one tap, and puts every safety check behind that tap.

## How a stamp is collected

Staff confirm every stamp. Either the staff tablet scans the customer's code (QR or NFC), or the customer scans a code at the counter, which only creates a request for staff to approve.

## Main flow: staff scans customer

```mermaid
sequenceDiagram
  autonumber
  actor Cu as Customer phone
  actor St as Staff tablet
  participant API as Backend
  participant DB as PostgreSQL
  participant RT as Realtime + push

  Cu->>Cu: Show signed, short-lived code (QR or NFC)
  St->>API: Scan code
  API->>API: Verify signature, expiry, card, billing access
  API-->>St: Issue session (customer, card, progress)
  St->>API: Item count + Send
  API->>DB: Approve inside a serializable transaction, with a row lock
  Note over API,DB: Idempotent: a retried Send cannot double-stamp
  DB-->>API: Committed
  API->>RT: Emit progress event, and push if the app is closed
  RT-->>Cu: "Stamp added, 7 of 10"
```

## Request lifecycle

```mermaid
stateDiagram-v2
  [*] --> Pending: scan or customer request
  Pending --> Approved: staff Send / approve
  Pending --> Rejected: staff reject, or expiry
  Approved --> Voided: staff undo (recorded in the ledger)
  Approved --> [*]
  Rejected --> [*]
  Voided --> [*]
```

- **Approval is serializable and idempotent.** Two tablets, a double-tap or a network retry all end up as one stamp. Each layer covers a different failure: the idempotency key turns a repeated request into the same result, and the serializable transaction with a row lock stops two different requests from both spending the same card state.
- **Side effects happen after commit.** The push notification and the wallet update are written to an outbox inside the same transaction, then delivered by a worker that retries. A customer is never told about a stamp that was rolled back, and a crash cannot lose the notice of one that was not. Live socket updates are best effort; the tablet and phone re-sync from a snapshot on reconnect.
- **Undo is a ledger entry, not a delete.** Voiding a stamp writes a reversal record, so billing usage and analytics stay consistent.

## Abuse controls

Stamping is rate-limited, needs an active merchant subscription, and every stamp needs a staff tap. Other anti-fraud controls are intentionally not described here.

## Rewards

Progress rolls into reward unlocks. Timed work, such as expiring old rewards, runs in the scheduler process.

---

[Overview](../README.md) · [Authentication →](02-auth.md)
