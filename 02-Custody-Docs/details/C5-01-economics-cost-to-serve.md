# [C5] Custody economics: cost to serve — DETAIL

> **Category:** C5 Economics & Strategic Value · **Difficulty:** ◔ · **Banking-relevant:** yes / 💳
> **Companion brief:** `briefs/C5-01-economics-cost-to-serve.md`
>
> **Target reader:** An architect or business analyst who needs to connect operating design with the cost of providing custody services.

## 1. Definition

Cost to serve is an estimate of the resources consumed to provide a defined set of services to a client, account, asset class, or segment over a stated period. It may include direct costs and a reasonable allocation of shared costs. It is a management measure whose result depends on scope, cost allocation, and assumptions; it is not a single objectively correct number.

## 2. Why it matters

Custody combines recurring platform costs with variable activity such as settlements, corporate actions, reconciliations, tax work, and client support. If costs are allocated only by assets under custody or account count, operational complexity can be hidden. A credible model helps identify expensive manual work, evaluate automation, understand segment economics, and inform pricing or service decisions.

## 3. Core concepts

| Term | Meaning |
|---|---|
| Direct cost | A cost traceable to a service or activity, such as a sub-custody charge. |
| Shared cost | A cost supporting multiple clients or services, such as a common ledger platform. |
| Cost driver | An activity or factor used to explain resource consumption. |
| Activity-based costing | A method that assigns costs through activities and their drivers. |
| Fully loaded cost | Direct cost plus allocated shares of selected shared costs. |
| Marginal cost | The additional cost of serving one more unit of demand, which may differ from average cost. |
| Cost-to-income ratio | Operating expense divided by income for a defined business scope. |

## 4. How to build a useful model

1. **Define the unit and period:** Client, account, market, transaction, or service; monthly or annual.
2. **Define service scope:** Include only services actually provided, and document exclusions such as advisory or asset management.
3. **Gather cost pools:** Staff, technology, market infrastructure, sub-custodians, data, controls, support, and allocated overhead.
4. **Measure activities:** Account maintenance, settlement instructions, asset-servicing events, manual breaks, tax cases, reports, and service contacts.
5. **Choose allocation drivers:** Use causal measures where available; document approximations and avoid false precision.
6. **Calculate and compare:** Show direct, allocated, and total cost alongside revenue and service quality.
7. **Validate with operators:** Check whether the model reflects real workflows and exceptions.
8. **Use cautiously:** Test sensitivity before changing fees, exiting clients, or committing to automation.

```mermaid
flowchart LR
    Scope[Define service and unit] --> Pools[Collect cost pools]
    Scope --> Activity[Measure activity]
    Pools --> Allocate[Apply documented drivers]
    Activity --> Allocate
    Allocate --> Estimate[Cost estimate with assumptions]
    Estimate --> Compare[Compare to revenue and service outcomes]
    Compare --> Decision[Pricing, process, or investment decision]
```

## 5. Cost drivers and options

| Driver | Why it can matter | Measurement caution |
|---|---|---|
| Account count and complexity | More account structures can require more maintenance and controls. | A simple count ignores differences in service scope. |
| Settlement volume and markets | Each market can add infrastructure and operational activity. | Trade count alone may not capture exception effort. |
| Corporate actions and tax cases | Events and documentation can require manual processing. | Event complexity varies; use case types where possible. |
| Reconciliation breaks | Investigation and correction consume operations capacity. | Distinguish genuine breaks from timing differences. |
| Client support and reporting | Custom requests can add people and technology costs. | Contact counts need to reflect complexity and resolution effort. |
| Provider and market charges | External fees may vary by market, asset, or transaction. | Reconcile actual invoices and contract terms. |

## 6. Relationships to sibling topics

- **Revenue model:** Identifies income sources to compare against costs.
- **Service levels:** Higher service commitments can change staffing and technology needs.
- **STP and exception management:** Automation may lower some handling costs while creating platform and control costs.
- **Strategic investment:** Cost analysis can inform build/buy decisions but is only one input.

## 7. Banking context

Client profitability and pricing decisions need governance. Cost estimates should not be treated as a reason to weaken required controls or service protections. Allocation methods should be consistent, explainable, and reviewed by finance and the business. Where client charges or disclosures are affected, legal, compliance, and conduct requirements apply.

## 8. Worked example

**Scenario:** Compare the cost of two custody service profiles. One has a small domestic portfolio with standard reporting; the other has multiple markets, frequent elections, and bespoke reporting.

**Method:** Calculate direct provider and transaction costs; measure staff effort, exception volume, event cases, reporting runs, and support contacts; allocate shared platform and control costs using documented drivers. Present ranges where allocations are uncertain. Compare against fees and service outcomes. Use the findings to identify process improvements before considering price changes.

**Decision record:**

```markdown
# ADR-COST-01: Cost-to-serve model scope
## Status
Proposed
## Context
Current reporting allocates custody cost only by assets, hiding operational complexity.
## Decision
Build a service-level model that separates direct, activity-driven, and allocated costs and documents assumptions.
## Consequences
- The business can compare client profiles and target process improvements.
- Activity data and allocation rules require ongoing validation.
- Model outputs are estimates and should not be presented as exact client-level costs.
## Alternatives considered
1. Allocate all costs by assets; rejected as it does not reflect operations workload.
2. Attribute every shared cost to individual clients; rejected as false precision.
```

## 9. Adoption signals

- **Ready:** Finance and operations agree on scope, reliable activity data exists, and allocation assumptions can be explained.
- **Not ready:** Costs are incomplete, provider charges are unallocated, or different business units use incompatible definitions.
- **Common failures:** Double counting, arbitrary allocations, ignoring controls and support, and using estimates as exact prices.

## 10. Common confusions

| Confusion | Distinction |
|---|---|
| Cost to serve vs. fee | Cost estimates resources; the fee is the amount charged under commercial terms. |
| Average vs. marginal cost | Average spreads total cost over a unit; marginal estimates the added cost of one more unit. |
| AUC vs. activity | Asset value may drive some revenue or risk, but does not alone explain operational effort. |

## 11. Tools and standards

Use finance-approved cost pools, general ledger mappings, activity data, and management reporting tools. Keep the model’s definitions, period, allocation method, and assumptions versioned. Compare estimates with actual provider invoices and operational volumes.

## 12. Decision checklist

Record unit, period, included services, cost pools, drivers, source data, allocations, uncertainty range, reviewers, and permitted uses of the estimate.

## 13. Practice

1. Identify five cost drivers for a global equity custody account.
2. Separate direct cost from allocated cost in a sample model.
3. Explain why similar asset values can produce different service costs.
4. Identify one process improvement before recommending a fee change.

## Summary

Cost-to-serve analysis connects custody activity with the resources required to support it. It is useful for process, pricing, and investment decisions when its scope and assumptions are clear. Treat the result as a governed estimate, compare it with service outcomes and revenue, and avoid false precision.

---

**Status:** ☐ Not started · ☐ In progress · ✅ Covered
*Last updated: 2026-11-30*
