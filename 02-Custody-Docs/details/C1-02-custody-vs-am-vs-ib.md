# [C1] Custody, asset management, wealth management, and investment banking — DETAIL

> **Category:** C1 Foundations · **Difficulty:** ● · **Banking-relevant:** yes / 💳  
> **Companion brief:** `briefs/C1-02-custody-vs-am-vs-ib.md`
>
> **Target reader:** An enterprise architect or trainee who needs to explain service boundaries and responsibility in a bank.

## 1. Definition

These are related but distinct services:

- **Custody** records and services client assets under an agreed arrangement.
- **Asset management** makes or implements investment decisions under a mandate.
- **Wealth management** coordinates a broader set of financial needs for an individual, family, or other client. It may include advice, planning, investment management, or referrals depending on the provider and agreement.
- **Investment banking** serves organisations and issuers with services such as raising capital, underwriting, or advice on major corporate transactions.

They are not universally separate legal entities or regulated activities in every jurisdiction. The precise scope, duties, and permissions depend on the service, agreement, client, and local law.

## 2. Why the boundaries matter

Clients need to know who is making a decision, who is carrying it out, who is keeping the records, and who is accountable when something goes wrong. A bank that sells several services should make handoffs, authorisations, fees, disclosures, and records clear. This helps prevent an investment instruction from being mistaken for a custody action or an advisory service from being treated as discretionary management.

## 3. Core concepts

| Term | Meaning |
|---|---|
| Mandate | Agreement setting the provider’s authority, service scope, limits, and responsibilities. |
| Discretionary management | The manager makes investment decisions within the mandate without requesting client approval for every trade. |
| Non-discretionary service | The client makes or approves investment decisions before the provider acts, as described in the agreement. |
| Advice | A recommendation or guidance service; its legal meaning and obligations vary by jurisdiction and context. |
| Conflict of interest | A situation in which a provider’s interests or relationships could affect how it acts for a client. |
| Issuer | An organisation that creates or offers a financial instrument, such as a company issuing shares or bonds. |
| Handoff | A transfer of an instruction, information, or responsibility between services or entities. |

## 4. How the services fit together

1. A client selects one or more services and signs the relevant agreements.
2. The bank records which legal entity provides each service and which permissions or approvals apply.
3. The client or asset manager makes an investment decision, according to the mandate.
4. A broker or trading function executes the order where required.
5. Settlement transfers cash and securities under market rules.
6. The custodian records and services the resulting holding, and reports agreed information to the client.
7. A wealth adviser may help the client understand the wider financial context, within the adviser’s agreed role.
8. An investment bank may advise an issuer or organisation on a separate capital-raising or transaction activity.

```mermaid
flowchart LR
    Client[Client or investor] -->|selects services and gives authority| Services[Service agreements]
    Client -->|investment goal| AM[Asset manager or client decision]
    AM -->|authorised trade instruction| Broker[Broker or trading function]
    Broker --> Settlement[Settlement process]
    Settlement --> Custody[Custody records and servicing]
    Custody -->|positions, income, event information| Client
    Wealth[Wealth manager] -->|planning or advice within mandate| Client
    Issuer[Company or issuer] -->|capital raising or transaction need| IB[Investment bank]
```

### Architecture questions

- Which entity has the client contract for each service?
- Which system records the client’s authority and mandate limits?
- How are instructions authenticated and attributed to the party that gave them?
- Which system is authoritative for a trade, settlement, and client position?
- How are conflicts identified, disclosed, reviewed, and recorded?
- How are fees presented so a client can distinguish different services?

## 5. Service combinations and trade-offs

The client’s needs affect how services are combined. These are common design considerations, not assumptions about every client in a segment:

| Client type | Common custody and service considerations |
|---|---|
| Individual / retail | Clear statements, accessible support, and straightforward transfer and event notices. |
| Wealth / family office | Multiple accounts, tailored reporting, coordination across advisers, and clear service responsibilities. |
| Asset manager or fund | High-volume instructions, fund-level records, reconciliation, and links to investment operations. |
| Pension fund or insurer | Governance, reporting, oversight, and evidence aligned to their mandate and local rules. |
| Sovereign or public institution | Cross-border operating arrangements, local market access, and transparent provider oversight. |

The specific requirements come from the client agreement, operating model, asset mix, and jurisdiction.

| Model | Benefit | Concern |
|---|---|---|
| One provider offers several services | Fewer client handoffs and a more joined-up experience | Responsibilities and conflicts must remain visible |
| Separate providers | Clearer separation and choice | More contracts, data sharing, and reconciliation between firms |
| Bank group with separate entities | Can combine shared technology with legal and operational separation | Requires governance and clear intercompany arrangements |
| Discretionary management with custody | The manager can act within agreed investment limits while another service records holdings | Mandate, instruction authority, and responsibility for errors must be clear |

## 6. Relationships to sibling topics

- **Custody value chain:** Shows where holdings enter, settle, are serviced, and are reported.
- **Onboarding and account structure:** Capture client identity, legal relationships, and service mandates.
- **Trade settlement:** Connects an investment decision to the movement of cash and securities.
- **Client service model:** Explains who communicates with the client and resolves questions.
- **Economics and fees:** Separates charges for custody, management, advice, and issuer services.

## 7. Banking context

Banks may combine several services, but obligations depend on what is actually performed and by which entity. Some services may create conflicts that require controls or disclosure; specific legal duties vary by jurisdiction and product. Do not assume every wealth manager is a fiduciary, every custodian has only a contractual duty, or every group must use a separate legal entity for each service. Legal and compliance teams should confirm the relevant definitions.

Operationally, the bank should maintain clear records of client instructions, decision authority, execution, settlement, and resulting positions. If an issue arises, the bank should be able to trace the chain without guessing which team acted.

## 8. Worked example

**Hypothetical:** A client receives planning advice from a wealth adviser, appoints an external asset manager, and holds assets through the bank’s custody service.

**Design:** The client’s agreements identify the adviser’s role, the manager’s discretionary authority and limits, and the custodian’s record-keeping and servicing responsibilities. The asset manager sends an authorised trade instruction to the broker or settlement function. The custodian updates the client position after settlement and sends agreed reporting. A service issue is routed to the responsible team, and all handoffs retain a shared reference.

**Decision record:**

```markdown
# ADR-SVC-01: Service boundaries for a combined client relationship
## Status
Proposed
## Context
The client uses planning, investment management, and custody services across multiple providers.
## Decision
Maintain a service map linking each agreement, decision authority, system of record, fee, and issue owner.
## Consequences
- The client and operations teams can identify who is responsible for each action.
- Provider changes require updates to mandates and system permissions.
- Data sharing must follow client permissions and bank policy.
## Alternatives considered
1. Treat the whole relationship as one service; rejected because responsibilities and authority become unclear.
```

## 9. Adoption signals

- **Ready:** Agreements, permissions, fees, decision authority, and system ownership are mapped for each service.
- **Not ready:** A staff member cannot tell whether an instruction is advice, a client decision, a trade, or a custody update.
- **Common failures:** Treating a group brand as a single legal provider, unclear trade authority, hidden fees, and conflict controls that exist only in policy documents rather than workflow.

## 10. Common misunderstandings

| Misunderstanding | Correct explanation |
|---|---|
| “The custodian chooses what to buy.” | Investment decisions normally belong to the client or an authorised manager, subject to the service agreement. |
| “Wealth management always includes asset management.” | Wealth management scope varies; some providers advise or coordinate without managing a portfolio. |
| “Investment banking manages client portfolios.” | Investment banking generally serves issuers and organisations; it is distinct from individual portfolio management. |
| “One bank brand means one responsibility.” | A group may have several entities, contracts, and service teams. |

## 11. Tools and standards

Use a service catalogue, legal-entity map, client mandate store, identity and authorisation controls, trade and settlement records, conflict-management process, and client disclosure materials. Record regulatory sources for the relevant jurisdiction rather than applying a global label to every service.

## 12. Decision checklist

For each service, record provider entity, client agreement, scope, decision authority, permissions, system of record, instructions, data sharing, fees, conflicts, handoffs, and issue owner.

## 13. Practice

1. Explain the four services in plain language and give one example for each.
2. Draw a trade from client decision through settlement to custody records.
3. Identify the responsible party for a wrong investment decision, a failed settlement, and an incorrect statement.
4. Map the systems and agreements for a client using multiple providers.

## Summary

Custody, asset management, wealth management, and investment banking can sit within one group, but they answer different client needs and carry different responsibilities. Clear agreements, authority records, system ownership, and handoffs help the bank explain who decided, who acted, and who maintains the client’s records.

---

**Status:** ☐ Not started · ☐ In progress · ✅ Covered  
*Last updated: 2026-11-30*
