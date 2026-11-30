# C4-05 Integration architecture — BRIEF

> **Category:** C4 — Technology & Data · **Audience:** New custody and banking professionals
> **Companion detail:** `details/C4-05-integration-architecture.md`

## In one sentence

Integration architecture is the plan for how systems exchange information and work together safely and reliably.

## Why it matters

A custody service may connect to client systems, market infrastructures, sub-custodians, payment systems, and internal applications. Each connection needs clear message meaning, security, timing, and error handling. Poorly managed links create duplicate work, mismatched records, and hard-to-trace failures.

## Key ideas

- **Interface:** The agreed way one system sends information to another, such as an API, message, or file.
- **Data contract:** The agreed fields, meanings, and rules for a message.
- **Adapter:** A component that translates between one system’s format and another’s.
- **Routing:** Choosing where a message should go.
- **Retry and exception handling:** What happens when a message cannot be delivered or accepted.
- **Traceability:** Being able to follow a message and its status through the process.

## A simple picture

```mermaid
flowchart LR
    A[Client or market system] --> B[Secure connection]
    B --> C[Validate and translate]
    C --> D[Custody service]
    D --> E[Status or response]
    C --> F[Exception queue and review]
```

## Custody example

A client sends a settlement instruction. The receiving service checks the sender and required fields, translates the message if needed, and sends it to the appropriate processing system. It returns a status and records the message ID. If the instruction is invalid or cannot be delivered, it is held for investigation instead of disappearing silently.

## Remember

There is no single integration pattern that fits every connection. A shared format may reduce repeated translation, but systems still need clear ownership, compatible meanings, security, and a plan for failures and changes.

## Quick recall

For one interface, can you explain what is sent, who owns the connection, how success is confirmed, and what happens on failure?

---
**Status:** ☐ Not started · ☐ In progress · ☐ Reviewed
