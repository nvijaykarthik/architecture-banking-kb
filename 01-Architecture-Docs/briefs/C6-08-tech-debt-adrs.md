# [C6-08] Technical Debt and ADRs — BRIEF

> **Category:** C6 — Design Philosophy & Quality Attributes · **Difficulty:** ◑ core · **Banking-relevant:** yes
> **One-liner:** Technical debt is the future cost or constraint created when a design or implementation choice makes later change harder or riskier.
> **Why an EA cares:** Debt can accumulate in systems, data, operations, and governance; making it visible helps teams balance delivery speed with reliability, security, and change cost.

## Quick definition

Technical debt is a metaphor for the cost of a choice that expedites delivery or remains in place while creating future work or constraints. Some debt is deliberate and understood; some is accidental or discovered later. An ADR records the context, decision, alternatives, and consequences of a significant architectural choice, including debt accepted or created.

## Key ideas / terms

- **Debt item:** Specific limitation, affected asset, impact, owner, and evidence.
- **Interest:** Ongoing cost of carrying the debt, such as slower changes or operational effort.
- **Principal:** Effort or investment needed to reduce or remove it.
- **Risk acceptance:** Explicitly approved decision to retain a known exposure for a period or under conditions.
- **ADR:** Concise record of a consequential decision and its rationale.

## The mental model

Describe the debt, estimate its impact and uncertainty, identify options, assign an owner, and decide whether to repay, contain, or accept it. Revisit the decision when conditions change.

## One diagram

```mermaid
flowchart LR
    classDef critical fill:#ffe66d,stroke:#b8860b,stroke-width:2px,color:#000
    classDef context fill:#dfe6e9,stroke:#636e72,color:#000
    classDef decision fill:#a3e634,stroke:#3f6212,color:#000
    Choice[Design or delivery choice]:::context --> Debt[Known limitation and impact]:::critical
    Debt --> Options{Repay, contain, or accept?}:::decision
    Options -->|decision and rationale| ADR[Architecture decision record]:::context
    ADR --> Review[Owner and review trigger]:::decision
```

## When to use / when NOT to use

- ✅ **Use when:** A workaround, deferred change, or architectural constraint has a material effect on future delivery, risk, or operating cost.
- ⚠️ **Avoid when:** Labeling every old component as debt without identifying a specific consequence or decision.

## Banking example

A payment service depends on a vendor interface that lacks a tested export path. Record the operational and exit risk, feasible mitigations, accountable owner, and review date. Do not invent a repayment amount if the evidence does not support one.

## Common confusions

- **Technical debt vs defect:** a known limitation or trade-off vs behavior that fails an agreed requirement.
- **Debt register vs ADR:** inventory and prioritization of liabilities vs rationale for a particular decision.

## Interview / recall prompt

Explain one debt item, its consequence, options, owner, and the conditions that would trigger repayment or renewed approval.

---
**Status:** ☐ Not started · See detail doc: `[details/C6-08-tech-debt-adrs.md](../details/C6-08-tech-debt-adrs.md)`
