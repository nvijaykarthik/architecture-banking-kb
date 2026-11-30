# [C1] Custody and asset-management glossary — BRIEF

> **Category:** C1 Foundations · **Difficulty:** ● · **Banking-relevant:** yes / 💳

> **In one sentence:** A glossary gives people and systems a shared meaning for the words used in custody and asset management.

> **Why an architect or trainee should care:** Teams may use the same word for different things, or different words for the same thing. Clear definitions prevent requirements, reports, and operating procedures from being interpreted differently.

## Key terms

- **Custody:** Keeping records of client assets and providing agreed safekeeping and servicing.
- **Asset management:** Making investment decisions under a client mandate.
- **Instrument:** A financial asset such as a share, bond, or fund unit.
- **Position:** The quantity of an instrument recorded for an account at a particular time.
- **Beneficial owner:** The client or fund entitled to an asset’s benefits under the applicable arrangement and law.
- **Nominee:** A person or entity whose name may appear in a register or account while holding for others; the legal effect varies by market.
- **Omnibus account:** A pooled account for multiple clients, with an intermediary’s own records allocating each client’s share.
- **Segregated account:** An account that identifies a client or fund separately at a particular point in the custody chain.
- **Settlement:** Completion of a securities transaction through the exchange of securities and payment, under the relevant market rules.
- **CSD:** A central securities depository that operates securities accounts and/or settlement infrastructure in a market.
- **CCP:** A central counterparty that interposes itself between trading parties for products and services it clears.
- **Corporate action:** An issuer or fund event that affects a holding or gives the holder a payment or choice.
- **Reconciliation:** Comparing records from two or more sources and investigating differences.

## Mental model

Follow the chain: a client owns or is entitled to an investment; the bank and its providers maintain records; market infrastructure supports holding or settlement; and the bank reconciles those records and services related events. Clearing, settlement, and custody are connected but different activities.

```mermaid
flowchart LR
    Client[Client or fund] --> Bank[Bank custody records]
    Bank --> Custodian[Custodian or sub-custodian]
    Custodian --> CSD[CSD or market infrastructure]
    Trade[Trade] --> Clearing[Clearing, if applicable]
    Clearing --> Settlement[Settlement]
    Settlement --> Bank
    Bank -->|compare records| Reconcile[Reconciliation]
```

## Common mix-ups

- **Clearing vs. settlement:** Clearing determines obligations and may include netting or risk management; settlement completes the exchange.
- **Legal record vs. beneficial ownership:** The name in an account and the client’s rights are not always the same; check the applicable legal arrangement.
- **Custody vs. asset management:** Custody records and services holdings; asset management chooses investments.

**Status:** See the companion detail: `details/C1-08-glossary.md`.
