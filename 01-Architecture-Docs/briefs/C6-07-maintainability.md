# [C6-07] Maintainability — BRIEF

> **Category:** C6 — Design Philosophy & Quality Attributes · **Difficulty:** ● foundational · **Banking-relevant:** yes
> **One-liner:** Maintainability is the practical ease of understanding, changing, testing, and operating a system over time.
> **Why an EA cares:** Long-lived banking systems must adapt safely as products, controls, platforms, and teams change.

## Quick definition

Maintainability is a system quality shaped by its design, code, tests, documentation, tools, team skills, and operating practices. Clear boundaries, good feedback, and repeatable delivery can lower the effort and risk of change. A particular language or technology age does not determine maintainability by itself.

## Key ideas / terms

- **Modifiability:** effort and risk to make a specific change.
- **Modularity:** separation of responsibilities and dependencies.
- **Testability:** ease of verifying behavior and detecting regressions.
- **Operability:** ease of deploying, observing, diagnosing, and recovering a system.
- **Technical debt:** a specific limitation that creates future cost or constraint.

## The mental model

Trace a representative change through code, data, teams, tests, deployment, and operations. Improve the constraint that creates the greatest evidenced risk or delay.

## One diagram

```mermaid
flowchart LR
    classDef critical fill:#ffe66d,stroke:#b8860b,stroke-width:2px,color:#000
    classDef context fill:#dfe6e9,stroke:#636e72,color:#000
    classDef decision fill:#a3e634,stroke:#3f6212,color:#000
    Structure[Clear boundaries]:::critical --> Change[Localized changes]:::decision
    Tests[Automated tests]:::context --> Change
    Docs[Decision and operating knowledge]:::context --> Diagnose[Understand and diagnose]:::decision
    Observe[Runtime evidence]:::context --> Diagnose
```

## When to use / when NOT to use

- ✅ **Use when:** Change lead time, regression risk, on-call effort, or dependence on one specialist is growing.
- ⚠️ **Avoid when:** Replacing stable software solely because it is old or optimizing one code metric without evidence of user or maintainer impact.

## Banking example

Before changing a payment rule in a legacy batch process, map its dependencies, test coverage, operational handoffs, and reconciliation controls. Improve the path incrementally and verify that the change remains safe.

## Common confusions

- **Maintainability vs reusability:** ease of change vs ability to apply an element in other contexts.
- **Maintainability vs modernization:** a quality goal vs one possible intervention.

## Interview / recall prompt

Describe one costly change, identify its constraint, and propose an improvement with a measurable outcome.

---
**Status:** ☐ Not started · See detail doc: `[details/C6-07-maintainability.md](../details/C6-07-maintainability.md)`
