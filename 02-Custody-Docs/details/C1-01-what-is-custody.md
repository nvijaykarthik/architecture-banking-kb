# [C1] What is custody? — DETAIL

> **Category:** C1 Foundations · **Difficulty:** ● · **Banking-relevant:** yes / 💳
> **Companion brief:** `briefs/C1-01-what-is-custody.md`
>
> **Target reader:** An enterprise architect who needs to explain how custody works, what can go wrong, and what systems and teams need to coordinate.

## 1. The idea in plain language

Custody is the set of services and controls used to keep track of financial assets held for a client. Depending on the asset and market, this can include holding the asset, maintaining account records, passing instructions, collecting income, processing corporate events, and helping the client exercise rights.

Most shares and bonds are electronic. They move through a chain of records involving the client’s bank, one or more custodians, and market infrastructure such as a central securities depository. The custodian is responsible for its part of that chain; it does not necessarily appear as the owner in the company’s own register. Legal ownership, client rights, and insolvency protection depend on the account structure and the law that applies.

Custody is generally separate from deciding how to invest. A custodian may act on valid instructions, but an investment manager or client normally chooses the investments.

## 2. Why custody exists

Electronic markets make it possible to buy and sell investments quickly, but they also mean that ownership is represented through records held by several organisations. Custody helps answer practical questions such as: What does the client hold? Where is it recorded? Who should receive a payment? Which instruction is authorised?

Custody processes and controls help to:

- Keep accurate records and identify which assets belong to which client or fund.
- Pass holdings and instructions through the custody chain.
- Collect and distribute dividends, interest, and redemption proceeds.
- Inform clients about events and record their choices where a choice is required.
- Compare records between firms and investigate differences.
- Apply account segregation and other safeguards required by the relevant rules and agreements.

These controls reduce risk, but do not make loss or delay impossible. A firm can fail, records can disagree, and local insolvency rules can affect how quickly assets are returned. Reconciliation, clear responsibilities, and tested recovery procedures matter.

## 3. Important terms

| Term | Plain-language meaning |
|---|---|
| Custodian | A firm that keeps or administers assets and related records for a client. It may use other firms in the custody chain. |
| Legal title / registered holder | The person or organisation named in a legally relevant register or account. The name shown depends on the market and holding arrangement. |
| Beneficial owner | The client or fund entitled to the investment’s economic benefits or other rights under the applicable law and account terms. |
| Segregated account | An account that records a client’s or fund’s assets separately from other holdings. What that separation protects depends on law and account design. |
| Omnibus account | A shared account holding assets for several clients. The intermediary maintains detailed records that allocate each client’s share. |
| Corporate action | An event affecting an investment, such as a dividend, share split, rights offer, or takeover. |
| Reconciliation | Comparing two sets of records, for example the bank’s record and its custodian’s record, and resolving any mismatch. |
| Securities lending / reuse | Lending or otherwise using securities, often to earn a fee or provide collateral. This requires the relevant authority and can create additional risks for the client. |
| Lien or set-off right | A legal or contractual right that may allow a firm to retain assets or apply them against an unpaid debt. Whether it applies to client assets depends on the agreement and governing law. |

## 4. How a custody service works

The precise steps vary by asset and market, but a common flow looks like this:

1. **Open the account and agree responsibilities.** The client, bank, and any downstream custodian establish the account structure, permissions, markets, and reporting needs.
2. **Record a purchase or transfer.** After a trade settles or an asset is transferred, each relevant firm updates its records.
3. **Compare records.** The bank compares its books with records received from its custodian or market provider. Differences are investigated and corrected.
4. **Process payments and events.** The custody chain passes along dividends, interest, redemptions, tax information, and notices of events. If the client must choose an option, the instruction needs to reach the relevant deadline.
5. **Report to the client.** The bank provides statements and transaction information, using reconciled data and explaining relevant delays or exceptions.

### Core flow

```mermaid
flowchart LR
    Client[Client or fund] --> Bank[Bank records and servicing]
    Bank <-->|positions, instructions, confirmations| Custodian[Custodian]
    Custodian <-->|holdings and settlement records| Market[Depository or market infrastructure]
    Market -->|income or event proceeds| Custodian
    Custodian -->|confirmed information and payments| Bank
    Bank -->|statement, cash, or choice request| Client
```

### Example: a dividend

1. A company declares a dividend on a share.
2. The event information moves through the market and custody chain.
3. Each firm checks the holdings and payment details it has recorded.
4. Any tax treatment is applied according to the investor’s status, market rules, and available documentation.
5. The net amount is passed to the client’s account and shown in the client’s records.

If one firm has the wrong position, tax status, or payment instruction, the amount may be wrong or late. Reconciliation and clear exception handling help identify the cause.

## 5. What the architecture needs to make clear

For each asset class and market, document:

- Which system is the bank’s authoritative record of the client’s position?
- Which external firm or market account holds or records the asset?
- How are client instructions authenticated, approved, and sent?
- How are daily positions, transactions, and cash compared across firms?
- Who investigates breaks, how quickly, and how are unresolved breaks escalated?
- Which system calculates and reports income, tax, fees, and corporate-action entitlements?
- How are client statements corrected when upstream information changes?
- What happens if a provider is unavailable or insolvent?

The bank’s client ledger, investment manager’s portfolio system, custodian’s records, and depository records serve different purposes. They should be linked by identifiers, timestamps, clear ownership, and reconciliation controls. A client statement should not silently treat an unconfirmed external record as final.

## 6. Common operating choices and trade-offs

| Choice | What it means | Main benefit | Main concern |
|---|---|---|---|
| Individual / segregated account | The account identifies one client or fund separately at a particular point in the custody chain. | Easier identification and reporting at that level. | May cost more; legal protection still depends on the arrangement and local law. |
| Omnibus account | One account contains holdings for multiple clients, with the provider maintaining the client-level breakdown in its own books. | Can be efficient and lower cost. | A mismatch in the provider’s client-level records can make allocation harder to resolve. |
| Use an external custodian | The bank contracts another firm to hold or administer assets in some markets. | Access to local markets and specialist operations. | Adds provider, country, and reconciliation dependencies. |
| Direct market access | The bank connects directly to market infrastructure where it is eligible. | More direct control over the connection and records. | Requires membership, operational capability, and market-specific controls. |
| Securities lending or reuse | Client securities are lent or used under an authorised arrangement. | May generate additional income or support financing. | Adds counterparty, liquidity, legal, and operational risk; client permission and applicable rules matter. |

These are design choices, not universal recommendations. Legal, compliance, operations, product, and technology teams should assess them for the relevant jurisdiction and client type.

## 7. How custody relates to nearby services

- **Investment management:** The manager decides what to buy, hold, or sell within its mandate. Custody records and services the resulting holdings.
- **Trading:** A broker or trading desk arranges a purchase or sale. Custody maintains records around the holding.
- **Clearing and settlement:** Clearing determines obligations after a trade; settlement completes the exchange of cash and securities. Custody supports the holding before and after settlement.
- **Prime brokerage:** A package of services for investment firms that may include custody, financing, securities lending, and trade support.
- **Depository:** Market infrastructure that holds or records securities and supports transfers. A bank may access it directly or through another custodian.

## 8. A worked architecture example

**Scenario:** A wealth bank wants to offer clients access to shares in several foreign markets through an external custodian.

**Design questions:**

1. What is the bank’s client-level record, and who owns its accuracy?
2. Does the external custodian use individual or pooled market accounts?
3. How often are positions and cash compared, and what tolerance triggers investigation?
4. How are dividends, tax details, and corporate-action choices passed to clients?
5. What is the fallback if a market or custodian connection is unavailable?

**Example decision record:**

```markdown
# ADR-01: Foreign-share custody service
## Status
Proposed
## Context
The bank needs to offer foreign shares while keeping a clear client-level record and a controlled process for payments and corporate actions.
## Decision
Use an approved external custodian for market access. Keep the bank's client position ledger as the source for client statements, reconciled against the custodian's records.
## Consequences
- The bank gains access to markets supported by the custodian.
- The bank must monitor the provider and reconcile positions, cash, and events.
- Client rights and asset protections must be documented for each account structure and jurisdiction.
- A service outage or unresolved record difference can delay client reporting or payments.
## Alternatives considered
1. Direct access to each market, subject to eligibility and operating capability.
2. A different external provider, compared on coverage, controls, cost, and recovery arrangements.
```

## 9. Risks and useful controls

| Risk | Example control |
|---|---|
| Position mismatch | Regular automated reconciliation, clear break ownership, ageing reports, and escalation deadlines. |
| Late or incorrect income | Validate event data, compare expected and received cash, and track unresolved payment exceptions. |
| Missed client election | Capture deadlines, send clear notices, record client choices, and monitor whether instructions were accepted. |
| Unauthorised instruction | Strong authentication, role-based approval, limits, and an auditable instruction history. |
| Provider outage or failure | Due diligence, service monitoring, tested continuity plans, and a documented asset-recovery process. |
| Misunderstood client protection | Explain account structure, use of third parties, any asset reuse, and relevant jurisdiction-specific risks in client materials. |

## 10. Common misunderstandings

| Misunderstanding | Better explanation |
|---|---|
| “The custodian always owns the securities.” | The name in the relevant records varies. A custodian may hold records or assets for a client without being the beneficial owner. The legal position depends on the market and arrangement. |
| “Segregated means risk-free.” | Separate records can help identify assets, but do not remove operational, provider, or legal risk. |
| “Omnibus means no client-level records.” | The shared account is at one level of the chain; the intermediary still needs records showing each client’s share. |
| “Custody includes investment decisions.” | Choosing investments is normally the client’s or investment manager’s role. |
| “Settlement and custody are the same.” | Settlement completes a trade; custody records and services the resulting holding over time. |
| “A custodian can freely lend client assets.” | Lending or reuse depends on the applicable rules, account terms, and required client authority. |

## 11. Regulation and standards: how to use them

Custody rules differ by jurisdiction, client type, asset, and service. Avoid treating one rulebook as universal. For a real design, confirm the current local requirements with legal and compliance specialists.

- In the **EU**, the UCITS framework describes depositary safekeeping, segregation, and ownership-record duties for UCITS funds. MiFID-related rules require relevant information to be given to clients when client instruments are held by third parties or in omnibus accounts.
- **ISO 20022** provides financial messaging standards used in some market processes. It helps systems exchange structured information; it does not itself define who owns an asset or how insolvency protection works.
- Market and industry practices (including corporate-action and settlement messaging) vary. Confirm the specific market’s rules and the provider’s supported message formats before designing interfaces.

Useful starting points:

- [UCITS Directive, Article 22 — EUR-Lex](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:02009L0065-20260416)
- [Commission Delegated Regulation (EU) 2017/565, Article 49 — EUR-Lex](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:02017R0565-20220802)

## 12. Practice

1. Explain custody to a client using the example of a dividend passing through several firms.
2. Draw the record chain for one market and label which system owns each record.
3. Describe how the bank finds and resolves a position mismatch.
4. Compare individual and omnibus accounts for a proposed service, including legal and operational questions.
5. Explain why custody does not mean the custodian chooses the client’s investments.

## Summary

Custody helps clients and institutions keep track of investments and handle the payments and events linked to them. It often involves several firms and record systems. Good architecture makes responsibilities, client instructions, reconciliations, and exception handling clear. The exact ownership rights and protections depend on the market, account structure, and applicable law.

---

**Status:** ✅ Covered
*Last updated: 2026-11-24*
