# Authentication and sessions
<sub>[Stampifi architecture](../README.md) › Design doc 2 of 7</sub>

Customers in a café queue will not create a password. Phone-number sign-in is the only identity most of them will accept, and it also gives every merchant a natural customer key. Stampifi uses Firebase for the hard part, SMS delivery and verification, and keeps everything after that first-party.

## Sign-in

```mermaid
sequenceDiagram
  autonumber
  actor U as User
  participant App as Mobile app
  participant FB as Firebase Auth
  participant API as Backend
  participant DB as Sessions

  U->>App: Phone number
  App->>FB: Request SMS code
  FB-->>U: SMS
  U->>App: Enter code
  App->>FB: Verify code
  FB-->>App: Firebase ID token
  App->>API: Exchange ID token
  API->>API: Verify token with Firebase Admin, require a verified phone
  API->>DB: Create session
  API-->>App: Stampifi access + refresh tokens
  Note over App,API: From here on, Firebase tokens are never used as API credentials
```

**Why exchange the token instead of using Firebase tokens directly?** The backend needs to revoke a session at once, for example after a security event, a role change or a stolen device. It also needs to attach role and session state to each token. A third-party token can't give either guarantee.

## Google and Apple sign-in

Social sign-in is offered for convenience. The provider's ID token is verified against its published signing keys. A new social account gets a **restricted session** until the user also verifies a phone number, so the phone stays the one key for loyalty data.

## Sessions

```mermaid
stateDiagram-v2
  [*] --> Active: sign-in
  Active --> Active: refresh (rotated)
  Active --> Revoked: sign-out, security event, role change, admin action
  Revoked --> [*]
  Active --> Expired: idle timeout
  Expired --> [*]
```

- Refresh tokens are rotated, with reuse detection.
- Revocation is checked on **every** authenticated request, so a revoked session fails on its very next call rather than when its token expires.

## Roles and authorisation

| Role | Can |
|---|---|
| Customer | Collect stamps, see cards and rewards, manage their own data |
| Merchant owner | Manage places, cards, staff, billing and analytics for places they own |
| Staff | Run stamping on the places they were invited to, with the permissions the owner granted |
| Admin | Internal review and support tools |

Authorisation has two layers: a capability check on each route ("can this role call this?"), and an ownership check on each object ("does this merchant own this place?"). Both are declared in one matrix and covered by tests, so a new endpoint without a decision shows up in review instead of shipping open.

---

[← Check-in](01-check-in.md) · [Overview](../README.md) · [Wallet passes →](03-wallet.md)
