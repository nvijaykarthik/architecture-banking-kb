# [C7] Fraud, error, and cyber risk — DETAIL

> **Category:** C7 Risk & Control · **Difficulty:** ◑ · **Banking-relevant:** yes / 💳  
> **Companion brief:** `briefs/C7-03-fraud-error-cyber.md`
>
> **Target reader:** An architect or operations lead designing controls and incident response across custody processes.

## 1. Definition

Fraud, error, and cyber risk are related but distinct:

- **Fraud** involves deliberate deception or concealment for an improper benefit.
- **Error** is an unintentional mistake or omission in a process, record, or decision.
- **Cyber risk** concerns threats to systems, networks, devices, or information, including loss of confidentiality, integrity, or availability.

One event can involve several of these. The initial classification may change as evidence emerges. A bank should apply its approved taxonomy and applicable reporting rules rather than treat these terms as mutually exclusive.

## 2. Why it matters

Custody processes move or record valuable assets and depend on messages, staff, providers, and client instructions. A false instruction may be enabled by a compromised mailbox; an outage may delay a legitimate settlement; or a manual error may create an incorrect position without malicious intent. Siloed response can delay asset protection, evidence preservation, recovery, and required notifications.

## 3. Core terms

| Term | Meaning |
|---|---|
| Social engineering | Manipulating a person into sharing information or taking an unsafe action. |
| Business email compromise | Fraud using or impersonating an email account to influence a payment, instruction, or sensitive disclosure. |
| Incident | An event requiring assessment and response under the bank’s incident process. |
| Control failure | A safeguard did not operate as designed or did not prevent or detect the event. |
| Containment | Immediate steps to limit further harm while preserving evidence. |
| Root-cause analysis | Review of contributing causes and control weaknesses after stabilisation. |
| Near miss | An event that did not cause loss but exposed a weakness or could have caused harm. |

## 4. How response works

1. **Detect or receive a report:** A staff member, client, monitoring tool, or provider raises a concern.
2. **Triage:** Record what is known, preserve relevant evidence, assess potential asset or service impact, and involve fraud, operations, security, legal, and compliance as appropriate.
3. **Contain:** Apply proportionate measures such as verifying instructions through a trusted channel, restricting a credential, stopping a pending instruction, or isolating an affected system.
4. **Investigate:** Establish intent, actions, data or systems affected, transactions involved, provider dependencies, and control failures.
5. **Recover:** Restore systems or records, reconcile positions and cash, resolve client impacts, and confirm that operations can safely resume.
6. **Notify:** Make client, law-enforcement, regulator, insurer, or other notifications where required by applicable rules and policy.
7. **Learn:** Document root causes, control improvements, accountable owners, and deadlines; track completion.

```mermaid
flowchart LR
    Detect[Report or alert] --> Triage[Assess impact and preserve evidence]
    Triage --> Contain[Contain immediate risk]
    Contain --> Investigate[Investigate intent, process, and technology]
    Investigate --> Recover[Recover service and reconcile records]
    Recover --> Notify[Notify parties as required]
    Notify --> Improve[Correct controls and track actions]
    Improve --> Monitor[Monitor for recurrence]
```

### Three lenses for investigation

- **Intent:** Was there evidence of deliberate deception or unauthorised benefit?
- **Process:** Did a person or procedure make an unintentional mistake, or did a control fail?
- **Technology:** Were systems, credentials, data, networks, or providers compromised or unavailable?

Do not decide intent solely from the financial outcome. An unauthorised transfer can be caused by fraud, error, cyber compromise, or a combination.

## 5. Control options and trade-offs

| Control | Helps with | Limitation |
|---|---|---|
| Dual approval for sensitive changes | Reduces risk from one person acting alone | Colluding approvers or weak verification can still defeat it |
| Independent callback through a trusted contact channel | Verifies high-risk instructions | Needs current contact records and staff training |
| Role-based access and least privilege | Limits what an account or staff member can do | Incorrect role design can overgrant access |
| Reconciliation and exception monitoring | Finds mismatched or unauthorised records and movements | Detection may occur after an event; matching rules need care |
| Security monitoring and endpoint controls | Detects some compromise or suspicious system activity | Alerts need triage and do not prove fraud by themselves |
| Incident exercises and recovery tests | Improve readiness and coordination | Must reflect real providers, data, and business cut-offs |

## 6. Relationships to sibling topics

- **Risk categories:** Places these events within the bank’s operational, financial-crime, and technology risk taxonomies.
- **Strong control:** Provides governance, ownership, and independent review.
- **Break management:** Handles operational mismatches that may indicate error, fraud, or a technical issue.
- **Cyber resilience:** Focuses on preparing for, responding to, and recovering from technology incidents.
- **Financial crime controls:** Address suspicious activity, sanctions, money laundering, and related obligations.

## 7. Banking and regulatory context

The bank should use its current incident management and regulatory-reporting processes. Obligations depend on the entity, event, affected service, data, and jurisdiction. EU DORA (Regulation (EU) 2022/2554) establishes ICT risk-management, incident-management and reporting, resilience-testing, information-sharing, and ICT third-party-risk requirements for in-scope financial entities. It does not mean every fraud, error, or operational event is reported identically or that all categories have one universal deadline.

Source: [Regulation (EU) 2022/2554 — EUR-Lex](https://eur-lex.europa.eu/eli/reg/2022/2554/oj?uri=CELEX%3A32022R2554).

For a custody operation, preserve a traceable record of the event, affected accounts and transactions, decisions, approvals, notifications, and reconciliation. Legal and compliance teams determine external reporting obligations.

## 8. Worked example

**Hypothetical:** A client reports an unexpected change to settlement instructions. A payment is pending, and the client’s relationship manager recently received a suspicious email.

**Response:** Operations pauses or verifies the pending instruction using the approved process. Security checks whether the mailbox or credentials were compromised. Fraud investigators assess impersonation and intent. Operations reconciles the client and provider records, while legal and compliance determine notification obligations. The bank records the evidence and follows the incident through recovery and corrective actions.

**Decision record:**

```markdown
# ADR-RISK-03: Shared custody incident triage
## Status
Proposed
## Context
Potentially fraudulent instructions can involve operations, security, and client-service teams.
## Decision
Use one incident record with linked fraud, operational, and cyber assessments, a named incident lead, and separate accountable owners for required actions.
## Consequences
- Teams share evidence and status without losing specialist ownership.
- Access to sensitive incident information must be controlled.
- Reporting classifications and deadlines remain jurisdiction- and event-specific.
## Alternatives considered
1. Separate tickets with no shared reference; rejected because critical facts may be missed.
2. One team owns every incident; rejected because specialist decisions still require accountable experts.
```

## 9. Adoption signals

- **Ready:** Reporting channels, incident lead, evidence handling, escalation paths, recovery steps, and notification decision-makers are defined.
- **Not ready:** Teams do not know how to stop a pending instruction or preserve evidence.
- **Common failures:** Treating the first classification as final, delaying containment while debating labels, and closing a case before client positions and cash are reconciled.

## 10. Common misunderstandings

| Misunderstanding | Correct explanation |
|---|---|
| “Cyber means fraud.” | A cyber event may have no fraudulent intent or financial gain. |
| “An error is harmless if it was accidental.” | Unintentional errors can still cause material loss or client harm. |
| “Every event must fit one category.” | Multiple classifications may apply and can change as facts emerge. |
| “A monitoring tool proves intent.” | Tools produce signals; investigation establishes what happened. |
| “One platform creates a single source of truth.” | Case tools support coordination; authoritative transaction, client, and system records remain important. |

## 11. Tools and standards

Use the bank’s approved identity and access management, endpoint and network monitoring, security information and event management, case management, reconciliation, and recovery tools. Select tools based on coverage and integration; no product alone prevents fraud, error, and cyber incidents. Apply current primary regulations and bank policies for reporting and retention.

## 12. Decision checklist

Identify detection sources, incident owner, evidence preservation, containment authority, client impact, system and provider impact, reconciliation needs, notification decisions, recovery criteria, root-cause review, and action tracking.

## 13. Practice

1. Classify a compromised email that leads to a wrong settlement instruction using all three lenses.
2. Identify immediate steps to protect assets and preserve evidence.
3. Draw the coordination between security, fraud, operations, legal, and client service.
4. Explain why regulatory reporting deadlines must be checked for the specific event and jurisdiction.

## Summary

Fraud, error, and cyber risk describe different aspects of events that may overlap in custody operations. A strong response preserves evidence, contains immediate harm, coordinates specialist teams, reconciles client records, and applies the correct notification rules. Classification supports the response; it should not delay it.

---

**Status:** ☐ Not started · ☐ In progress · ✅ Covered  
*Last updated: 2026-11-30*
