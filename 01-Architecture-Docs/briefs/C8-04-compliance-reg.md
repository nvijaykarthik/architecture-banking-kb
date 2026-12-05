# [C8-04] Compliance and Regulation — BRIEF

> **Category:** C8 — Reference Architecture, Standards & Principles · **Difficulty:** ○ advanced · **Banking-relevant:** yes
> **One-liner:** Compliance architecture connects applicable obligations to accountable controls, system behaviors, and evidence.
> **Why an EA cares:** Architecture choices affect whether obligations can be implemented, operated, and evidenced across systems and providers.

## Quick definition

Compliance is an organization's adherence to applicable laws, regulations, supervisory requirements, contracts, and internal policies. Architecture supports compliance by making data flows, control boundaries, ownership, and evidence needs explicit. It does not determine legal applicability or guarantee compliance; those judgments require authorized Legal, Compliance, and control owners.

## Key ideas / terms

- **Obligation:** A requirement that applies to a specific entity, activity, data, or jurisdiction.
- **Control:** A measure designed to meet or manage an obligation.
- **Evidence:** Information showing that a control is designed and operating as intended.
- **Applicability:** The documented basis for determining whether an obligation applies.
- **Exception:** An approved, bounded deviation handled under the organization's process.

## The mental model

Verify applicability, map the obligation to a control and owner, implement it in process and technology, collect evidence, and review effectiveness and change.

## One diagram

```mermaid
flowchart LR
    classDef critical fill:#ffe66d,stroke:#b8860b,stroke-width:2px,color:#000
    classDef context fill:#dfe6e9,stroke:#636e72,color:#000
    classDef decision fill:#a3e634,stroke:#3f6212,color:#000
    Source[Applicable law, rule, contract]:::context --> Applicability[Scope and interpretation]:::decision
    Applicability --> Control[Control owner and design]:::critical
    Control --> System[Process and system implementation]:::context
    System --> Evidence[Evidence and monitoring]:::critical
    Evidence --> Review[Assurance, remediation, change]:::decision
```

## When to use / when NOT to use

- ✅ **Use when:** Designing or changing a service with legal, regulatory, contractual, or policy obligations.
- ⚠️ **Avoid when:** Treating an architecture pattern or automated scan as a substitute for legal interpretation, control ownership, or assurance.

## Banking example

For a payment service, map applicable payment-data, operational-resilience, privacy, and incident-reporting obligations to controls, owners, system behaviors, and evidence. Validate scope and interpretations with the responsible teams.

## Common confusions

- **Compliance vs security:** compliance concerns applicable obligations; security is a discipline and capability that may support them.
- **Control implementation vs compliance:** implementing one control does not prove all applicable requirements are met.
- **Evidence vs attestation:** evidence supports assurance; attestation is a formal statement under a defined process.

## Interview / recall prompt

Explain who determined applicability, which control addresses the obligation, where it is implemented, what evidence exists, and who reviews it.

---
**Status:** ☐ Not started · See detail doc: `[details/C8-04-compliance-reg.md](../details/C8-04-compliance-reg.md)`
