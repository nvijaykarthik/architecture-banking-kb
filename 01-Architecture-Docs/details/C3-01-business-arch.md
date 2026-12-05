# [C3-01] Business Architecture — DETAIL

> **Category:** C3 — Architecture Domains · **Difficulty:** ● foundational · **Banking-relevant:** yes
> **Companion brief:** `[briefs/C3-01-business-arch.md](../briefs/C3-01-business-arch.md)`

## 1. Definition and scope

Business architecture is a business-oriented representation of an enterprise that connects strategy and operating capabilities to organizational change. Depending on the question, it may describe outcomes, capabilities, value streams, value propositions, information, organization, policies, and relationships among them. It is not one mandatory diagram or a replacement for process design.

## 2. Core concepts

| Concept | Meaning | Useful question |
|---|---|---|
| Outcome | Intended business result and measure | What should improve, for whom? |
| Capability | What the business must be able to do | What ability enables the outcome? |
| Value stream | End-to-end stages that deliver value | Where is value created or lost? |
| Process | Activities, decisions, and handoffs | How is work performed today? |
| Organization | Roles, units, and accountability | Who is accountable and who collaborates? |
| Business information | Concepts and facts needed to operate | Which definitions and owners matter? |

## 3. How to build a useful model

1. Name the decision the model will support and identify its stakeholders.
2. Start with strategy and measurable outcomes; separate outcomes from proposed solutions.
3. Define capabilities with stable, business-focused names and clear scope.
4. Map the relevant value stream and processes at the detail needed for the decision.
5. Connect capabilities to owners, information, policies, and applications where traceability adds value.
6. Validate terminology and relationships with business owners; record assumptions and disagreements.
7. Keep models versioned and update them when material operating changes occur.

```mermaid
flowchart TD
    classDef critical fill:#ffe66d,stroke:#b8860b,stroke-width:2px,color:#000
    classDef context fill:#dfe6e9,stroke:#636e72,color:#000
    classDef support fill:#a3e634,stroke:#3f6212,color:#000
    Strategy[Strategy and outcomes]:::critical --> Cap[Capabilities]:::support
    Cap --> VS[Value streams]:::context
    VS --> Process[Processes and controls]:::context
    Cap --> Info[Information and ownership]:::context
    Cap --> Apps[Applications and technology]:::context
    Feedback[Measures and feedback]:::support -.-> Strategy
```

## 4. Banking example

Suppose a bank wants to reduce payment exceptions. Define the outcome and baseline (for example, exception rate and resolution time). Map related capabilities—payment initiation, validation, clearing, settlement, exception management—and the value stream from instruction to confirmed settlement. Then identify handoffs, information definitions, control owners, and systems that contribute to exceptions. Avoid assuming a target percentage or a regulatory mandate without evidence from the bank's own data and control owners.

## 5. Trade-offs and pitfalls

- Capability maps can be stable across reorganizations, but capability boundaries still depend on purpose and stakeholder agreement.
- Too much detail makes maps expensive to maintain; too little detail hides ownership and investment choices.
- Capability heat maps are hypotheses until backed by outcome measures and evidence.
- A process is not automatically a value stream; a process describes work, while a value stream emphasizes end-to-end value delivery.
- Business architecture should not be used to justify a technology decision already made without validation.

## 6. Relationships to other topics

- **Data architecture:** clarifies business information concepts, ownership, and flows.
- **Application architecture:** identifies systems that enable capabilities and processes.
- **Portfolio management:** uses capability impact and outcome evidence to compare investment options.
- **Change management:** translates target changes into adoption, role, and operating-model work.

## 7. Practice

Choose a banking outcome, model its capabilities and value stream, and trace one capability to people, information, processes, applications, and a measurable result. Ask the business owner to validate every relationship.

## 8. Summary

Business architecture connects enterprise outcomes to the capabilities and operating structures that deliver them. Its value comes from making a decision clearer and traceable; models should remain proportionate, validated, and tied to evidence.

---
**Status:** ☐ Not started · **Last updated:** 2026-12-05
