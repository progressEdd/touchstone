# Roadmap: touchstone

## Overview

Touchstone's journey: codify common AI use cases as a documented corpus, run them against different coding harnesses and models in isolated worktrees, and record the experiences so tool and model choices rest on evidence. The corpus is the foundation — every later run and comparison is grounded in it.

## Next up

**⏭️ 01-ai-use-case-corpus** — settle the corpus documentation format (OKF vs SKOS/SHACL) and document the four seed AI use cases.

## Phases

- [ ] **Phase 01: ai-use-case-corpus** — settle the corpus format and document the four seed AI use cases (from todos 01–02)

## Phase details

### Phase 01: ai-use-case-corpus

- **Goal:** Settle the documentation format for touchstone's AI-use-case corpus (OKF v0.3 vs SKOS/SHACL) and document the four seed use cases in it
- **Depends on:** nothing
- **Requirements:** UC-01 … UC-09, REM-01
- **Success criteria** (what must be TRUE):
  1. The corpus format decision (OKF in or out; SKOS/SHACL in or out) is recorded with rationale
  2. A single corpus directory holds one documented file per AI use case in the settled format
  3. All four seed use cases are documented: invoice field extraction, CSV data profiling/joins, RAG over enterprise knowledge, fullstack web app

Plans:
- [x] 01-01: rebuild the corpus root — 00-experiments base minus sandbox files, LICENSE + lean .gitignore, 00-dev-starter precheck
- [x] 01-02: invoice-field-extraction — OKF concept doc + three synthetic invoices + gold expected-fields.json
- [x] 01-03: csv-data-profiling — OKF concept doc + messy CSV pair (orders/customers) with enumerated gold quirks
- [x] 01-04: rag-enterprise-knowledge — OKF concept doc + four-doc KB corpus + wiki page + gold-sourced questions
- [x] 01-05: fullstack-web-app — OKF concept doc (three testing modes) + spec.md distilled from LAND.E with linked provenance
- [x] 01-06: library README rewrite (assay convention, format rationale) + bundle-root index.md (OKF v0.3) + ad-hoc validate.py pass
- [x] 01-07: REM-01 codebase-map remap — codebase-scan dispatch from the root checkout, all four **Mapped:** dates advance

## Progress

| Phase | Plans complete | Status | Completed |
|-------|----------------|--------|-----------|
| 01 `ai-use-case-corpus` | 0/0 | Defining | — |

<!--
Conventions:
- Integer phases (1, 2, 3) are planned work; decimal phases (2.1) are urgent insertions.
- Phase numbering never restarts; completed milestones collapse into <details> blocks.
- Only /skill:review (ship) ticks boxes or edits history here.
-->
