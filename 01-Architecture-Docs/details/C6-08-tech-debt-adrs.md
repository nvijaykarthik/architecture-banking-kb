# [C6-08] Technical Debt and ADRs — DETAIL

> **Category:** C6 — Design Philosophy & Quality Attributes · **Difficulty:** ◑ core · **Banking-relevant:** yes
> **Companion brief:** `[briefs/C6-08-tech-debt-adrs.md](../briefs/C6-08-tech-debt-adrs.md)`

## 1. Definition

**Technical debt** is a metaphor for future cost, constraint, or risk created when a design or implementation choice makes change harder. The metaphor is useful only when linked to a concrete item and consequence. Debt can be deliberate or accidental; it may be acceptable, but it should not be hidden or assumed to have a precise financial value without evidence.

An **architecture decision record (ADR)** captures a significant decision, its context, the chosen option, alternatives, and consequences. ADRs can record why a debt was incurred, accepted, mitigated, or repaid.

## 2. Types of debt

Useful categories include architecture and design constraints, code and test limitations, data quality or migration gaps, infrastructure and platform dependencies, operational toil, security exposure, and documentation or knowledge gaps. These categories overlap; their purpose is to support ownership and prioritization, not to create a universal taxonomy.

## 3. Debt record fields

| Field | What to capture |
|---|---|
| Description | Specific limitation and affected system or capability |
| Origin and rationale | How it arose; whether it was deliberate or discovered later |
| Consequence | Change delay, operational effort, failure exposure, security impact, or other evidence |
| Uncertainty | What is unknown and how to validate it |
| Options | Repay, reduce, contain, replace, or accept with controls |
| Owner and priority | Accountable person or team and relative urgency |
| Review trigger | Date, event, threshold, or business change that reopens the decision |
| Linkage | Related ADRs, incidents, risks, controls, and roadmap items |

## 4. Prioritization

Compare debt items using business impact, likelihood, change frequency, operational burden, security and resilience exposure, reversibility, and repayment effort. Use measured evidence where available. A simple qualitative ranking is often more honest than a fabricated monetary “interest rate.” Portfolio-level estimates should state assumptions and confidence.

```mermaid
flowchart TD
    classDef critical fill:#ffe66d,stroke:#b8860b,stroke-width:2px,color:#000
    classDef context fill:#dfe6e9,stroke:#636e72,color:#000
    classDef decision fill:#a3e634,stroke:#3f6212,color:#000
    Observe[Identify limitation and evidence]:::context --> Assess[Assess impact, likelihood, uncertainty]:::critical
    Assess --> Options{Choose response}:::decision
    Options -->|reduce or remove| Plan[Funded remediation]:::context
    Options -->|retain temporarily| Accept[Document acceptance and controls]:::critical
    Plan --> Review[Verify outcome and close item]:::context
    Accept --> ReviewDate[Review at trigger or date]:::decision
```

## 5. Worked example

**Debt:** A payment reconciliation job relies on a manually maintained mapping table. Changes require a specialist and delayed release windows. **Evidence:** number of changes, incidents, reconciliation exceptions, and elapsed change time. **Options:** automate validation, introduce an owned reference-data service, or retain the process with a documented control and backup owner. The decision depends on business impact, control requirements, and cost. An ADR records the selected option and its trade-offs; the debt register tracks the resulting work and review date.

## 6. ADR guidance

An ADR should be concise, dated, and linked to the decision it records. A commonly used structure is:

```markdown
# ADR-XXX: <decision title>
## Status
Proposed | Accepted | Superseded | Deprecated

## Context
Problem, constraints, requirements, and relevant evidence.

## Decision
The selected option and its scope.

## Consequences
Benefits, costs, risks, debt created or repaid, and follow-up actions.

## Alternatives considered
Options and reasons for accepting or rejecting them.
```

Record superseding decisions as new ADRs and link them; do not silently rewrite history. Store ADRs where the affected teams can find and maintain them.

## 7. Banking considerations

Debt in a critical payment, identity, or reporting path can affect customers, operational resilience, auditability, or change risk. Escalation and acceptance authority should follow the institution's risk and governance model. A debt record does not itself satisfy a regulatory obligation or constitute formal risk acceptance unless the authorized process says so.

## 8. Failure modes

- Calling every modernization request “debt” to secure funding.
- Recording a debt item with no owner or evidence.
- Treating estimated principal and interest as precise facts.
- Keeping a debt register disconnected from incidents, roadmaps, and risk management.
- Treating an ADR as approval for a risk outside the decision maker's authority.
- Closing an item when code changes, without verifying the operational outcome.

## 9. Practice

Choose one known limitation. Write a debt record with evidence, impact, uncertainty, options, owner, and review trigger. Then write an ADR for the decision to repay, contain, or accept it.

## 10. Summary

Technical debt is useful as a management concept when tied to specific consequences, evidence, and ownership. ADRs preserve decision context; debt records make liabilities visible and actionable. Reassess accepted debt as business conditions and risks change.

---
**Status:** ☐ Not started · **Last updated:** 2026-12-05
