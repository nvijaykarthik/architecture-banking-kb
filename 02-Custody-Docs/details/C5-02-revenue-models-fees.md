# [C5] Revenue models and fees — DETAIL

> **Category:** C5 Economics & Strategic Value · **Difficulty:** ◔ · **Banking-relevant:** yes / 💳
> **Companion brief:** `briefs/C5-02-revenue-models-fees.md`
>
> **Target reader:** An architect or analyst connecting custody services, commercial agreements, billing, and revenue reporting.

## 1. Definition

A custody revenue model describes the sources of income from custody services and the basis on which clients are charged. It includes commercial rules, eligibility, rates, minimums, tiers, waivers, pass-through costs, billing timing, and accounting treatment. The agreement and jurisdiction determine which charges are permitted and how they must be disclosed.

## 2. Why it matters

Fee arrangements influence client choice, service scope, system requirements, and business economics. If the billing platform cannot represent contract terms, charges may be missed, duplicated, or difficult to explain. Complex pricing can also create disputes and weaken client trust.

## 3. Common revenue and fee terms

| Term | Meaning |
|---|---|
| Asset-based fee | A charge calculated using an agreed asset measure and rate. |
| Transaction fee | A charge linked to a defined transaction or instruction. |
| Service fee | A charge for a separately defined service or deliverable. |
| Minimum / floor | A minimum amount due under agreed conditions. |
| Tiered rate | A rate that changes across agreed balance or volume bands. |
| Pass-through | An external cost passed to the client under the agreement. |
| Waiver / rebate | A charge reduction governed by an authorised commercial rule. |
| Fee basis | The balance, activity, or service measure used to calculate the charge. |

## 4. How the fee process works

1. Sales and product define the service and proposed fee terms.
2. Legal and compliance review the contract and disclosure requirements.
3. The fee schedule is configured with effective dates, eligibility, tiers, and approval evidence.
4. Source systems provide balances and billable events.
5. The fee engine calculates charges and preserves the inputs and rules used.
6. Billing presents charges to the client and posts receivables or account debits as agreed.
7. Finance reconciles calculations, invoices, cash collection, adjustments, and revenue postings.
8. Client service handles questions using a reproducible calculation trail.

```mermaid
flowchart LR
    Agreement[Client agreement] --> Setup[Approved fee setup]
    Balances[Positions and fee basis] --> Engine[Fee calculation]
    Events[Billable activity] --> Engine
    Setup --> Engine
    Engine --> Invoice[Invoice or statement]
    Invoice --> Collection[Collection or account debit]
    Collection --> Reconcile[Finance reconciliation]
    Engine --> Trail[Calculation and approval trail]
```

## 5. Fee models and trade-offs

| Model | Benefit | Concern | Good fit when |
|---|---|---|---|
| Asset-based | Relates charge to a balance measure and can be predictable | Income changes with market values; may not reflect operational effort | Contract and eligible asset measure are clear |
| Transaction-based | Links charges to activity | Can be hard to forecast and may discourage useful activity | Transactions are measurable and the fee basis is transparent |
| Fixed service fee | Simple for a defined scope | May underprice high usage or overcharge low usage | Service scope and volume limits are well defined |
| Hybrid | Can reflect multiple service drivers | More complex to configure, disclose, and explain | Each charge has a distinct contractual basis |

## 6. Related topics

- **Cost to serve:** Supports understanding of service economics; it does not dictate client price.
- **Benchmark fees:** Compares competitive offers but requires like-for-like scope.
- **Client reporting:** Shows how charges and explanations appear to clients.
- **Securities lending and collateral:** May generate separate income subject to mandate, risk, and allocation rules.
- **Profitability:** Combines revenue, cost, risk, and strategic value.

## 7. Banking context

Fee design must fit the client contract, disclosures, product governance, billing controls, and applicable conduct rules. The bank should be able to reproduce a fee calculation from source balances, activity, the fee schedule version, and approved adjustments. Pass-through costs and any markups should be treated according to contract and local requirements. Never imply that one regulatory disclosure rule or fee practice applies in every jurisdiction.

## 8. Worked example

**Scenario:** A custody agreement charges a periodic fee based on eligible assets, includes a minimum, and lists separate charges for selected transactions.

**Design:** Store the schedule with client, account, asset eligibility, rate, minimum, currency, effective dates, and authorised waiver rules. Reconcile eligible balances to the source ledger. Calculate fees using the correct period convention, present the breakdown, and retain the inputs for client queries. Reconcile billed and collected amounts to finance records.

**Decision record:**

```markdown
# ADR-FEE-01: Versioned custody fee schedule
## Status
Proposed
## Context
Commercial terms vary by client and must be accurately billed and explained.
## Decision
Use a versioned fee schedule with effective dates, explicit basis, approvals, and calculation evidence.
## Consequences
- Charges can be reproduced and reviewed.
- Contract setup and amendments require controlled workflow.
- Legacy exceptions must be migrated and approved before billing.
## Alternatives considered
1. Maintain rates in spreadsheets; rejected because change control and auditability are weak.
2. Apply one standard rate to all clients; rejected because agreements differ.
```

## 9. Adoption signals

- **Ready:** Contract terms are structured, source data is reliable, approvals are recorded, and reconciliations are owned.
- **Not ready:** Fee agreements cannot be mapped to accounts or billing cannot reproduce its calculations.
- **Common failures:** Wrong effective dates, incorrect asset eligibility, double charging, unapproved waivers, hidden pass-throughs, and billing from stale positions.

## 10. Common confusions

| Confusion | Distinction |
|---|---|
| Fee vs. revenue | The fee is charged to a client; revenue is the amount recognised under accounting rules. |
| Asset-based vs. AUM management fee | Both may use asset values, but they pay for different services and mandates. |
| Pass-through vs. markup | Pass-through recovers an external cost; a markup adds an amount if contractually and legally permitted. |
| Gross income vs. retained income | Rebate sharing, expenses, tax, and client allocations can reduce the retained amount. |

## 11. Tools and standards

Use contract lifecycle, product catalogue, fee configuration, billing, general ledger, and reconciliation systems with controlled interfaces. Align rate and amount precision, currency, rounding, effective dates, and client reporting with approved finance and technology standards. Benchmarking sources should be current and comparable in service scope.

## 12. Decision checklist

Record service scope, fee basis, eligibility, tiers, floors, currency, billing frequency, effective dates, pass-through treatment, tax, waivers, approvals, client disclosure, calculation evidence, and dispute handling.

## 13. Practice

1. Calculate a sample fee using a stated asset basis and rate, then identify data dependencies.
2. Explain why a transaction fee may not align with cost to serve.
3. List evidence needed to investigate a disputed charge.
4. Compare a fixed fee with a hybrid fee for the same defined service.

## Summary

A custody revenue model turns agreed services into controlled, explainable charges. The architecture must connect contracts, balances, events, calculation rules, billing, collection, and finance reconciliation. Clear terms and reproducible calculations support both sound economics and client trust.

---

**Status:** ☐ Not started · ☐ In progress · ✅ Covered
*Last updated: 2026-11-30*
