# [C4] APIs and open ecosystem — DETAIL

> **Category:** C4 Technology & Data · **Difficulty:** ◑ · **Banking-relevant:** yes / 💳
> **Companion brief:** `briefs/C4-08-apis-ecosystem.md`
>
> **Target reader:** An enterprise architect designing safe, supportable connections between custody services and their consumers.

## 1. Definition

An API is a published contract through which one software component requests data or an action from another. The contract covers the operation, required fields, identity and permission model, response, errors, and versioning. An API is not merely a URL and is not automatically open to the public; a bank can expose it only to approved internal or external consumers.

## 2. Why it exists

Without stable interfaces, each new consumer may require a one-off connection to a provider’s internal system. That increases coupling: a change in one system can break many others. A governed API offers a reusable boundary and makes access easier to monitor. It does not remove the need for data agreements, operational controls, or provider oversight.

## 3. Core vocabulary

| Term | Meaning |
|---|---|
| Consumer / provider | The system requesting a service / the system offering it. |
| API contract | The operation, schema, field meaning, validation, response, and error rules. |
| Gateway | A controlled entry point that can authenticate callers, route requests, enforce limits, and log activity. |
| Authentication | Verifying the identity of a user or system. |
| Authorisation | Checking what that identity may access or change. |
| Idempotency key | A request identifier used to recognise retries and reduce duplicate processing for supported operations. |
| Webhook / event | A notification sent when a relevant change occurs. Delivery may be delayed or repeated, so consumers should handle duplicates and confirm state. |
| Service level | Agreed expectations for availability, latency, support, and recovery. |

## 4. How it works

1. A client obtains credentials through an approved onboarding process.
2. It sends a request over an encrypted connection with the required identity and authorisation evidence.
3. The gateway checks the caller, permission scope, traffic limits, and request shape.
4. The custody service validates the business request against account, instrument, and mandate rules.
5. The service returns data or an acknowledgement. Longer-running work may return a reference that the client uses to check status.
6. The provider records the request and outcome, monitors errors and usage, and communicates planned or emergency changes.

```mermaid
sequenceDiagram
    participant C as Consumer
    participant G as API Gateway
    participant S as Custody Service
    participant A as Audit and Monitoring
    C->>G: Authenticated request
    G->>G: Check identity, scope, limits
    G->>S: Valid request
    S->>S: Check business rules
    S->>A: Record request and outcome
    S-->>G: Data, acknowledgement, or error
    G-->>C: Response and correlation ID
```

### Interface patterns

- **Synchronous request/response:** Useful when the answer is quick and the caller can wait. Set timeouts and define retry behavior.
- **Asynchronous request/status:** Useful for instructions that may take time or depend on a market response. Return a correlation ID and a clear status model.
- **Event notification:** Useful for changes such as a corporate-action update. Provide replay or recovery options because notifications can be missed.
- **File or network message:** Still appropriate where market participants require established message formats or batch processing. An API does not need to replace every existing channel.

## 5. Design choices and trade-offs

| Choice | Useful when | Main concern | Trade-off |
|---|---|---|---|
| Synchronous vs. asynchronous | Immediate reads vs. long-running instructions | Timeouts or unclear status | Simplicity vs. resilience |
| Polling vs. event notification | Simple low-volume status vs. timely updates | Polling load vs. missed/duplicate events | Ease vs. timeliness |
| Internal vs. external API | Bank-to-bank system use vs. approved clients/providers | Different identity and support boundaries | Control vs. ecosystem reach |
| Standard vs. provider-specific schema | Broad interoperability vs. market-specific detail | Lowest common denominator vs. translation burden | Portability vs. completeness |

## 6. Related topics

- **Integration architecture:** Places APIs alongside events, files, and market messaging.
- **Reference data:** Gives shared meaning to identifiers and fields exchanged through an API.
- **Straight-through processing:** Uses validated interfaces to reduce manual re-keying but still needs exception handling.
- **Security architecture:** Defines identity, permissions, secrets, encryption, and monitoring controls.
- **Data architecture:** Defines authoritative sources, lineage, retention, and data quality.

## 7. Banking context

Custody APIs may expose sensitive client holdings or accept instructions that can move assets. The design must protect confidentiality and prevent unauthorised or duplicate actions. Apply the bank’s security, privacy, record-keeping, outsourcing, and operational-resilience requirements to the specific service and jurisdiction. The API standard alone does not satisfy those obligations.

Core controls include least-privilege scopes, strong service identity, encryption, request validation, rate limits, transaction approval where needed, durable audit records, correlation IDs, alerting, and a tested revoke/rotate process for credentials.

## 8. Worked example

**Scenario:** A bank’s client portal needs to show custody positions and accept corporate-action elections.

**Design:** Provide a read-only position endpoint and a separate election endpoint. The position response includes valuation time and status. The election endpoint verifies the account mandate, event deadline, available choice, and duplicate request key. It returns an acknowledgement and correlation ID; the portal then checks the instruction status and displays the confirmed outcome. If the API is unavailable, the bank uses a documented, controlled fallback channel and reconciles instructions received there.

**Decision record:**

```markdown
# ADR-API-01: Custody client API pattern
## Status
Proposed
## Context
The portal needs timely positions and a controlled way to submit time-sensitive elections.
## Decision
Use a read API for positions and an asynchronous, separately authorised API for elections. Return correlation IDs and support status checks.
## Consequences
- Consumers can integrate through a documented contract.
- The bank must operate identity, audit, availability, versioning, and incident controls.
- Fallback instructions require reconciliation to prevent duplicate submission.
## Alternatives considered
1. Direct database access; rejected because it bypasses service controls and couples consumers to implementation details.
2. Email only; retained only as a documented contingency channel.
```

## 9. Adoption signals

- **Ready:** A named product owner, documented data meanings, security model, support model, monitoring, and consumer onboarding process exist.
- **Not ready:** The provider cannot explain field meaning, permissions, cut-offs, error handling, or recovery.
- **Common failures:** Treating receipt as completion, exposing excessive data, retrying non-idempotent instructions, breaking consumers with unannounced changes, and lacking event replay.

## 10. Common confusions

| Confusion | Distinction |
|---|---|
| API vs. API gateway | The API is the service contract; the gateway is one control and routing component. |
| Authentication vs. authorisation | Identity proof and permission checks are separate. |
| HTTP success vs. business success | A technically accepted request may still fail a downstream business or market check. |
| API vs. open access | An API can be private and restricted to named consumers. |

## 11. Standards and tools

Use an agreed API description format and schema, secure transport, and the bank’s approved identity and secret-management mechanisms. Define compatibility and deprecation rules. Select API management, logging, and testing tools through the bank’s technology standards. For securities activity, preserve existing market message requirements where applicable; do not translate away legally or operationally significant fields.

## 12. Architecture decision checklist

Record the consumer, service owner, data classification, operations, authorisation scopes, synchronous or asynchronous pattern, retry rules, duplicate protection, status model, versioning, availability target, fallback, audit retention, and exit plan.

## 13. Practice

1. Draw the path of a read-only position request and a value-moving instruction.
2. Explain why an acknowledgement does not prove that an instruction completed.
3. Design retry and duplicate handling for a client election.
4. List the evidence needed to investigate a disputed API instruction.

## Summary

APIs are reusable, governed connections between systems. In custody, they can expose holdings or carry instructions, so their contract must cover identity, permission, business validation, status, audit, and recovery—not only message format. Use an API where it fits, while keeping required market channels and contingency processes under control.

---

**Status:** ☐ Not started · ☐ In progress · ✅ Covered
*Last updated: 2026-11-30*
