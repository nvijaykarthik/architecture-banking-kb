# [C8-04] Compliance and Regulation — DETAIL

> **Category:** C8 — Reference Architecture, Standards & Principles · **Difficulty:** ○ advanced · **Banking-relevant:** yes
> **Companion brief:** `[briefs/C8-04-compliance-reg.md](../briefs/C8-04-compliance-reg.md)`

## 1. Definition and boundaries

Compliance is an organization's adherence to applicable obligations, including laws, regulations, supervisory requirements, contracts, and internal policies. **Compliance architecture** describes how architecture decisions support the design, implementation, operation, and evidence of controls. It does not replace legal interpretation, control ownership, audit, or formal assurance.

Applicability depends on entity type, activity, jurisdiction, data, service, contractual commitments, and effective dates. A requirement should be attributed to an authoritative source and interpreted by the organization's authorized Legal, Compliance, Risk, or control owners.

## 2. Obligation-to-evidence mapping

Maintain a traceable relationship among:

| Element | Questions |
|---|---|
| Obligation | What source, clause, jurisdiction, scope, and effective date apply? |
| Applicability | Who approved the interpretation and what assumptions remain? |
| Control objective | What outcome must be achieved? |
| Control | What process, role, or technology measure addresses the objective? |
| Owner | Who designs, operates, monitors, and approves exceptions? |
| Evidence | What records demonstrate design and operation, where are they held, and for how long? |
| Assurance | Who reviews effectiveness, and how are gaps corrected? |

Avoid assuming one technical control satisfies multiple obligations without checking scope and evidence requirements. Reuse may be possible, but mappings should be explicit and reviewable.

## 3. Architecture workflow

1. **Identify change:** describe the system, service, data, providers, and jurisdictions affected.
2. **Determine applicability:** consult authorized Legal, Compliance, Privacy, Risk, and control owners.
3. **Map obligations:** link authoritative sources to control objectives and accountable owners.
4. **Design controls:** place responsibilities across people, process, data, applications, infrastructure, and suppliers.
5. **Implement proportionately:** use automation where reliable and useful; retain manual controls where appropriate.
6. **Collect evidence:** capture configuration, approvals, logs, test results, and operating records with provenance and access controls.
7. **Review and remediate:** assess evidence, address gaps, record exceptions, and update mappings when obligations or systems change.

```mermaid
flowchart TD
    classDef critical fill:#ffe66d,stroke:#b8860b,stroke-width:2px,color:#000
    classDef context fill:#dfe6e9,stroke:#636e72,color:#000
    classDef decision fill:#a3e634,stroke:#3f6212,color:#000
    Change[System or business change]:::context --> Scope[Determine entities, activities, data, jurisdictions]:::decision
    Scope --> Interpret[Confirm applicable obligations with owners]:::critical
    Interpret --> Map[Map obligation to objective, control, owner]:::decision
    Map --> Implement[Implement and operate controls]:::context
    Implement --> Evidence[Collect traceable evidence]:::critical
    Evidence --> Review[Assure, remediate, update mappings]:::decision
    Review -.->|change or finding| Scope
```

## 4. Technology and evidence

Policy-as-code, configuration checks, identity controls, logging, data lineage, and automated tests can support control operation and evidence gathering. Define the check's scope, false-positive handling, access to evidence, retention, and exception process. A machine-readable endpoint is not inherently required or appropriate; evidence APIs should be exposed only when justified and securely governed.

Evidence should be attributable, relevant to the control, protected against unauthorized alteration, and retained according to applicable requirements. Logs and immutable storage alone do not establish that a control is effective.

## 5. DORA example

For in-scope EU financial entities, Regulation (EU) 2022/2554 establishes requirements across ICT risk management, incident handling and reporting, digital operational resilience testing, and ICT third-party risk. The organization must determine which provisions and technical standards apply to its entity and activities. DORA is not a general “architecture certification” and does not prescribe a universal recovery time or require a public evidence API.

Major ICT-related incident reporting timelines are specified in the regulation and related technical standards. Commission Delegated Regulation (EU) 2025/301 sets the initial report deadline as early as possible, within four hours of classification as a major ICT-related incident and no later than 24 hours after awareness, for the applicable entities and process. This is an incident-reporting deadline, not an incident-response or recovery objective. See [Regulation (EU) 2022/2554](https://eur-lex.europa.eu/eli/reg/2022/2554/oj) and [Delegated Regulation (EU) 2025/301](https://eur-lex.europa.eu/eli/reg_del/2025/301/oj).

## 6. Banking example

When a bank changes a payment gateway, map applicable requirements for payment data, access, resilience, third parties, incident handling, and records. Document scope decisions, assign control owners, update network and identity controls, test failure behavior, and preserve relevant evidence. Compliance and Legal confirm applicability; Security, Operations, Risk, and product owners implement and operate the controls.

## 7. Common failure modes

- Treating every law, standard, or framework as applicable to every service.
- Citing article numbers without checking the current authoritative text and entity scope.
- Treating a control catalog or automated scan as a complete compliance assessment.
- Collecting evidence without provenance, ownership, retention, or access controls.
- Assuming the cloud provider or external assessor transfers the institution's responsibilities.
- Describing an exception as approved without the authorized owner and review date.
- Reusing a control mapping without checking that the requirement and evidence actually match.

## 8. Practice

Pick one system change. Create a small mapping of source, applicability decision, control objective, owner, system behavior, evidence, assurance method, and review trigger. Identify which interpretations require Legal or Compliance input.

## 9. Summary

Compliance architecture makes the path from applicable obligation to control, implementation, ownership, evidence, and assurance explicit. Keep interpretations tied to authoritative sources and scope, automate only where useful, and distinguish design support from legal judgment and formal assurance.

---
**Status:** ☐ Not started · **Last updated:** 2026-12-05
