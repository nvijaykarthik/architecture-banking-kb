# [C6-09] Architecture Decision Records — BRIEF

> **Category:** C6 — Design Philosophy & Quality Attributes · **Difficulty:** ◑ core · **Banking-relevant:** yes
> **One-liner:** An architecture decision record (ADR) preserves the context, choice, and consequences of a significant architectural decision.
> **Why an EA cares:** ADRs make rationale discoverable, support consistent implementation, and help teams revisit decisions when assumptions change.

## Quick definition

An ADR is a concise, version-controlled record of one consequential decision. Common sections are title, status, context, decision, consequences, and alternatives. Formats vary; the essential goal is to explain what was decided, why, and what follows.

## Key ideas / terms

- **Decision:** A choice that shapes architecture or constrains future options.
- **Context:** Drivers, requirements, constraints, assumptions, and evidence.
- **Consequences:** Benefits, costs, risks, and follow-up actions.
- **Status:** Proposed, accepted, superseded, or another clearly defined state.
- **Superseding ADR:** A new record that links to the decision it replaces while preserving history.

## The mental model

Capture a decision near the time it is made, link it to its evidence and affected systems, and revisit it only when a meaningful trigger changes the context.

## One diagram

```mermaid
flowchart LR
    classDef critical fill:#ffe66d,stroke:#b8860b,stroke-width:2px,color:#000
    classDef context fill:#dfe6e9,stroke:#636e72,color:#000
    classDef decision fill:#a3e634,stroke:#3f6212,color:#000
    Context[Drivers, constraints,<br/>assumptions]:::context --> ADR[Decision record]:::critical
    Alternatives[Options considered]:::context --> ADR
    ADR --> Choice[Chosen option and status]:::decision
    Choice --> Consequences[Consequences and actions]:::context
    Consequences -.->|review trigger| ADR
```

## When to use / when NOT to use

- ✅ **Use when:** A choice has meaningful consequences, alternatives, risk, or cross-team impact.
- ⚠️ **Avoid when:** Recording routine implementation details that are obvious from code or can change without architectural impact.

## Banking example

Record a decision to retain a legacy ledger while introducing a new payment orchestration layer. Explain the migration constraints, reconciliation and control implications, alternatives, and conditions for revisiting the choice.

## Common confusions

- **ADR vs meeting minutes:** a focused decision and rationale vs a record of discussion.
- **ADR vs policy:** a decision in a specific context vs a reusable rule for many decisions.
- **ADR vs risk acceptance:** rationale for an architectural choice vs formal acceptance by an authorized risk owner.

## Interview / recall prompt

Explain a decision's context, options, choice, consequences, status, and how future teams can supersede it.

---
**Status:** ☐ Not started · See detail doc: `[details/C6-09-adrs.md](../details/C6-09-adrs.md)`
