# [C6-09] Architecture Decision Records — DETAIL

> **Category:** C6 — Design Philosophy & Quality Attributes · **Difficulty:** ◑ core · **Banking-relevant:** yes
> **Companion brief:** `[briefs/C6-09-adrs.md](../briefs/C6-09-adrs.md)`

## 1. Definition

An **architecture decision record (ADR)** is a concise record of one significant architecture decision, including the context that shaped it, the chosen option, and its consequences. ADR practice has multiple formats; no single template is mandatory across all organizations. Records are most useful when stored with version history and linked to affected systems, requirements, and delivery work.

## 2. When to write an ADR

Write one when a decision materially affects quality attributes, system boundaries, technology direction, data ownership or flow, security, resilience, vendor dependence, or future options. Teams should agree on local triggers and decision authority. Avoid requiring an ADR for every code-level choice.

## 3. Recommended structure

```markdown
# ADR-XXX: <decision title>
## Status
Proposed | Accepted | Superseded | Deprecated

## Context
Drivers, constraints, assumptions, evidence, and the problem to resolve.

## Decision
The selected option, its scope, and any conditions.

## Consequences
Benefits, costs, risks, constraints, debt, and follow-up actions.

## Alternatives considered
Options and the reasons they were accepted or rejected.

## Links
Related ADRs, requirements, systems, and implementation work.
```

## 4. Workflow and lifecycle

1. Identify a decision that needs rationale beyond the implementation itself.
2. Collect the relevant drivers, constraints, and evidence.
3. Compare viable alternatives against the decision criteria.
4. Record the choice and consequences; mark it proposed if not yet approved.
5. Obtain review from the accountable decision maker under the organization's governance model.
6. Link implementation and operational evidence to the record.
7. When context changes, write a new ADR that supersedes or amends the earlier choice; preserve history.

```mermaid
flowchart TD
    classDef critical fill:#ffe66d,stroke:#b8860b,stroke-width:2px,color:#000
    classDef context fill:#dfe6e9,stroke:#636e72,color:#000
    classDef decision fill:#a3e634,stroke:#3f6212,color:#000
    Need[Decision needed]:::context --> Options[Compare alternatives]:::decision
    Options --> Record[Write ADR with context and consequences]:::critical
    Record --> Review[Review and assign status]:::decision
    Review --> Implement[Link implementation and evidence]:::context
    Implement --> Trigger{Context changed?}:::decision
    Trigger -->|yes| New[Write superseding ADR]:::critical
    New --> Review
    Trigger -->|no| Retain[Keep decision discoverable]:::context
```

## 5. Governance and quality

Define who may propose, review, accept, and supersede decisions. Keep the workflow proportionate: many teams use lightweight peer review, while decisions with broad enterprise or regulated impact may need additional accountable stakeholders. An ADR documents rationale; it does not automatically grant approval, waive a control, or replace formal risk acceptance.

Good records are specific, dated, searchable, concise, honest about uncertainty, and explicit about consequences. Avoid vague statements such as “best practice” without evidence or decision criteria.

## 6. Banking example

**Context:** A bank must introduce a new payment orchestration layer while the existing ledger remains authoritative. **Options:** replace the ledger first, introduce an adapter and migrate incrementally, or retain the current routing design. **Decision:** select incremental migration if reconciliation, control ownership, and rollback can be demonstrated. **Consequences:** dual-running and reconciliation work remain until defined exit criteria pass. Record the decision and separately obtain risk/control approvals where needed.

## 7. Common failure modes

- Writing an ADR after the fact to rationalize an undocumented choice.
- Treating a proposed ADR as approved.
- Recording conclusions without rejected alternatives or trade-offs.
- Rewriting an old ADR and losing the reason for the historical decision.
- Using ADRs as a substitute for requirements, system documentation, or operational runbooks.
- Making ADRs mandatory for trivial changes, causing teams to stop reading them.

## 8. Practice

Write an ADR for a service boundary or data-replication decision. Include the business driver, quality scenarios, constraints, at least two viable options, consequences, owner, and a trigger that would cause reconsideration.

## 9. Summary

ADRs preserve decision context so teams can understand and maintain architectural choices over time. Keep records focused, linked, and versioned; use governance proportional to impact, and distinguish architectural rationale from approval and risk acceptance.

---
**Status:** ☐ Not started · **Last updated:** 2026-12-05
