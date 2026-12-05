# [C6-05] Architecture Trade-offs — BRIEF

> **Category:** C6 — Design Philosophy & Quality Attributes · **Difficulty:** ◑ core · **Banking-relevant:** yes
> **One-liner:** An architecture trade-off is a choice where improving one concern can worsen another under stated constraints.
> **Why an EA cares:** Making trade-offs explicit helps stakeholders compare options, accept residual risk, and revisit a decision when conditions change.

## Quick definition

Architectural decisions balance competing goals such as latency, resilience, security, cost, delivery speed, and maintainability. A trade-off is context-dependent: a design choice can affect several qualities, and some options may be dominated by another. The goal is not to find a universal optimum but to select a defensible option for the system's needs.

## Key ideas / terms

- **Quality attribute scenario:** A measurable stimulus and expected response used to compare designs.
- **Opportunity cost:** Benefit forgone by selecting one option over another.
- **Dominated option:** An option that is worse on relevant criteria without a compensating advantage.
- **Pareto frontier:** Set of feasible options where improving one criterion requires worsening another.
- **Reversibility:** How easily the choice can be changed if assumptions prove wrong.

## The mental model

Define the goals and constraints, compare feasible options using evidence, document the gains and costs, and monitor whether assumptions remain valid.

## One diagram

```mermaid
flowchart LR
    classDef critical fill:#ffe66d,stroke:#b8860b,stroke-width:2px,color:#000
    classDef context fill:#dfe6e9,stroke:#636e72,color:#000
    classDef decision fill:#a3e634,stroke:#3f6212,color:#000
    Goals[Stakeholder goals and constraints]:::context --> Options[Feasible architecture options]:::decision
    Evidence[Scenarios, measurements, risks]:::context --> Compare[Compare benefits and costs]:::critical
    Options --> Compare
    Compare --> Choice[Decision and rationale]:::decision
    Choice --> Monitor[Validate outcomes and assumptions]:::context
    Monitor -.->|new evidence| Compare
```

## When to use / when NOT to use

- ✅ **Use when:** Selecting a pattern, platform, deployment model, consistency approach, or recovery strategy with meaningful consequences.
- ⚠️ **Avoid when:** Calling a clearly inferior option a trade-off without identifying any compensating benefit.

## Banking example

A payment service compares synchronous ledger access with an asynchronous workflow. The decision weighs customer-visible latency, transaction semantics, failure behavior, operations, and reconciliation. Business owners define acceptable outcomes; Risk and Operations review exposures.

## Common confusions

- **Trade-off vs compromise:** trade-off describes competing consequences; a compromise may be one selected point but is not required.
- **Trade-off vs risk assessment:** design comparison vs analysis of uncertain events and impacts; both may inform a decision.

## Interview / recall prompt

Name the options, decision criteria, evidence, gains and costs, accepted risk, and the condition that would trigger reconsideration.

---
**Status:** ☐ Not started · See detail doc: `[details/C6-05-tradeoffs.md](../details/C6-05-tradeoffs.md)`
