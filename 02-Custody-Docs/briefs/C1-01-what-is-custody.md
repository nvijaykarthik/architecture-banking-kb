# [C1] What is custody? — BRIEF

> **Category:** C1 Foundations · **Difficulty:** ● · **Banking-relevant:** yes / 💳

> **In one sentence:** Custody is the service that keeps a reliable record of a client’s investments, protects them under the rules that apply, and helps handle payments and events such as dividends.

> **Why a bank architect or trainee should care:** A bank needs to know who is responsible for each record, instruction, payment, and client update. If the bank’s records do not match the custodian’s or market infrastructure’s records, a client may see the wrong balance, receive money late, or face delays when selling an investment.

## Quick definition

When you buy shares, they are usually recorded electronically rather than kept as paper certificates. A **custodian** helps hold or record those investments for a client, often through other banks and market organisations. It may also process dividends, interest, tax information, and client instructions.

The custodian does not normally choose investments for the client. The client (or an authorised investment manager) makes those decisions. Exactly whose name appears in which record, and what rights the client has if a firm fails, depends on the market, account arrangement, and local law. A custodian does not automatically own the investment just because it keeps the record.

## Key ideas in everyday terms

- **Legal record / legal title:** The name or account entry recognised by the relevant company, bank, or market system. It may be the client, a nominee, or an intermediary, depending on the arrangement.
- **Beneficial owner:** The person or fund entitled to the investment’s value and benefits under the applicable rules, even if an intermediary’s name appears in an upstream record.
- **Segregated account:** An account that identifies a particular client’s holdings separately. The exact legal protection depends on local law and the account terms.
- **Omnibus account:** A shared account used for holdings belonging to multiple clients. The intermediary keeps its own records to show each client’s share.
- **Corporate action:** Something that changes an investment or creates a choice or payment, such as a dividend, share split, or takeover offer.
- **Using or lending client assets:** Some arrangements allow securities to be lent or used as collateral, but this requires the relevant legal authority and permissions. It can add risk; it is not an automatic feature of custody.

## A simple mental model

Think of custody as a chain of linked records. Your bank records what it holds for you; the bank may in turn use another custodian; that firm may connect to a market depository. Each party must pass on instructions and payments and compare records so differences are found and fixed.

Custody is different from:

- **Investing:** deciding what to buy or sell.
- **Trading:** arranging or carrying out a purchase or sale.
- **Settlement:** exchanging the money and investment when a trade completes.

Custody supports these activities by keeping records and servicing the holdings over time.

## How the pieces fit

```mermaid
flowchart LR
    Client[Client or fund] -->|owns or is entitled under applicable law| Records[Custody records]
    Records -->|positions and statements| Client
    Records -->|payment or event information| Service[Income and corporate action service]
    Service -->|cash or choices| Client
    Records <-->|compare and correct records| Market[Other custodian or market system]
```

## Banking example

A customer buys shares through a bank. The bank records the customer’s position and may hold the shares through another custodian and a market depository. When the company declares a dividend, the payment travels back through that chain. The bank checks the amount, applies any relevant tax handling, and credits the customer’s account. If the records disagree, staff or systems need to investigate before the customer’s statement and payment are correct.

## Common mix-ups

- **Custody vs. investment management:** A custodian records and services holdings; an investment manager decides what to buy and sell.
- **Custody vs. settlement:** Settlement completes a trade; custody keeps and services the holding after the trade.
- **Custody vs. prime brokerage:** Prime brokerage is a wider package of services, often for investment firms. Custody may be one part of it.

## Quick recall

**Question:** What does a custodian do, and why should the bank compare its records with other firms’ records?

**Answer:** A custodian keeps records of investments and helps process payments and events linked to them. Comparing records helps catch missing or incorrect holdings, payments, and instructions. The custodian’s exact legal role and the client’s protection depend on the account structure and local law.

**Status:** See the companion detail: `details/C1-01-what-is-custody.md`.
