# [C9] Digital-asset custody — DETAIL

> **Category:** C9 Emerging & Systemic · **Difficulty:** ○ · **Banking-relevant:** yes / 💳
> **Companion brief:** `briefs/C9-01-digital-assets-custody.md`
>
> **Target reader:** An architect evaluating custody controls, records, and provider responsibilities for blockchain-based assets.

## 1. Definition

Digital-asset custody is a service that safeguards or controls digital assets, or the means of access to them, on behalf of a client, while maintaining records and providing agreed administration. For many blockchain assets, a private key or signing process authorises transactions. Custody therefore combines cryptographic controls with client agreements, legal rights, internal records, operations, and network monitoring. The exact service and legal classification depend on the asset, activity, provider, and jurisdiction.

## 2. Why it matters

Transactions may be irreversible after confirmation, and key loss or compromise can make assets inaccessible or allow unauthorised transfer. The bank also has to reconcile blockchain activity with its own client register. A blockchain address does not necessarily identify the client or explain the legal rights represented by a token. The operating model must connect technical control with legal and accounting records.

## 3. Core vocabulary

| Term | Meaning |
|---|---|
| Private key | Secret cryptographic material used to authorise transactions. |
| Wallet | Software or hardware that manages keys or signing requests and tracks addresses and transactions. |
| Hot wallet | A wallet whose signing workflow is connected to online systems for more frequent activity. |
| Cold storage | An approach that keeps signing capability offline or separated from ordinary online operations. |
| HSM | Hardware security module; a protected device for cryptographic operations and key management. |
| MPC | Multi-party computation; a set of cryptographic techniques that can distribute signing control without necessarily assembling the complete key in one place. |
| Multisignature | A protocol condition requiring signatures from multiple keys for a transaction. |
| Seed phrase | A human-readable representation from which some wallet keys can be derived; it requires strong protection. |
| On-chain record | Transaction or balance information written to a distributed ledger. |
| Client register | The custodian’s record of each client’s rights, holdings, and movements. |
| Proof of reserves | Evidence about assets held at a point in time; alone it does not establish complete liabilities, encumbrances, or solvency. |

## 4. How the service works

1. **Define the service and legal entity:** Identify which assets and networks are supported, what is held, who controls signing, and which client rights are recorded.
2. **Onboard the client and asset:** Verify the client, account, mandate, supported address and network, and any relevant restrictions.
3. **Create and protect signing authority:** Generate keys or key shares through a controlled process, separate duties, protect recovery material, and test backup procedures.
4. **Receive assets:** Validate the network and address, monitor confirmations, and credit the client register only under documented rules.
5. **Approve an instruction:** Authenticate the client, check permissions and limits, screen according to policy, and obtain required approvals.
6. **Sign and broadcast:** Use controlled signing infrastructure, retain approval evidence, and submit the transaction to the intended network.
7. **Monitor and reconcile:** Track transaction status, fees, confirmations, reorganisations where relevant, and any difference between on-chain balances and client entitlements.
8. **Recover or exit:** Maintain a tested process for key compromise, provider failure, network disruption, client transfer, and service closure.

```mermaid
flowchart LR
    Instruction[Client instruction] --> Validate[Validate identity, authority, asset, and address]
    Validate --> Approve[Apply limits and required approvals]
    Approve --> Sign[Protected signing process]
    Sign --> Broadcast[Broadcast to selected network]
    Broadcast --> Confirm[Monitor confirmation and fees]
    Confirm --> Reconcile[Update and reconcile client register]
    Reconcile --> Report[Report status to client]
    Recovery[Recovery and incident controls] --> Sign
    Recovery --> Reconcile
```

### Control areas

- Key generation, access, signing policy, recovery, rotation, and destruction.
- Separation of duties and approval thresholds.
- Address allow-lists and client confirmation for new destinations where appropriate.
- Network, token-contract, and chain-fork monitoring.
- Transaction limits, fee controls, screening, and incident escalation.
- Independent reconciliation between on-chain records and client-level entitlements.
- Provider due diligence, business continuity, exit, and return of assets or means of access.

## 5. Architecture choices and trade-offs

| Choice | Benefit | Concern |
|---|---|---|
| Online hot wallet | Faster operational access | Greater exposure to online compromise; needs strict limits and monitoring |
| Offline or cold signing | Reduces online exposure | Slower processing and more complex recovery and operations |
| Multisignature | Makes multiple keys necessary under the network protocol | Network and wallet support varies; key loss and recovery still need management |
| MPC | Can distribute signing authority and support flexible approval policies | Implementation, vendor dependency, and recovery design require careful review |
| In-house custody | More direct control over design and operations | Requires specialist skills, infrastructure, governance, and regulatory permissions where applicable |
| Third-party provider | May offer mature infrastructure and specialist operations | Adds outsourcing, concentration, legal, and exit dependencies |

No control pattern is universally safest. Evaluate threat model, supported network, transaction volume, recovery needs, client mandate, provider design, and legal arrangement.

## 6. Relationships to sibling topics

- **Account structure and client-asset rules:** Determine how client rights and assets are recorded and protected.
- **Digital-asset settlement:** Uses custody controls but is a separate process for exchanging assets and payment.
- **Reconciliation:** Compares blockchain activity with internal client records and expected movements.
- **Cyber and fraud risk:** Covers threats to credentials, approvals, key material, providers, and client channels.
- **Tokenised securities:** May involve both on-chain records and rights maintained by an issuer, registrar, or other legal system.

## 7. Banking and regulatory context

Regulatory treatment depends on jurisdiction, asset, provider, and exact service. In the EU, the Markets in Crypto-assets Regulation (MiCA), Article 75, sets requirements for crypto-asset service providers offering custody and administration, including client agreements, position records, custody policy, client statements, return arrangements, and segregation in specified circumstances. Read the rule and applicable national measures before designing a service; this summary is not a substitute for legal analysis.

Source: [Regulation (EU) 2023/1114, Article 75 — EUR-Lex](https://eur-lex.europa.eu/eli/reg/2023/1114/2024-01-09).

The bank should separately assess financial-crime, sanctions, privacy, operational-resilience, client-asset, outsourcing, and prudential requirements that apply to its role. Do not claim that a proof-of-reserves exercise, HSM, or third-party audit alone establishes legal ownership or insolvency protection.

## 8. Worked example

**Scenario:** A bank considers offering custody for a supported crypto-asset to institutional clients.

**Design questions:** Which legal entity provides the service? Does the bank hold the asset, control keys, or arrange a third party? How are client positions recorded? What happens if the network halts or reorganises? How are key recovery and service exit tested? How are liabilities reconciled to on-chain assets?

**Example decision:** Use a segregated client register linked to wallet and transaction records, a threshold signing policy with separated operators, daily reconciliation, independent monitoring, and tested recovery. Document the provider, legal, and operational assumptions. Do not make a client-asset protection claim until legal review confirms it.

**Decision record:**

```markdown
# ADR-DAC-01: Digital-asset custody control model
## Status
Proposed
## Context
The bank needs to determine whether it can support a defined asset and network safely and lawfully.
## Decision
Proceed only after legal classification, client-rights analysis, key-control design, reconciliation, incident response, and provider exit have been approved.
## Consequences
- The service has explicit scope and control ownership.
- Network or token changes require review before support is enabled.
- Client claims about segregation and recovery must match legal evidence.
## Alternatives considered
1. Use a specialist provider, subject to due diligence and oversight.
2. Do not offer the service until capability and permissions are established.
```

## 9. Adoption signals

- **Ready:** Legal entity and service scope are clear; key governance, client register, reconciliation, incident response, and recovery are tested.
- **Not ready:** Key ownership is unclear, client liabilities cannot be reconciled, or recovery depends on undocumented vendor actions.
- **Common failures:** Confusing keys with legal ownership, relying on a single operator, assuming cold storage is risk-free, and treating proof of reserves as a complete financial statement.

## 10. Common misunderstandings

| Misunderstanding | Correct explanation |
|---|---|
| “The custodian holds the key, so it owns the asset.” | Technical access and legal entitlement are separate questions. |
| “Cold storage means no cyber risk.” | Offline controls reduce some threats but introduce physical, insider, recovery, and process risks. |
| “MPC and multisignature are the same.” | They are different techniques and depend on protocol and implementation. |
| “Proof of reserves proves solvency.” | Asset evidence alone may not establish complete liabilities, claims, or encumbrances. |
| “Every token represents the same kind of right.” | Token rights depend on the asset, issuer, contract, and legal framework. |

## 11. Tools and standards

Evaluate key-management and signing technology, HSMs, MPC or multisignature implementation, blockchain analytics, transaction monitoring, and reconciliation tools against the bank’s threat model and architecture standards. Review cryptographic design and recovery independently. For regulatory scope, use current primary legislation and regulator guidance for the relevant jurisdiction.

## 12. Decision checklist

Record supported assets and networks, service legal entity, client rights, key control, approval policy, recovery, network monitoring, fees, reconciliation, provider dependencies, regulatory permissions, incident handling, asset return, and exit plan.

## 13. Practice

1. Explain the difference between control of a key and a client’s legal right.
2. Draw the approval and signing path for an outbound transfer.
3. Design a reconciliation between client entitlements and wallet balances.
4. Describe what evidence proof of reserves does and does not provide.

## Summary

Digital-asset custody links cryptographic signing controls with client rights, records, operations, and legal obligations. Good design protects signing authority, verifies instructions, monitors the network, reconciles client positions, and tests recovery. No single technology proves ownership, solvency, or regulatory compliance.

---

**Status:** ☐ Not started · ☐ In progress · ✅ Covered
*Last updated: 2026-11-30*
