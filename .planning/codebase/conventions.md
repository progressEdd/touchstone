# Conventions

**Mapped:** 2026-12-19

## Naming

- **Use-case folders: plain kebab-case slugs, flat at the repo root on `master`** — `invoice-field-extraction/`, `csv-data-profiling/`, `rag-enterprise-knowledge/`, `fullstack-web-app/`. No numeric prefixes, no nesting; reading order comes from `README.md`'s table, never from folder names.
- **The concept doc is always `readme.md`** (lowercase) inside the use-case folder — OKF concept ID `<folder>/readme`. A non-concept reference doc sits beside it in the same folder (`fullstack-web-app/spec.md`).
- **Assets live under `<slug>/assets/`**, grouped by kind (`assets/invoices/`, `assets/kb/`, `assets/wiki/`); gold data sits beside the task it judges (`assets/expected-fields.json`, `assets/questions.md`).
- **shippEdd artifacts are `NN-slug`** on the planning line: `.planning/phases/01-ai-use-case-corpus/01-CONTEXT.md`, `01-RESEARCH.md`, `01-0N-PLAN.md`, `01-0N-SUMMARY.md`; todos `NN-slug.md` under `.planning/todos/pending/`. State-dir documents are UPPER_SNAKE (`STATE.md`, `ROADMAP.md`, `REQUIREMENTS.md`); codebase maps are lowercase (`stack.md`, `architecture.md`).
- **Planning-line top-level dirs keep numeric prefixes ordered by lifecycle**: `00-dev-log/`, `00-supporting-files/`, `01-dev-onboarding/`, `02-worktrees/`. Dev-log notes are date-named `YYYY-MM-DD.md`, created from `.foam/templates/daily-note.md`.
- **kebab-case everywhere else** — branches, worktree dirs, files. The worktree dir mirrors the branch path exactly (`assay/invoice-field-extraction/pi/gpt-4o-mini` ↔ `02-worktrees/invoice-field-extraction/pi/gpt-4o-mini`).

## Patterns

- **Docs-as-data is the product**: every corpus Markdown file carries OKF v0.3 YAML frontmatter — `type` (`Use Case`; `Reference` for `fullstack-web-app/spec.md`), `title`, `description`, `tags`, `generated` (`by: human:progressEdd`, `at`), and `sources` only where external material is cited (LAND.E in `fullstack-web-app/spec.md` and its readme). Machine-readability comes from the frontmatter; human comparability from the fixed body skeleton.
- **Fixed doc skeleton — Problem → Task → Inputs → Evaluation criteria** — identical section order in every use-case readme. A new use case must follow it exactly so docs compare side-by-side.
- **Self-contained use-case folders**: the readme plus its assets are everything a run needs; no cross-folder references, no shared assets on `master`.
- **Gold data beside the task**: evaluation criteria key to committed gold — `invoice-field-extraction/assets/expected-fields.json` (`expected` keyed by filename), `rag-enterprise-knowledge/assets/questions.md` (question → gold source → must-contain), `fullstack-web-app/spec.md`'s acceptance criteria.
- **Reference depth**: task, inputs, and evaluation criteria are complete enough to launch and judge a harness run from the doc alone (`.planning/REQUIREMENTS.md` UC-05).
- **No secrets in the corpus**: the lean `.gitignore` blocks `.env*`; the only credential surface is the planning line's `00-supporting-files/data/sample.env.file` with `$INSERT_*` placeholders.
- **Planning-line code patterns** (unchanged): machine-read YAML frontmatter for state (`.planning/STATE.md`, todos); configuration via env vars loaded with python-dotenv, never committed secrets; minimal error handling (the notebook's repo-root fallback in `02-worktrees/00-experiments/sandbox.ipynb`); no async, no classes, no frameworks. Agent rules live in `AGENTS.md` (`~/`-relative paths in docs, image paths, worktree conventions).

## Git

- **Branch topology is the load-bearing convention** (see `.planning/codebase/architecture.md`): `master` = corpus only; `00-dev-starter` = replicator snapshot of the infra shape; `progressedd` = personal + planning line (docs-side shippEdd commits land here); `00-experiments`/`vibe-coding` = pattern branches; `shippedd/implement/<phase-slug>` = phase implementation branches.
- **Assay convention** (documented in the library `README.md` on `master`): branches `assay/<use-case>/<harness>/<model>` with worktrees mirrored at `02-worktrees/<use-case>/<harness>/<model>`; one branch per (use case, harness, model) experiment, cut from `master`; nested by use case so `git branch` output groups experiments under what is being tested.
- **Never land workflow machinery on `master`** — `.planning/`, `.agents/`, `.pi/`, `.foam/`, `AGENTS.md`, `.gitmodules`, dev-log/supporting dirs belong to the planning line only; corpus commits are content commits (use-case folders, `index.md`, `README.md`, `LICENSE`, `.gitignore`).
- **Commit subjects carry the plan id, conventional-commit flavored**: `rebuild(01-01): corpus root cut from 00-experiments minus sandbox files`, `feat(01-02): invoice-field-extraction concept doc and synthetic invoice assets`, `docs(01-06): rewrite README as the pattern-library intro with assay convention`. Planning-line bookkeeping: `chore(01-ai-use-case-corpus): 01-0N executed — summary recorded`. Subtree syncs appear as `Squashed '.agents/skills/shippEdd/' …` merge commits.
- **No PR/CI conventions**: no `.github/`, no branch protection, no PR templates on any branch; push target is origin (`progressEdd/touchstone`).
- **Submodule/subtree over vendoring** on the planning line: `.gitmodules` (`01-dev-onboarding`), `git subtree` for shippEdd (pull command in the planning line's `README.md`).

## Where to add new code

- **New use case** — flat kebab-case folder on `master` following the naming + skeleton conventions above; link it from `index.md`'s use-case list and `README.md`'s reading-order table.
- **New assay** — `assay/<use-case>/<harness>/<model>` branch plus the mirrored worktree, cut from `master`; name the `<harness>` and `<model>` segments exactly as the tools are called (e.g. `assay/invoice-field-extraction/pi/gpt-4o-mini`).
- **New planning artifact** — only through shippEdd templates/skills into `.planning/phases/NN-<slug>/`; hand-editing `STATE.md`/`ROADMAP.md` frontmatter outside the skills breaks the router; never on `master`.
- **New pattern branch (non-assay experiment)** — planning-line convention per `02-worktrees/README.md`: branch == worktree name under `02-worktrees/`, registered in that README's "Available Worktrees".
- **New config keys** — `.planning/config.json` (workflow / runs / github shape), `.pi/planning.json` (per-agent model tiers) — planning line only.
- **Commit style** — short imperative subject carrying the plan id; no CI gates exist, so self-review before push.
