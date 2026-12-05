# [C8-05] Risk and Resilience Architecture — DETAIL

> **Category:** C8 — Reference Architecture, Standards & Principles · **Difficulty:** ○ advanced · **Banking-relevant:** yes
> **Companion brief:** `[briefs/C8-05-risk-resilience.md](../briefs/C8-05-risk-resilience.md)`

## 1. Definition and scope

Risk architecture connects objectives and risk appetite to threats, vulnerabilities, controls, dependencies, and accountable owners. Resilience architecture designs how critical services prepare for, withstand, respond to, and recover from disruption. It spans technology, people, facilities, processes, data, and third parties.

## 2. Establish the risk context

For each service or capability, identify:

- Business outcomes and criticality, including customer and market impacts.
- Data classifications, jurisdictions, and legal or contractual constraints.
- Internal and external dependencies, including shared platforms and subcontractors.
- Threats and disruption scenarios, such as cyberattack, data corruption, regional outage, supplier failure, staffing shortage, or loss of connectivity.
- Existing controls, control owners, residual risk, and evidence gaps.

Use the institution's approved risk method. A single numeric score can hide uncertainty, correlated dependencies, and severe low-frequency events.

## 3. Recovery objectives

RTO and RPO should be agreed for a business service based on impact analysis, dependency behavior, data recovery requirements, and applicable obligations. Distinguish objectives from measured performance and contractual commitments. A system's recovery time may differ from the time needed to restore the business service end to end.

Also define:

- Minimum acceptable service and safe degraded modes.
- Maximum tolerable disruption and decision points for escalation.
- Recovery order and dependencies.
- Data integrity checks, reconciliation, and return-to-normal criteria.
- Communications and customer or counterparty handling.

## 4. Design and assurance process

1. Map critical services to technology and non-technology dependencies.
2. Select realistic disruption scenarios and consider common-cause failures.
3. Design prevention, detection, containment, response, and recovery controls.
4. Specify ownership, runbooks, decision rights, and communication paths.
5. Test backups, restoration, failover, manual workarounds, and reconciliation.
6. Record results, gaps, remediation owners, and residual risk decisions.
7. Reassess after material architecture changes, incidents, exercises, or supplier changes.

```mermaid
flowchart TD
    classDef critical fill:#ffe66d,stroke:#b8860b,stroke-width:2px,color:#000
    classDef context fill:#dfe6e9,stroke:#636e72,color:#000
    classDef decision fill:#a3e634,stroke:#3f6212,color:#000
    Service[Critical service and outcomes]:::context --> Deps[People, process, data,<br/>technology, suppliers]:::context
    Deps --> Scenarios[Disruption and threat scenarios]:::decision
    Scenarios --> Controls[Prevent, detect, contain]:::critical
    Controls --> Recovery[Response, recovery, reconciliation]:::critical
    Recovery --> Exercise[Exercise and evidence]:::decision
    Exercise --> Gaps[Remediation or risk decision]:::context
    Gaps -.->|review| Deps
```

## 5. Banking example

For an instant-payment capability, analyze loss of the ledger connection, identity provider, network carrier, cloud region, and key supplier. Define whether requests are rejected, queued, or routed to an approved alternate path. Test restoration of the ledger and reconciliation of transactions accepted before failure. Business, operations, security, risk, and compliance owners approve the objectives and fallback behavior.

## 6. Regulatory considerations

Applicable requirements depend on jurisdiction, institution type, service, and data. For in-scope EU financial entities, DORA establishes ICT risk-management, business-continuity, response and recovery, and resilience-testing requirements. It does not impose one universal RTO/RPO or a single recovery architecture. Confirm applicability and detailed obligations with Compliance and Legal. See [Regulation (EU) 2022/2554](https://eur-lex.europa.eu/eli/reg/2022/2554/oj).

## 7. Common failure modes

- Recovery plans omit people, supplier, identity, DNS, encryption-key, or network dependencies.
- Backups exist but have not been restored and checked for integrity.
- Failover is tested but failback and reconciliation are not.
- RTO/RPO are copied from a template without business impact analysis.
- A “high availability” design shares a common failure domain.
- Exercises measure infrastructure recovery but not customer or business service recovery.
- Findings are not remediated or formally accepted by the authorized owner.

## 8. Practice

Select a banking service. Draw its dependency map, define two disruption scenarios, write business-approved RTO/RPO and degraded-mode expectations, and plan an exercise that checks recovery, data integrity, communications, and reconciliation.

## 9. Summary

Risk and resilience architecture makes critical dependencies and failure behavior explicit. Effective designs link impact analysis to controls, recovery objectives, accountable owners, and tested evidence. Avoid universal thresholds; use the requirements and risk appetite that apply to the actual service.

---
**Status:** ☐ Not started · **Last updated:** 2026-12-05
