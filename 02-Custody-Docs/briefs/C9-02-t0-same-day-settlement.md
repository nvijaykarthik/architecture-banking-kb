# [C9] T+0 and same-day settlement — BRIEF

> **Category:** C9 Emerging & Systemic · **Difficulty:** ○ · **Banking-relevant:** yes / 💳

> **In one sentence:** T+0 settlement means a trade is scheduled to settle on the same business day it is agreed, while same-day processing can also describe payments or steps that do not settle the whole trade.

> **Why an architect or trainee should care:** Faster settlement can shorten the period when a trade is unsettled, but it also compresses the time for matching, funding, fixing errors, and responding to failures.

## Quick explanation

The “T” is the trade date; T+0 means settlement is intended for that same date. It does not necessarily mean instant settlement. Securities settlement commonly links delivery and payment through delivery versus payment (DvP), under the rules of the relevant market system. Faster timing does not remove liquidity needs; participants may need cash and securities earlier and with less time to correct problems.

## Key terms

- **Trade date:** The date the transaction is agreed.
- **Settlement date:** The date the transaction is due to complete.
- **T+0:** Settlement on the trade date, under the relevant market calendar and rules.
- **DvP:** A method linking securities delivery to payment to reduce principal risk.
- **Intraday liquidity:** Funds available during the business day to meet payment and settlement obligations.

## Mental model

Faster settlement compresses the chain: execution, matching, funding, instruction, and settlement must all happen sooner. The design question is not only “How fast?” but also “What liquidity, controls, cut-offs, and recovery are needed?”

```mermaid
flowchart LR
    Trade[Agree trade] --> Match[Match and validate]
    Match --> Fund[Make cash and securities available]
    Fund --> DvP[Settle using market rules, such as DvP]
    DvP --> Confirm[Confirm and update records]
    Failure[Break or funding shortfall] --> Resolve[Repair, defer, or fail under market rules]
    Match --> Failure
    Fund --> Failure
```

## Banking example

Moving from T+1 to T+0 for a market would require participants to complete matching, funding, and instructions earlier on trade date. The bank would assess whether clients and providers can meet the tighter cut-offs and whether liquidity and exception teams can operate the process reliably.

## Common mix-ups

- **T+0 vs. instant payment:** A payment system may move money quickly without settling a securities trade.
- **T+0 vs. atomic settlement:** Same-day settlement is about timing; atomic settlement is about coordinating multiple legs so they complete together or not at all.
- **Faster settlement vs. lower liquidity need:** Earlier settlement can increase the need to have cash or securities ready sooner.

## Further reading

- [CPMI-IOSCO Principles for Financial Market Infrastructures](https://www.bis.org/committees/cpmi/pfmi/overview): settlement finality and financial-market infrastructure principles.
- [BIS, On the future of securities settlement](https://www.bis.org/publications/future-securities-settlement): discusses DvP and liquidity considerations.

**Status:** See the companion detail: `details/C9-02-t0-same-day-settlement.md`.
