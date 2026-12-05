# [C6-10] Architecture Evaluation — BRIEF

> **Category:** C6 — Design Philosophy & Quality Attributes · **Difficulty:** ○ advanced · **Banking-relevant:** yes
> **One-liner:** Architecture evaluation tests whether a proposed design can meet stakeholder goals and quality requirements under explicit scenarios.
> **Why an EA cares:** Reviewing trade-offs before implementation can expose risks that are expensive to discover during migration or production operation.

## Quick definition

An architecture evaluation is a structured assessment of an architecture against stakeholder concerns, business goals, constraints, and quality attribute scenarios. ATAM is one scenario-based method for identifying trade-offs and risks; other reviews may use lighter or more formal approaches.

## Key ideas / terms

- **Scenario:** A stimulus, context, response, and measurable response target.
- **Risk:** A design choice that may prevent an important quality requirement from being met.
- **Sensitivity point:** A design decision whose value strongly affects a quality attribute.
- **Trade-off point:** A decision that affects multiple quality attributes, often in opposing ways.
- **Finding:** A documented risk, non-risk, issue, or open question with an owner.

## The mental model

Stakeholders define goals and scenarios; architects explain the design and its rationale; reviewers probe the mechanisms, assumptions, and trade-offs; the team records findings and follow-up actions.

## One diagram

```mermaid
flowchart LR
    classDef critical fill:#ffe66d,stroke:#b8860b,stroke-width:2px,color:#000
    classDef context fill:#dfe6e9,stroke:#636e72,color:#000
    classDef decision fill:#a3e634,stroke:#3f6212,color:#000
    Goals[Business goals and concerns]:::context --> Scenarios[Measurable quality scenarios]:::critical
    Scenarios --> Review[Architecture mechanisms and assumptions]:::decision
    Review --> Findings[Risks, trade-offs, open questions]:::critical
    Findings --> Actions[Owners, decisions, validation]:::context
```

## When to use / when NOT to use

- ✅ **Use when:** A system is high impact, technically uncertain, expensive to change, or subject to important reliability, security, or performance concerns.
- ⚠️ **Avoid when:** Running a heavyweight workshop without decision makers, concrete scenarios, or a plan to act on findings.

## Banking example

Evaluate a payment-platform design against scenarios for peak load, loss of a region, delayed fraud scoring, duplicate client requests, and recovery from corrupted data. Let business, operations, security, and risk owners define acceptable responses and thresholds.

## Common confusions

- **Architecture evaluation vs compliance audit:** design adequacy and risk analysis vs evidence that specified controls operate.
- **ATAM vs a checklist:** structured scenario and trade-off analysis vs a list of review prompts.

## Interview / recall prompt

Describe the stakeholders, scenarios, design mechanisms, trade-offs, findings, and follow-up actions in an evaluation.

---
**Status:** ☐ Not started · See detail doc: `[details/C6-10-evaluation.md](../details/C6-10-evaluation.md)`
