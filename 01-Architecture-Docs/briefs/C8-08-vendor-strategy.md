# [C8-08] Vendor and Ecosystem Strategy — BRIEF

> **Category:** C8 — Reference Architecture, Standards & Principles · **Difficulty:** ◑ core · **Banking-relevant:** yes
> **One-liner:** Vendor strategy aligns third-party services and contracts with business needs, architecture, risk appetite, and exit options.
> **Why an EA cares:** Provider choices create operational dependencies, data flows, concentration exposure, and switching costs that affect the bank beyond procurement.

## Quick definition

Vendor strategy covers selection, integration, governance, monitoring, and exit or renewal for third-party products and services. It includes technical interoperability, security and resilience responsibilities, data handling, contract terms, and realistic portability. Outsourcing does not remove the institution's own responsibilities; exact obligations depend on the service and applicable rules.

## Key ideas / terms

- **Dependency:** A service or component relied on to deliver an outcome.
- **Concentration risk:** Exposure created when critical services depend on the same provider or failure domain.
- **Lock-in:** Switching costs or constraints that make exit difficult or impractical.
- **Exit plan:** Steps, owners, data handling, and continuity arrangements for termination or replacement.
- **Escrow:** A contractual arrangement that may release specified materials on agreed triggers; it is not a complete exit plan.

## The mental model

Assess the dependency before selection, design the integration and controls, monitor service and concentration exposure, and maintain a proportionate exit strategy for critical dependencies.

## One diagram

```mermaid
flowchart LR
    classDef critical fill:#ffe66d,stroke:#b8860b,stroke-width:2px,color:#000
    classDef context fill:#dfe6e9,stroke:#636e72,color:#000
    classDef decision fill:#a3e634,stroke:#3f6212,color:#000
    Need[Business capability]:::context --> Assess[Due diligence and risk assessment]:::decision
    Assess --> Contract[Roles, controls, data, service terms]:::critical
    Contract --> Integrate[Bounded interface and monitoring]:::context
    Integrate --> Review[Performance and concentration review]:::decision
    Review --> Exit[Renew, remediate, or execute exit plan]:::critical
```

## When to use / when NOT to use

- ✅ **Use when:** Selecting or materially changing a critical cloud, SaaS, data, payment, or managed-service dependency.
- ⚠️ **Avoid when:** Requiring an expensive dual-provider design for every low-impact tool without a risk-based case.

## Banking example

Before adopting a fraud-scoring service, map data sent to the provider, decision authority, availability dependencies, model-change controls, service targets, incident coordination, and data return/deletion. Agree a fallback and exit approach with business, security, legal, and risk owners.

## Common confusions

- **Vendor strategy vs procurement:** lifecycle architecture and dependency decisions vs sourcing and commercial process.
- **Escrow vs exit plan:** access to specified materials under contract triggers vs a tested transition of service and data.

## Interview / recall prompt

Explain the dependency, data and control boundaries, concentration exposure, service monitoring, and credible exit options.

---
**Status:** ☐ Not started · See detail doc: `[details/C8-08-vendor-strategy.md](../details/C8-08-vendor-strategy.md)`
