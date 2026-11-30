# [C6] Account lifecycle — BRIEF

> **Category:** C6 Organization & Service · **Difficulty:** ◑ · **Banking-relevant:** yes / 💳

> **In one sentence:** Account lifecycle describes how a custody account is opened, maintained, changed, restricted when needed, and eventually closed.

> **Why this matters:** Clear account states help teams know which services are permitted, which reviews are due, and what must happen to assets and records when a relationship ends.

## Quick explanation

An account lifecycle is not always a single fixed sequence. A typical account is opened, becomes active, may be reviewed or restricted, and is eventually transferred or closed. A death notification, sanctions concern, legal order, or client request can trigger special handling. The legal steps and permitted actions depend on the account, mandate, jurisdiction, and circumstances.

## Key terms

- **Lifecycle state:** The account’s current operational status, such as opening, active, restricted, closure in progress, or closed.
- **Transition:** A recorded change from one state to another, with a reason and required approvals.
- **Restriction:** A control limiting some account activity while a review or legal process is underway.
- **Retention:** Keeping records for the period required by law and bank policy after closure.

## Mental model

For each state, define what activity is allowed, who owns the next step, what evidence is needed, and how the state is changed. Preserve the history so staff can explain who changed the account status, when, and why.

```mermaid
stateDiagram-v2
    [*] --> Opening
    Opening --> Active: checks and agreements complete
    Active --> Review: scheduled or triggered review
    Review --> Active: resolved
    Review --> Restricted: action required
    Restricted --> Active: restriction lifted with approval
    Active --> Closure: client or bank initiates closure
    Closure --> Closed: assets and obligations resolved
    Closed --> Retained: records held under retention rules
```

## Banking example

A client asks to close an account. The bank confirms authority, checks open trades, unsettled cash, pending corporate actions, fees, and transfer instructions, then moves remaining assets as agreed. The account is marked closed only after operational steps are complete; records are retained under applicable rules.

## Common mix-ups

- **Account lifecycle vs. account management:** Lifecycle defines states and transitions; account management carries out ongoing client and operational work.
- **Restricted vs. closed:** A restriction limits activity; it does not mean the account has been closed or that all activity is prohibited.

**Status:** See the companion detail: `details/C6-06-account-lifecycle.md`.
