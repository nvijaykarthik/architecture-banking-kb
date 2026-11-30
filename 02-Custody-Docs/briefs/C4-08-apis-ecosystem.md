# [C4] APIs and open ecosystem — BRIEF

> **Category:** C4 Technology & Data · **Difficulty:** ◑ · **Banking-relevant:** yes / 💳

> **In one sentence:** APIs let custody systems exchange information and requests with clients, market providers, and other bank systems in a controlled, agreed format.

> **Why an architect or trainee should care:** An API makes connection easier to reuse, but it does not by itself make a request safe, correct, or legally authorised. The bank still needs identity checks, permissions, validation, audit records, and a way to handle delays or failures.

## Quick definition

An application programming interface (API) is a defined way for one system to ask another system for information or an action. A custody API might return a position, provide corporate-action details, or accept a settlement instruction. The provider controls what the API supports; the client and provider must agree on meaning, security, service levels, and error handling.

## Key terms

- **API contract:** The agreed request, response, field meanings, and error behavior.
- **Authentication:** How a system proves its identity.
- **Authorisation:** What that identity is allowed to see or do.
- **Idempotency:** A safeguard that helps prevent a retried request from doing the same action twice.
- **Event notification:** A message that tells a subscriber something changed, rather than waiting for it to ask repeatedly.

## Mental model

Treat an API as a controlled service counter between systems. The gateway checks who is asking and applies traffic limits; the custody service checks the request and business rules; the audit trail records the result. For time-sensitive or long-running work, the caller also needs a status or acknowledgement path.

```mermaid
flowchart LR
    Client[Bank or client system] --> Gateway[Secure API gateway]
    Gateway --> Service[Custody service]
    Service --> Records[Position and instruction records]
    Service --> Audit[Audit and monitoring]
    Service -->|response or status| Gateway
    Gateway --> Client
```

## Banking example

A bank portal requests a client’s latest settled positions. The API verifies the bank’s identity and the user’s access, returns only permitted accounts, and records the request. A separate instruction API would need stronger checks, validation, duplicate protection, and confirmation of whether the instruction was accepted or rejected.

## Common mix-ups

- **API vs. data feed:** An API is an interface contract; a feed is a delivery pattern and may use an API or another transport.
- **Authentication vs. authorisation:** Proving identity does not grant every permission.
- **Request accepted vs. business completed:** An acknowledgement may mean only that the request was received, not that settlement or processing finished.

**Status:** See the companion detail: `details/C4-08-apis-ecosystem.md`.
