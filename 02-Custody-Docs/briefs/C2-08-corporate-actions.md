# [C2] Corporate actions — BRIEF

> **Category:** C2 Core Business Flows · **Difficulty:** ◑ · **Banking-relevant:** yes / 💳

> **In one sentence:** A corporate action is an event announced by a company or fund that changes an investment or gives investors a payment or choice.

> **Why an architect or trainee should care:** Notices and instructions pass through several firms and have deadlines. A missed or incorrectly applied event can leave a client with the wrong cash or number of shares, or cause the client to lose an opportunity to make a choice.

## Quick definition

Examples include dividends, share splits, rights offers, mergers, and takeover offers. A custodian receives event information, works out which recorded holdings may be affected, passes notices to clients, collects client choices when needed, sends valid instructions onward, and updates records when the event completes. The issuer or its agent and market infrastructure define the event; the custodian administers its part of the process.

## Key terms

- **Announcement date:** When the event is made public.
- **Ex-date:** The date from which a buyer generally no longer receives the event entitlement under the market’s rules.
- **Record date:** The date used to determine eligible holdings, subject to the market’s settlement and entitlement rules.
- **Election:** A choice the investor can make, such as accepting cash or shares in an offer.
- **Mandatory event:** An event processed for eligible holders without a client choice, such as many share splits.
- **Voluntary event:** An event that requires an investor to choose whether or how to participate.
- **Default option:** What happens if no valid choice is received by the deadline.

## A simple mental model

Treat an event like a time-sensitive case with a clear trail: receive the notice, validate it, identify affected positions, tell clients, gather instructions, submit them before the market deadline, apply the result, and reconcile records and cash. Each step needs an owner and an audit trail.

```mermaid
flowchart LR
    Notice[Receive and validate notice] --> Positions[Identify eligible holdings]
    Positions --> Notify[Notify client and show deadline]
    Notify --> Choice{Client choice needed?}
    Choice -->|No| Process[Process event]
    Choice -->|Yes| Election[Collect and validate choice]
    Election --> Submit[Send before market deadline]
    Submit --> Process
    Process --> Reconcile[Update records and reconcile]
    Reconcile --> Report[Confirm outcome to client]
```

## Banking example

A company offers shareholders cash or shares in a takeover. The custodian sends the offer details and deadline to the bank. The bank checks the client’s eligible position, records the client’s choice, and sends the instruction through the custody chain. After the event, the bank checks that the cash or new shares match the confirmed result before updating the client’s statement.

## Common mix-ups

- **Corporate action vs. ordinary trade:** A corporate action is initiated by an issuer or fund and applies under event rules; an ordinary trade is an investor’s order to buy or sell.
- **Mandatory vs. voluntary:** A mandatory event is applied to eligible holders; a voluntary event needs an election or follows a stated default.
- **Record date vs. ex-date:** Both help determine entitlement, but they serve different purposes and their relationship depends on the market’s settlement rules.

## Quick recall

Explain the lifecycle in order: **notice → affected positions → client notice → election (if needed) → market instruction → booking → reconciliation and confirmation**. Mention deadlines, default handling, and the need to investigate mismatches.

**Status:** See the companion detail: `details/C2-08-corporate-actions.md`.
