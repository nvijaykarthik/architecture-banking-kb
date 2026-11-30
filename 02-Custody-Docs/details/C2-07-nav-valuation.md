# [C2] Fund valuation and net asset value — DETAIL

> **Category:** C2 Core Business Flows · **Difficulty:** ◑ · **Banking-relevant:** yes / 💳  
> **Companion brief:** `briefs/C2-07-nav-valuation.md`
>
> **Target reader:** An architect or trainee who needs to understand the valuation inputs, calculation, ownership, and controls around a fund NAV.

## 1. Definition

Net asset value (NAV) is the value of a fund’s assets minus its liabilities at a stated valuation date and time. NAV per unit (or per share) is the fund’s net assets divided by the number of units or shares outstanding, using the fund’s rules. NAV is not the same thing as NAV per unit, a client’s custody balance, or the value of every security at an executable market price.

## 2. Why it matters

Funds use valuation outputs for reporting and, depending on the fund type and rules, for subscriptions, redemptions, and performance measurement. A wrong position, price, currency rate, accrual, liability, or unit count can change the result. The impact and correction process depend on the fund documents, service agreements, materiality policy, and applicable rules.

## 3. Core concepts

| Term | Meaning |
|---|---|
| Valuation date/time | The specified point for valuing the portfolio and liabilities. |
| Gross assets | The value assigned to fund assets before subtracting liabilities. |
| Liabilities | Amounts owed by the fund, including expenses, borrowings, and other obligations. |
| Net assets | Gross assets less liabilities. |
| NAV per unit | Net assets divided by units or shares outstanding. |
| Accrued income | Income earned by the fund but not yet received. |
| Accrued expense | Expense incurred but not yet paid. |
| Fair value | A valuation determined under the applicable accounting and fund valuation framework when a directly observable price is unavailable or unsuitable. |
| Price tolerance | A control threshold that flags an input or movement for review. |
| Pricing error | An error in a valuation input, method, calculation, or output. The required response depends on policy and applicable rules. |

## 4. How NAV is produced

1. **Set the valuation point:** Identify the fund, valuation date and time, currency, and applicable pricing rules.
2. **Collect positions and cash:** Obtain records from portfolio, custodian, broker, administrator, and other sources as defined in the operating model.
3. **Obtain prices and exchange rates:** Use approved sources, preserve timestamps, and flag missing, stale, or out-of-tolerance values.
4. **Value holdings:** Apply the fund’s policy and approved valuation methods, including methods for assets without a reliable quoted price.
5. **Add income and liabilities:** Include accrued income, expenses, fees, borrowings, and other relevant obligations.
6. **Apply approved adjustments:** Process corporate actions, tax, valuation adjustments, and other items according to fund policy.
7. **Calculate net assets and per-unit NAV:** Subtract liabilities from assets, then divide by units outstanding if calculating the per-unit value.
8. **Review exceptions and approve:** Investigate material breaks, apply maker-checker controls, and record approval.
9. **Publish and retain evidence:** Distribute the approved output to authorised consumers and retain inputs, methods, overrides, and versions.

```mermaid
flowchart LR
    Positions[Positions and cash] --> Holdings[Value holdings]
    Prices[Prices and FX rates] --> Holdings
    Policy[Fund valuation policy] --> Holdings
    Accruals[Accruals and liabilities] --> NetAssets[Calculate net assets]
    Holdings --> NetAssets
    NetAssets --> Units[NAV per unit = net assets / units]
    UnitCount[Units outstanding] --> Units
    Units --> Review[Review exceptions and approve]
    Review --> Publish[Publish and retain evidence]
```

### Responsibility boundary

Who calculates the NAV depends on the fund and service model. A fund administrator may perform fund accounting and calculation; the investment manager may provide holdings and valuation inputs; the custodian may supply position and cash records or perform oversight; the depositary may have separate oversight duties for certain funds. Do not assume the custodian is always the NAV calculator or the single authoritative source for all inputs.

## 5. Valuation approaches and trade-offs

| Approach | Useful when | Main concern |
|---|---|---|
| Quoted market price | A reliable price is available for the instrument and valuation point | Market closure, stale quote, or low liquidity can make the quote unsuitable |
| Independent pricing source | A security needs a controlled price source or comparison | Vendors can differ in coverage, timing, and methodology |
| Model-based valuation | No reliable market quote exists or the instrument requires modelling | Assumptions and model governance need review and documentation |
| Manual valuation adjustment | A documented exceptional condition requires a controlled override | Risk of inconsistent judgment or inadequate evidence |
| Daily vs. periodic valuation | Frequency reflects fund rules, asset liquidity, and investor dealing | More frequent pricing raises data and control demands; less frequent pricing can delay visibility |

The fund’s documents, accounting framework, and applicable regulation determine which approach is acceptable.

## 6. Relationships to sibling topics

- **Safekeeping and position records:** Provide holdings and cash inputs but do not by themselves determine NAV.
- **Corporate actions:** Can change holdings, income, and valuation inputs.
- **Cash management:** Supplies cash balances and movements relevant to net assets.
- **Reconciliation:** Compares valuation inputs and records across sources.
- **Reporting and statements:** Distribute approved NAV or valuation information to permitted users.

## 7. Banking context and controls

Valuation is a controlled fund process with roles that vary by service arrangement. Important controls include approved price sources, input timestamps, stale-price and outlier checks, documented valuation policies, independent review of overrides, reconciliation of positions and cash, versioned calculations, and a defined pricing-error process. Applicable requirements vary by fund type and jurisdiction; legal and compliance teams should map the current rules to the fund and service.

## 8. Worked example

**Hypothetical:** A fund holds listed equities, bonds, cash, and one less-liquid instrument. The administrator receives the position and cash files from the custodian. Prices for listed holdings come from approved sources; the less-liquid instrument is valued under the fund’s documented method. Accrued interest and fees are included. The resulting total net assets are divided by the confirmed unit count. A stale bond price exceeds the review tolerance, so the administrator investigates it before approving the NAV.

**Decision record:**

```markdown
# ADR-NAV-01: Price exception review
## Status
Proposed
## Context
Some holdings have stale or missing prices at the valuation point.
## Decision
Use source timestamps and tolerance checks to create review cases. An authorised reviewer must approve a replacement or valuation adjustment, with the source and rationale retained.
## Consequences
- Exceptions are visible before publication.
- Review capacity and clear escalation deadlines are required.
- The process must match the fund's valuation policy and applicable rules.
## Alternatives considered
1. Carry forward every prior price automatically; rejected because some stale prices require review.
2. Replace all missing prices with one vendor value; rejected because coverage and valuation methods differ.
```

## 9. Adoption signals

- **Ready:** Valuation policy, responsibilities, sources, tolerances, unit controls, exception owners, and approval evidence are defined.
- **Not ready:** Holdings cannot be reconciled, price timestamps are unavailable, or manual overrides lack an approval trail.
- **Common failures:** Mixing valuation time zones, using an unapproved price, omitting an accrual, using the wrong unit count, and publishing before exceptions are resolved.

## 10. Common misunderstandings

| Misunderstanding | Correct explanation |
|---|---|
| “NAV is the price of each unit.” | NAV is total net assets; NAV per unit divides by units outstanding. |
| “The custodian always calculates NAV.” | Responsibilities depend on the fund and service arrangement. |
| “Every holding has a live market price.” | Some assets require approved valuation methods and review. |
| “NAV is a continuous real-time value.” | Many funds calculate NAV at defined times or intervals; frequency depends on fund terms and rules. |
| “A price error automatically means regulatory restatement.” | Impact and remediation depend on facts, materiality, fund policy, and applicable rules. |

## 11. Tools and standards

Use fund accounting or administration systems, approved pricing services, portfolio and custody records, reconciliation tools, workflow for price exceptions, and versioned calculation storage. Maintain links to the fund’s governing documents, valuation policy, accounting framework, and current jurisdiction-specific rules.

## 12. Decision checklist

Record valuation scope, date/time, sources, price hierarchy, currency handling, accruals, liabilities, unit source, tolerances, override approval, publication audience, error materiality, correction process, and record retention.

## 13. Practice

1. Calculate net assets and NAV per unit for a simple fund balance sheet.
2. Explain what the custodian may provide to a fund administrator.
3. Design a stale-price exception and approval workflow.
4. List evidence needed to reproduce a published NAV.

## Summary

NAV values a fund’s assets and liabilities at a defined point. The calculation depends on positions, prices, accruals, liabilities, valuation policy, and unit count. Clear role ownership, reconciled inputs, controlled exceptions, and retained evidence help make the result explainable and reliable.

---

**Status:** ☐ Not started · ☐ In progress · ✅ Covered  
*Last updated: 2026-11-30*
