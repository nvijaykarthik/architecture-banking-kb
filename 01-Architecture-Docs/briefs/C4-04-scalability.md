# [C4-04] Scalability — BRIEF

> **Category:** C4 — System & Software Design · **Difficulty:** ◑ core · **Banking-relevant:** yes
> **One-liner:** Scalability is a system's ability to handle growth in workload while continuing to meet defined service objectives.
> **Why an EA cares:** Capacity, latency, cost, and operational limits shape platform and data decisions, especially during predictable or unexpected peaks.

## Quick definition

Scalability describes how a system's capacity and quality attributes change as workload grows or shifts. **Vertical scaling** increases resources on a node; **horizontal scaling** adds nodes; **functional or geographic growth** may require new capabilities or locations. Scalability is related to performance but not identical: performance describes behavior at a workload, while scalability describes how behavior changes as workload changes.

## Key ideas / terms

- **Workload profile:** request rate, concurrency, payload, data size, and workload mix over time.
- **Capacity:** sustainable load while meeting agreed latency, error, and resource targets.
- **Bottleneck:** resource or dependency limiting system throughput.
- **Backpressure:** signal or behavior that prevents a faster producer from overwhelming a slower consumer.
- **Horizontal scaling:** adding instances; benefits depend on state, contention, and dependencies.

## The mental model

Measure representative workloads, identify the bottleneck, define acceptable service behavior under load, and select the least complex scaling approach that meets the target with operating headroom.

## One diagram

```mermaid
flowchart LR
    classDef critical fill:#ffe66d,stroke:#b8860b,stroke-width:2px,color:#000
    classDef context fill:#dfe6e9,stroke:#636e72,color:#000
    classDef decision fill:#a3e634,stroke:#3f6212,color:#000
    Load[Measured workload]:::context --> Bottleneck[Capacity bottleneck]:::critical
    Bottleneck --> Choice{Scale up, scale out,<br/>partition, or limit load?}:::decision
    Choice --> Capacity[Capacity with headroom]:::critical
    Capacity --> Verify[Load test and monitor]:::context
```

## When to use / when NOT to use

- ✅ **Use when:** Workload growth, burstiness, or data volume threatens defined service objectives.
- ⚠️ **Avoid when:** Adding nodes before finding the bottleneck; the limit may be a database, lock, external API, or network.

## Banking example

For payment authorization, measure peak request rate and dependency latency, then test the complete path including ledger and fraud services. Set safe overload behavior and capacity targets with product and operations owners; do not assume every request can be queued or delayed.

## Common confusions

- **Scalability vs performance:** response and throughput at a workload vs behavior as workload changes.
- **Elasticity vs scalability:** capacity can grow vs capacity can also adjust dynamically to demand.

## Interview / recall prompt

Name the workload, service objectives, bottleneck, scaling choice, overload behavior, and evidence from capacity testing.

---
**Status:** ☐ Not started · See detail doc: `[details/C4-04-scalability.md](../details/C4-04-scalability.md)`
