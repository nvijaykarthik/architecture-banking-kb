# [C4] Reference data management — BRIEF

> **Category:** C4 Technology & Data · **Difficulty:** ◑ · **Banking-relevant:** yes / 💳

> **In one sentence:** Reference data management keeps the descriptive information and identifiers that systems use to recognise instruments, accounts, entities, and markets.

> **Why this matters:** A wrong or outdated identifier can cause a trade, position, payment, report, or corporate action to be linked to the wrong item or rejected by a provider.

## Quick explanation

Reference data includes details such as an instrument’s identifiers, issuer, currency, maturity, and market. Sources may supply different codes for the same instrument, while one instrument can have several valid identifiers. The bank needs rules to match, approve, version, and distribute this information, while retaining the source and effective date.

## Key terms

- **ISIN:** An international identifier for a financial instrument, governed by ISO 6166.
- **CUSIP:** A nine-character identifier used mainly for securities in the US and Canada.
- **SEDOL:** A seven-character identifier used for securities in UK and Irish markets.
- **RIC:** A Refinitiv instrument code; it is a vendor identifier, not a universal security key.
- **Internal ID:** A bank-managed identifier used to link records across its own systems.
- **Golden source:** The approved source for a particular data element or attribute.

## Mental model

Receive information from approved sources, compare it with existing records, resolve differences, approve changes, and publish the resulting data with lineage and effective dates. Do not assume one code is always a universal identifier or that all provider codes are interchangeable.

```mermaid
flowchart LR
    Sources[Market and vendor sources] --> Ingest[Ingest and validate]
    Ingest --> Match[Match identifiers and attributes]
    Match --> Review{Ambiguous or conflicting?}
    Review -->|Yes| Steward[Data steward review]
    Review -->|No| Master[Approved reference record]
    Steward --> Master
    Master --> Consumers[Custody, settlement, pricing, reporting]
    Master --> History[Source, effective date, and change history]
```

## Banking example

A settlement instruction arrives with a provider code, while the custody ledger stores an internal instrument ID and the market requires an ISIN. The reference service maps the codes using approved, effective-dated data. If the mapping is ambiguous or stale, the instruction is held for review rather than guessed.

## Common mix-ups

- **Identifier vs. instrument:** An identifier is a code; the instrument is the financial product it refers to.
- **Reference data vs. transaction data:** Reference data describes an item; transaction data records an event or movement involving it.
- **One master vs. one identifier:** A bank may maintain one internal record with several valid external identifiers.

**Status:** See the companion detail: `details/C4-04-reference-data-management.md`.
