# [C3] SIPC protection — DETAIL

> **Category:** C3 Regulatory, Risk & Compliance · **Difficulty:** ◑ · **Banking-relevant:** yes / 💳
> **Companion brief:** `briefs/C3-04-sipc-protection.md`
>
> **Target reader:** An architect or banking professional who needs to explain the scope and limits of US brokerage customer protection.

## 1. Definition

The Securities Investor Protection Corporation (SIPC) is a US non-profit corporation established by federal law. In a qualifying failure of a SIPC-member broker-dealer, SIPC may ask a court to commence a liquidation proceeding and appoint a trustee to administer customer claims. The process is intended to return eligible customer cash and securities that are missing, subject to the Securities Investor Protection Act (SIPA) and statutory limits.

SIPC is not a bank deposit insurer, securities regulator, or guarantee against investment loss. The common protection limit is up to $500,000 per eligible customer, including a maximum of $250,000 for cash. Eligibility and claim treatment depend on the facts and law.

## 2. Why it exists

Customers may be unable to access cash or securities when a brokerage firm fails, especially if customer property is missing or records are incomplete. The SIPA process provides a legal mechanism to identify customer property, process eligible claims, and return or replace missing securities where possible. It does not guarantee that every customer will recover every amount or that a firm will remain open.

## 3. Core concepts

| Term | Meaning |
|---|---|
| SIPC member | A brokerage firm that is a SIPC member; membership and account location should be verified. |
| Customer | A person or entity that meets the SIPA legal definition for the proceeding. |
| Customer property | Property treated under SIPA as held for customers; allocation follows the statute and court process. |
| Net equity | A legal calculation used in a SIPA proceeding to determine customer claims; it is not simply the account’s latest market value. |
| Protection limit | The statutory cap of up to $500,000 per eligible customer, including up to $250,000 for cash, subject to claim rules. |
| Cash claim | Cash held for the purpose of purchasing securities may be treated differently from cash held for another purpose. |
| Market loss | A decline in the market value of an investment; SIPC does not protect against it. |
| SIPA proceeding | A court-supervised liquidation or direct payment process under SIPA. |

## 4. How it works

1. A SIPC-member brokerage firm fails or is unable to meet obligations to customers.
2. SIPC evaluates whether a SIPA proceeding is appropriate and may seek a court order for liquidation.
3. A trustee reviews the firm’s records, property, and customer claims.
4. Customers file claims according to the court’s instructions and deadlines.
5. Customer property is distributed under the statutory process. Where eligible customer securities are missing, the trustee may seek to purchase or replace them within the process and limits.
6. SIPC advances may be used where necessary and permitted, subject to the customer’s claim and statutory maximums.
7. Claims not satisfied through customer property or SIPC protection may have other legal treatment; they are not automatically covered.

```mermaid
flowchart LR
    Failure[Broker-dealer failure] --> Decision[SIPC and court process]
    Decision --> Trustee[Trustee reviews records and property]
    Trustee --> Claim[Customer files claim]
    Claim --> Eligibility[Determine customer status and claim]
    Eligibility --> Property[Distribute customer property]
    Eligibility --> Missing{Eligible property still missing?}
    Missing -->|Yes| SIPC[Apply SIPC protection and limits]
    Missing -->|No| Return[Return available property]
    SIPC --> Recovery[Return or replace eligible property where possible]
```

## 5. What is and is not protected

| Situation | General treatment |
|---|---|
| Missing securities at a qualifying SIPC-member brokerage proceeding | May be eligible for return or replacement, subject to SIPA, the customer’s claim, and limits. |
| Cash in a brokerage account for purchasing securities | May be eligible, subject to the cash sublimit and legal conditions. |
| Decline in the market price of securities | Not protected by SIPC. |
| Investment recommendation or performance promise | Not protected by SIPC. |
| Property at a firm that is not a SIPC member or not within the relevant account | May not be eligible; confirm the legal account relationship. |
| Commodities, futures, or other excluded products | Coverage is limited or unavailable depending on the product and statutory definition; check the current law and SIPC guidance. |
| Crypto-assets or digital-asset products | Do not assume protection. Eligibility depends on legal classification, account, and facts; consult current primary guidance. |

SIPC’s public guidance says it does not protect market losses and explains that its process is limited to eligible customer property at member brokerages. See [SIPC’s coverage overview](https://www.sipc.org/for-investors/what-sipc-protects) and the [SEC Investor Bulletin](https://www.investor.gov/introduction-investing/general-resources/news-alerts/alerts-bulletins/investor-bulletins/investor-bulletin-sipc-protection-part-1-sipc-basics).

## 6. Relationships to sibling topics

- **Client-asset rules:** Broker-dealer safeguarding and record requirements are separate from SIPC’s liquidation protection.
- **Bank deposit insurance:** FDIC protection applies to eligible deposits at insured banks; brokerage cash is not automatically an insured bank deposit.
- **Custody:** SIPC relates to qualifying brokerage customer property, not every service called custody.
- **Digital-asset custody:** Product classification and account relationship need specific legal analysis; do not infer SIPC coverage from a brokerage interface.
- **Business continuity:** A firm may continue operating, transfer accounts, or enter liquidation; SIPC is not a routine continuity service.

## 7. Banking context

Banks and broker-dealers should identify which legal entity holds each client asset, where the account is booked, whether that entity is a SIPC member, and which customer disclosures apply. Client materials should distinguish brokerage assets, bank deposits, and products outside SIPC scope. System tagging may support accurate reporting, but the legal classification must be approved and maintained by legal and compliance teams.

SIPC should not be described as an “insurance backstop” without explaining its limited statutory process and eligibility. It is also inaccurate to equate SIPC protection with customer-asset segregation or say SIPC is a first-loss insurer.

## 8. Worked example

**Hypothetical:** A client has securities and cash in an account at a SIPC-member broker-dealer. The firm enters a SIPA proceeding and the trustee finds some securities and cash are missing.

**What to explain:** The trustee determines the customer’s claim under SIPA. The $500,000 limit, including the $250,000 cash sublimit, may apply to eligible claims; it is not a blanket limit on the market value of all investments in every circumstance. Securities that are present may be returned through the proceeding; missing eligible securities may be treated under the statutory process. If the securities merely lost value before the firm failed, SIPC does not reimburse the loss.

**Decision record:**

```markdown
# ADR-SIPC-01: Brokerage protection disclosure data
## Status
Proposed
## Context
Client reporting must distinguish brokerage property from bank deposits and products with different protection regimes.
## Decision
Maintain legal-entity, account-location, product-classification, and membership data with approved client disclosure language.
## Consequences
- Reports can avoid overstating protection.
- Product classification changes require legal review and controlled updates.
- Client-facing materials must explain eligibility and limits.
## Alternatives considered
1. Apply one “insured” flag to every account; rejected because protections are not interchangeable.
```

## 9. Adoption signals

- **Ready:** The firm can identify member status, account location, product type, client disclosure, and claim-record responsibilities.
- **Not ready:** Products are labelled “protected” without a legal basis, or cash and securities are conflated with bank deposits.
- **Common failures:** Calling SIPC an insurer of investment value, treating membership as coverage of every affiliate, and implying that segregation and SIPC are the same protection.

## 10. Common misunderstandings

| Misunderstanding | Correct explanation |
|---|---|
| “SIPC guarantees the account balance.” | It is a limited legal protection process for eligible customer property in a qualifying proceeding. |
| “SIPC protects against market loss.” | It does not protect against a decline in investment value. |
| “SIPC is the securities regulator.” | SEC and FINRA have regulatory roles; SIPC’s role is different. |
| “Brokerage cash is the same as a bank deposit.” | Account type, legal entity, and purpose determine which protection regime may apply. |
| “A SIPC member’s affiliate account is automatically covered.” | Account location and legal customer relationship matter. |

## 11. Sources and standards

- [SIPC — What SIPC Protects](https://www.sipc.org/for-investors/what-sipc-protects)
- [SEC Investor Bulletin — SIPC Protection: Basics](https://www.investor.gov/introduction-investing/general-resources/news-alerts/alerts-bulletins/investor-bulletins/investor-bulletin-sipc-protection-part-1-sipc-basics)
- Securities Investor Protection Act and applicable SEC rules; use current primary texts for legal analysis.

## 12. Decision checklist

Identify the legal entity and account location, membership, client and product eligibility, protection limits, cash purpose, disclosures, source of classification, review owner, and process for updating client records.

## 13. Practice

1. Explain SIPC protection without calling it a guarantee or investment insurance.
2. Compare SIPC and FDIC by protected entity, product, and failure scenario.
3. Identify what an architect must know before showing a protection label in a client portal.
4. Explain why account location matters when a broker has multiple affiliates.

## Summary

SIPC is a limited US legal protection process for eligible customer property at a failed member brokerage. It may help return or replace missing cash and securities within statutory limits, but it does not cover investment performance. Accurate architecture and client communication depend on the legal entity, account, asset type, and customer claim.

---

**Status:** ☐ Not started · ☐ In progress · ✅ Covered
*Last updated: 2026-11-30*
