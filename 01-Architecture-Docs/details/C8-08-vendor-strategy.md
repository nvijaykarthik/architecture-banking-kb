# [C8-08] Vendor and Ecosystem Strategy — DETAIL

> **Category:** C8 — Reference Architecture, Standards & Principles · **Difficulty:** ◑ core · **Banking-relevant:** yes
> **Companion brief:** `[briefs/C8-08-vendor-strategy.md](../briefs/C8-08-vendor-strategy.md)`

## 1. Definition and scope

Vendor and ecosystem strategy governs the lifecycle of third-party products and services that contribute to business capabilities. It connects business value, architecture, security, data, resilience, contract terms, ongoing oversight, and exit planning. It should be proportionate to criticality and dependency exposure.

## 2. Assess the dependency

For each material provider or service, identify:

- Business capability and services supported, including critical or important functions where relevant.
- Data processed, stored, or transferred; ownership, access, location, retention, return, and deletion requirements.
- Technical dependencies, interfaces, identity paths, subcontractors, and shared failure domains.
- Service commitments, support and incident coordination, recovery capabilities, and evidence available.
- Substitutability, migration effort, skills, portability, and operational concentration.
- Contractual, legal, regulatory, security, and financial considerations, validated by the relevant owners.

## 3. Lifecycle process

1. **Frame the need:** define the capability, outcomes, constraints, and build/buy/partner options.
2. **Assess:** perform proportionate business, technical, security, privacy, resilience, legal, and financial due diligence.
3. **Contract:** assign responsibilities, service terms, audit and information rights, incident duties, data handling, subcontracting visibility, change notification, and exit provisions as applicable.
4. **Integrate:** establish bounded interfaces, identity controls, data minimization, monitoring, and operational ownership.
5. **Monitor:** review service performance, incidents, material changes, concentration, and risk evidence.
6. **Exercise exit:** verify data export, replacement or workaround, cutover, continuity, and deletion steps for critical dependencies.
7. **Renew, remediate, or exit:** make decisions using updated evidence and risk appetite.

```mermaid
flowchart TD
    classDef critical fill:#ffe66d,stroke:#b8860b,stroke-width:2px,color:#000
    classDef context fill:#dfe6e9,stroke:#636e72,color:#000
    classDef decision fill:#a3e634,stroke:#3f6212,color:#000
    Need[Business need and options]:::context --> Assess[Proportionate due diligence]:::decision
    Assess --> Contract[Responsibilities and exit terms]:::critical
    Contract --> Integrate[Interfaces, data, controls, operations]:::context
    Integrate --> Monitor[Service and risk monitoring]:::decision
    Monitor --> Review{Renew, remediate, or exit?}:::decision
    Review -->|renew or remediate| Integrate
    Review -->|exit| Transition[Data, service, and continuity transition]:::critical
```

## 4. Architecture and sourcing options

| Option | Potential benefit | Considerations |
|---|---|---|
| Single provider | Simpler integration and accountability | Concentration, substitutability, and recovery dependency |
| Multiple providers | May reduce certain dependencies or improve choice | More integration, operational complexity, and consistency concerns |
| Managed service | Access to provider capability and operations | Shared responsibility, oversight, data, and exit requirements |
| In-house capability | Direct control and organizational knowledge | Skills, cost, scale, and ongoing operation remain with the institution |
| Escrow or source access | May provide access to specified materials on contractual triggers | Does not by itself supply staff, infrastructure, rights, or a working replacement |

No option is universally preferable. Assess the actual service, criticality, jurisdiction, risk appetite, and viable alternatives.

## 5. Banking example

A bank considers a hosted fraud-scoring service. The architecture review maps transaction data sent to the provider, the bank's decision authority, provider and subcontractor dependencies, model-change controls, latency and availability needs, outage behavior, incident contacts, and data return/deletion. The bank agrees a fallback and tests export and transition steps. Risk and Compliance determine which third-party oversight obligations apply; the architecture documents implementation and evidence links.

## 6. Regulatory considerations

Third-party ICT requirements vary by jurisdiction and entity scope. For in-scope EU financial entities, DORA includes ICT third-party risk management and contractual/oversight provisions, and establishes a register-of-information framework. Do not state that a bank is automatically liable for every vendor breach or that a fixed concentration percentage applies without analyzing the law, contract, facts, and supervisory guidance. See [Regulation (EU) 2022/2554](https://eur-lex.europa.eu/eli/reg/2022/2554/oj); confirm current applicability with Legal and Compliance.

## 7. Common failure modes

- Assuming a vendor contract or certification transfers the institution's accountability.
- Treating an API boundary as proof that data risk or operational dependence is controlled.
- Sending more data than the use case requires.
- Relying on escrow without a feasible, tested transition plan.
- Requiring multi-sourcing even when it adds greater risk or cannot meet consistency needs.
- Assuming cloud hosting automatically creates portability or geographic separation.
- Using arbitrary concentration caps without linking them to approved risk appetite and service impact.

## 8. Decision record prompt

Capture the business need, options, provider and subcontractor dependencies, data flows, control responsibilities, service objectives, concentration analysis, contract constraints, exit plan, approved exceptions, and review triggers. Link the decision to due diligence, risk assessments, contracts, and operational evidence where permitted.

## 9. Practice

Select a critical third-party service. Draw the dependency and data-flow map, identify the accountable owners, and outline an exit exercise that tests continuity, export, migration, access, and deletion.

## 10. Summary

Vendor strategy treats providers as managed dependencies across selection, integration, oversight, and exit. Effective decisions are risk-based, supported by clear responsibilities and technical boundaries, and grounded in service-specific evidence. Escrow, multi-sourcing, and portability are tools whose value depends on a credible operating plan.

---
**Status:** ☐ Not started · **Last updated:** 2026-12-05
