# [C4] Data mesh for custody analytics — BRIEF

> **Category:** C4 Technology & Data · **Difficulty:** ○ · **Banking-relevant:** yes / 💳

> **In one sentence:** A data mesh is an operating approach where business teams own and publish useful data products under shared bank-wide rules.

> **Why an architect or trainee should care:** Custody data is spread across accounts, positions, cash, events, and providers. A mesh can make trusted data easier to find and reuse, but it will fail if teams publish inconsistent definitions or ignore access, lineage, and quality.

## Quick definition

Instead of sending every data request to one central team, the team closest to a subject—such as positions or corporate actions—takes responsibility for a documented, supported data product. Shared platform and governance teams provide common tools and rules for access, quality, privacy, and lineage. A mesh is an organisational and design approach, not a specific database product.

## Key terms

- **Data product:** A maintained dataset or service with an owner, clear meaning, quality expectations, and known consumers.
- **Domain owner:** The team accountable for the meaning and quality of data in its business area.
- **Federated governance:** Shared rules applied consistently while domain teams manage their own products.
- **Lineage:** A record of where data came from and how it changed.

## Mental model

Think of teams as publishing maintained “data services” from their domains. Shared rules make products safe to discover and use; shared platform tooling helps teams publish them without each building everything from scratch.

```mermaid
flowchart LR
    Source[Custody source systems] --> Domain[Domain team owns positions product]
    Domain --> Product[Documented, quality-checked data product]
    Policy[Shared privacy and access rules] --> Product
    Platform[Shared data platform] --> Product
    Product --> Risk[Risk and control analytics]
    Product --> Client[Client and management reporting]
```

## Banking example

A positions data product publishes settled and pending quantities with definitions, timestamps, quality checks, and authorised access. Risk and reporting teams can reuse it without independently rebuilding position logic. The product owner remains responsible for correcting defects and communicating changes.

## Common mix-ups

- **Data mesh vs. data lake:** A lake is a storage pattern; mesh describes ownership and product responsibilities and may use many storage technologies.
- **Data product vs. raw table:** A product includes meaning, quality, support, and access controls.
- **Federated vs. no governance:** A mesh still needs common standards and oversight.

**Status:** See the companion detail: `details/C4-09-data-mesh.md`.
