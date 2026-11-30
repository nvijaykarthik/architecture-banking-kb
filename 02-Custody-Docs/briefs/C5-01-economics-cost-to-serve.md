# [C5] Custody economics: cost to serve — BRIEF

> **Category:** C5 Economics & Strategic Value · **Difficulty:** ◔ · **Banking-relevant:** yes / 💳

> **In one sentence:** Cost to serve estimates the resources a bank uses to support a custody client, account, or activity.

> **Why an architect or trainee should care:** Knowing the main cost drivers helps the bank price services, choose where to automate, and understand which processes make a client relationship costly or efficient.

## Quick definition

Custody costs include people, technology, market access, sub-custody, controls, and client support. Some costs rise with every account or transaction; others are shared across many clients. A useful model connects actual operational activity to cost instead of dividing total costs evenly across accounts.

## Key terms

- **Direct cost:** A cost clearly linked to an activity or client, such as a market transaction fee.
- **Allocated cost:** A shared cost assigned using a stated method, such as a share of platform operations.
- **Cost driver:** A measurable activity that helps explain cost, such as settlement instructions or manual breaks.
- **Cost to serve:** The estimated cost of providing agreed services to a client or segment over a defined period.

## Mental model

Start with service activity, measure the resources it uses, and assign direct and shared costs transparently. Compare that estimate with revenue and service outcomes before changing pricing or service design.

```mermaid
flowchart LR
    Service[Client service scope] --> Activity[Accounts, trades, events, support]
    Activity --> Resources[People, systems, market and provider fees]
    Resources --> Cost[Cost to serve estimate]
    Revenue[Fees and other income] --> Economics[Client or segment economics]
    Cost --> Economics
    Economics --> Decisions[Pricing, automation, service design]
```

## Banking example

Two clients hold similar asset values, but one has a few domestic positions while the other requests many cross-border settlements, custom reports, and manual corporate-action handling. Their asset value is similar; their activity and provider costs may not be. A cost model makes the difference visible without assuming the more complex client is automatically unprofitable.

## Common mix-ups

- **Cost to serve vs. price:** Cost estimates resource use; price is a commercial decision that also reflects value, competition, contracts, and conduct obligations.
- **Allocated cost vs. exact marginal cost:** An allocation is a management estimate and may not equal the cost of serving one additional transaction.

**Status:** See the companion detail: `details/C5-01-economics-cost-to-serve.md`.
