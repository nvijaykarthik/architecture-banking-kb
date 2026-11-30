# [C7] Fraud, error, and cyber risk — BRIEF

> **Category:** C7 Risk & Control · **Difficulty:** ◑ · **Banking-relevant:** yes / 💳

> **In one sentence:** Fraud is deliberate deception, error is an unintentional mistake, and cyber risk involves threats to systems or information; one incident can involve more than one.

> **Why this matters:** A suspicious instruction may involve a compromised account, a human mistake, and a fraudulent request. Operations, security, and fraud teams need a shared way to investigate and contain it.

## Quick explanation

These labels describe different aspects of an incident. A genuine client may make an error; a criminal may use a cyberattack to create a fraudulent instruction; or a cyber outage may occur without fraud. Classify what happened based on evidence and the bank’s risk taxonomy rather than forcing every event into a single category.

## Key terms

- **Fraud:** Deliberate deception or concealment for an improper benefit.
- **Error:** An unintentional mistake or omission in a process, record, or decision.
- **Cyber incident:** An event affecting the confidentiality, integrity, or availability of systems or data.
- **Social engineering:** Manipulating a person into sharing information or taking an unsafe action.
- **Incident response:** The process for detecting, containing, investigating, recovering from, and learning from an incident.

## Mental model

Look at intent, action, and technology separately: Was someone trying to deceive? What mistake or control failure occurred? Was a system or data exposed or disrupted? One event can receive multiple labels and need coordinated response.

```mermaid
flowchart LR
    Signal[Alert or report] --> Triage[Preserve evidence and assess]
    Triage --> Fraud{Possible deliberate deception?}
    Triage --> Error{Possible process or data mistake?}
    Triage --> Cyber{Possible system or data threat?}
    Fraud --> Response[Coordinate fraud, operations, and security response]
    Error --> Response
    Cyber --> Response
    Response --> Recover[Contain, recover, notify as required, and learn]
```

## Banking example

A staff member receives a request to change the settlement instructions for a client. The request may be legitimate, mistaken, or fraudulent. If the staff member’s email account was compromised, it may also be a cyber incident. The bank should verify the request through an approved channel, restrict risky changes while investigating, preserve evidence, and involve the right teams.

## Common mix-ups

- **Fraud vs. error:** Intent is relevant, but may not be known at the start of an investigation.
- **Cyber vs. fraud:** A cyber incident can enable fraud, but many cyber incidents do not involve fraud.
- **Incident label vs. response:** Labels help reporting; they do not replace containment and client protection.

## Banking context

Incident reporting and notification duties vary by jurisdiction and event type. Use the bank’s current incident classification and escalation procedures, and confirm applicable regulatory deadlines with compliance and legal teams. In the EU, [DORA](https://eur-lex.europa.eu/eli/reg/2022/2554/oj?uri=CELEX%3A32022R2554) sets digital operational resilience requirements for in-scope financial entities, including incident management and reporting.

**Status:** See the companion detail: `details/C7-03-fraud-error-cyber.md`.
