# [C3-08] Cloud and Platform Architecture — BRIEF

> **Category:** C3 — Architecture Domains · **Difficulty:** ○ advanced · **Banking-relevant:** yes
> **One-liner:** Cloud and platform architecture defines how workloads use provider services and shared runtime capabilities to meet business, security, operational, and cost needs.
> **Why an EA cares:** Provider, region, service, and operating-model choices shape resilience, portability, data handling, and long-term cost.

## Quick definition

Cloud architecture covers the deployment and integration of cloud services, including identity, networking, data, security, operations, and recovery. Platform architecture provides reusable capabilities such as runtime environments, deployment pipelines, observability, and policy controls. A platform can be on-premises, cloud-based, or hybrid; multi-cloud is an option with added operational cost, not a default goal.

## Key ideas / terms

- **IaaS:** Provider-managed compute, storage, and networking primitives.
- **PaaS:** Provider-managed runtime or platform for deploying applications.
- **SaaS:** Provider-operated application consumed as a service.
- **Landing zone:** Governed cloud environment and foundational account, network, identity, and policy setup.
- **Shared platform:** Reusable capabilities operated for multiple product teams.
- **Shared responsibility:** Security and operational duties divided between provider and customer by service and contract.

## The mental model

Choose a workload and its quality, data, and operational requirements first. Select a service and deployment model that meets them, then design identity, network boundaries, delivery, observability, recovery, and cost controls around the workload.

## One diagram

```mermaid
flowchart LR
    classDef critical fill:#ffe66d,stroke:#b8860b,stroke-width:2px,color:#000
    classDef context fill:#dfe6e9,stroke:#636e72,color:#000
    classDef decision fill:#a3e634,stroke:#3f6212,color:#000
    Team[Product team]:::context --> Platform[Shared platform capabilities]:::critical
    Platform --> Runtime[Compute and managed services]:::decision
    Runtime --> Workload[Banking workload]:::context
    Platform --> Controls[Identity, policy, logging]:::critical
    Controls --> Workload
    Workload --> Ops[Monitoring, recovery, cost]:::decision
```

## When to use / when NOT to use

- ✅ **Use when:** Selecting hosting services, building shared runtime capabilities, planning migrations, or defining cloud operating controls.
- ⚠️ **Avoid when:** Choosing multi-cloud solely to claim portability or assuming a provider service removes the customer's security and operating responsibilities.

## Banking example

A bank hosting a customer-facing loan service defines its data classification, approved regions, identity controls, service objectives, recovery plan, vendor dependencies, and cost owner before selecting managed services. Requirements must be verified for the actual jurisdiction, contract, and workload.

## Common confusions

- **Cloud vs platform:** consumption and operation of provider services vs reusable developer-facing capabilities.
- **Hybrid vs multi-cloud:** a mix of on-premises and cloud environments vs use of multiple cloud providers.
- **Cloud-native vs cloud-hosted:** designed to use cloud characteristics vs merely deployed on cloud infrastructure.

## Interview / recall prompt

Explain the workload requirements, chosen service model, shared responsibilities, and how identity, resilience, data handling, operations, and cost are addressed.

---
**Status:** ☐ Not started · See detail doc: `[details/C3-08-cloud-platform.md](../details/C3-08-cloud-platform.md)`
