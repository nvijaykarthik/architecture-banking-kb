# [C3-10] Current, Target, and Transition Architecture — BRIEF

> **Category:** C3 — Architecture Domains · **Difficulty:** ● foundational · **Banking-relevant:** yes
> **One-liner:** Current, target, and transition architectures describe the baseline, intended future, and intermediate states used to plan and govern change.
> **Why an EA cares:** A credible target needs a fact-based baseline and a feasible sequence of changes, including dependencies, risks, and temporary states.

## Quick definition

The **current architecture** describes the relevant state as it exists now, including known gaps and uncertainty. The **target architecture** describes the desired state for a defined scope and horizon. **Transition architectures** describe intermediate states that enable controlled movement from current to target. A reference architecture is a reusable model and is not automatically the enterprise's target.

## Key ideas / terms

- **Baseline:** validated description of the current state at a stated point in time.
- **Target:** intended future state with scope, assumptions, and success measures.
- **Gap:** a difference between baseline and target that requires action or explicit acceptance.
- **Transition state:** a planned intermediate state with an owner, exit conditions, and duration.
- **Roadmap:** sequenced initiatives and dependencies that move the architecture toward the target.

## The mental model

Baseline + target + constraints → gaps → options → transitions → measurable outcomes. Revisit the target when strategy, constraints, or evidence changes.

## One diagram

```mermaid
flowchart LR
    classDef critical fill:#ffe66d,stroke:#b8860b,stroke-width:2px,color:#000
    classDef context fill:#dfe6e9,stroke:#636e72,color:#000
    classDef decision fill:#a3e634,stroke:#3f6212,color:#000
    Current[Current state<br/>validated baseline]:::context --> Gap[Capability, data,<br/>technology gaps]:::decision
    Gap --> T1[Transition state 1<br/>controls and migration]:::critical
    T1 --> T2[Transition state 2]:::critical
    T2 --> Target[Target state<br/>outcomes and measures]:::context
```

## When to use / when NOT to use

- ✅ **Use when:** Modernizing platforms, integrating acquisitions, responding to strategy changes, or sequencing compliance and resilience work.
- ⚠️ **Avoid when:** Treating a target diagram as an approved implementation plan or hiding uncertainty in the current-state inventory.

## Banking example

A bank replacing a payment engine may retain a legacy ledger during an initial transition, route selected products to a new platform, reconcile both, and retire the old path only after agreed controls and operational criteria pass.

## Common confusions

- **Target vs reference architecture:** organization-specific intended state vs reusable guidance for a class of solutions.
- **Transition architecture vs project plan:** architectural snapshot and constraints vs detailed delivery schedule.

## Interview / recall prompt

Explain how you establish a baseline, define a measurable target, identify gaps, and govern temporary states and exit criteria.

---
**Status:** ☐ Not started · See detail doc: `[details/C3-10-asis-tobe.md](../details/C3-10-asis-tobe.md)`
