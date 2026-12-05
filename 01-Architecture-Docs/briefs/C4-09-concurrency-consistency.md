# [C4-09] Concurrency and Consistency — BRIEF

> **Category:** C4 — System & Software Design · **Difficulty:** ○ advanced · **Banking-relevant:** yes
> **One-liner:** Concurrency describes overlapping operations; consistency describes the guarantees those operations receive when they read and update shared state.
> **Why an EA cares:** A balance update, payment retry, and analytical read may need different guarantees. The architecture must preserve business invariants while meeting latency and availability objectives.

## Quick definition

**Concurrency** is the execution of multiple operations whose time intervals overlap. **Consistency** describes how reads observe writes across operations or replicas. Concurrency control mechanisms such as transactions, locks, and version checks help preserve data invariants; they do not by themselves define the consistency guarantee of a distributed system.

## Key ideas / terms

- **Isolation:** The degree to which concurrent database transactions interfere with one another.
- **Linearizability:** Each operation appears to take effect atomically at some point between its invocation and response.
- **Serializability:** A transaction outcome is equivalent to some serial ordering of committed transactions.
- **MVCC:** Stores multiple row versions so transactions can read a consistent snapshot while writes proceed.
- **Optimistic concurrency:** Detects conflicting updates at commit, often with a version number or conditional write.
- **Idempotency:** Repeating the same logical request does not repeat its effect; useful for safe retries.

## The mental model

Start with the business invariant, such as “a debit must not spend funds twice.” Choose a transaction or coordination mechanism that protects it. Separately define what other readers may observe and how the system behaves when a node or network is unavailable.

## One diagram

```mermaid
flowchart LR
    classDef critical fill:#ffe66d,stroke:#b8860b,stroke-width:2px,color:#000
    classDef context fill:#dfe6e9,stroke:#636e72,color:#000
    classDef decision fill:#a3e634,stroke:#3f6212,color:#000
    Request[Concurrent debit requests]:::context --> Txn[Atomic transaction<br/>check and update balance]:::critical
    Txn -->|commit| Ledger[(Authoritative ledger)]:::critical
    Ledger -->|replicate asynchronously| View[Read model<br/>bounded staleness]:::decision
```

## When to use / when NOT to use

- ✅ **Use when:** Multiple requests can update shared state, retries can duplicate effects, or replicas serve reads.
- ⚠️ **Avoid when:** Do not add distributed coordination where a single process or database transaction already meets the requirement; coordination adds latency and failure modes.

## Banking example

A transfer must debit one account and credit another atomically within the authoritative ledger. A mobile balance view may be served from a read model with a documented freshness target, provided the UI does not present a stale value as an authoritative available balance.

## Common confusions

- **Concurrency vs consistency:** overlapping execution vs guarantees about visible state.
- **Serializability vs linearizability:** transaction ordering vs real-time ordering of individual operations.
- **Idempotency vs exactly-once delivery:** safe repeated effects vs a delivery guarantee; idempotency is commonly used to handle at-least-once delivery.

## Interview / recall prompt

Explain the invariant first, then identify the transaction boundary, the consistency guarantee, and the failure/retry behavior. Mention one read path that may tolerate bounded staleness and how that staleness is communicated.

---
**Status:** ☐ Not started · See detail doc: `[details/C4-09-concurrency-consistency.md](../details/C4-09-concurrency-consistency.md)`
