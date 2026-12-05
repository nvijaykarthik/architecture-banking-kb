# [C6-06] Architecture Fitness Functions — BRIEF

> **Category:** C6 — Design Philosophy & Quality Attributes · **Difficulty:** ○ advanced · **Banking-relevant:** yes
> **One-liner:** A fitness function is an automated or repeatable check that evaluates an architecture characteristic against an explicit criterion.
> **Why an EA cares:** Fitness functions can make important architectural constraints visible in delivery and operations, reducing drift while teams change systems.

## Quick definition

Architecture fitness functions evaluate a system's architecture against a defined characteristic, such as dependency rules, performance targets, security policy, or resilience behavior. They can be automated or manual, run in development, deployment, or production, and may be quantitative or qualitative. They complement tests and reviews rather than replacing them.

## Key ideas / terms

- **Criterion:** The property and acceptable result being evaluated.
- **Scope:** Component, service, repository, deployment, or portfolio covered by the check.
- **Feedback:** When and how results reach the people who can act on them.
- **Fitness function:** A repeatable check, not necessarily a single test or numerical score.
- **Drift:** Difference between intended constraints and observed architecture or behavior.

## The mental model

Turn an important architectural expectation into a measurable check, run it where the result is actionable, assign ownership for failures, and review whether the check still reflects the intended outcome.

## One diagram

```mermaid
flowchart LR
    classDef critical fill:#ffe66d,stroke:#b8860b,stroke-width:2px,color:#000
    classDef context fill:#dfe6e9,stroke:#636e72,color:#000
    classDef decision fill:#a3e634,stroke:#3f6212,color:#000
    Principle[Architecture expectation]:::context --> Check[Automated or repeatable evaluation]:::critical
    Check --> Result{Criterion met?}:::decision
    Result -->|yes| Feedback[Record evidence]:::context
    Result -->|no| Action[Investigate, remediate, or approve exception]:::critical
    Action --> Feedback
```

## When to use / when NOT to use

- ✅ **Use when:** A quality attribute or design constraint needs ongoing, repeatable evidence.
- ⚠️ **Avoid when:** A proxy metric is treated as the architectural goal or a failing check blocks work without clear ownership and exception handling.

## Banking example

For services handling payment data, a pipeline check can detect prohibited dependency or configuration changes. A separate resilience exercise measures recovery behavior. Neither check alone proves regulatory compliance or end-to-end service quality.

## Common confusions

- **Fitness function vs unit test:** architecture-level criterion across a component or system vs test of a specific unit's behavior; they may overlap.
- **Fitness function vs KPI:** repeatable evaluation of a system property vs a broader indicator that may be organizational or business-level.

## Interview / recall prompt

State the architectural expectation, how it is evaluated, where feedback arrives, who owns failures, and what limits the measure has.

---
**Status:** ☐ Not started · See detail doc: `[details/C6-06-fitness-functions.md](../details/C6-06-fitness-functions.md)`
