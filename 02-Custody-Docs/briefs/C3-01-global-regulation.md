# [C3] Global custody regulation — BRIEF

> **Category:** C3 Regulatory, Risk & Compliance · **Difficulty:** ◑ · **Banking-relevant:** yes / 💳

> **In one sentence:** Custody regulation is a collection of jurisdiction-specific rules that apply to particular firms, assets, services, and client relationships.

> **Why this matters:** A system can support several markets, but the bank still needs to know which legal entity performs each service and which local rules apply to client assets, settlement, reporting, and resilience.

## Quick explanation

There is no single global custody rulebook. Requirements depend on the bank’s role, the asset and client type, where the service is provided, and which market infrastructure is involved. A regulation may govern a specific activity—such as a broker’s handling of customer property or the resilience of a financial entity—without defining every custody arrangement.

## Key terms

- **Jurisdiction:** The country or legal region whose rules may apply.
- **Regulated entity:** The legal company authorised or supervised for a particular activity.
- **Client-asset safeguarding:** Rules and controls for holding, recording, and protecting client money or securities.
- **Market infrastructure:** Systems such as a central securities depository or clearing house, subject to their own rules and oversight.
- **Applicability:** Whether a rule applies to this entity, service, client, and asset.

## Mental model

Start with the actual service and legal entity, then map the applicable rules and evidence. Do not begin with a list of acronyms and assume each applies to every custody service.

```mermaid
flowchart LR
    Service[Service and client] --> Entity[Legal entity and permissions]
    Entity --> Jurisdiction[Relevant jurisdiction]
    Asset[Asset and market] --> Rules[Applicable rules]
    Jurisdiction --> Rules
    Rules --> Controls[Controls and records]
    Controls --> Evidence[Reporting, audit, and oversight evidence]
```

## Examples of rule families

- US broker-dealer rules include customer-protection requirements for firms that carry customer cash and securities.
- EU rules include frameworks for fund depositaries, investment services, central securities depositories, derivatives, and digital operational resilience.
- The UK and Asia-Pacific each have separate national rules; requirements should be checked country by country.

## Common mix-ups

- **Regulator vs. regulation:** A regulator supervises or enforces; a regulation or rule sets requirements.
- **CSDR vs. EMIR:** CSDR covers central securities depositories and settlement discipline; EMIR covers derivatives-market obligations.
- **Global architecture vs. global rule:** A shared platform may be possible, but legal and operational controls still need local scope.

## Starting sources

- [SEC Rule 15c3-3 customer-protection guidance](https://www.sec.gov/about/divisions-offices/division-trading-markets/division-trading-markets-compliance-guides/guide-broker-dealer-registration)
- [EU UCITS Directive, Article 22](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:02009L0065-20260416)
- [CPMI-IOSCO Principles for Financial Market Infrastructures](https://www.bis.org/committees/cpmi/pfmi/overview)

**Status:** See the companion detail: `details/C3-01-global-regulation.md`.
