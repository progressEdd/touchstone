# Architecture

**Mapped:** 2026-12-19

## Shape

A **branch-partitioned pattern library**: the repo's product (the corpus) and its workflow machinery live on different branches of one git history, with experiments isolated in worktrees under `02-worktrees/`. Branch topology:

- `master` — the pattern library (corpus) ONLY: library `README.md`, `LICENSE` (GPL-2.0), a lean `.gitignore`, bundle-root `index.md`, and four flat top-level use-case folders. No workflow machinery, no sandbox files, no executable code.
- `00-dev-starter` — the starter line: the full repo-infra + shippEdd-setup shape (the pre-corpus master content) for replicators; a snapshot, not advanced by day-to-day work.
- `progressedd` — the owner's personal working line and the planning branch: `.planning/`, `.agents/`, `.pi/`, `.foam/`, `AGENTS.md`, `02-worktrees/README.md`, `00-dev-log/`, `00-supporting-files/`, `01-dev-onboarding/` (submodule) all live here; docs-side shippEdd commits land on it. This checkout, and the home of this map.
- `00-experiments`, `vibe-coding` — pattern branches (unchanged); `00-experiments` is checked out as a worktree at `02-worktrees/00-experiments/` (the uv/Python sandbox), `vibe-coding`'s worktree is not currently checked out.
- `shippedd/implement/phase-01-ai-use-case-corpus` — the phase-01 implementation branch; its head is the corpus-content ground truth (`git show refs/heads/shippedd/implement/phase-01-ai-use-case-corpus:<path>`), checked out at `02-worktrees/shippedd/implement/phase-01-ai-use-case-corpus/`.
- `assay/<use-case>/<harness>/<model>` — one branch per assay (test run of one use case against one harness and model), cut from `master`, worktree mirrored at `02-worktrees/<use-case>/<harness>/<model>`.

The corpus is ONE OKF v0.3 bundle rooted at the repo root: `index.md` declares the bundle (`okf_version: "0.3"`, title, description, license) and links the four use cases; each `readme.md` is a concept (ID `<folder>/readme`).

## Key directories

On `master` (the corpus — its complete tracked tree):
- `README.md` — library intro: what the corpus is, reading-order table of the four use cases, the assay convention, format rationale (OKF, SKOS/SHACL ruled out), license.
- `LICENSE` — GPL-2.0.
- `.gitignore` — lean: `02-worktrees/`, `.env`/`.env.*`, OS junk (`.DS_Store`, `Thumbs.db`), editor junk (`.idea/`, `.vscode/`, `*.swp`). The generic Python gitignore does not ride on this branch.
- `index.md` — OKF v0.3 bundle root with the four use-case links.
- `invoice-field-extraction/` — `readme.md` + `assets/invoices/invoice-alpha.txt`, `invoice-beta.txt`, `invoice-gamma.txt` (synthetic invoices) + `assets/expected-fields.json` (target schema + gold extraction).
- `csv-data-profiling/` — `readme.md` + `assets/orders.csv` + `assets/customers.csv` (deliberately messy pair).
- `rag-enterprise-knowledge/` — `readme.md` + `assets/kb/` (four policy/checklist docs) + `assets/wiki/eng-team-charter.md` + `assets/questions.md` (six gold-sourced evaluation questions).
- `fullstack-web-app/` — `readme.md` (three testing modes) + `spec.md` (distilled from LAND.E; OKF `type: Reference` concept with `sources` provenance).
- **Absent by design**: `.planning/`, `.agents/`, `.pi/`, `.foam/`, `AGENTS.md`, `.gitmodules`, `00-dev-log/`, `00-supporting-files/`, `01-dev-onboarding/`, `02-worktrees/README.md`, sandbox files, and any executable code or build/test tooling.

On `progressedd` (the planning line — this checkout):
- `.planning/` — shippEdd state dir, tracked: `STATE.md` (frontmatter `next_action`/`progress` is the machine-read surface), `ROADMAP.md`, `REQUIREMENTS.md`, `config.json`, `codebase/*.md` (this map), `phases/01-ai-use-case-corpus/` (CONTEXT, RESEARCH, per-plan PLAN/SUMMARY artifacts), `todos/pending/`.
- `.agents/skills/shippEdd/` — shippEdd skills git subtree (personas, templates, prompts, scripts, SKILL.md files).
- `.pi/` — pi harness config: `agents/*.md` personas, `planning.json` model tiers; `.pi/git/` and `.pi/settings.json` are untracked.
- `.foam/` — Foam note templates feeding `00-dev-log/` daily notes.
- `00-dev-log/`, `00-supporting-files/`, `01-dev-onboarding/` — dev log, shared experiment data + env sample, and the onboarding submodule (not initialized).
- `02-worktrees/` — worktree and run home; only `README.md` is tracked on this line. Registered worktrees: `02-worktrees/00-experiments/` (Python sandbox) and `02-worktrees/shippedd/implement/phase-01-ai-use-case-corpus/` (the landing branch). Run dirs (not git worktrees): `02-worktrees/01-ai-use-case-corpus/01-0N/` (per-plan dispatch homes) and `02-worktrees/codebase-scan*/` (scan runs).
- `README.md`, `AGENTS.md`, `LICENSE`, `.gitignore` (generic Python boilerplate), `.gitmodules` — starter-line chrome.

## Data flow

One assay — the corpus's reason to exist — traced entry → exit:

1. **Entry:** a consumer picks a use case from `index.md` or the `README.md` reading-order table and opens its concept, e.g. `invoice-field-extraction/readme.md`.
2. **Setup:** cut the assay branch + worktree from `master`: `git worktree add 02-worktrees/<use-case>/<harness>/<model> -b assay/<use-case>/<harness>/<model> master`.
3. **Run:** the harness/model executes the readme's **Task** section using only that folder's **Inputs** (e.g. the three invoices plus the schema in `assets/expected-fields.json`).
4. **Output artifact:** whatever the Task names — one JSON object per invoice keyed by filename; a profile/join/cleaning plan; cited answers; the built app plus build log — produced inside the assay worktree, on the assay branch.
5. **Exit:** the artifact is judged against the readme's **Evaluation criteria** (gold values in `invoice-field-extraction/assets/expected-fields.json`, gold sources in `rag-enterprise-knowledge/assets/questions.md`, `fullstack-web-app/spec.md`'s acceptance criteria). Assay work stays on its `assay/` branch; assays are compared through the use-case docs' evaluation criteria.

The second flow is the shippEdd planning loop, entirely on `progressedd`: `STATE.md` frontmatter `next_action` → skill command (`/skill:define` → `/skill:implement` → `/skill:review`) → persona agent dispatched (run dirs under `02-worktrees/`) → artifacts written back into `.planning/`.

## Where to add new code

- **A new AI use case (corpus content)** — a new flat kebab-case folder on `master`: `<slug>/readme.md` (OKF v0.3 concept frontmatter, ID `<slug>/readme`, fixed skeleton Problem → Task → Inputs → Evaluation criteria) plus every asset under `<slug>/assets/`; link it from `index.md` and `README.md`. Nothing else rides on `master`.
- **A new assay (test run)** — `git worktree add 02-worktrees/<use-case>/<harness>/<model> -b assay/<use-case>/<harness>/<model> master`; all run code and output lives on that branch; judging follows the use-case readme's evaluation criteria. Nothing is registered back on `master`.
- **New workflow machinery / planning state** — `progressedd` only, through shippEdd skills into `.planning/` (harness config in `.pi/`, note templates in `.foam/`); `00-dev-starter` stays a frozen snapshot; never commit these to `master`.
- **New Python experiment code** — `02-worktrees/00-experiments/` (uv project), or a new pattern branch + worktree following the planning line's `02-worktrees/README.md` conventions.
- **New shared experiment data/env, screenshots** — `00-supporting-files/data/` and `00-supporting-files/images/<fileBasenameNoExtension>/<yyyyMMddHHmmss>.<ext>` (per `AGENTS.md`), planning line only.
