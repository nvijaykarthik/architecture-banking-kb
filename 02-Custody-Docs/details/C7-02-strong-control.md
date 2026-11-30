# C7-02 Strong controls — DETAIL

> **Category:** C7 — Risk & Control
> **Companion brief:** `briefs/C7-02-strong-control.md`
> **Audience:** Readers who need to understand how controls work in custody operations.

## 1. What a control is

A control is a step, rule, or system feature intended to reduce a risk. It may prevent an unwanted action, detect it after it happens, or help the organization recover. Examples include checking authority before releasing an instruction, comparing two records, limiting system access, and reviewing unusual activity.

“Strong control” is not one universal legal term with one required three-part formula. The right design depends on the risk, process, assets involved, and applicable rules. A sensible control is clear, proportionate, assigned to an owner, and supported by evidence.

## 2. Why controls matter in custody

Custody depends on accurate records and authorized instructions. A control may help protect against:

- an instruction submitted by someone without authority;
- an incorrect or duplicate payment or settlement instruction;
- an unauthorized change to a client or account record;
- a missed exception or unreconciled difference;
- misuse of privileged system access; or
- a failure to investigate and escalate a problem.

Controls reduce risk; they do not eliminate it. People can make mistakes, systems can fail, and controls can be bypassed or poorly designed.

## 3. Common control types

| Type | Plain-language meaning | Example |
|---|---|---|
| Preventive | Tries to stop a problem before it happens | A system blocks release when required approval is missing. |
| Detective | Tries to find a problem that has happened | A daily comparison highlights unmatched positions. |
| Corrective | Helps fix a problem and limit its effects | A documented process suspends processing and corrects a confirmed error. |
| Manual | A person performs or reviews the check | An authorized reviewer checks a high-risk instruction. |
| Automated | A system applies the check | Access rules prevent a user from approving their own request. |

One control may have more than one characteristic. An automated rule can prevent some errors and generate an alert for others.

## 4. Separation of duties and dual control

**Separation of duties** means dividing important responsibilities so that one person does not have unchecked control over a risky process. The split might be between requesting and approving an action, changing data and reviewing the change, or processing and reconciling a transaction.

**Dual control** means that two authorized people must take part in a defined action. For example, policy may require two approvals before releasing a high-risk payment or changing sensitive settlement details.

These ideas are related but not identical. Separation of duties is about how responsibilities are divided across a process. Dual control is a specific requirement for more than one person to participate in an action. Neither term means that exactly three different people must design, execute, and verify every control.

Small teams may not be able to separate every task. In that case, the organization should identify the risk and define a suitable compensating check, such as prompt independent review, restricted access, or a second-person reconciliation. The choice should follow policy and risk assessment, not an assumed universal rule.

## 5. A simple control lifecycle

```mermaid
flowchart TD
    A[Identify a risk] --> B[Choose a check]
    B --> C[Assign owner and define evidence]
    C --> D[Run the process]
    D --> E{Did the check pass?}
    E -->|Yes| F[Continue and retain evidence]
    E -->|No| G[Hold or contain the issue]
    G --> H[Investigate, correct, and escalate if needed]
    H --> I[Review whether the control should change]
    I --> B
```

For a control to be usable, staff should know what triggers it, who performs it, what counts as a pass or failure, where the evidence is stored, and who handles exceptions.

## 6. Example: changing settlement instructions

Suppose a client asks the bank to change settlement details. A risk-based process could:

1. Confirm that the request came through an accepted channel and from an authorized contact.
2. Validate required fields and check for inconsistencies.
3. Require an appropriately authorized reviewer for the change, according to policy.
4. Record who requested, entered, and approved the change, along with timestamps and the before-and-after values.
5. Send a confirmation or alert through an approved channel.
6. Route failed checks or unusual requests to a named team for investigation.

This is an illustrative design, not a mandatory checklist for every institution. The required steps vary by market, client agreement, risk rating, and local rules.

## 7. How to judge whether a control is working

Ask practical questions:

- Is the risk the control addresses clearly described?
- Does the control cover the relevant accounts, systems, locations, and transaction types?
- Are responsibilities and approval limits understood?
- Can a person bypass the control, and if so, is the bypass limited, logged, and reviewed?
- Does the evidence show that the check happened, rather than only that a policy exists?
- Are failed checks resolved promptly and consistently?
- Does a reviewer periodically examine whether the control still fits the process?

Testing may include reviewing records, observing the process, checking system settings, or replaying a sample transaction. The appropriate method and frequency depend on risk and the organization’s assurance plan.

## 8. Common failure patterns

- **Shared accounts:** It becomes difficult to tell who performed an action.
- **Overbroad access:** Users can change or approve more than their role requires.
- **Routine overrides:** Staff bypass a control so often that the exception becomes the real process.
- **Weak evidence:** A check may have happened, but the organization cannot show when or how.
- **Unowned exceptions:** Alerts are generated without a clear team responsible for resolving them.
- **Stale procedures:** The process changes but the control description and training do not.
- **False assurance from automation:** A system rule is assumed to work without checking configuration, changes, failures, or access to override it.

## 9. Practical design checklist

Before introducing or changing a control, document:

1. The unwanted event or error it is meant to address.
2. The step or system rule that reduces the risk.
3. The owner and the people or systems that perform it.
4. The expected evidence and where it is retained.
5. What happens when the check fails or must be bypassed.
6. How the organization will check that the control is still working.
7. Any applicable internal policy, client commitment, or jurisdiction-specific requirement.

## 10. Terms that are easy to confuse

| Term | Meaning |
|---|---|
| Control design | How the control is intended to work. |
| Control operation | Whether people or systems actually perform it. |
| Control effectiveness | Whether the control, as designed and operated, adequately addresses the risk. |
| Control evidence | Records that help demonstrate what was done and when. |
| Control exception | A failed check, deviation, or case requiring follow-up. |

## 11. Further learning

Start with the relevant institution’s control policy and process documentation. For formal requirements, consult the current rules and guidance that apply to the legal entity, activity, and jurisdiction. Frameworks such as COSO’s Internal Control—Integrated Framework can help organize thinking, but they do not replace local legal analysis or an organization’s own risk assessment.

## 12. Practice

Choose a custody process, such as releasing an instruction or reconciling a position. Describe one risk, one preventive or detective control, the evidence it leaves, and how an exception is handled. Then consider what could bypass the control and what additional check would be proportionate.

## Summary

A strong control is one that addresses a real risk, fits the process, has a clear owner, leaves useful evidence, and routes failures to someone who can act. Separation of duties and dual control are valuable tools, but their use should reflect the activity and its risk. A written policy alone does not show that a control works.

---
**Status:** ☐ Not started · ☐ In progress · ☐ Reviewed
