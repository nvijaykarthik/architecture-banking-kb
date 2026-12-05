# [C3-01] Business Architecture — BRIEF

> **Category:** C3 — Architecture Domains · **Difficulty:** ● foundational · **Banking-relevant:** yes
> **One-liner:** Business architecture describes the capabilities, value streams, organization, information, and policies through which an enterprise creates outcomes.
> **Why an EA cares:** It gives technology decisions a business context and helps connect investment to outcomes without confusing organization charts with how value is delivered.

## Quick definition

Business architecture is a structured, business-oriented view of an enterprise and its relationships to strategy and change. Common elements include capabilities, value streams, organization, information, products, and policies. A business architecture model is a decision aid, not a claim that the enterprise operates as a perfect hierarchy.

## Key ideas / terms

- **Capability:** What the business needs to be able to do, independent of a specific organization or application.
- **Value stream:** The stages through which value is delivered to a stakeholder.
- **Business process:** A sequence of activities that produces a defined outcome.
- **Organization map:** Roles, units, and accountability; it may change more often than capabilities.
- **Business outcome:** A measurable result tied to strategy, such as reduced payment exceptions.

## The mental model

Start with outcomes, identify the capabilities and value streams that produce them, then map processes, information, roles, and supporting applications where those views help answer a decision.

## One diagram

```mermaid
flowchart LR
    classDef critical fill:#ffe66d,stroke:#b8860b,stroke-width:2px,color:#000
    classDef context fill:#dfe6e9,stroke:#636e72,color:#000
    classDef support fill:#a3e634,stroke:#3f6212,color:#000
    Goal[Business outcome:<br/>reliable payments]:::critical --> Capability[Payment processing capability]:::support
    Capability --> Stream[Authorize → clear → settle]:::context
    Capability --> People[Roles and controls]:::context
    Capability --> Apps[Ledger, gateway, reconciliation]:::context
```

## When to use / when NOT to use

- ✅ **Use when:** Prioritizing investments, defining a target operating model, planning a merger, or tracing a business outcome to change.
- ⚠️ **Avoid when:** Treating a capability map as a detailed process model or using it as a substitute for stakeholder validation.

## Banking example

For payment exception reduction, map the outcome to capabilities such as authorization, clearing, settlement, and exception management. Use the map to identify ownership and investment gaps; confirm process and regulatory-control details with the relevant teams.

## Common confusions

- **Capability vs process:** ability the business needs vs the sequence used to perform work.
- **Business architecture vs organization chart:** business structure and value delivery vs reporting relationships.

## Interview / recall prompt

Describe how an outcome connects to capabilities and value streams, then explain how those models inform—not dictate—technology choices.

---
**Status:** ☐ Not started · See detail doc: `[details/C3-01-business-arch.md](../details/C3-01-business-arch.md)`
