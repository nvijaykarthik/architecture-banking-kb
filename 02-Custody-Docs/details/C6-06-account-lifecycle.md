# [C6] Account lifecycle — DETAIL

> **Category:** C6 Organization & Service · **Difficulty:** ◑ · **Banking-relevant:** yes / 💳
> **Companion brief:** `briefs/C6-06-account-lifecycle.md`
>
> **Target reader:** An architect designing account states, servicing workflows, and controls across the life of a custody relationship.

## 1. Definition

Account lifecycle is the set of operational states, events, and controlled transitions that describe an account from setup through servicing and eventual closure. It includes the status of the account, the services available in that status, required reviews, ownership of work, and the record of changes. It is not necessarily a simple one-way sequence: an account may be reopened, restricted, transferred, or placed under special handling.

## 2. Why it matters

Accounts can remain open for years and involve assets, pending instructions, client permissions, reporting, and legal obligations. Without clear lifecycle controls, an account may be used before onboarding is complete, remain active after a restriction should apply, or be marked closed while assets or unresolved events remain. The lifecycle model helps operations, compliance, technology, and client teams coordinate their responsibilities.

## 3. Core concepts

| Term | Meaning |
|---|---|
| State | The account’s current operational status, such as opening, active, restricted, closure in progress, or closed. |
| Trigger | An event or scheduled review that may require a state change. |
| Transition | A change between states, with defined conditions, approvals, and evidence. |
| Restriction | A control that limits specified activity; it does not automatically mean every account function is blocked. |
| Dormant / inactive | A status defined by policy or local rules for accounts with limited activity. It does not mean the account has no assets or obligations. |
| Closure | The controlled process of ending the account service, resolving assets, cash, fees, and open items. |
| Retention | Preserving records for the required period after closure. |
| Reopening | Restoring an account to service under defined checks and approvals. |

## 4. How it works

1. **Opening:** Capture required client and account information, agreements, authority, service scope, and risk approvals.
2. **Activation:** Confirm required checks are complete and enable only the permitted services.
3. **Ongoing servicing:** Maintain client details, permissions, contacts, reporting preferences, and account data.
4. **Review:** Run periodic or event-triggered checks, such as document refreshes, mandate changes, or risk reviews.
5. **Restriction or special handling:** Apply a scoped restriction when there is a valid trigger. Record what is blocked, what remains allowed, who can approve exceptions, and the review date.
6. **Closure request and assessment:** Confirm the requester’s authority, check open trades, pending settlement, cash, corporate actions, loans, collateral, fees, tax or reporting needs, and transfer instructions.
7. **Close and retain:** Complete agreed transfers and outstanding obligations, communicate the result, close the account, and retain records under applicable rules.
8. **Reopen if needed:** Verify the reason, client authority, current information, and approvals before restoring activity.

```mermaid
stateDiagram-v2
    [*] --> Opening
    Opening --> Active: required checks complete
    Active --> Review: schedule or trigger
    Review --> Active: requirements satisfied
    Review --> Restricted: action or approval needed
    Restricted --> Active: authorised release
    Active --> Closure: approved closure request
    Restricted --> Closure: closure permitted
    Closure --> Closed: assets and open items resolved
    Closed --> Retained: records kept for required period
    Closed --> Opening: approved reopening
```

### Data and workflow needs

At minimum, store the account identifier, legal entity, client relationship, service scope, current state, effective time, trigger, reason, approver, evidence reference, next review date, and downstream systems notified. Keep the state history append-only or otherwise auditable. Do not let a lifecycle update silently erase earlier reasons or approvals.

## 5. State-model choices

| Design | Benefit | Concern |
|---|---|---|
| One simple status field | Easy to understand and integrate | Cannot represent separate legal, servicing, and product restrictions clearly |
| Multiple status dimensions | Captures distinct restrictions and servicing conditions | More complex rules and system integration |
| Central lifecycle service | Consistent state and transition controls | Can become a bottleneck or single dependency |
| Domain-owned state with shared rules | Fits varied product needs | Requires common definitions and reliable synchronization |

Keep legal status, operational service status, and product-specific eligibility distinct where they can change independently.

## 6. Related topics

- **Onboarding:** Supplies checks and agreements required to activate an account.
- **Account structure:** Defines the ownership and hierarchy the lifecycle applies to.
- **KYC and financial crime controls:** May create review or restriction triggers.
- **Client asset rules:** Affect how assets are handled and recorded during closure or transfer.
- **Service levels:** Set expectations for review, transfer, and closure processing.
- **Record retention:** Defines how long evidence and account history must be preserved.

## 7. Banking context

Lifecycle steps often depend on law, client type, product, and jurisdiction. For example, a death notification may require specialist review, but it does not support one universal rule that all activity must stop or that a beneficiary can receive assets automatically. The bank must apply the account documentation, local law, court or authority requirements where relevant, and internal controls. Retention periods also vary; do not apply one country’s period as a global standard.

The bank should be able to show why a state changed, what activities were affected, how clients and downstream providers were informed, and how the restriction or closure was resolved.

## 8. Worked example

**Scenario:** A client requests transfer and closure of a custody account.

**Process:** The service team verifies authority and confirms the receiving account. Operations checks pending trades, unsettled cash, corporate-action elections, loans, collateral, fees, and any assets that cannot transfer in kind. Compliance confirms any required review. The bank agrees a plan for residual items, sends transfer instructions, monitors acknowledgements, reconciles final positions and cash, and closes the account after required obligations are resolved. The record then moves to retention according to the applicable schedule.

**Decision record:**

```markdown
# ADR-LIFE-01: Account closure control
## Status
Proposed
## Context
Closure requests can arrive while transfers, events, or fees remain open.
## Decision
Use a closure workflow that records authority, checks open items, tracks provider acknowledgements, reconciles final balances, and confirms completion before the account is marked closed.
## Consequences
- Closure status reflects operational completion.
- The workflow requires ownership for each open-item type.
- The retention schedule must be jurisdiction-aware.
## Alternatives considered
1. Close the account immediately on client request; rejected because open items may remain unresolved.
```

## 9. Adoption signals

- **Ready:** Account states have owners, permitted activities, transition rules, approvals, evidence, and downstream notifications.
- **Not ready:** Different systems use conflicting status values or staff cannot determine what a restriction permits.
- **Common failures:** Treating a restriction as a full block without checking scope, closing with open items, losing state-change evidence, and using a global retention period without legal review.

## 10. Common misunderstandings

| Misunderstanding | Correct explanation |
|---|---|
| “Every account follows the same fixed sequence.” | Events and product requirements can create alternate transitions and special handling. |
| “Restricted means all activity is blocked.” | Restrictions should state which activities are blocked and which remain permitted. |
| “Closed means all records can be deleted.” | Retention obligations may continue after services end. |
| “Death notification automatically transfers assets to a beneficiary.” | Distribution depends on account terms, law, and any required authority or documentation. |

## 11. Tools and standards

Use the bank’s approved workflow, case management, KYC, account master, document management, and audit capabilities. Align identifiers and state events across systems. Confirm applicable retention, privacy, client asset, and estate-handling rules with legal and compliance specialists.

## 12. Decision checklist

Define states, entry and exit conditions, permitted activity, trigger sources, approval roles, evidence, client notification, downstream updates, open-item checks, retention, exception handling, and reopening controls.

## 13. Practice

1. Draw an account transfer-and-close process with open settlements.
2. Define the difference between restricted, dormant, and closed for one service.
3. List what evidence an auditor would need for a restriction.
4. Explain why estate handling and retention need jurisdiction-specific review.

## Summary

An account lifecycle model makes account status and responsibility clear from opening to closure. It should distinguish different kinds of restrictions, retain a traceable history, and prevent premature closure while assets or obligations remain. Legal steps, estate handling, and retention periods must be applied to the relevant jurisdiction and account.

---

**Status:** ☐ Not started · ☐ In progress · ✅ Covered
*Last updated: 2026-11-30*
