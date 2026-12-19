# Requirements: touchstone

**Defined:** 2026-12-18

## v1 requirements (phase 01: ai-use-case-corpus)

| ID | Requirement | Phase | Status |
|-------|-------------------------------------------|---------|---------|
| UC-01 | master holds only the pattern library — the rewritten library README, LICENSE, `.gitignore`, and use-case folders; no sandbox files, no workflow machinery | 01-ai-use-case-corpus | Complete |
| UC-02 | the previous master's full shape (repo infra + shippEdd setup) is preserved on a branch named `00-dev-starter`, and `progressedd` remains the personal working line | 01-ai-use-case-corpus | Complete |
| UC-03 | the library root holds four self-contained use-case folders with kebab-case slugs — `invoice-field-extraction`, `csv-data-profiling`, `rag-enterprise-knowledge`, `fullstack-web-app` — each carrying its `readme.md` plus all assets and supporting files | 01-ai-use-case-corpus | Complete |
| UC-04 | every use-case `readme.md` carries OKF v0.3 frontmatter and follows the fixed skeleton Problem → Task → Inputs → Evaluation criteria | 01-ai-use-case-corpus | Complete |
| UC-05 | every seed doc reaches reference depth — task, inputs, and evaluation criteria are complete enough to launch and judge a harness run from the doc alone | 01-ai-use-case-corpus | Complete |
| UC-06 | the three data-flavored use cases ship small synthetic runnable assets — sample invoices, a messy CSV pair, and a small RAG corpus with a wiki page | 01-ai-use-case-corpus | Complete |
| UC-07 | `fullstack-web-app` ships a `spec.md` distilled from the public LAND.E repo (provenance linked), with NeuroNarrate noted as a sibling exemplar | 01-ai-use-case-corpus | Complete |
| UC-08 | the library README documents the assay convention — `assay/<use-case>/<harness>/<model>` branches with worktrees mirrored under `02-worktrees/<use-case>/<harness>/<model>` | 01-ai-use-case-corpus | Complete |
| UC-09 | the fullstack-web-app readme's evaluation section describes the three testing modes: model-direct, harness-workflow (via shippEdd), and future agent-mediated | 01-ai-use-case-corpus | Complete |
| REM-01 | Codebase map remap: `.planning/codebase/` reflects this phase's re-architecture — every **Mapped:** date advances past 2026-12-18 before ship | 01-ai-use-case-corpus | Complete |

## Deferred (v2+)

- <REQ-NN>: <requirement> — deferred because <reason>

## Out of scope

| Feature | Reason |
|--------------|--------------------------------------|
| <feature> | <why explicitly excluded> |

<!--
Conventions:
- Statuses: Pending → In progress → Complete | Blocked.
- IDs are <CAT>-<NN> (e.g. AUTH-01) once categories emerge; plain REQ-NN is fine to start.
- Every v1 requirement maps to exactly one phase; unmapped = roadmap gap.
- /skill:review verifies each requirement and flips its status to Complete.
-->
