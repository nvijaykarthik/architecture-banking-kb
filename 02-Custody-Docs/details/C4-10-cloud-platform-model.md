# [C4] Cloud and platform operating model — DETAIL

> **Category:** C4 Technology & Data · **Difficulty:** ○ · **Banking-relevant:** yes / 💳
> **Companion brief:** `briefs/C4-10-cloud-platform-model.md`
>
> **Target reader:** An enterprise architect assessing where custody workloads should run and how teams can use a shared platform safely.

## 1. Definition

Cloud computing provides configurable computing resources and services over a network. A platform operating model combines infrastructure, reusable services, automation, controls, support, and decision rights so product teams can deploy and operate workloads. Cloud is a delivery model; it is not itself an architecture, security control, or resilience guarantee.

## 2. Why it exists

Traditional infrastructure procurement can be slow and inconsistent. A platform can standardise environments, identity, logging, deployment, monitoring, and recovery. The trade-off is greater reliance on provider services, configuration discipline, cost management, and contract and exit planning. A bank remains accountable for its client service and data.

## 3. Core terms

| Term | Meaning |
|---|---|
| IaaS / PaaS / SaaS | Infrastructure, platform, or software service models with different divisions of operational responsibility. |
| Shared responsibility | Provider and customer duties for security and operations; specifics vary by service. |
| Landing zone | A governed environment with network, identity, logging, and policy controls established before workloads deploy. |
| Availability zone / region | Provider-defined locations or failure domains; their independence and suitability must be verified. |
| Recovery time objective (RTO) | Target time to restore a service after disruption. |
| Recovery point objective (RPO) | Target for how much data loss, measured in time, is acceptable after disruption. |
| Portability | Ability to move a workload or data to another environment, which may require redesign. |
| Platform team | Team providing shared tools, templates, and support to application teams. |

## 4. How the model works

1. Classify the workload, data, criticality, legal obligations, dependencies, and service objectives.
2. Select hosting and service models that meet those requirements.
3. Provision a governed environment with identity, network segmentation, encryption, logging, and policy controls.
4. Deploy through controlled pipelines with change records and security checks.
5. Monitor service health, capacity, security, usage, and cost.
6. Test restore and continuity procedures, including provider failure and market cut-off scenarios.
7. Review service performance, provider concentration, and exit options over the life of the workload.

```mermaid
flowchart LR
    Requirements[Workload, data, and recovery needs] --> Placement[Choose hosting and service model]
    Placement --> LandingZone[Governed environment]
    LandingZone --> Deploy[Controlled deployment]
    Deploy --> Operate[Monitor service, security, and cost]
    Operate --> Recover[Test restore and continuity]
    Guardrails[Identity, network, encryption, logging] --> LandingZone
    Guardrails --> Deploy
    Operate --> Review[Provider and exit review]
```

### Responsibility boundary

The provider may operate physical facilities and managed components. The bank still needs to understand configuration, identity, data classification, application security, backups, recovery, incident response, and supplier oversight. The exact boundary changes between service models and must be documented.

## 5. Hosting options and trade-offs

| Option | Potential benefit | Main concern | Evaluate for |
|---|---|---|---|
| Bank-operated data centre | Direct control and existing integration | Capacity and lifecycle management remain with the bank | Legacy or tightly coupled workloads, subject to cost and resilience review |
| Public cloud | On-demand services and broad managed capabilities | Provider concentration, configuration risk, service dependency, and portability | Workloads whose data, controls, and recovery design meet bank requirements |
| Private cloud | More dedicated control with cloud-like automation | Higher operating burden and potentially narrower services | Specific isolation or integration needs |
| Hybrid | Supports staged change and workload-specific placement | More network, identity, data movement, and operational complexity | Transitional architectures or workloads with distinct constraints |

## 6. Related topics

- **Integration architecture:** Connectivity and message flows across hosting environments.
- **Security architecture:** Identity, access, encryption, segmentation, and monitoring requirements.
- **Business continuity:** Defines service recovery and critical-process priorities.
- **Data architecture:** Sets data placement, lineage, retention, and replication needs.
- **Platform landscape:** Describes the custody applications and technology dependencies being hosted.

## 7. Banking context

Custody workload placement must consider client confidentiality, data location and transfer, outsourcing and provider oversight, operational resilience, audit access, recovery evidence, and concentration risk. Applicable requirements vary by jurisdiction and service. A provider certification or contractual promise is evidence to assess, not a substitute for the bank’s own risk assessment and controls.

For settlement and corporate actions, recovery must account for business calendars, market cut-offs, provider windows, message replay, and reconciliation after restoration—not only whether servers restart.

## 8. Worked example

**Scenario:** A bank modernises its client reporting service while the custody ledger remains on premises.

**Decision:** Host the API and reporting calculation service on an approved platform, connect to the ledger through a controlled integration boundary, encrypt data in transit and at rest, restrict access by service identity, and keep immutable audit events. Define the reporting service’s RTO/RPO with the business. Test ledger-connection failure, cloud-region disruption, backup restoration, and replay without duplicate client statements.

**Decision record:**

```markdown
# ADR-CLOUD-01: Hosting the client reporting API
## Status
Proposed
## Context
The reporting service needs scalable access but depends on a custody ledger hosted elsewhere.
## Decision
Use the bank's approved platform with private connectivity, managed identity, central logging, and a tested recovery design. Keep ledger access behind a controlled integration service.
## Consequences
- Deployment and monitoring are standardised.
- The bank must manage provider configuration, data location, cost, and service continuity.
- Cross-environment connectivity is a critical dependency and must be monitored and tested.
## Alternatives considered
1. Keep the entire service on premises; viable but retains current deployment constraints.
2. Move the ledger at the same time; rejected for this phase because it increases migration risk.
```

## 9. Adoption signals

- **Ready:** Workload classification, provider assessment, accountable service owner, landing-zone controls, cost allocation, and tested recovery are in place.
- **Not ready:** The bank cannot locate data, identify provider dependencies, monitor the service, or restore it within agreed objectives.
- **Common failures:** Assuming cloud is secure by default, confusing redundancy with recovery, unbounded storage or compute costs, and no exit or data-export plan.

## 10. Common confusions

| Confusion | Distinction |
|---|---|
| Cloud vs. data centre | Cloud describes how services are provisioned and operated; it can be public, private, or hybrid. |
| Availability vs. recoverability | A redundant service may still lack usable backups or a tested restoration procedure. |
| Provider compliance vs. bank compliance | Provider evidence supports due diligence; the bank retains its own duties. |
| Portability vs. easy migration | Provider-specific services can make migration costly even when data export is possible. |

## 11. Tools and standards

Use the bank’s approved cloud provider, landing-zone patterns, identity and key management, logging, policy-as-code, deployment, monitoring, and cost tools. Confirm current requirements with the bank’s security, resilience, procurement, privacy, and regulatory teams. Avoid treating a generic reference architecture as proof of compliance.

## 12. Architecture decision checklist

Record workload criticality, data classification and locations, service model, provider dependencies, shared-responsibility split, network design, identity, encryption, audit, RTO/RPO, backup and replay, cost owner, concentration risk, and exit approach.

## 13. Practice

1. Map which controls belong to the provider, platform team, and application team.
2. Set RTO and RPO for a client statement service and justify them.
3. Draw the recovery path when the custody ledger is unavailable.
4. Explain why a cloud-region replica is not a complete disaster-recovery plan.

## Summary

A cloud platform can make custody technology faster to provision and more consistent to operate. The bank still owns workload security, data protection, provider oversight, and recovery outcomes. Choose hosting per workload, document the shared-responsibility boundary, and test full business recovery—including market and client processes.

---

**Status:** ☐ Not started · ☐ In progress · ✅ Covered
*Last updated: 2026-11-30*
