# [C4-07] Data Stores — BRIEF

> **Category:** C4 — System & Software Design · **Difficulty:** ◑ core · **Banking-relevant:** yes
> **One-liner:** A datastore choice should fit the data model, access patterns, consistency needs, scale, recovery, and operating capability of the workload.
> **Why an EA cares:** Store selection affects correctness, performance, resilience, security, portability, and the cost of changing data later.

## Quick definition

A datastore persists, indexes, or serves data through a defined query and consistency model. Relational, document, key-value, graph, search, time-series, and analytical stores solve different problems. OLTP and OLAP describe workload patterns rather than specific database products. A bank may use several stores, but each additional store adds integration and operational obligations.

## Key ideas / terms

- **OLTP:** Operational workloads with concurrent transactions and updates.
- **OLAP:** Analytical workloads that scan and aggregate large data sets.
- **Transaction and isolation:** Guarantees for atomic changes and concurrent operations.
- **Replication:** Copies data across nodes for availability, locality, or scale, with consistency trade-offs.
- **Polyglot persistence:** Multiple datastore types selected for distinct needs.
- **Data lifecycle:** Classification, access, retention, backup, archive, and deletion requirements.

## The mental model

Start with invariants and queries, then choose the simplest datastore that supports the required transaction, scale, recovery, and operating model. Treat caches, search indexes, and analytics stores as derived copies unless explicitly made authoritative.

## One diagram

```mermaid
flowchart LR
    classDef critical fill:#ffe66d,stroke:#b8860b,stroke-width:2px,color:#000
    classDef context fill:#dfe6e9,stroke:#636e72,color:#000
    classDef decision fill:#a3e634,stroke:#3f6212,color:#000
    Workload[Invariants, queries,<br/>volume, recovery]:::context --> Choice{Choose fit-for-purpose store}:::decision
    Choice --> Ledger[Transactional system]:::critical
    Choice --> Search[Search or graph projection]:::context
    Choice --> Analytics[Analytical platform]:::context
    Ledger -->|events or extracts| Derived[Governed derived data]:::decision
```

## When to use / when NOT to use

- ✅ **Use when:** Designing a new data boundary, changing access patterns, or selecting operational or analytical storage.
- ⚠️ **Avoid when:** Choosing a datastore by popularity or assuming a technology name guarantees consistency, immutability, or regulatory compliance.

## Banking example

Keep authoritative account postings in a transactional ledger designed around accounting invariants. Derive fraud graph and reporting views from governed events or extracts, with documented freshness and reconciliation behavior.

## Common confusions

- **OLTP vs OLAP:** operational transaction workload vs analytical query workload.
- **Replication vs backup:** live copies for service behavior vs recoverable point-in-time copies.
- **Append-only vs immutable:** append-only behavior vs tamper-resistant guarantees, which require additional controls.

## Interview / recall prompt

State the invariants and access patterns, identify the authoritative store, explain consistency and recovery, then describe how derived views are refreshed and governed.

---
**Status:** ☐ Not started · See detail doc: `[details/C4-07-datastores.md](../details/C4-07-datastores.md)`
