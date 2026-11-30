# C4-05 Integration architecture — DETAIL

> **Category:** C4 — Technology & Data
> **Companion brief:** `briefs/C4-05-integration-architecture.md`
> **Audience:** Readers who need to understand how custody systems connect.

## 1. What it means

Integration architecture describes how separate systems exchange information and coordinate work. It includes the connections, message formats, translations, routing, security, monitoring, and failure handling needed for those exchanges.

It does not mean every system must use one platform or one “universal” format. A connection can be simple or complex, synchronous or asynchronous, depending on the work and the systems involved.

## 2. Why it matters in custody

Custody activity crosses organizational and technical boundaries. For example, a settlement instruction may start in a client system, pass through a custodian’s processing service, and then be sent to a market infrastructure or another service provider. Each participant needs to understand the message and know whether it was accepted, rejected, or is still being processed.

Weak connections can cause:

- missing, duplicated, or delayed messages;
- different interpretations of the same field;
- uncertainty about whether an instruction completed;
- manual re-entry and avoidable errors; or
- difficulty reconstructing what happened during an incident.

## 3. Core building blocks

| Building block | Plain-language meaning |
|---|---|
| Interface | The agreed way to exchange information: an API, message, file, or another method. |
| Data contract | The definition of fields, meanings, permitted values, and version changes. |
| Adapter | A component that connects a system using one format or protocol to another. |
| Validation | Checks that the sender, message, and required information meet agreed rules. |
| Routing | Directing information to the correct service or destination. |
| Acknowledgement | A response that confirms receipt or reports a processing status. |
| Monitoring | Information that helps teams see delays, failures, and unusual volumes. |
| Trace identifier | A reference used to follow a message across connected systems. |

## 4. A typical message journey

```mermaid
flowchart LR
    A[Client or external system] --> B[Secure interface]
    B --> C[Authenticate and validate]
    C --> D[Translate if needed]
    D --> E[Route to custody service]
    E --> F[Process and record outcome]
    F --> G[Return status]
    C --> H[Hold invalid message for review]
    E --> I[Monitor delay or failure]
```

For each important connection, teams should define how messages are identified, what a successful response means, whether a retry is safe, how duplicate messages are handled, and who investigates unresolved exceptions.

## 5. Common connection patterns

- **Request and response:** One system asks for an action or information and waits for a reply. Useful when the sender needs an immediate answer; it can leave the caller waiting if the other service is slow.
- **Queued message:** A message is placed in a queue and handled later. This can absorb temporary delays, but the sender needs a way to see the later outcome.
- **Event notification:** A system announces that something happened, such as an instruction changing status. Consumers can act independently, but event ordering, duplicate delivery, and recovery need thought.
- **File exchange:** Systems exchange files on an agreed schedule. This remains useful in some operations, but creates timing and reconciliation needs.
- **Direct system link:** Two systems connect without a shared intermediary. It can be suitable for a small number of stable relationships, but each additional connection adds work to maintain.

These patterns are options, not maturity levels. The choice depends on volumes, deadlines, reliability needs, partner capabilities, and the consequences of delay or duplication.

## 6. Shared formats and translation

A shared data model can reduce repeated translation when several systems exchange similar information. However, adopting a format does not by itself make systems agree: each field still needs a clear business meaning, optional fields need defined behavior, and versions need a change process.

Industry standards such as ISO 20022 define message formats for particular financial business processes. They should be used where relevant to the exchange and counterparties. They are not a single universal format for every custody system or data type. A bank may also use internal models, provided ownership and mappings are clear.

## 7. Reliability, security, and traceability

For a custody interface, design decisions commonly include:

- authenticating the sending party and checking what it may do;
- protecting information while it moves and while it is stored;
- validating message content before processing;
- preventing or identifying duplicate submissions;
- recording receipt, processing, rejection, and retry outcomes;
- setting time limits and escalation routes for delayed messages; and
- ensuring support teams can trace a message without exposing unnecessary client data.

“Exactly once” delivery is not a safe assumption across arbitrary systems. A practical design often combines unique message identifiers, duplicate detection, acknowledgements, and reconciliation so that repeated delivery does not silently create repeated business effects.

## 8. Worked example: settlement instruction

A client submits an instruction through an agreed interface. The bank checks the sender’s authority and validates required fields. It records a unique reference and sends the instruction to the custody processing service. The client receives a receipt acknowledgement, then a later status when processing completes. If the message is invalid, the bank returns a clear rejection reason where appropriate. If delivery to the next system fails, the instruction is placed into a monitored exception process for retry or investigation.

This example describes a general pattern. Actual status codes, message formats, cut-off times, and responsibilities are set by the relevant service, market, contract, and operating procedure.

## 9. Common failure patterns

- **Unclear ownership:** No team is responsible for the connection or its exceptions.
- **Meaning drift:** A field changes meaning, but connected systems keep using the old interpretation.
- **Silent failure:** A message is rejected or lost without an alert or usable response.
- **Unsafe retry:** A repeated message triggers the same action twice.
- **One-off translation sprawl:** Similar mappings are implemented differently in multiple places.
- **Brittle shared dependency:** Many services rely on one integration component with no recovery plan.
- **Poor change notice:** One party changes an interface without enough time or support for consumers to adapt.

## 10. Practical design questions

For each connection, document:

1. Which business process does it support, and who owns that process?
2. Which party sends each message and which party is responsible for acting on it?
3. What do the fields and status responses mean?
4. How are access, confidentiality, and integrity protected?
5. What happens when a message is late, invalid, duplicated, or rejected?
6. How are service changes communicated and introduced?
7. How can teams reconcile the sender’s records with the receiver’s records?

## 11. Relationship to nearby topics

- **APIs and ecosystem:** APIs are one kind of interface; integration architecture also includes files, queues, events, and operational processes.
- **Reference data management:** Connected systems need consistent identifiers and agreed ways to resolve differences.
- **Data architecture:** Integration moves information; data architecture also covers how information is defined, stored, governed, and used.
- **Resilience and incident response:** Important connections need monitoring, fallback arrangements, and clear incident ownership.

## 12. Practice

Draw the journey of one message from a client into a custody process. Mark who sends it, each validation and handoff, the acknowledgement, the processing result, and the route for a failed message. Ask a colleague where a duplicate or delayed message would be detected.

## Summary

Integration architecture makes system-to-system work understandable and supportable. A good design explains the message, ownership, security, status, and failure path for each connection. Shared formats and central platforms can help, but they do not remove the need for clear business meaning, monitoring, reconciliation, and change management.

---
**Status:** ☐ Not started · ☐ In progress · ☐ Reviewed
