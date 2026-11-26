# Billing and entitlements
<sub>[Stampifi architecture](../README.md) › Design doc 4 of 7</sub>

Customers use Stampifi free. Merchants pay a monthly subscription. Billing has to be correct in both directions: a paying shop must never lose stamping mid-rush, and a shop that has stopped paying must not keep issuing value. This page covers the concepts. Prices and plan limits are product decisions and live on the website, not here.

## Shape

```mermaid
flowchart LR
  O["Owner taps Upgrade"] --> TX["Backend creates<br/>a checkout transaction"]
  TX --> CO["Hosted checkout page<br/>(Paddle.js)"]
  CO --> PD["Paddle"]
  PD -. "signed webhook" .-> WH["Webhook endpoint"]
  WH --> V{"Signature valid<br/>over the raw body?"}
  V -- no --> X["Reject"]
  V -- yes --> IN["Record the event<br/>once (idempotent)"]
  IN --> BW["Billing worker"]
  BW --> ENT["Update entitlements"]
  ENT --> GATE["Feature gates"]
```

## Decisions

- **Provider: Paddle.** Paddle acts as merchant of record, which takes sales-tax and VAT handling off a one-person company that sells into several countries. Billing goes through a provider abstraction; Paddle is the only implementation today. An earlier Stripe integration was retired.
- **The server creates the transaction.** The client never says what it is buying or for how much. It asks for a plan, and the backend builds the transaction.
- **Webhooks are the only source of truth.** The checkout redirect is treated as UX only. Access changes only when a verified webhook arrives.
- **Verify over the raw body.** The signature is checked against the exact bytes received, before any JSON parsing. Re-serialising first is a classic way to break or bypass HMAC verification.
- **Idempotent event log.** Every provider event is recorded once, keyed by its ID. Retried or reordered deliveries can't grant twice or downgrade by mistake.
- **A separate billing worker.** Provider calls and the slow parts of reconciliation run in their own process. A payment-provider outage degrades billing and nothing else.

## Entitlements

```mermaid
flowchart TB
  P["Plan tier"] --> F["Feature catalogue"]
  G["Admin grant"] --> F
  F --> A["Per-merchant access"]
  A --> S["Feature checks across the app"]
```

- Plans are tiers, mapped to a feature catalogue. The app asks "may this merchant do X?", never "is this merchant on plan Y?". That way a new plan or a promotion is a data change, not a code change.
- Admin grants go through the same entitlement path. Each one carries an idempotency key, so a double-click can't grant twice.
- Plan changes that would leave a merchant over a limit follow a written policy, decided ahead of time instead of improvised per ticket.

---

[← Wallet passes](03-wallet.md) · [Overview](../README.md) · [Deployment →](05-deployment.md)
