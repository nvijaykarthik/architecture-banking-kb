# C7-02 Strong controls — BRIEF

> **Category:** C7 — Risk & Control · **Audience:** New custody and banking professionals
> **Companion detail:** `details/C7-02-strong-control.md`

## In one sentence

A strong control is a practical check that helps prevent a mistake or misuse, or helps the organization find it quickly and respond.

## Why it matters

Custody operations handle instructions, records, cash, and securities. A wrong instruction or unauthorized change can affect a client. Controls make responsibilities clear, restrict risky actions, and leave evidence that work was done and reviewed.

## Key ideas

- **Approval:** A person with the right authority agrees that an action may proceed.
- **Separation of duties:** Where practical, the person who requests an important action is not the only person who approves or checks it.
- **Dual control:** Two authorized people are required for a defined action, such as releasing a sensitive payment.
- **Access control:** People and systems receive only the access needed for their work.
- **Evidence:** A record showing what happened, when, and who or what performed it.
- **Exception:** A case that did not follow the normal process and needs review or resolution.
- **Compensating control:** Another check used when the usual control cannot be applied.

## The basic flow

```mermaid
flowchart LR
    A[Request or change] --> B[Check authority and required information]
    B --> C{Checks pass?}
    C -->|Yes| D[Approve and process]
    C -->|No| E[Hold, correct, or escalate]
    D --> F[Keep evidence and review exceptions]
```

## Custody example

An operations employee enters a change to settlement instructions. The system checks the employee’s access, requires approval by a different authorized person, records the old and new values, and alerts the team if the change fails validation. The exact checks depend on the institution’s policy and the risk of the change.

## Remember

A control can look good on paper and still fail in practice. Teams need to know who owns it, how exceptions are handled, and whether records show that it is working. Independent review is useful, but it does not mean every control must be designed, run, and checked by three different people.

## Quick recall

Can you explain what risk the control addresses, who performs it, what evidence it leaves, and what happens when it fails?

---
**Status:** ☐ Not started · ☐ In progress · ☐ Reviewed
