# [C6-07] Maintainability — DETAIL

> **Category:** C6 — Design Philosophy & Quality Attributes · **Difficulty:** ● foundational · **Banking-relevant:** yes
> **Companion brief:** `[briefs/C6-07-maintainability.md](../briefs/C6-07-maintainability.md)`

## 1. Definition

**Maintainability** is the degree to which a system can be analyzed, modified, tested, and evolved effectively. It is a quality of the system in context: team skills, tooling, documentation, deployment practices, and operational constraints affect how easy change is in practice.

## 2. Why it matters

Long-lived services must absorb new products, interfaces, controls, platforms, and operating needs. Poor maintainability increases change lead time and regression risk, makes specialist knowledge harder to replace, and can turn routine work into high-risk migration. Maintainability is not equivalent to newness or a particular programming language.

## 3. Related qualities and concepts

| Concept | Relationship |
|---|---|
| Modifiability | Effort and risk to make a specific change. |
| Modularity | Structure that helps isolate responsibilities and change impact. |
| Testability | Ability to verify behavior and detect regressions. |
| Understandability | How readily maintainers can form an accurate model of behavior. |
| Technical debt | A limitation that creates future change cost or constraint. |
| Operability | Ease of deploying, observing, diagnosing, and recovering the system. |

## 4. Design and operating practices

- Use boundaries aligned to cohesive responsibilities and stable contracts.
- Make dependencies explicit and limit unnecessary coupling.
- Preserve automated tests for business rules and integration contracts.
- Keep build, deployment, and rollback repeatable.
- Make runtime behavior observable with useful logs, metrics, and traces.
- Document consequential decisions, data assumptions, and operational procedures.
- Reduce unnecessary variation in platforms and libraries while allowing justified exceptions.
- Include maintenance work in roadmaps and measure outcomes rather than code volume.

```mermaid
flowchart LR
    classDef critical fill:#ffe66d,stroke:#b8860b,stroke-width:2px,color:#000
    classDef context fill:#dfe6e9,stroke:#636e72,color:#000
    classDef decision fill:#a3e634,stroke:#3f6212,color:#000
    Structure[Clear boundaries and contracts]:::critical --> Change[Small, localized changes]:::decision
    Tests[Automated verification]:::context --> Change
    Docs[Decision and operating knowledge]:::context --> Diagnose[Understand and diagnose]:::decision
    Observability[Runtime evidence]:::context --> Diagnose
    Change --> Feedback[Measure lead time and regressions]:::critical
    Diagnose --> Feedback
```

## 5. Measure maintainability carefully

Useful evidence includes change lead time, change failure rate, time to diagnose, test feedback time, defect escape rate, dependency age, and repeated manual work. Interpret metrics in context; lines of code, cyclomatic complexity, or a single score do not directly measure maintainability. Combine quantitative indicators with developer and operator feedback and actual change examples.

## 6. Banking example

A payments team needs to change a clearing rule. If the rule is buried in a large batch program with no regression tests and only one maintainer, the change has high delivery and continuity risk. Possible improvements include extracting the rule behind a well-tested interface, capturing examples from operations, and ensuring a second team member can deploy and support it. The design should preserve reconciliation and audit evidence during the transition.

## 7. Common pitfalls

- Applying broad refactoring without a tested business case or safe migration path.
- Replacing a stable system solely because it is old.
- Optimizing static-analysis scores while ignoring delivery and operational friction.
- Treating documentation as a substitute for tests or knowledge sharing.
- Creating abstractions that hide behavior and make debugging harder.
- Measuring “technical debt” without identifying concrete consequences.

## 8. Practice

Choose a service that is costly to change. Identify one representative change, trace the affected modules, tests, teams, and deployment steps, then propose one improvement and define how its effect will be measured.

## 9. Summary

Maintainability is the practical ability to understand, change, verify, and operate a system over time. Improve it through clear boundaries, feedback, tests, observable behavior, and retained knowledge; evaluate results through real change and support outcomes rather than one code metric.

---
**Status:** ☐ Not started · **Last updated:** 2026-12-05
