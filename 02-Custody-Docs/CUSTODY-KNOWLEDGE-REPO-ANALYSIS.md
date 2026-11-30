# Custody Knowledge Repository — Coverage Analysis

**Review date:** 2026-11-30
**Scope:** Topic inventory in `briefs/` and `details/`, compared with `TASKS.md`, `topics.md`, `README.md`, and `LEARNING-PLAN.md`.

## Executive summary

The repository has a strong breadth-first outline. It already includes paired brief and detail files for **72 topics**, spanning Foundations through Emerging & Systemic. The current `TASKS.md` defines **92 topics**, so **20 planned topics have no brief or detail yet**. The most visible planned gaps are the advanced architecture/security topics and all ten C10 mastery-plan topics.

There were also tracking and consistency problems: the dashboard did not reflect the files on disk, some task-list filenames did not match the actual files, and `topics.md` describes an older taxonomy that differs substantially from `TASKS.md`. Two details (`C1-08` and `C2-08`) initially lacked Mermaid diagrams; both are now repaired.

**Overall assessment:** broad coverage is already present, but the catalog needs a source-of-truth cleanup and a small number of targeted additions before it can reliably show what is complete or missing. This is a topic-coverage review; it does not certify the accuracy or depth of every document.

## Inventory

| Check | Finding |
|---|---:|
| Brief files | 72 |
| Detail files | 72 |
| Topics with both files | 72 |
| Topics listed in `TASKS.md` | 92 |
| Listed topics with no pair of files | 20 |
| Detail files missing a Mermaid diagram after follow-up fixes | 0 |

The 72 existing brief filenames also have matching detail filenames. All 72 pairs now contain at least one Mermaid diagram in both files, meeting the repository's structural completion rule. Four C4 task paths have been aligned to the existing filenames.

## Planned topics still missing

These 20 entries appear in `TASKS.md` but have no brief or detail file:

| Area | Missing topics |
|---|---|
| C5 — Economics & Strategic Value | C5-07 Cost center vs. profit center; C5-08 Strategic investment decisions (build vs. buy, outsourcing, licensing) |
| C6 — Organization & Service | C6-07 Collaboration across bank functions; C6-08 Internal controls and audit / three lines of defense |
| C7 — Risk & Control | C7-07 Business continuity and disaster recovery; C7-08 Internal and external audits |
| C8 — Reference Architectures & Enterprise Patterns | C8-07 Security architecture for client assets; C8-08 Enterprise architecture interconnection and integration governance |
| C9 — Emerging & Systemic | C9-07 DLT / blockchain for settlement and custody; C9-08 Client experience, self-service, and portals |
| C10 — Your 2-Week Mastery Plan | C10-01 through C10-10: using the repo and time budget; weekly groups; core knowledge; red flags; meeting questions; milestones; practice; objective checklist; maturity self-score; sources and reading list |

The six C5–C9 additions are useful subjects. C10 is a different kind of content: these are learning aids rather than custody-domain topics. Keeping C10 as a separate learning track is reasonable, but its “covered” status should not be counted as document coverage until those files exist.

## Additional coverage gaps suggested by the topic catalog

These are not all absent concepts; some may be partially addressed across existing documents. They are topics that deserve an explicit home or a clearly stated section so a reader can find them:

1. **Client types and their distinct needs** — retail, wealth, asset managers, pension funds, insurers, sovereigns, and funds. `TASKS.md` lacks a dedicated client-segment topic, while the older `topics.md` includes one.
2. **Custody chain oversight and provider due diligence** — delegation, sub-custodian selection and monitoring, concentration risk, service exit, and asset-recovery planning. This could expand C8-05 and connect to C7-07 rather than become several overlapping topics.
3. **Asset servicing beyond corporate actions** — dividend and interest collection, tax relief/reclaims, income reconciliation, proxy processing, and client elections. These may sit across C2-08, C2-09, and C3-08; the catalog should state that coverage explicitly.
4. **Fund administration and transfer agency boundaries** — distinguish custody from fund accounting/NAV production and investor-register/transfer-agent services. Some boundary work is implied by C1-02, but the topic title does not promise these distinctions.
5. **Market infrastructure roles and lifecycle** — clearly distinguish broker, CCP, CSD, settlement system, custodian, and trade repository, including what each one does and does not do. This is scattered across the current list and more explicit in `topics.md`.
6. **Client-asset insolvency and recovery scenarios** — what records, reconciliations, legal opinions, and operational steps matter when a bank, sub-custodian, or depository fails. C3-02/C3-04/C8-05 could cover this, but it should be named as a learning outcome.
7. **Private markets and less liquid assets** — custody/record-keeping for private equity, real estate, fund interests, and assets that do not fit a standard CSD workflow. This appears in the older `topics.md` but not as a clear `TASKS.md` topic.
8. **Payments, FX, and income cash flows** — inbound/outbound cash, currency conversion, cut-offs, correspondent-bank dependencies, and payment exceptions. C2-06 covers cash management, but the older taxonomy points to a broader payment-flow topic.

I recommend first checking whether these belong inside existing detail documents. Add new IDs only for subjects that need independent learning objectives; otherwise add explicit sub-sections to avoid a larger, more repetitive catalog.

## Repository consistency issues

### 1. `TASKS.md` path mismatch (resolved)

The following task entries point to filenames that do not exist, despite a corresponding file with a different name being present:

| ID | `TASKS.md` expects | Existing brief and detail |
|---|---|---|
| C4-01 | `C4-01-custody-platform-landscape.md` | `C4-01-platform-landscape.md` |
| C4-02 | `C4-02-smart-custody-platform.md` | `C4-02-smart-custody-modernization.md` |
| C4-03 | `C4-03-data-model.md` | `C4-03-core-data-model.md` |
| C4-04 | `C4-04-reference-data.md` | `C4-04-reference-data-management.md` |

The task paths now point to the existing brief and detail filenames. Avoid keeping aliases or duplicate versions unless one is clearly marked as superseded.

### 2. Dashboard and row statuses (corrected for structural coverage)

- The dashboard says **C1: 8/8** and **C2: 12/12**, but C1 rows are marked `☐`; C1-01 is also marked `☐` even though its brief and detail exist.
- It says **C3–C9: 0 covered**, although paired files exist for all currently listed topics in those categories.
- It says **C10: 10/10**, but there are no `C10-*` files under either `briefs/` or `details/`.
- The total “covered” value and percentage do not follow the displayed category counts.
- `TASKS.md` says not to mark a topic covered until both files exist and each contains a Mermaid diagram. `details/C2-08-corporate-actions.md` has no Mermaid diagram, so its `✅` status should be reviewed against that rule.

The dashboard now reports 72 of 92 planned topic pairs (78%) as structurally covered, using the tracker’s stated rule. This means both files and diagrams exist; it does not certify that every claim has been fact-checked or every document has received an editorial review.

### 3. Three sources describe different catalogs

`TASKS.md` is framed as the current source of truth, but `topics.md` is a substantially different earlier outline with different category names and groupings. `LEARNING-PLAN.md` mostly points to IDs in the current taxonomy, so it is a useful companion, but it includes placeholder `example.com` references and a few study instructions that need review against the current learning sequence. Mark the older topic outline as historical or replace it with a mapping to `TASKS.md` so readers do not treat both lists as current.

`README.md` and both templates have been revised to reflect the repository layout and plain-language standards. The 13-section detail structure is now a guide rather than a claim that every existing file already conforms.

## Recommended next steps

1. **Resolve the additional topic gaps:** assign client segments, custody-chain oversight, asset-servicing scope, fund administration/transfer agency, insolvency recovery, private markets, and payment/FX flows to existing topics or add only the necessary new topics.
2. **Prioritize the six missing domain topics:** C5-07/08, C6-07/08, C7-07/08, C8-07/08, C9-07/08. Keep C6-08 and C7-08 distinct by focusing one on control ownership and the other on audit execution.
3. **Create or re-scope the C10 study materials:** these learning aids are currently listed as covered in the original dashboard but have no files; the corrected dashboard now shows 0/10.
4. **Mark `topics.md` historical or replace it with a mapping** to the canonical `TASKS.md` list. Review placeholder sources in `LEARNING-PLAN.md`.
5. **Continue the substantive editorial review:** structural coverage is not evidence that every legal claim, market fact, example, or architecture choice in the remaining topics is accurate or clear.

## Content review progress (2026-11-30)

The following pairs were rewritten or substantially corrected for plain-language explanation, removal of placeholders or unsupported claims, or correction of misleading statements: C1-01, C1-02, C1-08, C2-07, C2-08, C2-10, C3-01, C3-04, C4-02, C4-04, C4-05, C4-08, C4-09, C4-10, C5-01, C5-02, C5-03, C6-06, C7-02, C7-03, C7-06, C9-01, and C9-02. `README.md`, both templates, the learning-plan source links, and the legacy-topic notice were also revised. The remaining existing pairs have not yet received a full substantive editorial review.

A static scan also flagged claims that need source review before relying on them, including specific performance or loss figures and historical incidents in C8-02, C8-05, C8-06, and C9-03. The identified unsupported or misleading material in C2-10, C4-02, C4-04, C4-05, C7-02, and C7-06 was removed or rewritten in this editorial pass. This triage list is not a complete fact-check.

Regulatory, legal, market-specific, and financial statements should be checked against authoritative current sources before they are relied on. This review has already removed or qualified several unsupported claims, but it is not a certification of every document.

## Conclusion

The repository already has a substantial foundation: all 72 existing IDs have matching brief/detail pairs, and the tracker now reports their structural coverage accurately. Twenty planned topics still have no files, and several existing topics need substantive fact-checking and plain-language editing. Treat `TASKS.md` as the canonical list and continue the editorial pass before relying on the content as a complete reference.
