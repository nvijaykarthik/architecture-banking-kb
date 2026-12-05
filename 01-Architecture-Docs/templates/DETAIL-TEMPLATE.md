# [C?-??] [Topic Name] — DETAIL
> **Category:** C? — {Category name} · **Difficulty:** ●/◑/○ · **Banking-relevant:** yes/no

> **Companion brief:** `[briefs/{file}.md](../briefs/{file}.md)`

> **Target reader:** enterprise architect who must *explain, justify, and defend* the topic — not just recite it.

---

## 1. Precise definition
_{Rigorous, unambiguous definition. Distinguish near-identical terms. Cite the exact authoritative source and edition when relying on a standards-body definition; do not invent clause numbers or requirements.}

## 2. Why it exists (problem it solves)
_{What architectural pain drove this? What would happen without it? Why did it emerge historically?}

## 3. Core concepts & vocabulary
| Term | Precise meaning |
|------|-----------------|
| {term} | {definition} |
| {term} | {definition} |

## 4. How it works (architecture / mechanism)
_{Step-by-step or structural explanation. Include how the parts connect.}

### 4.1 Diagrams
_{2–4 Mermaid diagrams. MANDATORY: use `classDef` color coding to separate critical / important / supporting elements. Different diagrams can use different color schemes to encode different "what matters" dimensions.}

**Diagram A — Core structure (highlight the load-bearing parts = amber, supporting = grey):**
```mermaid
graph TD
    classDef critical fill:#ffe66d,stroke:#b8860b,stroke-width:2px
    classDef decision fill:#a3e634,stroke:#3f6212,stroke-width:1px
    classDef context fill:#dfe6e9,stroke:#636e72
    Start:::context --> Core[Load-bearing component]:::critical --> Outcome:::decision
```

**Diagram B — Lifecycle / flow (highlight decision points = green, failures = red):**
```mermaid
flowchart LR
    classDef ok fill:#a7f3d0,stroke:#065f46
    classDef risk fill:#fecaca,stroke:#991b1b
    A:::ok --> B:::risk --> C[End]:::ok
```

## 5. Variants, options & trade-offs
_{For each alternative: pros, cons, when-to-use. Be explicit about which axis differs (cost vs latency vs coupling vs governance).}

| Variant | When to pick | When to avoid | Key trade-off axis |
|---------|--------------|---------------|--------------------|
| A | {case} | {case} | {axis} |
| B | {case} | {case} | {axis} |

## 6. Relationships to sibling topics
- **{sibling A}:** {how it's a prerequisite / consumer / alternative}
- **{sibling B}:** {same}
- **{sibling C}:** {same}

## 7. Banking / financial-services context 💳
_{Concrete application in banking. Explain the business reason. Mention legal, regulatory, or control requirements only when applicable to the stated jurisdiction and scope; distinguish a verified obligation from an architectural recommendation.}

## 8. Reference architecture / worked example
_{A small but realistic worked example: the problem, the decision, the resulting diagram, and the ADR you'd write.}

```mermaid
graph LR
    classDef service fill:#bfdbfe,stroke:#1e40af
    classDef data fill:#fde68a,stroke:#92400e
    classDef boundary fill:#f1f5f9,stroke:#475569,stroke-dasharray: 5
    Client:::service --> API[API Gateway]:::service
    API --> Svc1[Service 1]:::service
    API --> Svc2[Service 2]:::service
    Svc1 --> DB[(Datastore)]:::data
```

## 9. Maturity & adoption signals
- **Adopt when:** {org readiness}
- **Anti-signals (don't adopt yet):** {signals}
- **Common failure modes:** {top 3}

## 10. Common confusions — the "don't mix" list
| Often confused | Real distinction |
|----------------|------------------|
| {X} vs {Y} | {precise} |
| {Z} vs {W} | {precise} |

## 11. Tools & standards to know
- **Standards/Frameworks:** {TOGAF ADM phase, ISO 42010, IDEF, etc.}
- **Common tooling:** {Enterprise Architect, Sparx EA, Archi, Modelio, draw.io, Miro, Jira Align, Confluence, etc.}
- **Mandatory reading (if any):** {books, white papers, articles}

## 12. ADR template (ready to fill in)
```markdown
# ADR-XXX: <decision>
## Status
Accepted | Proposed | Deprecated
## Context
...
## Decision
...
## Consequences
- Positive ...
- Negative ...
- ...
## Alternatives considered
1. ...
2. ...
```

## 13. Practice — apply it
1. **Recall:** define in 2 min without notes.
2. **Model:** produce an ArchiMate/UML diagram from scratch.
3. **ADR:** write a decision doc applying it to the banking example in §7.
4. **Defend:** roleplay explaining to a non-technical CRO / CIO.

## 14. Summary (1 paragraph)
_{A closing paragraph you could literally read aloud at a board.}

---
**Status:** ☐ Not started · ☐ In progress · ✅ Covered · **Last updated:** _{date}_
