# [C4-09] Concurrency and Consistency — DETAIL

> **Category:** C4 — System & Software Design · **Difficulty:** ○ advanced · **Banking-relevant:** yes
> **Companion brief:** `[briefs/C4-09-concurrency-consistency.md](../briefs/C4-09-concurrency-consistency.md)`
> **Target reader:** An architect who must select and explain state-management guarantees for a business operation.

## 1. Precise definition

**Concurrency** exists when operations overlap in time. **Concurrency control** determines how overlapping operations interact with shared state. **Consistency** is a term with several meanings: database consistency can mean preserving declared constraints, while distributed consistency models specify what values reads may observe relative to writes. State the intended meaning whenever making an architecture decision.

| Guarantee | Meaning | Example use |
|---|---|---|
| Atomicity | A transaction's changes commit together or not at all. | Debit and credit within one ledger transaction. |
| Serializability | Concurrent transactions have an outcome equivalent to some serial order. | Transfers with interacting balance constraints. |
| Linearizability | Operations appear to take effect in real-time order at a single point. | A strongly consistent account-state API, if required. |
| Eventual consistency | Replicas converge if updates stop and communication resumes. | Search or analytical read models. |

These guarantees are related but not interchangeable. A serializable database transaction does not automatically make every external read linearizable; eventual convergence does not guarantee a particular freshness bound.

## 2. Why it exists

Without explicit concurrency control, two withdrawals can both read the same available balance and both commit. Without a defined read-consistency contract, a client may observe stale or reordered information. The design must protect business invariants while balancing throughput, latency, availability, and operational complexity.

## 3. Core concepts and vocabulary

| Term | Precise meaning |
|---|---|
| **Race condition** | Outcome depends on the timing or interleaving of operations. |
| **Lost update** | One write overwrites another update based on an earlier read. |
| **Pessimistic locking** | Acquire locks before changing data; contention may block or deadlock. |
| **Optimistic concurrency** | Proceed without a lock and reject a commit if a version or predicate changed. |
| **MVCC** | Maintain versions so readers can use snapshots while writers create new versions. Exact behavior depends on isolation level and database. |
| **Idempotency key** | Identifier for a logical request, used to recognize retries and avoid repeating an effect. It requires durable, correctly scoped deduplication. |
| **Compensation** | A business operation that counteracts a prior committed step; it is not a rollback of history. |

## 4. How it works

1. Identify invariants and the authoritative owner of each piece of state.
2. Define the atomic transaction boundary. Prefer a local transaction where it meets the requirement.
3. Select isolation and coordination mechanisms based on contention and correctness needs.
4. Specify timeout, retry, duplicate-request, and conflict behavior.
5. Define read guarantees and freshness targets for replicas and projections.
6. Measure contention, replication lag, conflict rates, and failed/replayed requests.

```mermaid
flowchart TD
    classDef critical fill:#ffe66d,stroke:#b8860b,stroke-width:2px,color:#000
    classDef decision fill:#a3e634,stroke:#3f6212,color:#000
    classDef context fill:#dfe6e9,stroke:#636e72,color:#000
    Start[Identify business invariant]:::context --> Local{Can one datastore transaction enforce it?}:::decision
    Local -->|yes| Tx[Atomic transaction and suitable isolation]:::critical
    Local -->|no| Coord[Define coordination or workflow protocol]:::critical
    Tx --> Retry[Specify timeout, conflict, and idempotent retry behavior]:::decision
    Coord --> Retry
    Retry --> Read[Document read consistency and freshness]:::context
```

## 5. Options and trade-offs

| Option | Use when | Main cost or limitation |
|---|---|---|
| Pessimistic lock | Conflicts are common and waiting is acceptable. | Blocking, deadlocks, reduced throughput. |
| Optimistic version check | Conflicts are uncommon and retries are safe. | Work may be repeated; conflicts can starve under heavy contention. |
| Serializable transaction | Invariants require a serial outcome. | Higher contention or abort rates; behavior is implementation-specific. |
| Asynchronous projection | Read path can tolerate lag and needs independent scale. | Stale reads, replay/rebuild needs, and eventual convergence concerns. |
| Distributed coordination | An invariant spans independent state owners. | Network failure, latency, and recovery complexity; often better modeled as a workflow with explicit states. |

## 6. Banking worked example

For a transfer between two accounts in one ledger, use one transaction that validates available funds and records both sides atomically. Enforce uniqueness on the request identifier so a client retry after a timeout does not create a second transfer. Publish an event through a transactional outbox or equivalent mechanism after commit. Downstream notifications and analytics can consume the event at least once and deduplicate by event or transfer ID.

If accounts are owned by separate systems, do not imply that local transactions create global atomicity. Model the transfer as a workflow with pending, posted, failed, and compensated/reversed states; define customer-visible semantics and reconciliation responsibilities.

```mermaid
sequenceDiagram
    participant C as Client
    participant A as Transfer API
    participant L as Ledger
    participant O as Outbox
    participant P as Projection
    C->>A: Submit transfer with idempotency key
    A->>L: Validate and post atomically
    L->>O: Record event in same transaction
    A-->>C: Transfer ID and status
    O-->>P: Deliver event (may retry)
    P->>P: Deduplicate and update read model
```

## 7. Common failure modes

- Treating a retry as proof that the first request failed; it may have committed before the response was lost.
- Using an idempotency key without defining retention, scope, and concurrent duplicate behavior.
- Claiming “exactly once” across independent systems without specifying transactional boundaries.
- Serving stale balances without communicating freshness or distinguishing available from posted balance.
- Assuming MVCC eliminates all blocking, conflicts, or anomalies; isolation behavior varies by database.

## 8. Architecture decision record prompt

Record: invariant, owner of authoritative state, transaction boundary, isolation/consistency guarantee, duplicate handling, timeout and recovery behavior, read freshness, operational metrics, alternatives, and consequences. Validate any regulatory interpretation with the applicable control owner rather than inferring a consistency model from a regulation name.

## 9. Practice

1. Draw a concurrent debit race and show how the chosen transaction prevents it.
2. Explain what happens if the server commits but the response is lost.
3. Define the freshness contract for a mobile balance projection.
4. Design the workflow when the two accounts are owned by separate systems.

## 10. Summary

Choose concurrency and consistency guarantees from business invariants and client-visible behavior. Make transaction boundaries, retries, duplicates, and read freshness explicit. Use the simplest mechanism that preserves the required correctness, and treat distributed workflows as recoverable processes rather than pretending they are one database transaction.

---
**Status:** ☐ Not started · **Last updated:** 2026-12-05
