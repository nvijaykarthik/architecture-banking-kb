# [C2] Fund valuation and net asset value — BRIEF

> **Category:** C2 Core Business Flows · **Difficulty:** ◑ · **Banking-relevant:** yes / 💳

> **In one sentence:** A fund’s net asset value (NAV) is the value of its assets minus its liabilities at a stated valuation time; NAV per unit divides that amount by the number of units outstanding.

> **Why this matters:** Fund trades, subscriptions, redemptions, and reports may depend on a valuation. Incorrect prices, stale data, or missed accruals can affect investors and require corrections.

## Quick explanation

The fund’s valuation process brings together holdings, cash, market prices, accrued income, expenses, and other relevant adjustments. It applies the fund’s valuation policy and calculates net assets. The fund administrator or another appointed party often performs this calculation; the custodian may supply position and cash records and perform oversight or reconciliation, depending on the service arrangement.

**Formula:** net assets = valued assets − liabilities. **NAV per unit = net assets ÷ units outstanding.**

## Key terms

- **Valuation date and time:** The point at which the fund values its assets and liabilities.
- **Market value:** A value based on available market information; some assets require an approved valuation method when no reliable quoted price exists.
- **Accrual:** Income earned or expense incurred but not yet received or paid.
- **NAV per unit:** Net assets divided by the number of units outstanding.
- **Pricing error:** A material error in an input, method, calculation, or output that may require investigation and correction under fund policy and applicable rules.

## Mental model

Gather the fund’s positions and cash, value each item under the fund’s policy, include liabilities and accruals, calculate net assets and per-unit value, review exceptions, approve, publish, and retain the calculation evidence.

```mermaid
flowchart LR
    Holdings[Holdings and cash] --> Value[Value under fund policy]
    Prices[Prices and valuation inputs] --> Value
    Accruals[Income, expenses, liabilities] --> NetAssets[Calculate net assets]
    Value --> NetAssets
    Units[Units outstanding] --> PerUnit[NAV per unit]
    NetAssets --> PerUnit
    PerUnit --> Review[Review, approve, publish]
```

## Banking example

A fund administrator calculates a daily NAV using holdings and cash records supplied by the custodian, prices from approved sources, and the fund’s valuation policy. A price that is missing or outside a tolerance is escalated for review before the NAV is finalised. The custodian’s role depends on the agreed service and fund structure.

## Common mix-ups

- **NAV vs. NAV per unit:** NAV is the fund’s total net assets; NAV per unit divides that total by units outstanding.
- **Custody records vs. fund valuation:** Position records are an input; valuation applies prices, policies, liabilities, and approvals.
- **Market price vs. fair value:** A quoted price may be available, but some holdings require a valuation method under the fund’s policy.

**Status:** See the companion detail: `details/C2-07-nav-valuation.md`.
