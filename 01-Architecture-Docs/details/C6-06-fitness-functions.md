# [C6-06] Architecture Fitness Functions — DETAIL

> **Category:** C6 — Design Philosophy & Quality Attributes · **Difficulty:** ○ advanced · **Banking-relevant:** yes
> **Companion brief:** `[briefs/C6-06-fitness-functions.md](../briefs/C6-06-fitness-functions.md)`

## 1. Definition

An **architecture fitness function** is an automated or repeatable evaluation of a system's architecture against a defined characteristic or criterion. Examples include dependency constraints, security configuration, latency under a workload, recovery behavior, or conformance to a data boundary. Fitness functions may run during development, deployment, or operation and may be quantitative or qualitative.

## 2. Why they help

Architecture changes continuously as teams add features, update dependencies, and modify deployment environments. A review or diagram can become stale. Repeatable checks provide feedback closer to the change and make selected architectural expectations observable. They do not eliminate judgment: a measure is only a proxy for the property it evaluates.

## 3. Design a useful fitness function

1. Name the outcome or architectural constraint that matters.
2. Define the system boundary, applicable scenarios, and acceptable result.
3. Choose a measure that is informative and feasible to collect.
4. Run the check where the result can influence a decision.
5. Assign an owner for failures, exceptions, and maintenance of the check.
6. Review false positives, false negatives, and whether the criterion remains relevant.

```mermaid
flowchart TD
    classDef critical fill:#ffe66d,stroke:#b8860b,stroke-width:2px,color:#000
    classDef context fill:#dfe6e9,stroke:#636e72,color:#000
    classDef decision fill:#a3e634,stroke:#3f6212,color:#000
    Expectation[Architecture outcome or constraint]:::context --> Criterion[Scope and acceptance criterion]:::critical
    Criterion --> Check[Implement repeatable evaluation]:::decision
    Check --> Run[Run during change, deployment, or operation]:::context
    Run --> Result{Acceptable?}:::decision
    Result -->|yes| Evidence[Retain useful evidence]:::context
    Result -->|no| Response[Investigate, remediate, or approve exception]:::critical
    Response --> Review[Review measure and criterion]:::decision
    Review -.-> Criterion
```

## 4. Examples by lifecycle

| Lifecycle point | Example evaluation | Limit to state |
|---|---|---|
| Design/development | Check module dependencies or prohibited imports | Passing does not prove the boundary is well chosen. |
| Build | Scan dependencies against an approved policy | Results depend on inventory and policy coverage. |
| Deployment | Verify required configuration or network policy | Does not prove runtime behavior under all conditions. |
| Production | Measure latency, error rates, or queue age against objectives | A threshold is meaningful only with a representative workload and service context. |
| Resilience exercise | Measure recovery, data integrity, and reconciliation in a failure scenario | Covers only the tested scenario and environment. |

## 5. Banking example

A bank defines a constraint that services handling a payment data class must use approved secrets-management and logging configurations. A pipeline check evaluates repository and deployment configuration. Separately, a resilience exercise measures whether a payment workflow recovers and reconciles within approved objectives. Each check has an owner, evidence location, exception process, and review date. Neither is treated as proof of complete regulatory compliance.

## 6. Failure modes

- **Proxy drift:** teams optimize the measure while the desired outcome worsens.
- **No action path:** checks fail repeatedly without an owner or remediation process.
- **False confidence:** a passing automated check is treated as proof of quality or compliance.
- **Over-blocking:** noisy checks stop safe work and teams disable them.
- **Unbounded scope:** portfolio-wide rules ignore legitimate context or approved exceptions.
- **Stale criteria:** policies and thresholds remain after the underlying architecture or risk changes.

## 7. Governance and exceptions

State whether a check is advisory, blocking, or evidentiary. Define exception authority and duration, capture compensating measures where appropriate, and review temporary waivers. Keep fitness-function ownership with teams able to maintain the test, the criterion, and the response process.

## 8. Practice

Choose a material architecture constraint. Write the criterion, scope, measurement method, execution point, owner, exception path, and known limitations. Review a sample pass and failure with the teams affected.

## 9. Summary

Fitness functions make selected architecture expectations repeatable and visible. They work when criteria are tied to outcomes, measures are interpreted carefully, failures have owners, and checks evolve with the system. They complement human review and operational evidence rather than replacing them.

---
**Status:** ☐ Not started · **Last updated:** 2026-12-05
