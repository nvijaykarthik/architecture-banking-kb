# [C4] Data mesh for custody analytics — DETAIL

> **Category:** C4 Technology & Data · **Difficulty:** ○ · **Banking-relevant:** yes / 💳
> **Companion brief:** `briefs/C4-09-data-mesh.md`
>
> **Target reader:** An enterprise architect deciding how custody data should be owned, shared, and governed across analytics consumers.

## 1. Definition

A data mesh is a way to organise data work around business domains. Domain teams own and support data products; a shared self-service platform supplies common capabilities; and federated governance sets rules that apply across the organisation. It is not a single product, database, or synonym for a data lake.

## 2. Why it exists

In a central-only model, a small data team can become a queue for every business request. The team may lack the context to define what “settled position,” “available cash,” or “corporate-action entitlement” means. A mesh aims to put responsibility with teams that understand the source and business process, while still enabling safe reuse. It adds coordination work and only helps when domain ownership is real.

## 3. Core concepts

| Term | Meaning |
|---|---|
| Domain | A business area with related data and accountable subject experts, such as settlement or asset servicing. |
| Data product | A maintained dataset or data service with a named owner, defined meaning, quality checks, access policy, and consumer support. |
| Self-service platform | Shared tools for publishing, discovering, securing, and monitoring data products. |
| Federated governance | Common rules and decision-making across domains, with domain teams applying those rules to their products. |
| Data contract | An agreement on schema, meaning, quality, access, and change communication between producer and consumers. |
| Lineage | Evidence of where data came from and how it was transformed. |

## 4. How it works

1. Choose a domain with clear ownership and useful consumers.
2. Define a product around a business question, not merely a source table.
3. Agree the definitions, identifiers, quality measures, permitted use, and change policy.
4. Publish through shared platform services with access controls and discoverability.
5. Monitor quality and usage; assign incidents to the product owner.
6. Update the product contract and notify consumers before material changes.

```mermaid
flowchart LR
    Sources[Custody systems] --> Domain[Positions domain team]
    Domain --> Product[Positions data product]
    Platform[Shared platform] --> Product
    Governance[Common rules and controls] --> Product
    Product --> Consumer1[Risk analytics]
    Product --> Consumer2[Client reporting]
    Product --> Monitor[Quality, lineage, and usage monitoring]
```

### Custody product example

A positions product might include account and instrument identifiers, quantity, settled/pending status, currency, as-of time, source, and reconciliation state. It should define how corporate actions, pending trades, and corrections affect a position. A table containing quantities without these definitions is not a reliable product.

## 5. Options and trade-offs

| Approach | Benefit | Concern | Suitable when |
|---|---|---|---|
| Central data team owns products | Consistent specialist control | Can become a delivery bottleneck and miss domain meaning | A small organisation or tightly centralised regulatory dataset |
| Domain-owned products with shared governance | Clear subject ownership and reusable data | Requires capable domain teams and active coordination | Multiple domains have stable owners and recurring consumers |
| Hybrid model | Central teams own highly controlled shared data; domains own local products | Boundaries and accountability can become unclear | Different data classes need different ownership models |

## 6. Relationships to sibling topics

- **Core data model:** Defines shared entities and relationships; a data product may expose a useful view of them.
- **Reference data management:** Maintains common identifiers and descriptions needed across products.
- **Data architecture:** Defines platforms, flows, storage, lineage, and controls at enterprise level.
- **Reconciliation:** Produces important quality signals for position, cash, and transaction products.
- **Reporting:** Consumes governed data products but remains accountable for its own calculations and output controls.

## 7. Banking context

Custody analytics can support settlement monitoring, client reporting, risk, service metrics, and regulatory processes. A domain-owned model must still respect client confidentiality, purpose limitation, retention, auditability, and the bank’s regulatory reporting controls. Data ownership does not transfer legal accountability from the bank to a platform team. Define who approves access and who fixes inaccurate source or derived data.

## 8. Worked example

**Problem:** Risk and client-reporting teams each calculate holdings differently from settlement, custody, and corporate-action feeds.

**Decision:** Establish a positions data product owned jointly by the custody data steward and accountable operations domain. Publish a documented position definition, status fields, lineage, quality measures, access groups, and change notice. Consumers use the product for analysis; regulated statements retain their separate validation and approval controls.

**Decision record:**

```markdown
# ADR-DATA-01: Ownership of custody positions data
## Status
Proposed
## Context
Consumers need consistent position data, but source and lifecycle meaning belongs to custody operations.
## Decision
Assign a named custody domain owner to the positions data product and use shared platform controls for access, lineage, and monitoring.
## Consequences
- Consumers reuse a documented definition.
- The domain must fund ongoing quality and support work.
- Reporting teams remain responsible for validating their own outputs.
## Alternatives considered
1. Each consumer calculates positions independently; rejected because definitions drift.
2. Central team owns all meaning; rejected because it lacks operational decision rights.
```

## 9. Adoption signals

- **Ready:** Domain ownership, data stewardship capacity, shared access controls, catalogue, lineage, and incident processes exist.
- **Not ready:** No one can define the data, source quality is unknown, or teams cannot support downstream consumers.
- **Common failures:** Renaming a lake as a mesh, creating products without consumers, unclear accountability, inconsistent identifiers, and no change communication.

## 10. Common confusions

| Confusion | Distinction |
|---|---|
| Mesh vs. lake | A lake is a storage approach; a mesh defines domain ownership and product responsibilities. |
| Product vs. dataset | A product also includes quality, access, support, and change expectations. |
| Domain autonomy vs. silos | Shared definitions, platform services, and governance are needed to enable cross-domain use. |

## 11. Tools and standards

Select catalogue, lineage, data-quality, access-control, and platform tools that fit the bank’s approved technology and security architecture. Use common identifiers, metadata, schema/version conventions, retention rules, and data contracts. No single vendor product is required to implement the operating model.

## 12. Architecture decision checklist

Name the domain owner, product purpose, consumers, definitions, sources, quality measures, access policy, lineage, service level, incident path, change policy, and retirement plan.

## 13. Practice

1. Define “settled position” for a data product, including time and status.
2. Identify the owner for fixing a mismatched position: source, transformation, or consumer calculation.
3. Draw how a product is discovered, accessed, monitored, and changed.
4. Explain why a data lake alone does not provide data-product ownership.

## Summary

A data mesh places ownership of useful data products with the teams that understand their business meaning, supported by shared platform and governance. For custody, this can reduce duplicated position and event calculations, but it works only with clear accountability, consistent identifiers, controlled access, lineage, quality monitoring, and consumer support.

---

**Status:** ☐ Not started · ☐ In progress · ✅ Covered
*Last updated: 2026-11-30*
