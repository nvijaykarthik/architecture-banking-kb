# [C3] Global custody regulation — DETAIL

> **Category:** C3 Regulatory, Risk & Compliance · **Difficulty:** ◑ · **Banking-relevant:** yes / 💳
> **Companion brief:** `briefs/C3-01-global-regulation.md`
>
> **Target reader:** An architect or trainee who needs to identify which regulatory obligations attach to a custody service and how to reflect them in system design.

## 1. Definition

Global custody regulation is not one unified body of law. It is the set of rules that may apply to a service based on the legal entity providing it, the firm’s permissions, the client and asset, the market, and the location of relevant activity. The same bank group may have different obligations across entities and countries.

## 2. Why it matters

Custody services rely on records, providers, market infrastructure, and legal arrangements across borders. If the bank does not identify which entity holds or controls an asset, which local rules apply, or where records must be kept, it may design the wrong account structure, client disclosure, control, or report. A global technology platform can support local variations, but cannot replace the legal analysis that determines those variations.

## 3. Core concepts

| Term | Meaning |
|---|---|
| Legal entity | The specific company that contracts with the client or performs a regulated service. |
| Permission / authorisation | Approval to carry out defined activities in a jurisdiction, subject to conditions. |
| Client-asset rule | A requirement concerning how client cash or securities are held, recorded, reconciled, or used. |
| Market infrastructure | A system or institution such as a CSD, securities settlement system, CCP, or trade repository. |
| Applicability analysis | A documented assessment of whether a requirement applies to an entity, service, client, asset, or market. |
| Rule inventory | A controlled mapping from applicable obligations to accountable owners, controls, systems, and evidence. |
| Third-party oversight | Due diligence and monitoring of firms that perform services or hold assets on the bank’s behalf. |

## 4. How to map the regulatory surface

1. Describe the service in operational terms: who receives assets, records positions, transmits instructions, processes events, and reports to clients.
2. Identify the contracting and servicing legal entities, their permissions, branches, and locations.
3. Identify client type, asset class, account structure, market, and any third-party or market-infrastructure providers.
4. Ask legal and compliance teams to identify applicable laws, rules, guidance, contracts, and local interpretations.
5. Translate each obligation into an owner, control, system requirement, record, test, or reporting process.
6. Track effective dates and change events; reassess when an entity, service, product, or market changes.
7. Retain evidence that the control operated and that exceptions were reviewed.

```mermaid
flowchart LR
    Service[Service and activity] --> Entity[Legal entity and permissions]
    Client[Client type] --> Scope[Applicability assessment]
    Asset[Asset and account model] --> Scope
    Market[Market and providers] --> Scope
    Entity --> Scope
    Scope --> Obligation[Applicable obligations]
    Obligation --> Control[Control and accountable owner]
    Control --> Evidence[Records, tests, reports, and audit evidence]
```

### Illustrative rule families

| Area | Example framework | Design question |
|---|---|---|
| Broker-dealer customer protection | US Exchange Act Rule 15c3-3 | Is the entity a carrying broker-dealer holding customer cash or securities, and which possession, control, and reserve duties apply? |
| Investment services and client asset information | EU MiFID framework and implementing rules | What information must the firm provide when it holds client instruments directly or through a third party? |
| Fund depositary | EU UCITS and AIFMD frameworks | Which safekeeping, ownership-verification, oversight, and delegation duties apply to the fund and depositary? |
| Central securities depositories and settlement discipline | EU CSDR and local CSD laws | Which infrastructure and settlement requirements apply to the CSD, participant, and relevant transactions? |
| Derivatives | EU EMIR and other local derivatives rules | Which clearing, reporting, margin, and risk-mitigation obligations apply to the entity and transaction? |
| Digital operational resilience | EU DORA and other local ICT requirements | Which ICT risk, incident, testing, and third-party controls apply to the financial entity? |
| Financial crime | National AML, sanctions, and reporting rules | What customer, transaction, screening, and escalation duties apply to this service? |

These are examples, not a universal checklist. A rule may apply to one activity or entity but not another. A CSD is not the same as a CCP, and a custodian is not automatically the regulated party responsible for every infrastructure obligation.

## 5. Architecture options and trade-offs

| Design | Benefit | Concern |
|---|---|---|
| One global process and data model with local parameters | Reuse and consistent oversight | Local differences may be oversimplified |
| Separate local systems and processes | Clear local tailoring | Duplication, fragmented reporting, and difficult group oversight |
| Shared platform with jurisdiction-specific controls | Common technical base with local policy | Requires strong configuration governance and rule ownership |

The right pattern depends on legal structure and operational needs. Do not assume every jurisdiction requires a separate ledger or that one global ledger is always permitted.

## 6. Related topics

- **Client-asset rules:** Detailed safeguarding and use requirements for specific services.
- **Global regulation landscape:** This document maps scope; other topics explain particular rule families.
- **Compliance reporting:** Converts reporting obligations into data and operational flows.
- **Sub-custodian network:** Adds third-party, market, and jurisdiction dependencies.
- **DORA and business continuity:** Covers a specific resilience framework and related operational controls.

## 7. Banking context and sources

Use current primary sources and local legal analysis. Examples:

- US SEC material describes Rule 15c3-3 as a customer-protection rule for broker-dealers that carry customer cash and securities, including possession or control of fully paid and excess margin securities and reserve requirements. See the [SEC compliance guide](https://www.sec.gov/about/divisions-offices/division-trading-markets/division-trading-markets-compliance-guides/guide-broker-dealer-registration) and [SEC final rule materials](https://www.sec.gov/files/rules/final/2024/34-102022.pdf).
- The [EU UCITS Directive, Article 22](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:02009L0065-20260416) describes depositary safekeeping and ownership-verification duties for fund assets.
- The [EU MiFID delegated rules, Article 49](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:02017R0565-20220802) address client information about safeguarding instruments and funds, including third-party and omnibus arrangements.
- The [CPMI-IOSCO Principles for Financial Market Infrastructures](https://www.bis.org/committees/cpmi/pfmi/overview) are international standards for financial market infrastructures; they are not a substitute for local law.

Regulatory texts change and may be amended or interpreted. Track the source date, effective date, and scope used in the design decision.

## 8. Worked example

**Scenario:** A bank group offers custody to a fund through an EU depositary entity and uses a local sub-custodian for one market.

**Analysis:** Identify the contracting depositary and delegated provider; map fund type, asset, country, and account structure; obtain legal analysis of safekeeping, segregation, delegation, and client reporting duties; then assign controls for records, reconciliation, provider oversight, and escalation. The bank can use shared technology while preserving entity-specific permissions, workflows, and evidence.

**Decision record:**

```markdown
# ADR-REG-01: Regulatory obligation mapping for delegated custody
## Status
Proposed
## Context
The service uses an EU depositary and a local provider in another market.
## Decision
Maintain an obligation-to-control map by legal entity, service, asset, and jurisdiction. Legal and compliance approve applicability; business control owners evidence operation.
## Consequences
- Shared systems can be reused with controlled local configuration.
- Rule changes require assigned owners and effective-date monitoring.
- Provider oversight evidence must be available to the depositary.
## Alternatives considered
1. Treat provider controls as sufficient; rejected because the bank retains oversight duties.
2. Build an entirely separate platform for each jurisdiction; rejected unless legal or operational requirements demand it.
```

## 9. Adoption signals

- **Ready:** Legal entities, permissions, service scope, applicable obligations, accountable owners, and evidence sources are documented.
- **Not ready:** A global product is approved without local applicability review, or a rule is mapped to a system control without a clear owner.
- **Common failures:** Treating a directive as a directly applicable regulation without checking implementation, assuming regional rules are identical, and citing outdated summaries instead of current primary sources.

## 10. Common misunderstandings

| Misunderstanding | Correct explanation |
|---|---|
| “Custody has one global regulator.” | Oversight depends on the activity, entity, asset, and jurisdiction. |
| “CSDR says every client’s legal owner must appear in a CSD record.” | CSDR governs CSDs and settlement; it does not create one universal client ownership model. |
| “EMIR is the repo and settlement rulebook.” | EMIR addresses derivatives obligations; applicability depends on product and entity. |
| “A shared global system means one legal account structure.” | Technology reuse does not determine legal ownership or permitted account structures. |
| “A standard or regulator guidance replaces local legal advice.” | It informs analysis but may not answer the specific facts or national implementation. |

## 11. Tools and standards

Use a controlled obligations inventory, legal-entity and service catalogue, regulatory change process, control library, evidence repository, and reporting lineage. Standards such as CPMI-IOSCO PFMI inform FMI design and oversight but do not replace statutory obligations.

## 12. Decision checklist

Record the activity, client and asset, legal entity, location, permissions, third parties, applicable primary sources, accountable control owners, evidence, effective dates, reporting, and change triggers.

## 13. Practice

1. Map one custody activity to its legal entity, market, and primary rules.
2. Explain why a global architecture still needs local applicability analysis.
3. Distinguish CSD, CCP, custodian, and regulator roles.
4. Trace one obligation from legal source to system control and audit evidence.

## Summary

Custody regulation is determined by the actual entity, service, client, asset, and market. A strong architecture maps current obligations to accountable controls and evidence without treating one jurisdiction’s rules as universal. Keep legal analysis, technical implementation, and operational proof connected and versioned.

---

**Status:** ☐ Not started · ☐ In progress · ✅ Covered
*Last updated: 2026-11-30*
