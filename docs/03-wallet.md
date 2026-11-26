# Wallet pass lifecycle
<sub>[Stampifi architecture](../README.md) › Design doc 3 of 7</sub>

Many customers will never open a loyalty app, but they do open Apple Wallet or Google Wallet. A pass puts the card on the lock screen with no install. The design challenge is that each wallet platform has its own update model, and the pass has to stay correct after every stamp, reward and revocation.

## Principle: the pass is a credential, not a balance

The pass identifies the customer's card. It does **not** carry authority. Staff still tap **Send** for every stamp, and the backend stays the only source of truth for progress. That keeps a copied or forwarded pass low-risk by design, instead of depending on keeping the pass secret.

## Lifecycle

```mermaid
stateDiagram-v2
  [*] --> Issued: customer taps "Add to Wallet"
  Issued --> Registered: device registers for updates (Apple)
  Issued --> Saved: object created via API (Google)
  Registered --> Updated: stamp / reward / card change
  Saved --> Updated
  Updated --> Updated
  Updated --> Revoked: card deleted, account deleted, pass replaced
  Registered --> Revoked
  Saved --> Revoked
  Revoked --> [*]
```

## Apple Wallet

```mermaid
sequenceDiagram
  autonumber
  participant API as Backend
  participant APNs as Apple Push
  participant Dev as iPhone Wallet

  API->>Dev: Signed .pkpass (built and signed server-side)
  Dev->>API: Register device for this pass (PassKit web service)
  Note over API: Later, a stamp is approved
  API->>APNs: Empty "pass changed" push
  APNs-->>Dev: Wake
  Dev->>API: Which passes changed since the last update?
  API-->>Dev: List
  Dev->>API: Fetch latest pass
  API-->>Dev: Re-signed .pkpass with new progress
```

The backend implements Apple's pass web service: device registration, change polling and pass delivery. Pushes carry no data. The device always pulls the newly signed pass, so a push can never put state on the device by itself.

## Google Wallet

Google keeps the pass object on its side. The backend maps each card to a loyalty object and **patches** it when progress changes. It can also attach a short message, such as "reward unlocked". There is no device registration to manage, but every update is an outbound API call that can fail.

## Reliability

- Wallet updates run **after** the stamp commits. They never sit inside the stamping transaction, so a slow Apple or Google endpoint can't slow the counter down.
- Revocations go into a durable queue and a background job drains it with retries. A deleted account's pass is withdrawn even if the provider was down at the time.
- A revoked or replaced pass is refused at scan time, so a stale copy can't start a stamping session.

---

[← Authentication](02-auth.md) · [Overview](../README.md) · [Billing →](04-billing.md)
