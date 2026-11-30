# [C4] Reference data management — DETAIL

> **Category:** C4 Technology & Data · **Difficulty:** ◑ · **Banking-relevant:** yes / 💳  
> **Companion brief:** `briefs/C4-04-reference-data-management.md`
>
> **Target reader:** An architect or data steward who needs to design reliable identifiers and descriptive data across custody systems.

## 1. Definition

Reference data management (RDM) is the governed process for collecting, validating, maintaining, and distributing descriptive data used to identify and process business objects. In custody, this includes financial instruments, issuers, accounts, counterparties, markets, currencies, and settlement instructions. RDM combines source management, matching, stewardship, data quality, effective dating, and distribution. It is not simply a vendor feed or a database.

## 2. Why it matters

Custody systems receive information from clients, brokers, custodians, market infrastructures, data vendors, and internal product teams. Each source may use a different identifier or description. A wrong mapping can lead to a rejected instruction, an incorrect position, a missed corporate action, or a reporting error. Consistent identifiers help link records, but only if the mapping is valid for the instrument, market, and effective date.

## 3. Core concepts

| Term | Meaning |
|---|---|
| Reference data | Descriptive information used to identify or process an object. |
| Instrument | A financial product such as a share, bond, fund unit, or derivative. |
| Identifier | A code assigned under a scheme or by a provider to refer to an object. |
| ISIN | An international identifier for a financial instrument under ISO 6166. |
| CUSIP | A nine-character identifier used mainly for securities in the US and Canada. |
| SEDOL | A seven-character identifier used for securities in UK and Irish markets. |
| RIC | A Refinitiv instrument code, often linked to a market or quotation. |
| Internal ID | A bank-managed identifier used to link its own records. |
| Golden source | The approved source for a particular attribute, such as currency or maturity. Different fields may have different sources. |
| Data lineage | Evidence showing where a value came from and how it changed. |
| Effective date | The date from which a value or mapping is valid for business processing. |
| Steward | A person or role responsible for reviewing and resolving defined data issues. |

Do not assume one identifier fully describes an instrument, that one instrument always has exactly one external code, or that every vendor code is portable to other systems.

## 4. How it works

1. **Define the object and data needs:** Decide what instrument, account, entity, or market attributes are required and which systems consume them.
2. **Select approved sources:** Record the source and authority for each attribute, the licence or use conditions, and the refresh frequency.
3. **Ingest and preserve:** Retain the incoming data and metadata, including provider, timestamp, and effective date.
4. **Validate:** Check format, required fields, identifier checks, source status, and changes that may affect settlement or valuation.
5. **Match and resolve:** Compare identifiers and attributes. Use deterministic rules for clear matches and stewardship review for ambiguous cases.
6. **Approve and version:** Record the decision, approver, source evidence, effective date, and any superseded value.
7. **Distribute:** Publish the approved record to systems through controlled interfaces and notify affected consumers of material changes.
8. **Monitor:** Track stale records, failed mappings, duplicate objects, overrides, and downstream breaks.

```mermaid
flowchart LR
    Source[Market, provider, or client source] --> Ingest[Ingest with lineage]
    Ingest --> Validate[Validate format and attributes]
    Validate --> Match[Match identifiers]
    Match --> Decision{Clear match?}
    Decision -->|No| Steward[Steward reviews evidence]
    Decision -->|Yes| Approve[Approve and version record]
    Steward --> Approve
    Approve --> Publish[Publish to consumers]
    Publish --> Monitor[Monitor quality and downstream breaks]
```

### Matching and change control

Matching should use a combination of identifier, issuer, instrument type, market, currency, maturity, and other relevant attributes. A symbol or company name alone is often insufficient. Store aliases with their source and validity period rather than overwriting one code with another. Corporate actions, exchange changes, identifier replacement, and instrument lifecycle events may require new records or effective-dated changes.

## 5. Operating model options

| Model | Benefit | Concern |
|---|---|---|
| Central master-data team | Consistent review and distribution | Can become a bottleneck if business domains do not own data quality |
| Domain stewardship with shared standards | Subject experts resolve local meaning | Requires common definitions and cross-domain coordination |
| Vendor-provided master | Broad market coverage and maintained content | The bank must assess source authority, licensing, timeliness, and corrections |
| Federated sources by attribute | Uses the best source for each data element | Requires clear authority rules and conflict resolution |

Most banks use a combination: approved external sources, internal identifiers, central standards, and accountable business stewards.

## 6. Relationships to sibling topics

- **Core data model:** Defines how instruments, accounts, positions, and transactions relate.
- **Integration architecture:** Carries reference updates to consuming systems.
- **Reconciliation:** Helps find consequences of incorrect or stale mappings.
- **Corporate actions:** Uses instrument and event identifiers to allocate entitlements.
- **Compliance reporting:** May require specific identifiers and data attributes for a given regime.

## 7. Banking context and controls

Reference data affects settlement, valuation, corporate actions, client reporting, risk, and regulatory processes. Controls should include approved sources, validation rules, stewardship for exceptions, effective dating, change evidence, downstream impact analysis, and reconciliation. External identifiers and regulatory-reporting requirements are regime-specific; consult the applicable market and legal sources rather than assuming a code is accepted everywhere.

The bank should separate the source’s identifier from its internal key and preserve the mapping. This allows a provider code to change without rewriting historical transactions, while retaining enough information to reproduce past processing.

## 8. Worked example

**Hypothetical:** A settlement instruction arrives with a vendor code, but the bank’s core uses an internal ID and the market message requires a different identifier.

**Design:** The resolver checks a versioned alias table and confirms the code maps to the same instrument for the relevant market and date. If issuer, currency, or market attributes conflict, the instruction enters a stewardship queue. The approved mapping is distributed to settlement and reporting systems, and the source and effective date remain available for audit.

**Decision record:**

```markdown
# ADR-RDM-01: Internal instrument key and external aliases
## Status
Proposed
## Context
Multiple systems and providers use different identifiers for the same instrument.
## Decision
Maintain a bank internal key and store external identifiers as source- and date-qualified aliases.
## Consequences
- Internal records remain stable when provider codes change.
- Mapping quality, effective dates, and licensing need ownership.
- Ambiguous matches require a controlled review rather than automatic guessing.
## Alternatives considered
1. Use a vendor identifier as the bank-wide key; rejected because it couples internal records to one provider.
2. Store free-text symbols; rejected because matching and audit are unreliable.
```

## 9. Adoption signals

- **Ready:** Attribute owners, approved sources, mapping rules, steward capacity, lineage, and consumer impact processes are defined.
- **Not ready:** Systems overwrite identifiers without source history or business teams cannot resolve ambiguous matches.
- **Common failures:** Treating a ticker as a permanent identifier, ignoring validity dates, using one source for every attribute, and propagating corrections without identifying affected records.

## 10. Common misunderstandings

| Misunderstanding | Correct explanation |
|---|---|
| “ISIN is the one universal key for everything.” | It is an important instrument identifier, but internal records and other external identifiers still have roles. |
| “Reference data never changes.” | Identifiers, attributes, status, and mappings can change over time. |
| “One master per jurisdiction is always required.” | Mastering strategy depends on the data domain and business/legal needs; one internal record can hold several scoped identifiers. |
| “A vendor code is authoritative because it is widely used.” | Authority must be defined by attribute, use, market, and agreement. |
| “A successful lookup proves the match is correct.” | Matching rules can be wrong; evidence, quality checks, and exceptions remain necessary. |

## 11. Tools and standards

Use the applicable identifier schemes, source data agreements, internal data catalogue, stewardship workflow, quality checks, and distribution services. Record versions of ISO or market standards where relevant. Tooling may include a data catalogue, matching service, reference-data platform, cache, or graph, but the governance model matters more than the product name.

## 12. Decision checklist

Define objects, attributes, approved sources, identifier roles, matching rules, effective dating, stewardship, data licensing, update frequency, consumers, correction propagation, historical retention, and reconciliation controls.

## 13. Practice

1. Explain why a ticker is not a reliable permanent instrument key.
2. Draw the path from source feed to approved master and downstream settlement system.
3. List attributes that could help distinguish two similar-looking securities.
4. Design how a corrected identifier mapping affects historical transactions and future instructions.

## Summary

Reference data management makes sure custody systems use reliable, traceable descriptions and identifiers. Good design records which source supplied each value, when it applies, how ambiguous matches are resolved, and which systems consume the result. This reduces preventable mismatches without pretending one identifier or provider fits every use.

---

**Status:** ☐ Not started · ☐ In progress · ✅ Covered  
*Last updated: 2026-11-30*
