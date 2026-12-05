# [C4-07] Data Stores — DETAIL

> **Category:** C4 — System & Software Design · **Difficulty:** ◑ core · **Banking-relevant:** yes
> **Companion brief:** `[briefs/C4-07-datastores.md](../briefs/C4-07-datastores.md)`

## 1. Definition

A datastore persists, indexes, or serves data through a query model and consistency semantics. Store selection is a workload and operating decision: data model, access patterns, transaction boundaries, scale, latency, recovery, security, skills, and lifecycle all matter.

**OLTP** and **OLAP** describe broad workload patterns. They are not mutually exclusive product categories; an implementation may support both to varying degrees.

## 2. Common datastore models

| Model | Common fit | Important considerations |
|---|---|---|
| Relational | Structured data, constraints, joins, transactional operations | Schema evolution, transaction contention, scaling and replication model |
| Key-value | Lookup by key, low-latency access | Query flexibility, access-key design, consistency and hot keys |
| Document | Aggregate-shaped records with flexible fields | Cross-document transactions, duplicated data, query/index design |
| Wide-column | Distributed high-volume access patterns designed around keys | Query constraints, partitioning, consistency choices, data modeling |
| Graph | Relationship traversal and connected-data queries | Workload shape, write/read scale, operational complexity |
| Search index | Full-text search, relevance, faceting | Usually derived and eventually consistent; not a transactional system of record |
| Time-series | Time-indexed measurements and events | Retention, aggregation, cardinality, and long-range query cost |
| Analytical/columnar | Large scans, aggregations, reporting | Ingestion freshness, governance, reproducibility, and workload isolation |
| Object storage/data lake | Durable files and large datasets | Catalog, access, lifecycle, encryption, and consistent table formats |

These are tendencies, not guarantees. Product implementations vary; validate semantics and failure behavior in official product documentation and realistic tests.

## 3. Datastore selection questions

1. What facts and invariants must remain correct?
2. Which operations must be atomic, and what is the transaction boundary?
3. What are the dominant reads, writes, queries, and data volumes?
4. What consistency and freshness do clients require?
5. How do replication, failover, backup, restore, and corruption recovery work?
6. What are the security, privacy, data-location, retention, and deletion requirements?
7. Which team can operate the store, including upgrades and incidents?
8. What migration and exit path exists if requirements or product support change?

```mermaid
flowchart TD
    classDef critical fill:#ffe66d,stroke:#b8860b,stroke-width:2px,color:#000
    classDef context fill:#dfe6e9,stroke:#636e72,color:#000
    classDef decision fill:#a3e634,stroke:#3f6212,color:#000
    Invariants[Invariants and transaction boundaries]:::critical --> Workload[Queries, writes, volume, latency]:::context
    Workload --> Semantics[Consistency and recovery semantics]:::decision
    Semantics --> Lifecycle[Security, location, retention, deletion]:::context
    Lifecycle --> Candidate[Compare datastore candidates]:::decision
    Candidate --> Validate[Prototype, load test, recovery test]:::critical
    Validate --> Decide[Decision with rationale and owner]:::context
```

## 4. Authoritative and derived data

Identify which system owns an authoritative fact, such as a posted account entry. Caches, search indexes, analytics tables, and feature stores are often derived projections. Define how they are refreshed, how lag is exposed, how they are rebuilt, and what happens when they disagree with the source. “Single source of truth” is meaningful only when ownership, write authority, and reconciliation are defined.

## 5. Banking example

For a payment ledger, design storage around posting invariants, atomicity, auditability, backup, and recovery. A fraud graph or AML reporting platform can use a projection optimized for relationship or analytical queries. Define source events, freshness, replay and correction behavior, access controls, and reconciliation. Avoid assigning the label “CP” or “AP” to a whole product without specifying the operation and consistency model.

## 6. Data lifecycle and compliance

Data classification and handling requirements vary by data type, purpose, jurisdiction, and entity. Determine lawful processing, transfer, retention, deletion, and evidence obligations with Privacy, Legal, Compliance, and records owners. GDPR Chapter V concerns transfers to third countries under specified conditions; it is not a blanket rule requiring all EU personal data to remain in the EU. See [GDPR, Chapter V](https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng). BCBS 239 focuses on effective risk-data aggregation and reporting principles; it does not mandate a specific datastore or universal immutability design. See the [Basel Committee publication](https://www.bis.org/publ/bcbs239.htm).

## 7. Operational concerns

- Monitor latency, error rates, saturation, replication lag, storage growth, and backup health.
- Test restore and failover, including key access and application-level consistency.
- Plan schema changes, index changes, partition movement, and version upgrades.
- Separate workloads where noisy neighbors or resource contention can affect critical paths.
- Define retention and deletion jobs with evidence and appropriate controls.
- Document ownership, on-call responsibilities, and supported recovery procedures.

## 8. Common failure modes

- Choosing a store from a generic “NoSQL is faster” claim.
- Treating a search or cache index as authoritative for a transaction.
- Assuming replication is a backup or protects against accidental deletion and corruption.
- Using one database for workloads with conflicting service and governance needs without testing contention.
- Choosing a distributed database without understanding partition keys, transaction scope, and failure semantics.
- Claiming append-only storage is tamper-proof without access, integrity, key, and operational controls.

## 9. Practice

Choose one banking data capability. Document invariants, queries, workload, consistency, recovery, lifecycle requirements, authoritative owner, and derived copies. Compare two datastore options and define a test that could disprove your preferred choice.

## 10. Summary

Select datastores from invariants, access patterns, semantics, operations, and data lifecycle needs. Make authoritative ownership and derived-view behavior explicit. Product labels and regulatory names do not guarantee a particular architecture; validate implementation-specific behavior and applicable obligations.

---
**Status:** ☐ Not started · **Last updated:** 2026-12-05
