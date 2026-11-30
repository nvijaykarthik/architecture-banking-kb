# [C5] Revenue models and fees — BRIEF

> **Category:** C5 Economics & Strategic Value · **Difficulty:** ◔ · **Banking-relevant:** yes / 💳

> **In one sentence:** A custody revenue model explains which services the bank charges for and how those charges are calculated.

> **Why an architect or trainee should care:** Pricing affects product design, billing systems, client disclosures, profitability, and how easily clients can understand their statements.

## Quick definition

Custody revenue may come from account or asset-based fees, transaction charges, event processing, reporting, foreign-market services, and separately agreed ancillary services. Actual fee schedules vary by provider and contract. A sound model connects each charge to a clear service or agreed commercial basis and can calculate, explain, and reconcile it.

## Common fee bases

- **Asset-based:** Calculated from assets held or serviced, often using a rate and minimum.
- **Transaction-based:** Charged for an instruction, settlement, or other defined event.
- **Service-based:** Charged for a defined additional service or reporting arrangement.
- **Pass-through:** External costs charged under the contract, with clear handling of markup if any.

## Mental model

The client agreement defines what may be charged; the fee engine turns eligible events and balances into amounts; billing explains the charges; finance reconciles what was billed and collected.

```mermaid
flowchart LR
    Contract[Agreement and fee schedule] --> Rules[Versioned fee rules]
    Activity[Balances and service events] --> Rules
    Rules --> Calculate[Calculate charge]
    Calculate --> Bill[Client statement or invoice]
    Bill --> Reconcile[Reconcile billed, collected, and waived]
```

## Banking example

A client agreement may specify a periodic custody fee based on eligible holdings, with minimums and listed transaction charges. The fee engine uses approved positions and event records, applies the effective schedule, and provides a calculation trail so client service can explain a charge.

## Common mix-ups

- **Custody fee vs. asset-management fee:** Custody pays for safekeeping and servicing; management fees pay for investment decision-making under a separate mandate.
- **Revenue vs. yield:** Securities-lending or cash-related income has separate permissions, risks, and contractual treatment; it is not automatically a custody fee.
- **Gross charge vs. net income:** Waivers, taxes, pass-through costs, and collection timing can change the amount retained.

**Status:** See the companion detail: `details/C5-02-revenue-models-fees.md`.
