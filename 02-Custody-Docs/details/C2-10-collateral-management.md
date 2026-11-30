# C2-10 Collateral management — DETAIL

> **Category:** C2 — Core Business Flows
> **Companion brief:** `briefs/C2-10-collateral-management.md`
> **Audience:** Readers who need to understand the collateral process and its controls.

## 1. What collateral management means

Collateral management covers the operational work around assets provided to support an obligation. Depending on the arrangement, this can include agreeing eligible collateral, exchanging it, valuing it, checking whether enough has been provided, requesting adjustments, recording its location and status, and returning it when it is due.

It does not itself decide who legally owns an asset or whether a party has a right to reuse it. Those questions depend on the transaction documents, account structure, and applicable law.

## 2. Why it matters

Collateral can reduce exposure if a borrower or other party fails to meet an obligation, but it also creates operational work and risk. Firms need accurate positions, valuations, eligibility rules, deadlines, and records of movements. A mismatch can lead to an under-collateralized exposure, an unnecessary margin call, a settlement failure, or a dispute over return.

## 3. Key terms

| Term | Plain-language meaning |
|---|---|
| Collateral | Assets provided to support an obligation. |
| Pledgor / provider | The party providing collateral. |
| Secured party / receiver | The party receiving collateral under the arrangement. |
| Eligible collateral | Assets the agreement permits for that exposure. |
| Valuation | The value assigned to collateral for the agreement. |
| Haircut | A deduction from market value used in calculating the amount recognized. |
| Margin call | A request to provide additional collateral or return excess collateral. |
| Substitution | Replacing one collateral asset with another, subject to the agreement and controls. |
| Reuse / rehypothecation | Using collateral received from another party again, if permitted. Usage and legal meaning vary by agreement and jurisdiction. |
| Release | Returning collateral or removing a claim over it when the obligation or agreement allows. |

## 4. Typical lifecycle

```mermaid
flowchart TD
    A[Agree terms, eligible assets, and instructions] --> B[Calculate what is required]
    B --> C[Select and deliver collateral]
    C --> D[Confirm receipt and record location]
    D --> E[Value and monitor exposure]
    E --> F{Requirement met?}
    F -->|No| G[Call for more or return excess]
    G --> C
    F -->|Yes| H[Continue monitoring]
    H --> I[Release or substitute when allowed]
    I --> J[Reconcile and close records]
```

The actual process may be bilateral, supported by an agent or platform, or involve a central counterparty. The agreement and market process define the relevant steps and deadlines.

## 5. Valuation and haircuts

A simplified calculation is:

**Recognized collateral value = market value × (1 − haircut)**

If an asset is worth $100 and the applicable haircut is 10%, its recognized value in this simplified example is $90. If an obligation requires $100 of recognized collateral, the provider may need to deliver more than $100 of market value.

Real arrangements may include accrued interest, currency conversion, thresholds, minimum transfer amounts, concentration limits, valuation timing, and dispute procedures. The formula and inputs should come from the relevant agreement and process. A haircut is not a universal measure of safety and does not remove market or counterparty risk.

## 6. Margin calls and disputes

When the agreed collateral value no longer meets the requirement, the party responsible may issue or receive a margin call. The notice should identify the exposure, calculation, amount, currency, due time, and permitted delivery method under the arrangement.

The receiving party may dispute a valuation or calculation. Teams need a process to compare inputs, meet deadlines where possible, escalate unresolved differences, and keep a record of the decision. A disputed call should not be treated as resolved simply because a message was sent.

## 7. Reuse and client asset considerations

Reuse rights are not automatic. Before collateral is reused, the firm should confirm that the relevant agreement and applicable rules permit the intended use, that any required consent and disclosure are in place, and that the firm can track the resulting obligation and return requirement.

Segregation, client asset protections, and reuse restrictions differ by product, legal entity, client type, and jurisdiction. Avoid assuming a single percentage limit or a universal consent rule. The legal and compliance teams should confirm the applicable requirements for the actual arrangement.

## 8. Operational records and controls

Useful records commonly include:

- the governing agreement and eligible-asset schedule;
- the exposure and collateral calculations, including valuation time and inputs;
- instructions, confirmations, and settlement status;
- the account or location holding the collateral;
- substitutions, reuse, and release activity where applicable;
- margin calls, disputes, and resolution evidence; and
- reconciliations between internal records and counterparties or service providers.

Controls should address authorization, duplicate or incorrect movements, timely processing, access to sensitive data, exception ownership, and reconciliation. The specific design should match the transaction and the firm’s obligations.

## 9. Common sources of trouble

- **Wrong eligibility rules:** The system accepts an asset that the agreement does not permit.
- **Stale or inconsistent prices:** Parties calculate different collateral values.
- **Missed deadlines:** A valid call or return is processed too late.
- **Unclear location or status:** Records do not show whether assets are available, pledged, or in transit.
- **Untracked reuse:** The firm cannot connect reused assets to the obligations created by that reuse.
- **Weak release process:** Collateral remains encumbered after it should be returned, or is released before the obligation permits.
- **Spreadsheet dependence:** Critical calculations or approvals are difficult to reproduce and audit.

## 10. Example

Assume an agreement requires $100 of recognized collateral. A security with a market value of $120 is eligible and has a 10% haircut. Its simplified recognized value is $108, so it exceeds the requirement by $8. If the value later falls, or the exposure rises, the parties recalculate under their agreed process. Whether the excess can be returned, whether another asset can be substituted, and when a margin call is due depend on the agreement.

This is an arithmetic illustration only. It does not describe a specific client, contract, market rule, or regulatory limit.

## 11. Relationship to nearby topics

- **Securities lending and repo:** These are transactions that may involve collateral, but the transaction itself is distinct from the collateral-management process.
- **Custody and safekeeping:** Custody records and safeguards assets; collateral processing tracks the rights, movements, and obligations associated with assets provided as security.
- **Settlement:** Delivering collateral may require a securities or cash movement through a settlement process.
- **Liquidity management:** A margin call can create a need for cash or eligible securities by a specific deadline.

## 12. Questions to ask about a process

1. Which obligation is the collateral supporting?
2. Which assets are eligible, and who maintains that list?
3. How are price, haircut, currency, and exposure determined?
4. Who sends and receives calls, and how are disputes handled?
5. Where is the collateral held, and can it be reused or substituted?
6. What event permits release, and how is return confirmed?
7. Which records and reconciliations show the full lifecycle?

## Summary

Collateral management coordinates the assets and records used to support financial obligations. Reliable processes connect the agreement to eligibility, valuation, movement, monitoring, exceptions, and return. Reuse and client-asset treatment require particular care because rights and rules depend on the arrangement and jurisdiction.

---
**Status:** ☐ Not started · ☐ In progress · ☐ Reviewed
