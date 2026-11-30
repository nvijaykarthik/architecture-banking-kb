# [C1] Custody and asset-management glossary — DETAIL

> **Category:** C1 Foundations · **Difficulty:** ● · **Banking-relevant:** yes / 💳
> **Companion brief:** `briefs/C1-08-glossary.md`
>
> **Target reader:** An enterprise architect or trainee who needs consistent language across custody operations, systems, and clients.

## 1. What a glossary is

A glossary is a maintained list of terms and agreed meanings for a defined subject area. In custody, it helps teams use terms consistently in requirements, data models, reports, controls, and client explanations. It supports legal and regulatory interpretation but does not replace legal advice or the governing rules.

## 2. Why it matters

Custody spans clients, banks, custodians, brokers, CSDs, CCPs, and other providers. A term such as “position,” “owner,” or “settled” can mean different things depending on the system or market. If an interface maps terms incorrectly, statements can disagree, controls can fail, and teams may investigate the wrong problem. A shared glossary reduces this ambiguity when paired with data definitions and process ownership.

## 3. Core vocabulary

| Term | Plain-language meaning | Use with care |
|---|---|---|
| Custody | Safekeeping, record-keeping, and agreed servicing of assets for a client. | The precise legal service varies by jurisdiction and contract. |
| Asset management | Making investment decisions under an agreed mandate. | It may be combined with other services but remains a distinct responsibility. |
| Financial instrument | A financial asset such as a share, bond, or fund unit. | Legal definitions and product coverage vary. |
| Account | A legal or operational record used to hold cash or securities. | An account label alone does not determine ownership rights. |
| Position | A quantity of an instrument recorded for an account at a time and status. | Specify settled, pending, available, pledged, and valuation basis where relevant. |
| Legal title / registered holder | The person or entity identified in a legally relevant register or account. | This differs across holding structures and markets. |
| Beneficial owner | The client or fund entitled to benefits or rights under the relevant legal arrangement. | Do not assume this can be determined from one upstream account name. |
| Nominee | A person or entity whose name may be used in a register or account while holding for others. | The legal effect depends on local law and documentation. |
| Omnibus account | A pooled account for multiple clients with client-level allocation maintained in the intermediary’s records. | Requires reliable internal allocation and reconciliation. |
| Segregated account | An account that identifies a specific client or fund separately at a point in the custody chain. | Segregation can mean different things; do not promise insolvency protection without legal basis. |
| Broker | A firm that arranges or executes trades for clients. | A broker may also provide other services. |
| Clearing | Processes obligations after trading and may include netting, margin, and risk controls. | A CCP is involved only for products and transactions it clears. |
| CCP | A central counterparty that becomes buyer to each seller and seller to each buyer for cleared transactions, subject to its rules. | It does not clear every transaction or eliminate all risk. |
| Settlement | Completion of a transaction by transferring securities and cash or other consideration under market rules. | Timing and finality depend on system rules and applicable law. |
| CSD | A central securities depository that operates securities accounts and/or settlement services in a market. | Functions and legal roles vary by jurisdiction. |
| Sub-custodian | A provider used by a custodian to access or service assets in another market or arrangement. | Delegation does not automatically transfer the primary custodian’s responsibilities. |
| Corporate action | An issuer or fund event affecting an instrument or its holders. | Events can be mandatory, voluntary, or mandatory with options. |
| Reconciliation | Comparing records from separate sources and resolving differences. | A match does not prove every underlying record is legally correct. |
| Reference data | Descriptive information used to identify and process instruments, accounts, and counterparties. | Source, effective date, and identifier rules matter. |
| Default fund | Resources held under a CCP’s rules to help cover losses in a participant default. | It is not a deposit-insurance fund. |

## 4. How to use the glossary

1. Define the topic and the audience.
2. Prefer plain language, then include the formal term and abbreviation.
3. State jurisdiction or market scope when a definition is not universal.
4. Identify the owner responsible for approving changes.
5. Link terms to data fields, business processes, and authoritative sources where useful.
6. Review definitions when products, rules, or operating models change.

```mermaid
flowchart LR
    Business[Business term] --> Definition[Approved definition and scope]
    Definition --> Data[Data fields and identifiers]
    Definition --> Process[Process and control]
    Definition --> Interface[Messages and reports]
    Owner[Named glossary owner] --> Definition
    Review[Change and review process] --> Definition
```

## 5. Definition design choices

| Choice | Advantage | Risk |
|---|---|---|
| One enterprise definition | Easier to reuse across teams | Can hide valid market-specific differences |
| Core definition plus scoped variants | Preserves shared meaning and local distinctions | Needs clear scope and version management |
| Free-form local definitions | Fast to create | Creates conflicting reports, interfaces, and controls |

Use a common core definition and add a scoped variant when law, market practice, or product design requires it.

## 6. Related topics

- **Core data model:** Turns terms into entities, fields, identifiers, and relationships.
- **Reference data management:** Maintains the values used to identify instruments and counterparties.
- **Business process models:** Show when a term is used and which team owns the step.
- **Regulatory analysis:** Establishes the legal meaning and obligations for a specific jurisdiction.
- **Client communications:** Translate technical terms into explanations clients can understand.

## 7. Banking context

Glossary definitions influence operational controls and client communications. For example, “available position” must state whether it excludes unsettled, pledged, blocked, or otherwise restricted securities. The bank should identify authoritative definitions and ensure local legal terms are reviewed by the appropriate specialists. A glossary is not itself evidence that a control or legal requirement has been met.

## 8. Worked example

**Problem:** One report labels a quantity “holdings,” while another includes pending purchases and pledged securities in that same total.

**Decision:** Define separate measures: settled position, pending position, available-to-deliver quantity, and pledged quantity. Specify the as-of time, source, and whether reversals are included. Map each report field to the appropriate measure and assign an owner for changes.

**Decision record:**

```markdown
# ADR-TERM-01: Custody position terminology
## Status
Proposed
## Context
Reports use “holdings” for quantities with different settlement and restriction status.
## Decision
Use explicit position measures with status, as-of time, and source definitions.
## Consequences
- Consumers can interpret quantities consistently.
- Existing reports require mapping and may need migration.
- The domain owner must approve changes to definitions.
## Alternatives considered
1. Keep “holdings” and add footnotes; rejected because machine consumers still cannot distinguish status.
```

## 9. Adoption signals

- **Ready:** Terms have owners, scoped definitions, review dates, and links to data and processes.
- **Not ready:** Teams use important terms without agreement or cannot identify the source of a definition.
- **Common failures:** Treating a glossary as legal advice, using unexplained acronyms, flattening jurisdictional differences, and allowing duplicate definitions to drift.

## 10. Common confusions

| Confusion | Distinction |
|---|---|
| Glossary vs. data dictionary | A glossary explains business terms; a data dictionary describes fields and technical structures. They should be linked. |
| CSD vs. CCP | A CSD supports securities accounts and settlement infrastructure; a CCP clears specified transactions. |
| Clearing vs. settlement | Clearing determines obligations and risk processes; settlement completes the exchange. |
| Nominee vs. beneficial owner | A nominee may appear in a record; the client’s rights depend on the legal arrangement. |

## 11. Tools and standards

Use a maintained terminology repository or catalogue with owners, scope, synonyms, source links, and change history. Link business terms to data catalogues, message schemas, and process models. External definitions should cite the issuing regulator, market infrastructure, or standard and specify the version or date where relevant.

## 12. Decision checklist

For each term, record preferred label, definition, scope, synonyms, examples, source, owner, related fields/processes, effective date, and review date.

## 13. Practice

1. Define “available securities” for a settlement instruction.
2. Distinguish CSD, CCP, custodian, and broker in plain language.
3. Find a term that differs by jurisdiction and describe its scoped variants.
4. Map a glossary term to a field, report, and control.

## Summary

A useful glossary aligns the language used by clients, business teams, and systems. It should explain terms plainly, show where meanings vary, and link definitions to data and processes. In custody, precise terms around ownership, account structure, position status, and settlement help prevent operational and client misunderstandings.

---

**Status:** ☐ Not started · ☐ In progress · ✅ Covered
*Last updated: 2026-11-30*
