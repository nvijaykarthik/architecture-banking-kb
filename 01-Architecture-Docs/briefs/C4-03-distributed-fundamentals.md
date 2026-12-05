# [C4-03] Distributed Systems Fundamentals — BRIEF

> **Category:** C4 — System & Software Design · **Difficulty:** ●● · **Banking-relevant:** yes
> **One-liner:** A distributed system has components running on networked computers that coordinate through messages and can fail independently.
> **Why an EA cares:** Distribution can improve scale and fault isolation, but it adds latency, partial failure, and consistency choices that must reflect business requirements.

## Quick definition

A **distributed system** is a system whose components run on networked computers and coordinate by passing messages. Components can fail independently, and network delay or loss must be treated as normal design conditions. Distribution is a design choice driven by scale, availability, latency, and organizational needs; regulations may constrain location or resilience but do not universally require a distributed design.

## Key ideas / terms

- **Node / process:** An autonomous runtime (VM, container, function) executing a component.
- **Message / RPC:** The primitive of distribution; sync (RPC/REST) vs async (event/message).
- **Partition tolerance:** The system must operate even when the network partitions; CAP theorem.
- **CAP theorem:** During a network partition, a replicated service must trade off linearizable consistency against availability for affected operations. CAP is not a general “pick any two” menu.
- **Byzantine fault:** A node or the network behaves arbitrarily; relevant for MPC, fraud detection.
- **Idempotency:** An operation that can be applied multiple times with the same result; essential for async retries.

## The mental model

Imagine a bank with mobile, payment, and fraud services deployed across failure domains. The ledger may require strong transactional guarantees, while some analytical views can tolerate bounded staleness. These choices are made per operation and business invariant; a whole service is not automatically “CP” or “AP.”

## One diagram (mandatory)

```mermaid
graph LR
    classDef critical fill:#ffe66d,stroke:#b8860b,stroke-width:2px,color:#000
    classDef decision fill:#a3e634,stroke:#3f6212,stroke-width:1px
    classDef context fill:#dfe6e9,stroke:#636e72,color:#000
    classDef ok fill:#a7f3d0,stroke:#065f46
    Client[Mobile Client]:::context --> Gateway[API Gateway / Load Balancer]:::decision
    Gateway --> DC1[Delhi DRDC]:::critical
    Gateway --> DC2[London DRDC]:::critical
    DC1 --> Local[Local Payment Node]:::ok
    DC2 --> Local2[Local Authorization Node]:::ok
```

## When to use / when NOT to use

- ✅ **Use when:** The system serves 100+ million users, spans regions, or must survive a datacentre outage.
- ⚠️ **Avoid when:** The system is a single-machine utility (e.g., a nightly ETL script to a single data warehouse) or cost must be minimal and latency is sub-millisecond.

## Banking 💳 example

For a payment platform, architects should determine which traffic can fail over, what data may cross borders, and how much staleness or unavailability each operation can tolerate. For example:

- For a balance-affecting ledger operation, preserve the account invariant; if the required quorum is unavailable, reject or defer the operation rather than accept a conflicting write.
- A fraud feature view may allow bounded staleness if a separately defined risk policy covers stale or unavailable scores.
- Byzantine fault tolerance is a specialized choice for adversarial failures. Most services use crash-fault assumptions and layered security controls; any quorum design requires a threat model.

## Common confusions (don't mix these up)

- **Distributed vs decentralized:** Distributed describes components communicating over a network; decentralized describes the distribution of control. A distributed system can still have a central coordinator or leader.
- **Conflict-free replicated data types (CRDT) vs Conflict resolution:** CRDTs are *data types* that converge without coordination; conflict resolution is a *process* (last-write-wins, human adjudication).

## Interview / recall prompt

_"Explain distributed fundamentals in 2 minutes without notes."_ →

- A distributed system = autonomous computers + network messages.
- Network calls can be delayed, lost, duplicated, or reordered; code must handle partial failure.
- CAP trade-offs apply to affected operations during a partition, not as a permanent system label.
- Retries need timeouts, backoff, and idempotent handling where duplicate effects would be harmful.
- Verify resilience with analysis, recovery exercises, failure injection, and operational evidence; no single test proves it.

---
**Status:** ☐ Not started · See detail doc: `../details/C4-03-distributed-fundamentals.md`
