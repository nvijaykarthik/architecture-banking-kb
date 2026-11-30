# [C3] SIPC protection — BRIEF

> **Category:** C3 Regulatory, Risk & Compliance · **Difficulty:** ◑ · **Banking-relevant:** yes / 💳

> **In one sentence:** SIPC helps customers recover eligible cash and securities when a member brokerage firm fails and customer assets are missing, subject to legal limits.

> **Why this matters:** SIPC is often confused with deposit insurance or a guarantee against investment loss. A bank or broker must describe the protection accurately and distinguish brokerage assets from bank deposits and other products.

## Quick explanation

SIPC is a US non-profit corporation created under federal law. If a SIPC-member broker-dealer fails and customer assets are missing, SIPC may seek a court-supervised liquidation and help return eligible assets within limits. The standard limits are up to $500,000 per eligible customer, including up to $250,000 for cash. SIPC does not protect against a fall in investment value and does not cover every product or account arrangement.

## Key terms

- **SIPC member:** A brokerage firm that participates in SIPC; confirm the firm and where the account is held.
- **Customer claim:** A claim that meets the legal definition under the Securities Investor Protection Act.
- **Securities protection:** May involve returning the customer’s securities or replacing missing securities under the proceeding.
- **Cash limit:** The cash portion is limited to $250,000 within the overall $500,000 limit.
- **Market loss:** A decline in a security’s value; SIPC does not insure against this.

## Mental model

SIPC is a limited customer-protection process for missing property in a failed member brokerage, not a promise that an investment will keep its value. Eligibility depends on customer status, firm membership, asset type, account location, and the liquidation process.

```mermaid
flowchart LR
    Failure[Member broker-dealer failure] --> Process[Legal liquidation process]
    Process --> Missing{Eligible customer property missing?}
    Missing -->|No| Return[Customer property handled through proceeding]
    Missing -->|Yes| Claim[Customer files eligible claim]
    Claim --> Limits[Apply statutory limits and rules]
    Limits --> Recovery[Return or replace eligible property where possible]
    Market[Investment value decline] -->|Not insured by SIPC| NoCover[No SIPC recovery for market loss]
```

## Banking example

A customer holds securities and cash at a SIPC-member brokerage firm. If the firm fails and assets are missing, SIPC may help with the eligible claim, subject to the statutory limits. If the securities simply fall in value, SIPC does not reimburse that loss. A deposit held at a bank is evaluated under the applicable bank-deposit protection regime, not SIPC.

## Common mix-ups

- **SIPC vs. FDIC:** SIPC applies to eligible brokerage customer property in a qualifying broker failure; FDIC deposit insurance applies to eligible deposits at insured banks.
- **SIPC vs. regulator:** SIPC is not the SEC or FINRA and does not supervise a broker’s day-to-day conduct.
- **Custody protection vs. investment protection:** SIPC is not protection from poor advice, fraud losses in all circumstances, or market performance.

## Further reading

- [SIPC: What SIPC Protects](https://www.sipc.org/for-investors/what-sipc-protects)
- [SEC Investor Bulletin: SIPC Protection](https://www.investor.gov/introduction-investing/general-resources/news-alerts/alerts-bulletins/investor-bulletins/investor-bulletin-sipc-protection-part-1-sipc-basics)

**Status:** See the companion detail: `details/C3-04-sipc-protection.md`.
