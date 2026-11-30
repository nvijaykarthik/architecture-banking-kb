# [C9] T+0 and same-day settlement — DETAIL

> **Category:** C9 Emerging & Systemic · **Difficulty:** ○ · **Banking-relevant:** yes / 💳
> **Companion brief:** `briefs/C9-02-t0-same-day-settlement.md`
>
> **Target reader:** An architect assessing the process, liquidity, and control implications of settling securities trades on trade date.

## 1. Definition

T+0 means the settlement date is the same business date as the trade date, subject to the relevant market calendar and operating rules. It is a settlement-cycle convention, not a single universal system or a promise of instantaneous finality. “Same-day settlement” can also be used more loosely for cash payments or individual processing steps, so the asset and obligation must be specified.

## 2. Why it matters

Shorter settlement cycles can reduce the time a trade remains unsettled and may reduce some exposures. But they compress the time available for confirmation, matching, funding, securities availability, exception repair, and client communication. They can shift pressure into intraday liquidity and operational capacity. A faster cycle does not eliminate participant default, settlement failure, or liquidity risk.

## 3. Core terms

| Term | Meaning |
|---|---|
| Trade date (T) | The business date on which the trade is agreed. |
| Settlement cycle | The period between trade date and scheduled settlement date. |
| T+0 | Scheduled settlement on trade date. |
| DvP | Delivery versus payment: securities delivery is linked to payment to reduce principal risk. System design and legal arrangements determine how the link works. |
| FoP | Free of payment: securities are delivered without a linked payment leg in that instruction. |
| RTGS | Real-time gross settlement: transfers are settled individually as they are processed, subject to system rules and liquidity. It is commonly used for payments and may support cash legs. |
| Intraday liquidity | Funds accessible during the business day to meet obligations when due. |
| Settlement finality | The legally defined point when a transfer is final and cannot be revoked under the system rules and applicable law. |
| Atomic settlement | Coordinated settlement of multiple legs so either all relevant legs complete or none do, if the technical and legal arrangement supports it. |

## 4. How it works

1. A trade is executed and captured with the necessary settlement details.
2. Buyer and seller instructions are matched and validated.
3. Each participant ensures securities and cash are available or obtains permitted financing.
4. Instructions are submitted before the market’s T+0 cut-offs.
5. The settlement system processes linked or otherwise controlled cash and securities transfers.
6. Participants receive statuses, update internal books, and reconcile completed and failed instructions.
7. Exceptions are repaired or handled under the market’s rules, which may include deferral, penalty, or fail procedures.

```mermaid
sequenceDiagram
    participant B as Buyer bank
    participant S as Seller bank
    participant M as Settlement system
    B->>B: Capture trade and arrange cash
    S->>S: Confirm available securities
    B->>M: Submit payment and delivery instruction
    S->>M: Submit matching instruction
    M->>M: Validate, apply liquidity and settlement rules
    M-->>B: Settlement status
    M-->>S: Settlement status
    B->>B: Update records and reconcile
    S->>S: Update records and reconcile
```

### DvP and settlement models

DvP is intended to link the securities and payment legs to reduce principal risk. Different system designs can settle the legs gross or net and at different times. The legal framework and system rules define finality. DvP reduces principal risk but does not remove liquidity, replacement-cost, operational, or participant risks. The [BIS discussion of securities settlement](https://www.bis.org/publications/future-securities-settlement) describes DvP models and notes that liquidity remains relevant.

## 5. Design options and trade-offs

| Design | Potential benefit | Main concern |
|---|---|---|
| T+1 or later cycle | More time to match and arrange funding | Longer period of unsettled exposure |
| T+0 batch windows | Predictable processing windows and operational planning | Tight cut-offs and concentrated liquidity demand |
| Intraday gross settlement | Earlier finality for transactions that settle | Can require more intraday liquidity and operational monitoring |
| Atomic DvP on a shared platform | Can coordinate asset and payment legs closely | Legal finality, liquidity, interoperability, and recovery still need design |
| Staged transition | Allows participants to test readiness by market or asset | Temporary coexistence of multiple cycles increases complexity |

## 6. Related topics

- **Settlement and clearing:** Define the established lifecycle, participant obligations, and system roles.
- **Cash management and liquidity:** Determine funding availability and intraday monitoring.
- **Reconciliation:** Confirms internal records align with market statuses and completed movements.
- **T+1 implementation:** Provides a real example of industry-wide cut-off and operational change. DTCC reports that the US cycle for covered securities moved to T+1 on May 28, 2024: [DTCC T+1 overview](https://www.dtcc.com/initiatives/accelerated-settlement/US-T1).
- **Digital assets and DLT:** May change processing architecture but do not remove legal, liquidity, or risk requirements.

## 7. Banking context

Settlement infrastructure should provide clear and certain final settlement. The CPMI-IOSCO Principles for Financial Market Infrastructures state that an FMI should provide final settlement no later than the end of the value date and, where necessary or preferable, intraday or in real time. This principle does not mandate T+0 for every market. See [CPMI-IOSCO PFMI, settlement principle](https://www.bis.org/committees/cpmi/pfmi/overview).

For a T+0 design, the bank should model cash and securities availability by time, participant, currency, and market. It should define operational cut-offs, funding contingencies, client instruction deadlines, settlement status handling, fail escalation, and recovery after an outage. Shortening the cycle can reduce some risks while increasing the urgency and concentration of other obligations.

## 8. Worked example

**Scenario:** A market considers moving from T+1 to T+0 for a subset of liquid securities.

**Assessment:** Map trade capture, affirmation, funding, securities lending, client allocation, corporate actions, and provider cut-offs. Measure how many instructions currently arrive after the proposed cut-off and how much liquidity would be needed if expected receipts are delayed. Run simulations for a provider outage and a participant shortfall.

**Decision record:**

```markdown
# ADR-SET-01: Readiness for a T+0 market segment
## Status
Proposed
## Context
The market is considering same-day settlement for a defined set of instruments.
## Decision
Proceed only after end-to-end cut-offs, liquidity, client readiness, exception handling, and recovery are demonstrated for the segment.
## Consequences
- Some unsettled exposures may be shorter.
- Funding and repair windows become tighter and may increase intraday liquidity needs.
- Readiness must be monitored across clients, custodians, and market infrastructure.
## Alternatives considered
1. Keep the current cycle until market-wide readiness is demonstrated.
2. Pilot a limited segment with explicit volume and liquidity controls.
```

## 9. Adoption signals

- **Ready:** Trade data is timely, matching is automated, liquidity is monitored intraday, clients and providers meet cut-offs, and recovery is tested.
- **Not ready:** Instructions routinely arrive late, cash projections are unreliable, or exceptions cannot be resolved within the proposed window.
- **Common failures:** Assuming speed eliminates risk, underestimating intraday funding, confusing payment finality with securities finality, and lacking an agreed fail process.

## 10. Common misunderstandings

| Misunderstanding | Correct explanation |
|---|---|
| “T+0 means instant.” | It means same trade date; processing can still occur in scheduled windows. |
| “T+0 removes prefunding.” | Earlier settlement may require funds and securities to be available sooner. |
| “DvP removes every settlement risk.” | It reduces principal risk; liquidity, operational, replacement-cost, and participant risks remain. |
| “All instant payment systems settle securities.” | Payment systems and securities settlement systems have different roles. |

## 11. Sources and standards

- [CPMI-IOSCO Principles for Financial Market Infrastructures](https://www.bis.org/committees/cpmi/pfmi/overview) — settlement finality and FMI risk management.
- [BIS, On the future of securities settlement](https://www.bis.org/publications/future-securities-settlement) — DvP models and liquidity considerations.
- [DTCC US T+1 overview](https://www.dtcc.com/initiatives/accelerated-settlement/US-T1) — a current operating-cycle example; market-specific details should be checked with the relevant infrastructure.

## 12. Decision checklist

Define instruments and markets in scope, trade and settlement calendars, cut-offs, matching rules, DvP design, liquidity sources, client deadlines, provider readiness, failure handling, finality, reconciliation, and recovery.

## 13. Practice

1. Explain why T+0 is not necessarily instant settlement.
2. Draw a DvP flow and identify remaining liquidity risks.
3. List changes needed across operations, client channels, providers, and treasury.
4. Explain the difference between a faster payment and same-day securities settlement.

## Summary

T+0 is a settlement-cycle choice that compresses the time between trade and completion. It can shorten some exposures, but it also tightens matching, funding, and repair windows. A sound design considers DvP, legal finality, intraday liquidity, client and provider readiness, failure handling, and operational recovery.

---

**Status:** ☐ Not started · ☐ In progress · ✅ Covered
*Last updated: 2026-11-30*
