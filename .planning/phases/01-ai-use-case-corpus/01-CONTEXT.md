# Phase 01-ai-use-case-corpus Context

**Gathered:** 2026-12-18 — via `/skill:define` grilling

**GitHub parent:** #1
**Landing branch:** master (rebuilt this phase as the pattern-library branch, cut from `00-experiments`)
**Todos:** 01–02 (promoted by user request via /skill:define — source files remain in `todos/pending/`)

## Goal

Settle the documentation format for touchstone's AI-use-case corpus (OKF vs SKOS/SHACL) and document the four seed AI use cases in it.

## Decisions

| # | Question | Decision | Why | Issue |
|---|-----------------------------------|-------------------|---------------------------|
| 1 | Where does the corpus live in the repo? | master is restructured into flat top-level use-case folders — repo root holds one folder per use case, each with `readme.md` plus all its assets and supporting files | the repo root IS the corpus; one self-contained folder per use case, no container directory | #2 |
| 2 | Adopt OKF v0.3 as the corpus format, and what's the ruling on SKOS/SHACL? | Adopt OKF v0.3. SKOS/SHACL ruled out for now — they solve an RDF-graph problem this corpus doesn't have — with the door open to tack them on later (e.g. generated from the Markdown frontmatter) if a graph need ever emerges | todo 01 research: OKF is cat/diff/git-native and maps directly onto touchstone's stated needs; RDF tooling would be overkill | #3 |
| 3 | How deep do the four seed use-case docs go? | Reference depth — task, inputs (the assets), evaluation criteria, and OKF frontmatter: complete enough to launch and judge a harness run from the doc alone | the corpus must be immediately usable for testing — that's the phase goal | #4 |
| 4 | Branch/worktree naming for harness+model test runs? | `<tag>/<use-case>/<harness>/<model>`, worktree mirroring at `02-worktrees/<use-case>/<harness>/<model>` — one branch per (use case, harness, model) experiment; tag word still in brainstorm | nested by use case so `git branch` output groups experiments under what is being tested | #5 |
| 5 | How is the corpus branch built? | Branch off `00-experiments` and clear the sandbox files (`sandbox.ipynb`, `pyproject.toml`, `uv.lock`, `.python-version`), keeping the readme; the flat use-case folders are added on top | clean root matching the flat layout — the corpus inherits none of the old primary's clutter | #6 |
| 6 | Where does the corpus branch end up? | `master` becomes just the pattern library (corpus). Current master's shape is preserved as a **dev starter branch** for anyone replicating the setup; `progressedd` stays as the owner's personal version of that starter | separation of concerns: master = content for consumers; starter/progressedd = setup for replicators and the owner's workflow | #7 |
| 7 | Branch tag word for test runs? | `assay/` — the touchstone's own trade word for testing quality/purity | in-theme with the repo's name and metaphor; beats test/benchmark/gauntlet | #8 |
| 8 | What rides on the new master? | README (rewritten as the pattern-library intro) + LICENSE + `.gitignore` — nothing else | a public library declares its license; gitignore keeps junk out of branches cut from it; machinery stays on the starter line | #9 |
| 9 | Use-case folder naming? | Plain kebab-case slugs — `invoice-field-extraction/`, `csv-data-profiling/`, `rag-enterprise-knowledge/`, `fullstack-web-app/`; reading order comes from the README index, not folder numbers | clean root, no renumber churn on insertion | #10 |
| 10 | Name for the dev starter branch? | `00-dev-starter` — echoes the `00-experiments` numbered-branch style | matches the repo's existing branch-numbering language | #11 |
| 11 | Doc anatomy — body sections per use-case readme? | Fixed skeleton: Problem → Task → Inputs (assets + shapes) → Evaluation criteria; identical order across all use cases so docs compare side-by-side | a library's value is comparability; free-form bodies would erode it | #12 |
| 12 | Asset sourcing for the seed use cases? | Small synthetic assets authored this phase (sample invoices, messy CSV pair, small RAG corpus + wiki page); the fullstack-web-app use case grounds in a real project (decisions 13–14) | synthetic keeps the data-flavored use cases runnable and reproducible; the web-app task needs a real, meaty target | #13 |
| 13 | Which project grounds the fullstack-web-app use case? | **LAND.E** is the primary reference — a distilled `spec.md` written from it; NeuroNarrate noted as a sibling exemplar | LAND.E is public (safe to cite/clone) and finished with documented architecture; NeuroNarrate is the in-progress sibling | #14 |
| 14 | How does the spec become the test input, and what are the testing modes? | The distilled `spec.md` is the shared input. Three modes: **model-direct** (spec → model, judge the output), **harness-workflow** (build the project intentionally with shippEdd in the harness under test), and future **agent-mediated** (an LLM agent holding the spec context directs the model/harness). The readme's Evaluation section describes the modes | same spec exercises models and harnesses differently; agent-mediated is future work (todo 04) | #15 |
| 15 | Does this phase include mechanical OKF validation of the corpus docs? (settled post-research) | Ad-hoc only: run the OKF project's own single-file `validate.py` (PyYAML-only) during execute/verify against the corpus; nothing committed to the corpus branch | UC-01 keeps master machinery-free; the spec mandates no tooling; a committed validator has no home on the corpus branch | #16 |
| 16 | Mint a codebase-map remap requirement? (research flagged map-impact: planned) | Yes — REM-01 minted: `.planning/codebase/` reflects the re-architecture, every **Mapped:** date advances past 2026-12-18 before ship | decisions 1/5/6/8 rebuild master into the flat corpus, re-architecting what the map describes; /skill:review verifies the refresh at ship | #17 |
| 17 | Bundle granularity — one OKF bundle or one per use-case folder? (settled post-research) | One bundle at repo root: a minimal bundle-root `index.md` carries `okf_version: "0.3"`, title, description, license, and the four use-case links; use-case folders are subdirectories of the one bundle; each `readme.md` is a concept (ID = `<folder>/readme`) | the repo root IS the corpus (decision 1); one format declaration, no per-folder machinery; `index.md` is library content, not the machinery UC-01 excludes | #18 |

## Constraints

- Each use-case folder is self-contained: `readme.md` + all assets and supporting files live inside it
- The corpus branch is cut from `00-experiments` with the sandbox files cleared — no inherited clutter from the current primary
- `master` is just the pattern library — the workflow machinery (`.planning`, `.agents`, `.pi`, AGENTS.md, 02-worktrees) does NOT live on it; it stays on the dev starter / `progressedd` line
- The current master's shape (infra + shippEdd setup) must be preserved on the dev starter branch — nothing is lost in the rebuild

## Open questions

- Resolved by research (01-RESEARCH.md): OKF v0.3 frontmatter contract, concept-file mechanics, lightweight validation options, LAND.E provenance fields
- Settled post-research: validation approach (decision 15); remap row REM-01 minted (decision 16); bundle granularity (decision 17)
- none — frontier is clear
