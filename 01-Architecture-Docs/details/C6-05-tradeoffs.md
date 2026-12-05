# [C6-05] Architecture Trade-offs — DETAIL

> **Category:** C6 — Design Philosophy & Quality Attributes · **Difficulty:** ◑ core · **Banking-relevant:** yes
> **Companion brief:** `[briefs/C6-05-tradeoffs.md](../briefs/C6-05-tradeoffs.md)`

## 1. Definition

An architectural trade-off occurs when a design choice affects multiple goals or constraints and no feasible option is best on every relevant dimension. A choice may improve latency while increasing cost, or improve isolation while adding operational complexity. Not every decision has a meaningful trade-off; some options may simply be dominated.

## 2. Decision inputs

- Business outcomes and stakeholders affected.
- Functional requirements and quality attribute scenarios.
- Legal, security, data, operational, and delivery constraints.
- Feasible options, including the option to defer or retain the current design.
- Evidence from prototypes, measurements, incidents, contracts, or operational experience.
- Uncertainty, reversibility, dependencies, and the cost of changing later.

## 3. A practical comparison method

1. Frame the decision and scope; avoid comparing entire architectural styles when the decision concerns one boundary.
2. Agree criteria and relative importance with accountable stakeholders.
3. Define scenarios and measures for critical qualities.
4. Compare realistic options, including lifecycle and operating costs.
5. Identify dominated options, sensitivities, uncertainties, and residual risks.
6. Record the chosen option, rationale, consequences, owner, and review trigger.
7. Measure outcomes after implementation and revisit the decision when evidence changes.

```mermaid
flowchart TD
    classDef critical fill:#ffe66d,stroke:#b8860b,stroke-width:2px,color:#000
    classDef context fill:#dfe6e9,stroke:#636e72,color:#000
    classDef decision fill:#a3e634,stroke:#3f6212,color:#000
    Frame[Decision and scope]:::context --> Criteria[Goals, constraints, scenarios]:::critical
    Criteria --> Options[Feasible options and evidence]:::decision
    Options --> Compare[Benefits, costs, risks, uncertainty]:::critical
    Compare --> Choice[Decision with rationale]:::decision
    Choice --> Monitor[Measure consequences and trigger]:::context
    Monitor -.->|changed assumptions| Criteria
```

## 4. Using qualitative and quantitative analysis

Use quantitative measures where they are meaningful and supported by evidence. Examples include measured latency, capacity, recovery time, migration effort, or recurring operating cost. Qualitative ratings can help compare less measurable concerns but should define scale and confidence. Avoid false precision, unsupported estimates, and unweighted averages that hide a critical constraint.

For multiple objectives, a Pareto view can help identify options that are not dominated. It does not select the preferred option; stakeholder priorities, hard constraints, uncertainty, and risk appetite still determine the decision.

## 5. Banking example

A bank evaluates synchronous and asynchronous processing for payment status updates. Synchronous processing may provide immediate confirmation but couple the user journey to downstream availability. Asynchronous processing can isolate some failures but changes customer-visible status, reconciliation, and retry behavior. The team models timeout and duplicate-request scenarios, measures latency, and asks business and risk owners to define acceptable states. It records the option, residual risks, and conditions for revisiting the decision.

## 6. Common errors

- Treating one stakeholder's preference as the organization's requirement.
- Comparing unlike alternatives or omitting the current-state option.
- Assuming a technology automatically improves a quality attribute.
- Ignoring lifecycle, migration, operations, and exit costs.
- Hiding uncertainty behind precise-looking scores.
- Treating the Pareto frontier as a recommendation.
- Failing to measure whether the selected option produced the expected result.

## 7. Relationship to other practices

- **Quality attribute scenarios:** make desired behavior testable and comparable.
- **Architecture evaluation:** examines design risks and interactions among qualities.
- **ADRs:** preserve the decision and rationale.
- **Risk management:** analyzes uncertain events, impacts, controls, and acceptance authority.
- **Cost analysis:** estimates lifecycle costs using explicit assumptions.

## 8. Practice

Choose an architecture decision. Name three criteria, define one measurable scenario for each, compare at least two feasible options, identify uncertainty, and write a concise ADR with a review trigger.

## 9. Summary

Architecture trade-offs are explicit comparisons of feasible designs against business goals, constraints, and evidence. A sound decision makes consequences and uncertainty visible, assigns ownership, and checks the result after implementation.

---
**Status:** ☐ Not started · **Last updated:** 2026-12-05
