# C7-06 Liquidity and funding — DETAIL

> **Category:** C7 — Risk & Control
> **Companion brief:** `briefs/C7-06-liquidity-funding.md`
> **Audience:** Readers who need to understand funding needs and liquidity risk in custody.

## 1. What liquidity management means

Liquidity management is the planning and monitoring that helps a financial institution meet its payments and other obligations when due. It considers expected cash flows, available resources, the timing and location of funds, and actions available if conditions worsen.

This topic connects to custody because settlement, income payments, client activity, and margin requirements can create time-sensitive cash needs. The institution’s own liquidity management must remain distinct from the handling of client assets and protected client money.

## 2. Liquidity and solvency are different

An institution may own assets worth more than its liabilities and still be unable to make a payment on time if it cannot convert or move those assets quickly enough. That is a liquidity problem. Solvency concerns whether the value of assets is sufficient to meet liabilities overall. The two risks can interact, but they are not the same.

## 3. Common terms

| Term | Plain-language meaning |
|---|---|
| Inflow / outflow | Cash expected to arrive / leave. |
| Cash forecast | An estimate of expected balances and payments over time. |
| Funding source | A resource used to obtain cash, such as cash on hand, secured borrowing, or a committed facility. |
| Liquidity buffer | Resources held or designated to help meet unexpected cash needs, subject to rules and policy. |
| Encumbered asset | An asset already pledged or otherwise unavailable for unrestricted use. |
| Contingency funding plan | Agreed actions and responsibilities for a liquidity stress. |
| LCR | Liquidity Coverage Ratio, a regulatory measure intended to assess a bank’s ability to withstand a defined short-term stress period, where the rule applies. |
| NSFR | Net Stable Funding Ratio, a regulatory measure intended to encourage a more stable funding profile over a longer horizon, where the rule applies. |

Regulatory definitions, scope, calculations, and requirements depend on the jurisdiction and institution. A daily settlement forecast is an operational tool and should not be confused with these regulatory measures.

## 4. A basic operating cycle

```mermaid
flowchart TD
    A[Collect expected receipts and payments] --> B[Forecast by time, currency, and legal entity]
    B --> C[Compare needs with available resources]
    C --> D{Shortfall or stress?}
    D -->|No| E[Monitor and update forecast]
    D -->|Yes| F[Use approved funding actions]
    F --> G[Escalate under contingency plan]
    G --> H[Meet obligations where possible]
    H --> E
```

Forecasts should account for uncertainty, cut-off times, settlement calendars, expected but unconfirmed receipts, and operational dependencies. A resource is not available merely because it appears on a balance sheet: it may be pledged, restricted, in the wrong currency, held by another legal entity, or unavailable before a deadline.

## 5. Funding sources and trade-offs

Institutions may use cash balances, secured borrowing such as repo, committed credit facilities, or other approved sources. Each source has conditions: collateral eligibility, counterparty limits, documentation, notice periods, market availability, cost, and operational readiness.

A contingency plan should identify what can be used, who can authorize it, how quickly it can be accessed, and what happens if that source is unavailable. No funding source should be treated as certain under every stress scenario.

## 6. Client assets and protected cash

Client assets are not automatically a source of funding for the custodian. Whether assets may be pledged, transferred, or reused depends on the account structure, contract, applicable client-asset rules, and required permissions. A liquidity plan should distinguish the institution’s own resources from assets held for clients and include controls that prevent unauthorized use or commingling.

Specific client-money and reuse requirements vary by market and legal arrangement. They should be confirmed with the relevant legal, compliance, and treasury specialists rather than inferred from a general description.

## 7. Stress testing and contingency planning

Stress scenarios ask how cash needs and funding access might change under adverse conditions. Examples could include delayed receipts, a rise in margin requirements, reduced market liquidity, or a loss of access to a funding source. The scenarios and assumptions should reflect the institution’s business and applicable supervisory expectations.

A useful contingency plan defines warning indicators, decision owners, escalation routes, communications, available actions, and recovery steps. It should be reviewed and exercised periodically. A stress test is an estimate based on assumptions, not a guarantee that resources will be sufficient.

## 8. Custody example

A custodian expects several large securities settlements on the same day. Operations compares the payment schedule with confirmed cash balances and expected receipts by currency and account. A receipt is delayed, creating a projected shortfall. Treasury checks available institution-owned resources and approved funding facilities, while operations contacts the relevant participants and monitors the settlement deadline. If the shortfall may affect other obligations, the team escalates under its contingency plan. Client assets are handled only as the governing arrangements and rules permit.

The example is illustrative. Actual roles, funding arrangements, cut-off times, and regulatory requirements vary.

## 9. Common failure patterns

- **Overstated availability:** A forecast counts pledged, restricted, or unsettled assets as immediately usable cash.
- **Timing mismatch:** A receipt is expected before an outflow but arrives after the relevant cut-off.
- **Wrong currency or location:** Funds exist but cannot be used for the payment in time.
- **Concentration:** Several obligations rely on the same counterparty, market, or funding channel.
- **Stale assumptions:** Forecasts do not reflect changes in client behavior, market conditions, or settlement processes.
- **Untested backup:** A facility exists on paper but staff have not confirmed how to access it.
- **Client and own funds confused:** Systems or procedures fail to distinguish the institution’s resources from assets held for clients.

## 10. Practical questions

1. What obligations are due, when, and in which currency and legal entity?
2. Which receipts are confirmed, and which are only expected?
3. Which resources are truly available by the required time?
4. What conditions, approvals, or collateral apply to each funding source?
5. What warning indicators trigger escalation?
6. Which client assets or protected balances must be excluded or treated separately?
7. Who owns the response, and when was the contingency plan last exercised?

## 11. Relationship to nearby topics

- **Cash management:** Handles operational cash movements and balances; liquidity management also considers the institution’s broader ability to meet obligations.
- **Collateral management:** Collateral may support secured borrowing, subject to legal rights and operational readiness.
- **Settlement:** Settlement deadlines create specific payment and delivery needs.
- **Regulatory capital:** Capital and liquidity address different risks, though stress can affect both.

## 12. Further learning

For the Basel Committee standards, consult the current [Liquidity Coverage Ratio (LCR)](https://www.bis.org/committees/bcbs/basel-framework/standard/lcr) and [Net Stable Funding Ratio (NSFR)](https://www.bis.org/committees/bcbs/basel-framework/standard/nsf) chapters. National implementation and scope can differ, so check the rules for the relevant institution and jurisdiction.

## 13. Practice

Sketch a one-day cash forecast for a hypothetical custody service. Mark expected inflows, payment deadlines, currencies, and available funding. Then delay one receipt and identify the first warning, the team responsible, and the approved next step. Clearly exclude any client asset that is not available for the institution’s own use.

## Summary

Liquidity management helps an institution meet obligations on time by forecasting cash needs, checking genuinely available resources, preparing funding actions, and responding to stress. It includes operational settlement needs and wider funding and regulatory considerations. Good practice keeps client assets distinct, tests assumptions, and makes escalation and contingency actions clear.

---
**Status:** ☐ Not started · ☐ In progress · ☐ Reviewed
