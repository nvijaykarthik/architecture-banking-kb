# [C8-05] Risk and Resilience Architecture — BRIEF

> **Category:** C8 — Reference Architecture, Standards & Principles · **Difficulty:** ○ advanced · **Banking-relevant:** yes
> **One-liner:** Risk and resilience architecture identifies material threats and failure scenarios, then designs controls and recovery behaviors proportionate to business impact.
> **Why an EA cares:** Critical services need explicit tolerances, dependencies, recovery plans, and evidence that the design can meet approved objectives.

## Quick definition

Risk architecture connects business objectives and risk appetite to threats, vulnerabilities, controls, dependencies, and accountable owners. Resilience architecture addresses how a service anticipates, withstands, responds to, and recovers from disruption. Recovery time and recovery point objectives (RTO/RPO) are service-specific targets derived from impact analysis and applicable requirements; regulations do not set one universal value for all services.

## Key ideas / terms

- **Risk:** Uncertainty that could affect objectives, described with impact and likelihood or another approved method.
- **Resilience:** Ability to prepare for, withstand, respond to, and recover from disruption.
- **RTO:** Target time to restore a service or function after disruption.
- **RPO:** Target point in time to which data must be recoverable.
- **Dependency:** Internal or external service, data, people, location, or provider needed for operation.
- **Control:** Measure that changes risk; effectiveness requires evidence and ownership.

## The mental model

Identify critical outcomes and dependencies, analyze plausible disruption scenarios, choose preventive and recovery controls, assign owners, and exercise the plan. Use results and incidents to update risk assessments.

## One diagram

```mermaid
flowchart LR
    classDef critical fill:#ffe66d,stroke:#b8860b,stroke-width:2px,color:#000
    classDef context fill:#dfe6e9,stroke:#636e72,color:#000
    classDef decision fill:#a3e634,stroke:#3f6212,color:#000
    Outcome[Critical business outcome]:::context --> Scenario[Threat and disruption scenarios]:::decision
    Scenario --> Controls[Prevent, contain, respond]:::critical
    Controls --> Recovery[Recovery objectives and plans]:::critical
    Recovery --> Exercise[Exercise, measure, improve]:::decision
    Exercise -.->|lessons| Scenario
```

## When to use / when NOT to use

- ✅ **Use when:** Designing or changing critical services, cloud/vendor dependencies, recovery arrangements, or major data flows.
- ⚠️ **Avoid when:** Treating a generic system tier or pattern as a substitute for service-specific impact analysis and ownership.

## Banking example

For a payment service, identify ledger, identity, network, staffing, and third-party dependencies. Define approved recovery objectives and degraded behavior with business and risk owners, then test restoration and reconciliation against them.

## Common confusions

- **Risk vs issue:** uncertain future event vs condition already occurring.
- **RTO vs RPO:** time to restore vs acceptable recovery point for data.
- **Resilience vs availability:** broader ability to handle disruption and recover vs measured service availability.

## Interview / recall prompt

Explain a critical outcome, a plausible disruption, its dependencies, the controls and recovery objectives, and how evidence verifies the plan.

---
**Status:** ☐ Not started · See detail doc: `[details/C8-05-risk-resilience.md](../details/C8-05-risk-resilience.md)`
