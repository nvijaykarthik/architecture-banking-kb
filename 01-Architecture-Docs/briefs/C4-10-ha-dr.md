# [C4-10] High Availability and Disaster Recovery — BRIEF

> **Category:** C4 — System & Software Design · **Difficulty:** ○ advanced · **Banking-relevant:** yes
> **One-liner:** High availability reduces service interruption during component failures; disaster recovery restores services and data after a major disruption.
> **Why an EA cares:** Architecture must define failure domains, recovery objectives, dependencies, and tested operating procedures for critical services.

## Quick definition

**High availability (HA)** uses design and operations practices to meet an availability objective during expected failures. **Disaster recovery (DR)** addresses restoration after a severe disruption affecting a service, site, region, or provider. **RTO** is a target time to restore; **RPO** is a target recovery point for data. Objectives are service-specific and should be based on impact analysis and applicable obligations.

## Key ideas / terms

- **Availability objective:** agreed target for service availability over a defined period.
- **RTO / RPO:** recovery time / recovery point objectives.
- **Failover / failback:** switching to a recovery path / returning to the normal path.
- **Recovery point:** data state selected for restoration.
- **Common-cause failure:** one event or dependency affects supposedly redundant components.
- **Exercise:** evidence-based test of recovery procedures and outcomes.

## The mental model

Identify what must continue, define how degraded operation behaves, design independent failure domains, and test restoration, data integrity, reconciliation, and failback.

## One diagram

```mermaid
flowchart LR
    classDef critical fill:#ffe66d,stroke:#b8860b,stroke-width:2px,color:#000
    classDef context fill:#dfe6e9,stroke:#636e72,color:#000
    classDef decision fill:#a3e634,stroke:#3f6212,color:#000
    Primary[Primary service and data]:::critical -->|replication or backup| Recovery[Recovery environment]:::context
    Failure[Disruption detected]:::decision --> Decide{Fail over or restore?}:::decision
    Decide --> Recovery
    Recovery --> Validate[Integrity, service, reconciliation]:::critical
    Validate -->|approved| Normal[Resume service]:::context
```

## When to use / when NOT to use

- ✅ **Use when:** Service interruption or data loss has material customer, business, or control impact.
- ⚠️ **Avoid when:** Assuming multi-region deployment alone guarantees recovery; shared identity, data, DNS, staff, and supplier dependencies can still fail.

## Banking example

For a payment ledger, define which transactions may be accepted during a failure, how committed records are recovered, and how duplicates and in-flight payments are reconciled before service resumes.

## Common confusions

- **HA vs DR:** continuity through expected component failures vs recovery after major disruption.
- **RTO vs RPO:** time to restore vs acceptable data recovery point.
- **Backup vs recovery:** stored copy vs demonstrated ability to restore a consistent, usable service.

## Interview / recall prompt

Explain the service's availability objective, RTO/RPO, failure domains, recovery process, and evidence from restore and failover exercises.

---
**Status:** ☐ Not started · See detail doc: `[details/C4-10-ha-dr.md](../details/C4-10-ha-dr.md)`
