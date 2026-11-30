# C2-10 Collateral management — BRIEF

> **Category:** C2 — Core Business Flows · **Audience:** New custody and banking professionals
> **Companion detail:** `details/C2-10-collateral-management.md`

## In one sentence

Collateral management is the process of agreeing, valuing, tracking, and returning assets used to support a financial obligation.

## Why it matters

Banks and investment firms may need to provide assets to support borrowing, securities lending, derivatives, or clearing. The parties need to know which assets are eligible, how much they are worth for the agreement, where they are held, and when they can be returned. Poor records or unclear rights can create financial and client risks.

## Key ideas

- **Collateral:** Cash or other assets provided to reduce the risk that an obligation will not be met.
- **Pledging or posting:** Providing assets as security under an arrangement.
- **Valuation:** Estimating the current value of the assets for the arrangement.
- **Haircut:** A reduction applied to market value to allow for possible price changes or liquidation costs.
- **Margin call:** A request for more collateral or a return of excess collateral when agreed requirements are not met.
- **Reuse / rehypothecation:** Using collateral received from another party again, where the agreement and applicable rules allow it.
- **Release:** Returning collateral when it is no longer required, subject to the agreement and settlement process.

## A simple lifecycle

```mermaid
flowchart LR
    A[Agree terms and eligible assets] --> B[Provide collateral]
    B --> C[Value and monitor]
    C --> D{Enough collateral?}
    D -->|No| E[Request or provide more]
    E --> C
    D -->|Yes| F[Continue monitoring]
    F --> G[Return or release when due]
```

## Simple example

If an agreement requires $100 of collateral and applies a 10% haircut, an asset with a market value of $100 counts as $90 toward that requirement. The agreement may require more collateral. The haircut and eligible assets are set by the parties and may also be affected by applicable rules; 10% is only an illustration.

## Remember

Collateral is not automatically available for reuse just because a firm holds it. Rights, client consent where required, segregation, eligible use, and return obligations depend on the agreement and the law that applies.

## Quick recall

Can you explain what is pledged, how its usable value is determined, what triggers a margin call, and how it is returned?

---
**Status:** ☐ Not started · ☐ In progress · ☐ Reviewed
