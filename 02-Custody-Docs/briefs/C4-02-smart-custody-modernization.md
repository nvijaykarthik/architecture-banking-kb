# [C4] Custody platform modernization — BRIEF

> **Category:** C4 Technology & Data · **Difficulty:** ◑ · **Banking-relevant:** yes / 💳

> **In one sentence:** Custody platform modernization updates aging systems and connections so they can support current products, controls, and client needs more reliably.

> **Why this matters:** Modernization affects settlement, statements, corporate actions, data quality, resilience, and the cost of change. It is a business and operating-model decision, not simply a move from batch processing to real time.

## Quick explanation

Many custody platforms combine long-running core systems with newer APIs, event streams, and cloud services. Modernization may improve selected functions while keeping reliable batch processes where they still fit. The target depends on the service, market cut-offs, data needs, resilience requirements, provider capabilities, and migration risk.

## Key terms

- **API:** A defined way for systems to request information or an action.
- **Event-driven processing:** Systems notify one another when a business event occurs.
- **Event sourcing:** A data design that stores changes as a sequence of events and rebuilds current views from them.
- **Strangler migration:** Replacing a legacy capability gradually while old and new systems operate together.
- **Core ledger:** The controlled record of positions, cash, or transactions for a defined business purpose.

## Mental model

Modernize capability by capability: identify the business problem, define a controlled boundary, connect the new component, reconcile it with the existing record, and migrate users and data in stages.

```mermaid
flowchart LR
    Client[Clients and bank systems] --> Interface[APIs, events, and market messages]
    Interface --> Modern[Modern service components]
    Modern --> Core[Custody core and records]
    Core --> Reconcile[Reconciliation and controls]
    Legacy[Legacy platforms] --> Adapter[Managed adapters]
    Adapter --> Interface
    Reconcile --> Monitor[Operations and audit monitoring]
```

## Banking example

A bank may add an API for clients to view settled positions while the core custody ledger remains unchanged. The API must display the data’s as-of time, handle unavailable sources, and reconcile with the ledger. A later phase could replace the legacy position service after testing and migration controls are ready.

## Common mix-ups

- **Modernization vs. real-time:** A modern platform may still use batch where timing and control needs support it.
- **Event streaming vs. event sourcing:** Streaming transports events; event sourcing stores them as the basis for rebuilding state.
- **Cloud migration vs. modernization:** Moving hosting alone does not fix data, workflow, or control problems.

**Status:** See the companion detail: `details/C4-02-smart-custody-modernization.md`.
