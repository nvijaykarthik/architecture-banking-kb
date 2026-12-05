# [C6-10] Architecture Evaluation — DETAIL

> **Category:** C6 — Design Philosophy & Quality Attributes · **Difficulty:** ○ advanced · **Banking-relevant:** yes
> **Companion brief:** `[briefs/C6-10-evaluation.md](../briefs/C6-10-evaluation.md)`
> **Target reader:** An architect planning or facilitating an architecture review.

## 1. Definition and purpose

Architecture evaluation is a structured review of a proposed or existing architecture against business goals, stakeholder concerns, constraints, and quality requirements. It makes assumptions and trade-offs visible and identifies risks early. It does not guarantee that a design will succeed or replace security, operational, regulatory, or implementation-specific reviews.

The **Architecture Tradeoff Analysis Method (ATAM)** is a scenario-based method that explores quality attributes and the design decisions that affect them. A review can be tailored to scope and risk; do not claim that a lightweight checklist is a full ATAM evaluation.

## 2. Inputs and outputs

**Inputs:** decision scope, stakeholders, business drivers, quality attribute scenarios, architecture views, constraints, assumptions, and available evidence.

**Outputs:** documented risks and non-risks, sensitivity and trade-off points, issues and open questions, decisions or recommendations, and owned follow-up actions.

## 3. Scenario structure

A useful quality scenario specifies:

| Element | Question | Example |
|---|---|---|
| Source | Who or what generates the stimulus? | A payment client or operator |
| Stimulus | What event occurs? | A regional dependency becomes unavailable |
| Environment | Under what operating conditions? | Peak business load during a failover |
| Artifact | Which part of the system is affected? | Authorization service and ledger access |
| Response | What should the system do? | Continue within defined risk controls or reject safely |
| Response measure | How will success be judged? | Approved recovery time, error rate, data integrity, and reconciliation result |

Targets must come from business and control owners; avoid invented universal thresholds.

## 4. Evaluation process

1. **Set scope and decision:** clarify what is being evaluated, why now, and what decisions can result.
2. **Identify participants:** include business owners, architects, developers, operations, security, data, and risk/control specialists as relevant.
3. **Present drivers:** agree on goals, constraints, critical quality attributes, and priorities.
4. **Develop scenarios:** make the stimulus, environment, response, and measures concrete.
5. **Present architecture:** walk through relevant views and mechanisms, including assumptions and known gaps.
6. **Analyze decisions:** connect design choices to scenarios; identify risks, sensitivity points, and trade-off points.
7. **Record findings:** classify and prioritize findings, assign owners and due dates, and capture accepted risks and rationale.
8. **Follow up:** validate actions through prototypes, tests, operational evidence, or revised decisions.

```mermaid
flowchart TD
    classDef critical fill:#ffe66d,stroke:#b8860b,stroke-width:2px,color:#000
    classDef context fill:#dfe6e9,stroke:#636e72,color:#000
    classDef decision fill:#a3e634,stroke:#3f6212,color:#000
    Scope[Scope and business drivers]:::context --> Scenarios[Prioritized quality scenarios]:::critical
    Scenarios --> Present[Architecture and assumptions]:::context
    Present --> Analyze[Trace decisions to scenario responses]:::decision
    Analyze --> Findings[Risks, trade-offs, issues]:::critical
    Findings --> Actions[Owners and validation actions]:::context
    Actions -.->|evidence and updates| Analyze
```

## 5. Interpreting results

- A **risk** is an architectural choice or uncertainty that may prevent an important requirement from being met.
- A **non-risk** is a choice examined and judged acceptable for the stated scenario and assumptions; it is not a universal endorsement.
- A **sensitivity point** is a decision whose variation materially affects a quality attribute.
- A **trade-off point** affects multiple quality attributes, potentially in opposing ways.
- An **issue** is a concern that needs resolution but may not yet be tied to a specific architectural risk.

Prioritize by business impact, likelihood or uncertainty, reversibility, and cost of mitigation. Record confidence and evidence rather than presenting opinions as measurements.

## 6. Banking example

For a payment-platform modernization, stakeholders define scenarios for a regional outage, peak traffic, unavailable fraud scoring, duplicate client requests, and restoration after data corruption. The team traces the proposed design to each response: routing, quorum behavior, timeout policy, idempotency, recovery sources, and reconciliation. Risk and operations owners determine acceptable degraded behavior and targets. Findings may lead to a prototype, a revised recovery design, an explicit risk acceptance, or a deferred launch decision.

## 7. Common pitfalls

- Reviewing diagrams without business drivers or measurable scenarios.
- Inviting only architects and developers, excluding operational and business stakeholders.
- Treating one quality attribute as an absolute without explaining the trade-off.
- Confusing evaluation with compliance certification or a security assessment.
- Producing findings with no accountable owner, deadline, or validation path.
- Treating workshop outcomes as proof; assumptions and evidence still need confirmation.

## 8. Related methods

ATAM is suited to structured trade-off analysis. Other review approaches may focus on implementation readiness, risk, security, or a particular decision. Choose the method according to the decision, risk, and available participants; name what the review does and does not cover.

## 9. Practice

1. Write three measurable scenarios for a critical banking service.
2. Identify the design decisions each scenario depends on.
3. Find one sensitivity point and one trade-off point.
4. Write a finding with impact, evidence, owner, and validation action.

## 10. Summary

Architecture evaluation connects business concerns to concrete scenarios and design mechanisms. It is valuable when findings are evidence-based, trade-offs are explicit, and follow-up work is owned. It informs decisions but cannot guarantee future quality or replace other assurance activities.

---
**Status:** ☐ Not started · **Last updated:** 2026-12-05
