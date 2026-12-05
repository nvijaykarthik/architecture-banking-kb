# [C4-04] Scalability — DETAIL

> **Category:** C4 — System & Software Design · **Difficulty:** ◑ core · **Banking-relevant:** yes
> **Companion brief:** `[briefs/C4-04-scalability.md](../briefs/C4-04-scalability.md)`

## 1. Definition

Scalability describes how a system's capacity and quality attributes change as workload grows or shifts. A system scales well for a workload when it continues to meet agreed service objectives as demand increases without unacceptable cost or operating complexity. Define workload and objectives before claiming a system is scalable.

## 2. Workload and service objectives

Characterize request rate, concurrency, read/write mix, payload size, data growth, burst duration, geographic distribution, and dependency behavior. Define the response-time percentiles, error rate, throughput, freshness, and cost that matter for each journey. Peak-to-average ratio can help describe burstiness but depends on measurement window and workload.

## 3. Scaling approaches

| Approach | What changes | Benefits | Costs and limits |
|---|---|---|---|
| Vertical scaling | Resources on a node | Simpler state and operations in some systems | Hardware/service limits, cost curve, maintenance window |
| Horizontal scaling | Number of instances or nodes | More aggregate capacity and potential fault isolation | Coordination, network traffic, state placement, operational complexity |
| Partitioning/sharding | Distribution of data or work | Increases capacity when partitions are independent | Hot keys, cross-partition queries/transactions, rebalancing |
| Caching | Repeated reads served from a nearer/faster store | Lower latency and load on a source | Staleness, invalidation, cache stampedes, data-sensitivity concerns |
| Queueing and async work | Arrival separated from processing | Absorbs bounded bursts and smooths demand | Adds delay and requires queue limits, retries, and overload policy |
| Demand management | Rate limits, shedding, prioritization | Protects critical work and dependencies | Some work is delayed or rejected by design |

## 4. Capacity engineering process

1. Establish a representative workload and baseline from production-like data.
2. Define journey-level service objectives and acceptable overload behavior.
3. Load-test the end-to-end path, including stateful stores and external dependencies.
4. Find bottlenecks with telemetry and profiling; avoid assuming the compute tier is the limit.
5. Change one scaling dimension at a time where practical and measure the result.
6. Test scale-up, scale-down, rebalancing, recovery, and contention.
7. Set capacity alerts, headroom, quotas, and runbooks; revisit as workload changes.

```mermaid
flowchart TD
    classDef critical fill:#ffe66d,stroke:#b8860b,stroke-width:2px,color:#000
    classDef context fill:#dfe6e9,stroke:#636e72,color:#000
    classDef decision fill:#a3e634,stroke:#3f6212,color:#000
    Profile[Workload and service objectives]:::context --> Test[Measure end-to-end capacity]:::decision
    Test --> Bottleneck[Identify limiting resource or dependency]:::critical
    Bottleneck --> Option{Select scaling or demand control}:::decision
    Option --> Change[Implement and observe]:::context
    Change --> Verify[Retest capacity, cost, and failure behavior]:::critical
    Verify -.->|new evidence| Profile
```

## 5. Banking example

For payment authorization, benchmark realistic request mixes and transaction sizes at expected peaks. Include tokenization, fraud evaluation, the ledger, network calls, and operational logging. The system may scale stateless request handling horizontally, while the authoritative ledger remains constrained by transaction semantics and storage throughput. Define explicit policies for overload: reject, defer, or degrade only where the business and risk owners approve. A queue is not automatically safe for synchronous payment authorization.

## 6. Trade-offs and common failure modes

- Scaling front ends while a shared database remains saturated.
- Adding replicas that increase write amplification or contention.
- Sharding before understanding key distribution and cross-shard requirements.
- Autoscaling too slowly for burst duration or too aggressively for provider quotas.
- Queue growth hiding a sustained capacity shortfall.
- Caching sensitive or rapidly changing state without clear freshness and invalidation rules.
- Citing a large theoretical TPS number without workload, measurement, or service objectives.

## 7. Related topics

- **Distributed systems:** horizontal scaling adds network and partial-failure concerns.
- **Resilience:** scale-out can increase capacity but does not guarantee recovery or isolation.
- **Caching and async:** can reduce load or smooth bursts but change freshness and response behavior.
- **Observability:** needed to identify bottlenecks and validate scaling behavior.

## 8. Practice

Choose one banking journey. Define a workload profile and SLOs, draw its dependency path, identify likely bottlenecks, and design a capacity test that covers overload and recovery.

## 9. Summary

Scalability is workload- and objective-specific. Measure the full system, find the bottleneck, select appropriate scaling and demand controls, and retest behavior, cost, and failure modes. Do not assume that adding nodes solves stateful or dependency limits.

---
**Status:** ☐ Not started · **Last updated:** 2026-12-05
