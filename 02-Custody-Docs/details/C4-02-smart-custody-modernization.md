# [C4] Custody platform modernization — DETAIL

> **Category:** C4 Technology & Data · **Difficulty:** ◑ · **Banking-relevant:** yes / 💳  
> **Companion brief:** `briefs/C4-02-smart-custody-modernization.md`
>
> **Target reader:** An enterprise architect planning technology change across custody operations, controls, and client services.

## 1. Definition

Custody platform modernization is the planned replacement, extension, or redesign of systems and interfaces that support custody services. It can include updating core records, adding APIs, introducing event processing, improving data quality, moving workloads, or changing the operating model. “Smart custody” is sometimes used as a broad label for these changes; it is not a single standard architecture or product category.

## 2. Why it matters

Legacy systems may be difficult to change, expensive to maintain, or poorly connected to clients and providers. Modernization can improve service, resilience, data access, and delivery speed. It can also create migration, reconciliation, security, provider, and operational risks. Replacing batch with real-time processing is not automatically beneficial if market windows, controls, or business needs still support scheduled processing.

## 3. Core concepts

| Term | Meaning |
|---|---|
| API | A defined interface for a system to request data or an action from another system. |
| Event-driven architecture | A design where systems publish and respond to business events. |
| Event sourcing | A design that stores changes as events and derives current views from them. |
| Batch processing | Processing a set of records together at scheduled times. |
| Adapter | A component that translates between systems, message formats, or protocols. |
| Strangler migration | Replacing parts of a legacy system gradually while routing selected work to new services. |
| System of record | The system authoritative for a defined type of business record. Different records may have different authoritative systems. |
| Parallel run | Operating old and new processes together to compare outputs before cutover. |

## 4. How modernization works

1. **Identify the problem:** Use service outcomes, failure patterns, technology costs, and client needs rather than technology fashion.
2. **Map the current state:** Identify applications, data owners, interfaces, manual steps, controls, providers, and critical cut-offs.
3. **Define target outcomes:** Specify measurable goals such as fewer manual breaks, clearer data access, improved recovery, or safer change delivery.
4. **Choose a migration pattern:** Replace, wrap, split, or retain capabilities based on risk and dependencies.
5. **Set boundaries and records:** Define what the new component owns, which system remains authoritative, and how records are reconciled.
6. **Build and test:** Validate business behavior, permissions, message semantics, performance, recovery, audit, and exception handling.
7. **Migrate in stages:** Use controlled parallel runs, data validation, cutover criteria, and rollback plans.
8. **Retire safely:** Decommission old components only after dependencies, retention, and recovery needs are resolved.

```mermaid
flowchart LR
    Problem[Business problem and outcomes] --> Current[Map systems, data, and controls]
    Current --> Target[Choose target and migration pattern]
    Target --> Build[Build interfaces and controls]
    Build --> Parallel[Parallel run and reconcile]
    Parallel --> Cutover{Acceptance criteria met?}
    Cutover -->|No| Repair[Resolve differences]
    Repair --> Parallel
    Cutover -->|Yes| Migrate[Controlled cutover]
    Migrate --> Retire[Retire legacy when safe]
```

### Technology patterns

- **APIs:** Support controlled queries or instructions; require identity, permission, audit, and clear error behavior.
- **Events:** Provide timely notifications; consumers need replay or reconciliation because events can be delayed or duplicated.
- **Batch and files:** Remain useful for high-volume exchanges or established market processes; control timing and file completeness.
- **Event-sourced records:** May support traceability and derived views but require careful event versioning, correction, replay, and retention design.
- **Hybrid architecture:** Often combines legacy core functions with new interfaces and processing services during migration.

## 5. Migration options and trade-offs

| Option | Benefit | Concern |
|---|---|---|
| Wrap the legacy core with APIs | Adds controlled access without immediate core replacement | Can preserve underlying data and process constraints |
| Replace one capability at a time | Reduces the size of each change | Requires temporary coexistence and reconciliation |
| Replace the whole platform | Can simplify the target architecture | High migration, data, and operational risk |
| Move hosting to cloud | May provide managed infrastructure and elastic capacity | Does not by itself modernize business logic or controls |
| Add event processing | Can improve timely notification and integration | Requires replay, ordering, duplicate handling, and operations expertise |

## 6. Related topics

- **Platform landscape:** Describes the applications and providers being modernized.
- **Core data model:** Defines the entities and relationships used by old and new components.
- **Integration architecture:** Determines how APIs, messages, events, and files connect.
- **Reconciliation:** Validates parallel runs and ongoing cross-system records.
- **Cloud platform model:** Covers hosting and operational responsibility.
- **Business continuity:** Defines recovery requirements for the resulting service.

## 7. Banking context

Custody platform changes must protect client records and service continuity. Migration should preserve audit history, client authority, data lineage, access controls, settlement cut-offs, corporate-action deadlines, and tested recovery. Applicable outsourcing, data-location, operational-resilience, record-retention, and regulatory requirements depend on the service and jurisdiction. An event log or cloud provider does not automatically satisfy those obligations.

## 8. Worked example

**Hypothetical:** A bank wants to provide a portal with more timely position information, but its custody ledger is a stable legacy application.

**Decision:** Add a read-only API service that uses approved ledger extracts, labels each response with an as-of time, and reconciles its position view against the ledger. Do not accept trade instructions through the first release. Add a write path only after identity, authorisation, duplicate handling, audit, error recovery, and operational ownership are demonstrated.

**Decision record:**

```markdown
# ADR-MOD-01: Modernize position access in stages
## Status
Proposed
## Context
Clients need easier position access, while the custody ledger remains the authoritative source.
## Decision
Introduce a read-only API boundary, preserve the ledger as the source for positions, and reconcile the API view before expanding scope.
## Consequences
- Client access improves without immediate core replacement.
- The API service depends on ledger data freshness and availability.
- Write instructions remain out of scope until controls are ready.
## Alternatives considered
1. Replace the ledger immediately; rejected for this phase because scope and migration risk are high.
2. Expose the database directly; rejected because it bypasses controls and couples clients to internal schema.
```

## 9. Adoption signals

- **Ready:** Business outcomes, accountable owners, source-of-record boundaries, migration tests, reconciliation, and rollback are defined.
- **Not ready:** The bank cannot identify authoritative data, downstream consumers, or recovery steps.
- **Common failures:** Treating technology choice as the outcome, migrating without parallel reconciliation, and decommissioning legacy before retention and provider dependencies are addressed.

## 10. Common misunderstandings

| Misunderstanding | Correct explanation |
|---|---|
| “Modern custody must be real-time.” | Processing speed should match the business and market need; batch can remain appropriate. |
| “Event sourcing is required for an event-driven system.” | A system can publish events without storing all state as an event log. |
| “Cloud makes a platform resilient.” | Resilience depends on architecture, configuration, operations, and testing. |
| “A new API is just a wrapper.” | It creates a supported contract and controls that must be owned and maintained. |

## 11. Tools and standards

Use the bank’s approved API, event, data, security, deployment, observability, and recovery standards. Preserve market-specific message formats where required. Select cloud, event-streaming, and integration products through the bank’s normal architecture, security, procurement, and provider-risk reviews.

## 12. Decision checklist

Document business outcomes, scope, source systems, authoritative records, migration pattern, interface contracts, data lineage, access controls, market cut-offs, reconciliation, parallel-run criteria, rollback, provider dependencies, recovery, and retirement conditions.

## 13. Practice

1. Explain the difference between API-first, event-driven, and event-sourced.
2. Draw a staged migration from a legacy position ledger to a client API.
3. Define reconciliation and rollback criteria for a parallel run.
4. Identify which custody functions should remain batch-based and why.

## Summary

Custody modernization should solve a defined service or control problem, not pursue real-time processing for its own sake. A safe design identifies authoritative records, uses controlled boundaries, reconciles old and new outputs, and migrates in stages. APIs, events, cloud, and event sourcing are options whose benefits and risks must be assessed for each capability.

---

**Status:** ☐ Not started · ☐ In progress · ✅ Covered  
*Last updated: 2026-11-30*
