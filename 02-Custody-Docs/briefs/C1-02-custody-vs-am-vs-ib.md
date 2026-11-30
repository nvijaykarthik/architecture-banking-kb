# [C1] Custody, asset management, wealth management, and investment banking — BRIEF

> **Category:** C1 Foundations · **Difficulty:** ● · **Banking-relevant:** yes / 💳

> **In one sentence:** These services answer different questions: who keeps the asset record, who chooses investments, who supports the client’s wider financial needs, and who helps companies raise capital or complete major transactions.

> **Why this matters:** A bank may offer several services to one client, but contracts, permissions, decisions, fees, and records should make each responsibility clear.

## Quick explanation

- **Custody:** Keeps records of assets held for clients and provides agreed safekeeping and servicing.
- **Asset management:** Makes investment decisions under a client mandate, either with discretion or after client approval.
- **Wealth management:** Helps an individual or family coordinate broader financial needs. The exact service may include advice, planning, investment management, or referrals.
- **Investment banking:** Helps organisations raise capital or advises on transactions such as mergers. It is not the same as managing an individual client’s portfolio.

The same banking group can provide more than one service. The legal entity, agreement, and applicable rules determine who is responsible in a particular case.

## Key terms

- **Mandate:** The agreement describing what a service provider is allowed to do for the client.
- **Discretionary management:** The manager can make investment decisions within agreed limits without asking the client to approve each trade.
- **Non-discretionary management:** The client makes or approves the investment decision before the trade is placed.
- **Conflict of interest:** A situation where the provider’s interests could affect how it serves the client.

## Mental model

Ask four questions: Who keeps the record? Who makes the investment decision? Who advises or coordinates the client’s wider needs? Who advises a company or issuer on capital raising or a corporate transaction? A client may use several providers, so the handoffs and records must be clear.

```mermaid
flowchart LR
    Client[Client or organisation] -->|holds assets with| Custody[Custody service]
    Client -->|delegates investment choices to| AM[Asset manager]
    Client -->|seeks broader planning from| Wealth[Wealth manager]
    Company[Company or issuer] -->|seeks capital or transaction advice from| IB[Investment bank]
    AM -->|trade instructions| Custody
    Custody -->|positions and servicing information| Client
```

## Banking example

A family may receive financial planning from a wealth adviser, appoint an asset manager under a discretionary mandate, and hold investments through a custodian. One bank group might provide all three, or the family might use separate firms. The documents should show which firm makes investment decisions and which firm records and services the holdings.

## Common mix-ups

- **Custody vs. asset management:** Recording and servicing holdings is different from deciding what to buy or sell.
- **Wealth management vs. asset management:** Wealth management may address a wider set of needs; asset management focuses on investment decisions.
- **Investment banking vs. custody:** Advising an issuer on a transaction is different from holding assets for an investor.

**Status:** See the companion detail: `details/C1-02-custody-vs-am-vs-ib.md`.
