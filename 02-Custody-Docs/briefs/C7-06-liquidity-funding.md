# C7-06 Liquidity and funding — BRIEF

> **Category:** C7 — Risk & Control · **Audience:** New custody and banking professionals
> **Companion detail:** `details/C7-06-liquidity-funding.md`

## In one sentence

Liquidity management helps a financial institution have the cash and eligible assets it needs to meet payments and other obligations when they fall due.

## Why it matters

A custodian may need to make or receive payments, complete settlements, meet margin calls, and manage its own funding. Timing matters: an institution can have valuable assets and still lack cash in the right currency or place at the required time. Liquidity planning helps teams see expected inflows and outflows, prepare funding, and respond to stress.

## Key ideas

- **Cash flow:** Money expected to come in or go out over a period.
- **Liquidity need:** Cash or assets needed to meet an obligation on time.
- **Funding source:** A way to obtain cash, such as available cash balances, secured borrowing, or committed facilities.
- **Liquidity buffer:** Assets kept available to help meet unexpected outflows, subject to applicable requirements and internal policy.
- **Settlement funding:** Cash needed to complete a securities or payment transaction.
- **Liquidity stress test:** An exercise that estimates whether resources are sufficient under difficult conditions.
- **LCR / NSFR:** Basel liquidity measures that apply to in-scope banks under relevant rules; they are distinct from day-to-day settlement cash forecasts.

## Simple funding picture

```mermaid
flowchart LR
    A[Forecast payments and receipts] --> B[Compare needs with available resources]
    B --> C{Enough liquidity?}
    C -->|Yes| D[Meet obligations and monitor]
    C -->|No| E[Use approved funding or contingency actions]
    E --> D
    B --> F[Stress scenarios and escalation]
```

## Custody example

If expected settlement payments are higher than expected receipts, treasury and operations identify the shortfall and follow approved funding arrangements. They also check that funds are in the right currency, account, and place by the deadline. Client assets and cash must be handled according to the relevant account structure, contracts, and local rules; they should not be assumed available for the institution’s own funding.

## Remember

Liquidity management is broader than a single settlement or a collateral ledger. Funding access, asset eligibility, timing, currency, legal entity, client protections, and stress conditions all matter. LCR and NSFR do not guarantee that every payment can be made at every moment.

## Quick recall

Can you describe the expected cash need, available resources, deadline, backup action, and escalation path?

---
**Status:** ☐ Not started · ☐ In progress · ☐ Reviewed
