# [C4-03] Distributed fundamentals — DETAIL

> **Category:** C4 — System & Software Design · **Difficulty:** ●●
> **Companion brief:** `[briefs/C4-03-distributed-fundamentals.md](../briefs/C4-03-distributed-fundamentals.md)`
>
> > **Target reader:** enterprise architect who must *explain, justify, and defend* the topic — not just recite it.

---

## 1. Precise definition

A **distributed system** is a collection of computing nodes that coordinate by exchanging messages over a network. Useful design characteristics include:

1. **Autonomy:** Nodes operate independently and can fail without halting the entire system.
2. **Asynchrony:** There may be no globally accurate clock, and message delivery can be delayed or reordered.
3. **Partial failure:** Any component (network, node, storage) may fail independently at any point.

Network communication is not equivalent to local memory access: it has variable latency, can fail, and requires explicit protocols.

**CAP Theorem** (Gilbert & Lynch, 2002): For a replicated service, when a network partition occurs, it cannot guarantee both linearizable consistency and availability for every request. CAP availability means every request to a non-failing node eventually receives a response; it is not the same as a service-level availability percentage.

Partition tolerance is a practical requirement for networked systems; the relevant choice is how each operation behaves during a partition. “CP” and “AP” are shorthand descriptions, not universal labels for an entire application.

> **Sources:** Lamport L. *Time, Clocks, and the Ordering of Events in a Distributed System* (1978); Gilbert S. & Lynch N. *Brewer's Conjecture and the Feasibility of Consistent, Available, Partition-Tolerant Web Services* (2002).

## 2. Why it exists (problem it solves)

Before distributed systems, software fit in a single datacenter or on a single mainframe. Banking encountered three pressures:

1. **Location and regulatory constraints:** Applicable laws, supervisory expectations, contracts, and data classifications can constrain where data is stored or processed. Requirements vary by jurisdiction and data type; they do not universally require geographically distributed infrastructure.
2. **Fault isolation:** A London flood or a Mumbai earthquake cannot bring down payments to Singapore and Tokyo.
3. **Scale:** 5B+ payment transactions/month global retail banking (e.g., Mastercard, Visa, or a global wholesale payment platform) far exceeds single-node throughput.

Without distributed architecture, banks would suffer:

- **Single point of failure (SPOF):** A datacentre outage halts all clearance and settlement.
- **Vendor lock-in:** A single-region cloud provider becomes a strategic dependency.
- **Regulatory and contractual exposure:** cross-border processing may trigger transfer, localization, supervisory, or contractual requirements; assess the actual data and jurisdictions rather than assuming a blanket residency rule.

## 3. Core concepts & vocabulary

| Term | Precise meaning |
|------|-----------------|
| **Node** | An autonomous runtime (VM, container, serverless function). |
| **Session** | A stateful interaction between a client and a server across untrusted network. |
| **Message / RPC** | The primitive of distribution; synchronous (REST, gRPC) vs asynchronous (Kafka, SQS). |
| **Partition tolerance** | The system remains operational despite network partitions. |
| **CP / AP shorthand** | Describes a replicated design’s consistency or availability choice during a partition; it is not an all-purpose system classification. |
| **Byzantine fault** | A node behaves arbitrarily or maliciously rather than simply stopping or returning an error. |
| **Idempotency** | An operation that, when applied multiple times, has the same effect as if applied once. |
| **Linearizability** | A concurrency model where operations appear to occur instantaneously at a single point between invocation and response. |

## 4. How it works (architecture / mechanism)

### 4.1 Diagrams

**Diagram A — A globally distributed payment platform (critical = partition, decision = gateway):**

```mermaid
graph TD
    classDef critical fill:#ffe66d,stroke:#b8860b,stroke-width:2px
    classDef decision fill:#a3e634,stroke:#3f6212,stroke-width:1px
    classDef context fill:#dfe6e9,stroke:#636e72
    classDef ok fill:#a7f3d0,stroke:#065f46

    Client[Mobile Client / ATM]:::context --> GW[API Gateway / BGP Anycast]:::decision
    GW --> DNS[Global DNS / GeoDNS]:::context
    DNS --> Mumbai[Mumbai DRDC]:::critical
    DNS --> Dublin[Dublin DRDC]:::critical
    DNS --> Singapore[Singapore DRDC]:::critical
    Mumbai --> MConsist[Ledger: CP (Raft)]:::decision
    Dublin --> DProc[FX & FX-Rate Service: AP]:::ok
    Singapore --> SAuth[Auth Service: CP under quorum]:::decision
```

**Diagram B — CAP trade-off in a payment journey (risk = amber for unavailable, ok = green for available):**

```mermaid
flowchart LR
    classDef ok fill:#a7f3d0,stroke:#065f46
    classDef risk fill:#fecaca,stroke:#991b1b
    classDef critical fill:#ffe66d,stroke:#b8860b,stroke-width:2px

    Start[1. Authorization Request]:::critical --> AC{Account Check}
    AC -->|CP Ledger| OK1[Block Read]:::ok
    AC -->|CP Ledger| FAIL1[Fail Safe: Reject]:::risk
    OK1 --> FR{Fraud Score}
    FR -->|AP (stale acceptable)| OK2[Proceed with Stale Score]:::ok
    FR -->|AP (stale not ok)| FAIL2[Queue for Re-check]:::risk
```

### 4.2 Mechanism

Distributed systems rely on three *families of mechanisms*:

1. **Consensus & Replication:**
   - Consensus protocols such as Raft or Paxos can replicate state across nodes and preserve specified safety properties.
   - Quorum design, placement, and failure assumptions determine which operations can progress; no protocol removes latency or availability trade-offs.

2. **Partition Tolerance Patterns:**
   - **Circuit breaker:** If a downstream service (e.g., FX rate) times out 50% of the time, fail fast rather than propagate latency.
   - **Bulkhead:** Isolate resource pools per critical function (authorization vs reporting) so that a reporting flood cannot starve authorization.
   - **Timeout & retry:** Exponential backoff with jitter; never retry idempotently non-idempotent operations.

3. **Consistency Management:**
   - **Ledger paths:** Preserve accounting invariants and define explicitly whether writes fail, queue, or route to an independent authority when quorum is unavailable.
   - **Analytical paths:** A fraud score or read model may tolerate bounded staleness only when the risk policy and fallback behavior permit it. No general claim that a regulation makes a particular staleness acceptable.
   - **Service objectives:** Set latency, freshness, and availability objectives from measured workload and business impact rather than assuming universal thresholds.

## 5. Variants, options & trade-offs

| Pattern / Mechanism | When to pick | When to avoid | Key trade-off axis |
|---------------------|--------------|---------------|--------------------|
| **Consensus-backed replication** | Operations that need a defined ordering or single authoritative state | Workloads whose latency or partition behavior cannot meet requirements | *Consistency vs progress during failure* |
| **Asynchronous replication** | Read models, analytics, and workflows that tolerate bounded lag | Operations requiring immediate cross-replica agreement | *Availability/latency vs freshness* |
| **Byzantine-fault tolerance (BFT)** | A threat model includes arbitrary or malicious node behavior | Ordinary crash-fault workloads where complexity is not justified | *Adversarial resilience vs cost and complexity* |
| **Single-site deployment** | Small, low-criticality workloads with accepted recovery objectives | Workloads needing geographic availability or disaster recovery | *Simplicity vs failure-domain exposure* |
| **Edge distribution** (CDN, edge nodes) | Static KYC documents, non-sensitive marketing | UPI push notifications, real-time balance | *Latency vs data sensitivity* |

## 6. Relationships to sibling topics

- **Layering & modularity (C4-02):** Distributed systems *execute* layered/modular components across nodes.
- **Scalability (C4-04):** Autonomy and asynchrony enable horizontal scaling but complicate scaling-down (state residence).
- **Resilience (C4-05):** Distributed systems *require* resilience; partitions are the canonical failure mode.
- **Observability (C4-12):** Distributed trace IDs (OpenTelemetry) are mandatory to join messages across nodes.
- **APIs (C4-08):** The *contract* over which nodes communicate; RPC vs event is a stylistic and consistency-related choice.

## 7. Banking / financial-services context 💳

### Scenario
A **global retail bank** operates in 18 countries, processing **5B+ transactions/month** (card payments, UPI, SWIFT, RTGS). Each country has a **DRDC (Disaster Recovery Datacentre)** with mandated **data residency** requirements (EU data in EU; India data in India).

### Distributed design

| Subsystem | Deployment | CAP Mode | Rationale |
|-----------|------------|----------|-----------|
| **Payment ledger** | 3-node Raft across Mumbai, Dublin, Singapore | **CP** | Double-spend is illegal; must reject on partition rather than risk inconsistency. |
| **Fraud scoring** | Kafka stream + 5-replica Redis cluster | **AP** | 30s stale fraud score acceptable; downtime = 100% of fraudulent transactions through. |
| **KYC identity proofs** | S3 / MinIO in each region | **AP (read-optimized)** | Data is replicated asymm; updates propagated asynchronously; stale read under rare race acceptable. |
| **Authorization / 3D Secure 2.0** | 2 replicas per region + circuit breaker | **CP under quorum** | Must be available; if quorum lost, fail to fallback 3D Secure 1.0.2 |

### Regulatory and control considerations
Applicable requirements depend on the institution, service, jurisdiction, and data scope. Map resilience, security, data-location, and third-party obligations to controls with Compliance and Legal; do not infer that a regulation mandates a specific topology. Segmentation and recovery testing can support control objectives when required by the applicable standard.

## 8. Reference architecture / worked example

### Problem
A regional failover exercise reveals that increased traffic saturates the fraud-scoring dependency and causes timeouts on the authorization path. The bank has not agreed on safe behavior when scoring is slow or unavailable.

### Decision
Implement **triple-factor circuit breaking** and **priority-based bulkheads**:

1. Set a timeout and concurrency limit from measured latency and capacity objectives.
2. Isolate authorization resources from analytics and scoring workloads.
3. Define a risk-approved fallback or fail-closed behavior for unavailable scoring; do not assume a static score is safe.
4. Repeat recovery and failure-injection exercises and retain evidence of results and remediation.

### ADR

```markdown
# ADR-051: Enforce CP authorization and AP fraud with circuit breaking

## Status
Proposed

## Context
- A regional failover exercise exposed cascading timeouts from fraud scoring into authorization.
- The acceptable fallback depends on fraud risk policy and business approval.

## Decision
1. Deploy Envoy with RateLimitService for bulkheads.
2. Apply a bounded timeout and return an explicit unavailable/stale status when permitted by policy.
3. Route only to approved recovery regions that meet data-location and service objectives.
4. Exercise regional and dependency failures on an agreed schedule and track corrective actions.

## Consequences
- Positive: Scoring overload is isolated from authorization.
- Negative: A degraded scoring path can increase fraud exposure or reduce approvals; Risk must approve its use and thresholds.
- Evidence: Exercise results support operational resilience assurance but do not by themselves establish regulatory compliance.

## Alternatives considered
1. **Higher-cardinality fraud replicas:** Would increase cost 3x; rejected.
2. **Fully CP fraud:** Would require Raft consensus; latency > 500ms; rejected for UX.
```

### Diagram (reference architecture with resilience)

```mermaid
graph TD
    classDef critical fill:#ffe66d,stroke:#b8860b,stroke-width:2px
    classDef decision fill:#a3e634,stroke:#3f6212,stroke-width:1px
    classDef context fill:#dfe6e9,stroke:#636e72
    classDef ok fill:#a7f3d0,stroke:#065f46

    Client[Card / Mobile Client]:::context --> GW[API Gateway]:::decision
    GW --> Auth[Authorization: CP (Raft)]:::critical
    GW --> FB[Circuit Breaker]:::decision
    FB --> Fraud[Fraud: AP (Kafka + Redis)]:::ok
    Auth --> DW[(Settlement Ledger)]:::context
    Enroute[Kafka]:::decision --> Fraud
```

## 9. Maturity & adoption signals

- **Adopt when:** Multi-region deployment is mandated or cost-optimal; team has SRE/DevOps engineers.
- **Anti-signals (don't adopt yet):** Single-region, < 10 developers, no distributed trace tooling, no IAM least-privilege on inter-node traffic.
- **Common failure modes:**
  1. **Split-brain deadlock:** Two Raft leaders both believe they are primary after a network partition; coordinator writes diverge.
  2. **Timeout cascade / thundering herd:** 100k clients rediscover a cached rate limit after it expires at the same millisecond.
  3. **Data-location or transfer breach:** Replication crosses a jurisdictional boundary without the required assessment, safeguards, or approval for the data involved.

## 10. Common confusions — the "don't mix" list

| Often confused | Real distinction |
|----------------|------------------|
| Distributed vs decentralized | Distributed = partitioned network; Decentralized = no central coordinator (blockchain). |
| Eventual consistency vs stale data | Eventual consistency = a *system property*; stale data = a *symptom* that may or may not violate SLO. |
| CAP vs PACELC | CAP = partition vs consistency/availability; PACELC = partition vs latency (normal cases). |
| Byzantine fault vs crash fault | Byzantine = arbitrary (malicious) behavior; Crash = total but honest failure (memory safety, power cut). |

## 11. Tools & standards to know

- **Standards/Frameworks:** ISO/IEC 25010 (reliability, security), ISO/IEC 27017 (cloud), DORA (EU), RBI (India), PCI-DSS v4.0.
- **Common tooling:** Apache Kafka, Apache Pulsar, HashiCorp Consul/Raft, etcd, Consul KV, Spanner (CP), Yugabyte (CP/AP boundary), Envoy, Istio (service mesh), KEDA, Chaos Mesh, Gremlin, Jaeger / Tempo.
- **Mandatory reading:** *Designing Data-Intensive Applications* by Martin Kleppmann (2017), *Distributed Systems: Principles and Paradigms* by Tanenbaum (8th ed.), *Database System Concepts* for Raft/Paxos.

## 12. ADR template (ready to fill in)

```markdown
# ADR-XXX: <decision>
## Status
Accepted | Proposed | Deprecated

## Context
...

## Decision
...

## Consequences
- Positive ...
- Negative ...
- ...

## Alternatives considered
1. ...
2. ...
```

## 13. Practice — apply it

1. **Recall:** explain the CAP theorem to a non-technical CRO in < 90 seconds.
2. **Model:** produce an ArchiMate diagram of your bank's multi-region deployment; label each component's CAP mode.
3. **ADR:** write an ADR applying distributed consensus to a payment ledger that spans 3 countries.
4. **Defend:** roleplay explaining why a *fully consistent* fraud-scoring system is *not* worth 10x the infrastructure cost for a retail bank.

## 14. Summary (1 paragraph)

Distributed systems are the operational reality of global banking. The network is not a transmission pipe; it is an unreliable, partitioned substrate that introduces partition tails, clock drift, and partial failures. The EA's job is to *classify every subsystem* by its CAP choice—CP for money, AP for insight—and then to enforce that choice through infrastructure, IAM, and chaos engineering. Without this discipline, a single weather event or cloud-provider incident becomes a regulatory event.

---
**Status:** ☐ Not started · ☐ In progress · ✅ Covered · **Last updated:** 2026-09-14
