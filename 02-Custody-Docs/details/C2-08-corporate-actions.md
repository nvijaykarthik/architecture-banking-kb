# [C2] Corporate actions — DETAIL

> **Category:** C2 Core Business Flows · **Difficulty:** ◑ · **Banking-relevant:** yes / 💳
> **Companion brief:** `briefs/C2-08-corporate-actions.md`
>
> **Target reader:** An enterprise architect who needs to explain the event lifecycle, design the supporting controls, and identify where a client or market outcome can go wrong.

## 1. What it means

A corporate action is an event initiated or announced by an issuer, fund, or other authorised party that affects a financial instrument or the rights attached to it. Some events change the number or type of units held; some distribute cash or assets; others invite a holder to make a choice. The custodian receives and processes event information through its market and provider connections. It does not set the issuer’s terms or decide how a client should invest.

## 2. Why the process matters

Corporate actions combine information from multiple parties with strict deadlines. An event notice can arrive through a depository, sub-custodian, market data provider, issuer, or agent. The bank must associate that notice with the right instrument and accounts, explain the choice and deadline, collect authorised instructions, and reconcile the result.

Typical failure outcomes include a missed election, a late or invalid instruction, an incorrect entitlement, duplicate booking, or a client statement that does not match the external account. These failures can create financial loss, client complaints, regulatory issues, and costly manual correction.

## 3. Useful vocabulary

| Term | Meaning |
|---|---|
| Announcement date | The date the event is announced. |
| Ex-date | The date on or after which a buyer generally does not receive the event entitlement, according to the relevant market rules. |
| Record date | The date used by the issuer or market process to identify eligible holders. The settlement cycle and local rules affect how positions map to entitlement. |
| Payment date | The date cash or another distribution is due to be paid. |
| Mandatory event | An event processed for eligible holders without a choice, such as many stock splits. |
| Voluntary event | An event where the holder can choose whether or how to participate. |
| Mandatory with options | An event applied to eligible holders, but with a choice of form, such as cash or shares. |
| Election | A holder’s authorised choice, submitted by a stated deadline. |
| Default option | The outcome applied if no valid election is received. |
| Entitlement | The cash, securities, or right due to a holder under the event terms and applicable market rules. |
| Election deadline | The latest time the bank or its provider accepts the client’s choice. This may be earlier than the market deadline. |

## 4. How the process works

1. **Receive:** Ingest event notices from approved sources and retain the source, timestamp, and original message.
2. **Validate:** Check the instrument identifier, event type, dates, options, rates, currency, and source reliability. Resolve conflicting notices before sending client-facing information.
3. **Identify affected holdings:** Match the event to positions and account structures. Calculate expected entitlements using the relevant market, settlement, and account rules.
4. **Notify:** Provide clients with the event details, available choices, any default outcome, tax or fee information where known, and a clear bank deadline. Explain that terms may change if the issuer updates the event.
5. **Capture and validate choices:** Authenticate the client or authorised manager, check the instruction is allowed, prevent duplicates, and record when it was received.
6. **Submit:** Send the instruction through the required provider or market channel with enough time for downstream processing. Track acknowledgement, rejection, and amendment windows.
7. **Process the outcome:** Book cash, securities, or rights after the event is confirmed. Update positions and cash with links back to the event and election.
8. **Reconcile and report:** Compare expected and actual entitlements and balances. Resolve breaks and confirm the final outcome to the client.

```mermaid
flowchart LR
    Notice[Notice received] --> Validate[Validate event data]
    Validate --> Match[Match instrument and holdings]
    Match --> Notify[Notify affected clients]
    Notify --> NeedChoice{Choice required?}
    NeedChoice -->|No| Process[Process confirmed outcome]
    NeedChoice -->|Yes| Capture[Capture and validate election]
    Capture --> Deadline{Received by bank cut-off?}
    Deadline -->|Yes| Submit[Submit instruction and track acknowledgement]
    Deadline -->|No| Default[Apply documented default or escalation]
    Submit --> Process
    Default --> Process
    Process --> Reconcile[Book and reconcile outcome]
    Reconcile --> Confirm[Confirm to client]
```

### Main system responsibilities

- **Event management:** Stores event terms, versions, key dates, options, and source evidence.
- **Position and account services:** Identify eligible accounts and calculate expected entitlements.
- **Client channels:** Present notices and capture elections with clear cut-offs and acknowledgements.
- **Instruction gateway:** Validates, authorises, transmits, and tracks external instructions.
- **Books and records:** Post confirmed cash and security movements to the appropriate client and control ledgers.
- **Reconciliation and case management:** Compare expected with actual results and assign exceptions to an owner.

## 5. Event types and design considerations

| Event type | Example | Key processing need |
|---|---|---|
| Cash distribution | Dividend or interest distribution | Calculate expected gross amount, apply the relevant tax treatment, reconcile cash received and client credit. |
| Securities distribution | Stock dividend or spin-off | Determine the eligible position and new instrument, then create or update position records. |
| Capital reorganisation | Split, consolidation, conversion, merger | Apply the exchange ratio or conversion terms and preserve a traceable link between old and new positions. |
| Voluntary offer | Rights offer, tender, exchange offer | Explain options, collect the authorised choice, meet the deadline, and process any resulting cash or securities. |
| Meeting or consent | Shareholder meeting or bondholder consent | Route voting or consent instructions under the client mandate and applicable market process. |

Event terminology and processing can differ across markets and asset classes. The system should preserve the provider’s original terms alongside any normalised representation; do not silently discard source wording or event versions.

## 6. Relationship to other topics

- **Settlement:** The settled position and market settlement rules help determine which holdings are eligible.
- **Safekeeping and account structure:** These determine where positions are recorded and how client entitlements are attributed.
- **Proxy voting:** Meeting-related corporate actions overlap with voting services, but the voting mandate and election workflow may be separate.
- **Tax processing:** Withholding and reclaim processes affect the amount ultimately credited; tax eligibility should not be inferred from the event alone.
- **Reconciliation:** Event processing creates expected cash and security movements that must be checked against actual records.

## 7. Banking context and control objectives

Corporate-action processing is a client asset and conduct control. The bank should be able to show what information it received, what it told the client, which authority supported the client instruction, when the instruction was submitted, what response came back, and how the outcome was booked. Applicable client-asset, record-keeping, conduct, and market rules vary by jurisdiction and service; legal and compliance teams should map them to the bank’s actual activity.

Useful control objectives include:

- Use approved event sources and retain message lineage.
- Independently validate high-impact or conflicting terms.
- Apply maker-checker or equivalent approval to sensitive manual changes.
- Calculate an internal deadline that leaves time for downstream processing.
- Make default outcomes and the consequences of missing a deadline clear.
- Reconcile positions, elections, cash, and securities after processing.
- Escalate unresolved or potentially loss-causing events before the deadline where possible.

## 8. Worked example

**Scenario:** A listed company offers shareholders cash or shares in an acquisition. The bank receives the offer through its sub-custodian. The client holds shares in an omnibus account at the depository, while the bank maintains the client-level position record.

**Design:** The event service stores the source notice and its version; position services calculate the client’s eligible quantity; the portal displays the choices and bank cut-off; the instruction service checks the client’s authority and duplicate status; the sub-custodian acknowledgement is stored; and the booking service posts the confirmed cash or new shares. A reconciliation compares expected entitlements with the received result.

**Decision record:**

```markdown
# ADR-CA-01: Control model for voluntary corporate actions
## Status
Proposed
## Context
Client elections must be collected and sent through multiple providers before market deadlines.
## Decision
Maintain one versioned event record, calculate a bank cut-off earlier than the provider deadline, record client authority and acknowledgement, and reconcile the final result to the client position.
## Consequences
- Client choices and external responses are traceable.
- The bank needs reliable provider cut-off data and clear exception ownership.
- Updated issuer terms require version control and timely client communication.
## Alternatives considered
1. Process elections in email and spreadsheets; rejected because auditability and deadline monitoring are weak.
2. Rely only on provider confirmation; rejected because the bank still needs client-level records and reconciliation.
```

## 9. Adoption and readiness signals

- **Ready when:** The bank has authoritative client positions, approved notice sources, clear account mandates, a controlled client instruction channel, and ownership for breaks.
- **Not ready when:** Client entitlements cannot be mapped reliably, event deadlines are not tracked, or staff cannot identify which party owns an unresolved notice or election.
- **Common failure modes:** Conflicting event terms, stale positions, unclear defaults, late client elections, duplicate instructions, and unreconciled final bookings.

## 10. Common misunderstandings

| Misunderstanding | Correct distinction |
|---|---|
| “The custodian sets the event terms.” | The issuer or authorised agent sets the terms; the custodian distributes and processes them through its part of the chain. |
| “The record-date position alone always determines the final entitlement.” | Entitlement depends on the event terms, settlement cycle, market rules, and any claims or adjustments. |
| “No instruction means the client chose the default.” | The system may apply a documented default, but this is not the same as receiving an affirmative client choice. |
| “The provider deadline and client deadline are the same.” | The bank usually needs an earlier cut-off to validate and transmit instructions. |

## 11. Standards and source handling

Use the market infrastructure and custodian’s supported event messages and business rules for each market. ISO 15022 and ISO 20022 messages are used in parts of the securities industry, but message support and market adoption vary. Map provider fields to a common internal event model while retaining the original message and provider identifiers. Confirm current market deadlines and requirements with the relevant provider; do not hard-code one market’s calendar or terminology as universal.

## 12. Decision record prompt

For a new market or asset class, record: supported event types, approved data sources, account and entitlement model, client communication method, election cut-offs, default handling, external instruction channel, reconciliation control, exception owner, retention period, and recovery process.

## 13. Practice

1. Draw the lifecycle for a cash dividend and a voluntary takeover offer.
2. Explain why the client deadline should precede the market deadline.
3. List the evidence needed to investigate an election that was not processed.
4. Design a reconciliation for expected versus received securities after a merger.

## Summary

Corporate actions are deadline-driven processes that connect issuer information, client holdings, client choices, external instructions, and final postings. A good custody design keeps event terms and versions traceable, communicates choices clearly, proves that instructions were authorised and submitted on time, and reconciles the final cash and securities to client records.

---

**Status:** ☐ Not started · ☐ In progress · ✅ Covered
*Last updated: 2026-11-30*
