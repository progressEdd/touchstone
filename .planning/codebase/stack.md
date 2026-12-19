# Stack

**Mapped:** 2026-12-19

## Languages & runtimes

- **Markdown** — the language of the pattern library. On `master` (the corpus) every document is Markdown: the library `README.md`, the bundle-root `index.md`, each use-case `readme.md`, and `fullstack-web-app/spec.md`. On the planning line (`progressedd`) Markdown is also the workflow medium: `AGENTS.md`, `02-worktrees/README.md`, everything under `.planning/`, `.foam/templates/*.md`, `.pi/agents/*.md`.
- **YAML frontmatter** — machine-read metadata embedded in the corpus docs (the OKF v0.3 contract): `index.md` (`okf_version: "0.3"`, `title`, `description`, `license: "GPL-2.0-only"`), each use-case `readme.md` (`type`, `title`, `description`, `tags`, `generated`), `fullstack-web-app/spec.md` (`type: Reference` plus `sources`). On the planning line: `.planning/STATE.md`, `.planning/todos/pending/*.md`, `.foam/templates/*.md`.
- **JSON** — one corpus asset only: `invoice-field-extraction/assets/expected-fields.json` (target schema under `schema` + gold extraction under `expected`). Elsewhere it is tool config on the planning line: `.planning/config.json`, `.pi/planning.json`, `.pi/settings.json`.
- **CSV and plain text** — corpus data assets: `csv-data-profiling/assets/orders.csv` (12 rows × 6 columns), `csv-data-profiling/assets/customers.csv` (10 rows × 5 columns), `invoice-field-extraction/assets/invoices/invoice-alpha.txt` / `invoice-beta.txt` / `invoice-gamma.txt`.
- **Python 3.13 + uv** — pattern worktrees on the starter/planning line only, never on `master`. `02-worktrees/00-experiments/` (branch `00-experiments`) pins `3.13` via `.python-version` and `requires-python = ">=3.13"` in `pyproject.toml`, with `uv.lock` committed; `uv sync` creates `.venv`, `uv add <package>` extends deps; `sandbox.ipynb` executes on ipykernel. `vibe-coding` is the second pattern branch (worktree not currently checked out).
- **POSIX shell** — shippEdd skill scripts on the planning line: `.agents/skills/shippEdd/*/scripts/*.sh` (`state-dir.sh`, `dispatch.sh`, `wire-agents.sh`, `replay-commits.sh`).
- No Node/npm, no compiled language, no server runtime, and no package manifest exists on `master` — the corpus branch is pure content: no executable code, no build/test tooling.

## Frameworks & key dependencies

- **OKF v0.3 (Open Knowledge Format)** — the corpus format, the library's one real dependency: one bundle rooted at the repo root (`index.md` carries `okf_version "0.3"` + title/description/license + the four use-case links), each `readme.md` a concept (ID `<folder>/readme`), `fullstack-web-app/spec.md` a second concept (`type: Reference`, LAND.E provenance via `sources`). SKOS/SHACL ruled out — no RDF tooling in this repo (`.planning/phases/01-ai-use-case-corpus/01-CONTEXT.md` decision 2).
- **openai SDK** (`openai>=1.91.0`, `02-worktrees/00-experiments/pyproject.toml`) — every LLM call in `sandbox.ipynb`, pointed at Azure OpenAI, NVIDIA NIMS, and local Ollama endpoints; structured output via `client.beta.chat.completions.parse` + pydantic.
- **python-dotenv** (`>=1.1.0`) — loads `00-supporting-files/data/sample.env.file` (placeholder `$INSERT_*` values; real keys never committed) in the notebook.
- **ipykernel** (`>=6.29.5`) and **pydantic 2.11.7** (transitive via `openai` in `02-worktrees/00-experiments/uv.lock`) — notebook execution and structured-output models.
- **shippEdd skills** — git subtree of `github.com/progressEdd/shippEdd` at `.agents/skills/shippEdd/` on the planning line (`progressedd`, `00-dev-starter`); update with `git subtree pull --prefix=.agents/skills/shippEdd https://github.com/progressEdd/shippEdd.git master --squash`.
- **Foam** — VS Code knowledge-base layer on the planning line; `.foam/templates/daily-note.md` writes `00-dev-log/YYYY-MM-DD.md` notes.
- **pi agent harness** — `.pi/agents/{researcher,planner,executor,verifier}.md` personas + `.pi/planning.json` model tiers; `.pi/settings.json` installs the oppy package (`.pi/settings.json` and `.pi/git/` are untracked).
- **Git submodule** — `01-dev-onboarding` → `github.com/progressEdd/dev-onboarding.git` (`.gitmodules`, planning line only); not initialized in this checkout; init with `git submodule update --init 01-dev-onboarding`.

## Build & commands

- **No build step exists on `master`** — the corpus is Markdown plus data assets; there is nothing to compile, install, or run, and no dependency manifest. Keep it that way (`.planning/REQUIREMENTS.md` UC-01).
- **The library's one documented command** — cutting an assay (from `README.md` on `master`):
  `git worktree add 02-worktrees/<use-case>/<harness>/<model> -b assay/<use-case>/<harness>/<model> master`
- **Ad-hoc corpus validation** — the OKF project's own single-file `validate.py BUNDLE_ROOT [--json] [--strict]` (stdlib + PyYAML) run against the bundle root from outside the corpus branch during execute/verify; nothing of it is committed (`01-CONTEXT.md` decision 15).
- **Starter/planning line setup** — `git clone --recurse-submodules https://github.com/progressEdd/touchstone.git`, then `git worktree add 02-worktrees/00-experiments 00-experiments` (commands in the planning line's `README.md` and `02-worktrees/README.md`); experiment env: `cd 02-worktrees/00-experiments && uv sync`.
- **Running experiments** — open `02-worktrees/00-experiments/sandbox.ipynb` in Jupyter/VS Code and execute cells; no CLI entry point exists.
- **Workflow commands are shippEdd skills, not shell**: `/skill:bootstrap`, `/skill:define`, `/skill:implement`, `/skill:review`, `/skill:todo`, `/skill:wayfind`.
- **No test command** — see `.planning/codebase/testing.md`.

## Where to add new code

- **New corpus content (a new AI use case)** — on `master`, a new flat kebab-case folder `<slug>/` holding `readme.md` (OKF v0.3 frontmatter: `type: Use Case`, `title`, `description`, `tags`, `generated`; fixed skeleton Problem → Task → Inputs → Evaluation criteria) plus every asset under `<slug>/assets/`; link the folder from `index.md`'s use-case list and `README.md`'s reading-order table. No executable code, no tooling, no machinery files on this branch.
- **New Python experiment code** — never on `master`; on the starter/planning line's pattern worktrees: `git worktree add 02-worktrees/<pattern> -b <pattern> <source-branch>`, uv-managed (`pyproject.toml` + `uv add`), registered in the planning line's `02-worktrees/README.md` "Available Worktrees".
- **New LLM exploration scratch code** — new cells in `02-worktrees/00-experiments/sandbox.ipynb`, keeping the Markdown-heading-cell → code-cell section pattern.
- **New workflow/agent machinery** — planning line (`progressedd`) only: `.planning/` via shippEdd skills, personas in `.pi/agents/`. Never commit machinery to `master`.
- **New shared data/fixtures for experiments** — planning line only: `00-supporting-files/data/`; images per `AGENTS.md` at `00-supporting-files/images/<fileBasenameNoExtension>/<yyyyMMddHHmmss>.<ext>`. The corpus never gains shared assets outside a use-case folder.
