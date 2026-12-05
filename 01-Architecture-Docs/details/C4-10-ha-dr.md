# [C4-10] High Availability and Disaster Recovery — DETAIL

> **Category:** C4 — System & Software Design · **Difficulty:** ○ advanced · **Banking-relevant:** yes
> **Companion brief:** `[briefs/C4-10-ha-dr.md](../briefs/C4-10-ha-dr.md)`

## 1. Definitions

**High availability (HA)** is a set of architecture and operating practices intended to meet an agreed availability objective despite specified component failures. **Disaster recovery (DR)** is the capability to restore service and data after a severe disruption. HA and DR overlap but are not interchangeable: a highly available system can still lack a viable recovery path after data corruption or a common-cause event.

**RTO** is the target duration within which a service should be restored after disruption. **RPO** is the target recovery point, expressed as the maximum acceptable period of data loss. Both should be defined for a business service, not copied from a technology template.

## 2. Design inputs

- Business impact analysis and critical service outcomes.
- Availability, RTO, RPO, and data integrity requirements.
- Failure scenarios, including component, site, region, identity, network, supplier, cyber, and operator failures.
- Data consistency and in-flight transaction semantics.
- Dependencies, capacity, staffing, skills, access, and recovery authority.
- Legal, regulatory, contractual, and data-location requirements applicable to the service.
- Cost and operating capability for the proposed topology.

## 3. Architecture choices

| Choice | Strength | Consideration |
|---|---|---|
| Redundant components within a site | Handles selected component failures | Does not protect against site-wide or common-cause failures. |
| Active-passive recovery site | Separates primary and standby operation | Requires replication, failover decisions, and tested capacity. |
| Active-active deployment | Can distribute traffic and fail over quickly | Data consistency, split-brain, routing, and operational complexity need careful design. |
| Backups and restore | Protects against corruption, deletion, or ransomware when isolated | Restore time, completeness, keys, and application consistency must be tested. |
| Manual workaround | Can preserve limited business service when automation fails | Requires trained people, controls, capacity, and reconciliation. |

No topology automatically meets a particular RTO/RPO. Validate failure independence and operational readiness.

## 4. Recovery lifecycle

1. Detect and declare an incident using agreed criteria and decision rights.
2. Contain the failure and protect data integrity.
3. Select the recovery method and target recovery point.
4. Restore dependencies in an agreed order, including identity, keys, network, data, and application services.
5. Validate integrity, controls, capacity, and customer-facing behavior.
6. Reconcile in-flight and duplicate transactions; communicate service status.
7. Fail back only when the primary environment is safe and data is reconciled.
8. Record actual recovery measures, lessons, and remediation.

```mermaid
flowchart TD
    classDef critical fill:#ffe66d,stroke:#b8860b,stroke-width:2px,color:#000
    classDef context fill:#dfe6e9,stroke:#636e72,color:#000
    classDef decision fill:#a3e634,stroke:#3f6212,color:#000
    Detect[Detect and declare]:::decision --> Contain[Contain and protect integrity]:::critical
    Contain --> Choose{Fail over, restore, or workaround?}:::decision
    Choose --> Recover[Recover dependencies and service]:::critical
    Recover --> Validate[Validate data, controls, capacity]:::context
    Validate --> Reconcile[Reconcile in-flight work]:::critical
    Reconcile --> Resume[Resume and communicate]:::context
    Resume --> Review[Measure and improve]:::decision
```

## 5. Worked banking example

For a payment service, agree what happens to requests received during ledger unavailability. Preserve an authoritative record of accepted transactions and ensure retries cannot create duplicate effects. A recovery plan includes the ledger, cryptographic keys, identity, network routes, operator access, settlement interfaces, and reconciliation processes. Exercise both failover and restoration from backup; measure end-to-end service recovery rather than only infrastructure startup.

## 6. Testing and evidence

Use a combination of backup restore tests, component failover, site or region exercises, dependency failure injection, cyber recovery exercises, and business continuity rehearsals. Scope tests to minimize customer impact while producing useful evidence. Record scenario, scope, measured recovery, data validation, decisions, gaps, and remediation owners. A successful exercise supports assurance but does not prove every future failure mode.

## 7. Regulatory considerations

Recovery obligations vary by jurisdiction, institution, and service. For in-scope EU financial entities, DORA establishes ICT risk-management, business-continuity, response and recovery, and resilience-testing requirements. It does not define a universal RTO/RPO or one recovery topology. Derive objectives from impact analysis and validate detailed obligations with Compliance and Legal. See [Regulation (EU) 2022/2554](https://eur-lex.europa.eu/eli/reg/2022/2554/oj).

## 8. Common failure modes

- Replicas share a failure domain or identity control plane.
- Backups are inaccessible, incomplete, unencrypted, or never restored.
- Recovery works technically but misses data integrity, reconciliation, or business controls.
- Recovery capacity is undersized or recovery staff cannot access required credentials.
- Failover is automated without safe split-brain prevention or clear authority.
- Failback is omitted from the plan.
- Objectives are defined at component level but not validated end to end.

## 9. Practice

Create a service dependency map, define two disruption scenarios, and write recovery steps with decision owners. Plan an exercise that measures service restoration, data integrity, reconciliation, communication, and failback readiness.

## 10. Summary

HA reduces interruption for known failures; DR restores service after major disruption. Both depend on service-specific objectives, independent dependencies, safe data handling, operational readiness, and tested recovery and reconciliation. Treat actual exercise evidence as input to continual improvement.

---
**Status:** ☐ Not started · **Last updated:** 2026-12-05
