# [C3-10] Current, Target, and Transition Architecture — DETAIL

> **Category:** C3 — Architecture Domains · **Difficulty:** ● foundational · **Banking-relevant:** yes
> **Companion brief:** `[briefs/C3-10-asis-tobe.md](../briefs/C3-10-asis-tobe.md)`

## 1. Definitions

- **Current architecture:** a time-bounded description of the architecture in place for a stated scope. It should distinguish verified facts, known gaps, and assumptions.
- **Target architecture:** an intended future arrangement that supports defined business outcomes and constraints. It is a decision baseline, not proof that delivery is funded or feasible.
- **Transition architecture:** a planned intermediate architectural state used to manage a material change. It includes purpose, constraints, duration or review point, dependencies, and exit criteria.
- **Roadmap:** the coordinated sequence of initiatives, decisions, and dependencies that moves from current states through transitions toward a target.
- **Reference architecture:** reusable guidance that may inform a target but must be adapted to context.

## 2. Establishing the baseline

Set scope, owners, and an “as of” date. Gather evidence from system inventories, runtime telemetry, contracts, data flows, operational documentation, and stakeholder interviews. Record confidence and source for each material fact. Avoid presenting an incomplete inventory as a complete enterprise truth.

## 3. Defining a target

Start with outcomes and quality attributes. State the scope, time horizon, assumptions, legal and operational constraints, and decision owners. Describe only enough business, data, application, technology, security, and operating detail to support the decisions at hand. Include measurable acceptance criteria where possible.

## 4. Gap and transition planning

1. Compare baseline and target across relevant capabilities, information, applications, technology, controls, and operations.
2. Classify each gap as a change, dependency, risk, accepted deviation, or information gap.
3. Identify sequencing constraints such as data migration, coexistence, customer impact, and recovery needs.
4. Define transition states, owners, risks, controls, and exit conditions.
5. Align roadmap proposals with funding and delivery capacity; record decisions and exceptions.
6. Review architecture and roadmap as assumptions or evidence change.

```mermaid
flowchart LR
    classDef critical fill:#ffe66d,stroke:#b8860b,stroke-width:2px,color:#000
    classDef context fill:#dfe6e9,stroke:#636e72,color:#000
    classDef decision fill:#a3e634,stroke:#3f6212,color:#000
    Baseline[Current state<br/>facts + confidence]:::context --> Compare[Gap analysis<br/>outcomes + constraints]:::decision
    Target[Target state<br/>scope + measures]:::context --> Compare
    Compare --> Plan[Options, dependencies,<br/>risks, funding]:::decision
    Plan --> T1[Transition state<br/>owner + exit criteria]:::critical
    T1 --> T2[Later transition(s)]:::critical
    T2 --> Review[Measure outcomes<br/>and update baseline]:::context
    Review -.-> Compare
```

## 5. Banking example: payment platform modernization

The current state includes multiple payment routes, operational procedures, data stores, and reconciliation processes. The target may define common capabilities, interfaces, control evidence, service objectives, and a supported operating model. A transition could move one payment type first while legacy and new routes coexist. Explicitly define routing rules, reconciliation, duplicate prevention, rollback, customer communications, and retirement criteria. Regulatory and data-location constraints must be validated for the actual jurisdiction and service.

## 6. Common failure modes

- **Unverified baseline:** missing systems or undocumented dependencies invalidate sequencing.
- **Target without outcomes:** the target becomes a technology shopping list.
- **Permanent transition:** temporary dual-running persists without ownership or exit conditions.
- **False precision:** diagrams imply certainty where inventory or cost estimates are incomplete.
- **Reference equals target:** generic guidance is adopted without business, operating, or jurisdictional adaptation.
- **Architecture equals delivery plan:** a target state is mistaken for a funded, resourced implementation commitment.

## 7. Governance

Give each architecture view an owner and review date. Record decisions, assumptions, exceptions, and evidence links. Make transition exit decisions explicit, with accountable business, technology, operations, risk, and control owners as appropriate. Measure progress through outcomes and risk reduction, not diagram completion.

## 8. Practice

Pick a platform modernization. Produce a dated baseline with confidence levels, a measurable target, a gap list, and two transition states. For each transition, name the owner, customer impact, key risks, rollback conditions, and exit criteria.

## 9. Summary

Current, target, and transition architectures make change understandable and governable. Their usefulness depends on evidence, clear scope, measurable outcomes, and deliberate handling of intermediate states; they should evolve as the enterprise learns.

---
**Status:** ☐ Not started · **Last updated:** 2026-12-05
