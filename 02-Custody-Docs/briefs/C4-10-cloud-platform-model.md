# [C4] Cloud and platform operating model — BRIEF

> **Category:** C4 Technology & Data · **Difficulty:** ○ · **Banking-relevant:** yes / 💳

> **In one sentence:** A cloud platform provides shared computing and services on demand, while a platform operating model makes approved technology easier for teams to use safely.

> **Why an architect or trainee should care:** Custody systems have strict availability, data protection, audit, and market cut-off needs. Moving a workload to cloud does not transfer responsibility for those needs to the provider.

## Quick definition

Cloud computing supplies capabilities such as servers, storage, databases, and managed services over a network. A platform team packages approved capabilities, security controls, and deployment paths so application teams can build and operate services consistently. Cloud, private data-centre, and hybrid hosting can coexist; choose based on workload needs, regulation, resilience, cost, and exit options.

## Key terms

- **Shared responsibility:** The provider and bank each have security and operational duties; the division depends on the service.
- **Landing zone:** A preconfigured cloud environment with network, identity, logging, and security controls.
- **Resilience zone:** An independent location or failure domain used to withstand outages.
- **Portability:** How readily the workload and its data can move to another environment.

## Mental model

The cloud provider operates underlying services; the bank configures and uses them; the platform team supplies approved building blocks and guardrails; the application team remains accountable for its service and data.

```mermaid
flowchart TB
    Provider[Cloud or data-centre provider] --> Platform[Approved platform and guardrails]
    Security[Identity, network, logging, encryption] --> Platform
    Platform --> App[Custody application team]
    App --> Service[Client and market service]
    App --> Monitor[Service monitoring and recovery]
```

## Banking example

A bank may host a client-reporting API on a managed platform while keeping market connectivity or a legacy custody ledger in another environment. It documents data locations, recovery design, access, provider responsibilities, and how reporting continues during an outage.

## Common mix-ups

- **Cloud vs. public internet:** Cloud services can be privately connected and tightly restricted.
- **High availability vs. disaster recovery:** High availability handles some component failures; disaster recovery restores service after a larger disruption.
- **Provider security vs. bank security:** The provider secures parts of the service, while the bank still configures access, data, and workload controls.

**Status:** See the companion detail: `details/C4-10-cloud-platform-model.md`.
