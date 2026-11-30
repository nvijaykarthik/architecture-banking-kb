# [C9] Digital-asset custody — BRIEF

> **Category:** C9 Emerging & Systemic · **Difficulty:** ○ · **Banking-relevant:** yes / 💳

> **In one sentence:** Digital-asset custody combines records of a client’s rights with controls over the keys or other means used to access assets on a distributed ledger.

> **Why an architect or trainee should care:** A transaction signed with a private key may be difficult or impossible to reverse. The bank must control who can initiate and approve transactions, reconcile client records to the ledger, and understand the legal arrangement.

## Quick explanation

For many crypto-assets, control of a private key is needed to authorise an on-chain transfer. Custody may involve generating and protecting keys, approving transactions, monitoring the network, and maintaining a client-level register. Key control does not by itself prove legal ownership or guarantee that assets are recoverable if a provider fails. Tokenised securities can also have rights and records outside the blockchain.

## Key terms

- **Private key:** Secret cryptographic information used to authorise a transaction.
- **Hot wallet:** A wallet connected to online systems for more frequent transactions.
- **Cold storage:** A method that keeps signing capability offline or more isolated; the exact design varies.
- **MPC / multisignature:** Techniques that require multiple parties, devices, or key shares to approve a transaction.
- **On-chain / off-chain record:** Ledger activity visible on the blockchain / the custodian’s client and operations records.

## Mental model

Protect signing authority, verify the instruction, broadcast the transaction, monitor network confirmation, and reconcile the result to the client register. Keep legal rights, wallet control, network finality, and client accounting as separate questions.

```mermaid
flowchart LR
    Client[Authorised client instruction] --> Policy[Limits and approval policy]
    Policy --> Signing[Protected signing process]
    Signing --> Network[Distributed ledger]
    Network --> Monitor[Confirmation and monitoring]
    Monitor --> Reconcile[Reconcile client register]
    Reconcile --> Client
```

## Banking example

A client requests a token transfer. The bank checks the account mandate, destination address, asset, amount, and required approvals before signing. After broadcasting, it monitors confirmations and records the transaction result. The bank also explains which legal entity provides the service and what happens if keys, a provider, or the network becomes unavailable.

## Common mix-ups

- **Key custody vs. asset rights:** Controlling a key is a technical capability; the client’s legal rights depend on the agreement and law.
- **Proof of reserves vs. solvency:** Showing some wallet assets does not by itself prove all client liabilities or other obligations.
- **Tokenised asset vs. native crypto-asset:** A token may represent rights in an asset recorded elsewhere; the token and underlying asset need separate legal and operational analysis.

## Further reading

- [EU Markets in Crypto-assets Regulation, Article 75](https://eur-lex.europa.eu/eli/reg/2023/1114/2024-01-09) — requirements for crypto-asset service providers offering custody and administration in scope.

**Status:** See the companion detail: `details/C9-01-digital-assets-custody.md`.
