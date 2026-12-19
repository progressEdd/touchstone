# Testing

**Mapped:** 2026-12-19

## Runner & commands

- **No test runner exists — and none belongs on `master`.** No pytest/unittest/tox/nox config anywhere, no `conftest.py`, no test dependencies (the only Python manifest, `02-worktrees/00-experiments/pyproject.toml`, carries `ipykernel`, `openai`, `python-dotenv` only), no CI (`.github/` is absent on every branch). Run all / one / coverage: **not applicable** — there is no runner to drive. The corpus branch contains no executable code at all, so there is nothing to unit-test.
- **The library's test surface is the assay**: each use-case `readme.md`'s **Evaluation criteria** section is the rubric an assay run is judged against — `invoice-field-extraction/readme.md` criteria 1–7 keyed to the gold in `invoice-field-extraction/assets/expected-fields.json`; `rag-enterprise-knowledge/assets/questions.md` (question → gold source → what a correct answer must contain); `fullstack-web-app/spec.md`'s Acceptance criteria applied under the readme's three testing modes (model-direct, harness-workflow, agent-mediated-future). Judging is manual comparison against the criteria — no automated scorer exists or is committed.
- **Corpus doc validation is ad hoc** (`.planning/phases/01-ai-use-case-corpus/01-CONTEXT.md` decision 15): the OKF project's own single-file `validate.py BUNDLE_ROOT [--json] [--strict]` (stdlib + PyYAML) runs against the bundle root from **outside** the corpus branch during execute/verify. Nothing of it is committed — a committed validator has no home on `master` (`.planning/REQUIREMENTS.md` UC-01).
- **Workflow verification is procedural, not automated**: shippEdd's `/skill:review` phase checks `.planning/REQUIREMENTS.md` (UC-01…UC-09, REM-01) and the phase plans against the landed artifacts and flips requirement statuses — human/skill-gated, not a test suite.
- The only executable surface is `02-worktrees/00-experiments/sandbox.ipynb` — verified by executing its cells after `uv sync` in that worktree; nothing is asserted.

## Location & naming

- **No tests exist and no test naming convention is defined.** No `test_*` files and no `tests/` directories exist on any branch; do not invent a root-level suite on `master`.
- The closest things to tests are the committed gold assets, each inside its use-case folder on `master`: `invoice-field-extraction/assets/expected-fields.json` (`schema` + `expected`), `csv-data-profiling/readme.md`'s enumerated gold quirks (join key and normalization, date-format variants, the `"…$1,240.50"` quoted-amount hazard, the `ORD-007` duplicate row, the `C-101`/`c102` same-name trap, match counts), `rag-enterprise-knowledge/assets/questions.md`.
- Assay outputs live on their assay branches (`assay/<use-case>/<harness>/<model>`) in the mirrored worktrees `02-worktrees/<use-case>/<harness>/<model>` — the unit of comparison when testing harnesses and models.

## Where to add new code (tests)

- **Assay run code** (anything a harness/model writes while executing a use case) → the assay worktree `02-worktrees/<use-case>/<harness>/<model>`, on its `assay/…` branch. Never on `master`.
- **A real test runner, if an assay needs one** (e.g. to check its output artifact against gold) → pytest via uv inside that assay worktree: `uv add --dev pytest`, tests in `<worktree>/tests/test_<module>.py`, run `uv run pytest` from the worktree. First adopter sets the precedent and documents it there; the corpus branch never gains test tooling.
- **New evaluation criteria or gold data** → the use-case folder on `master`: extend the `readme.md` Evaluation criteria section and add/extend gold assets under `<slug>/assets/` — that is how "tests" grow in this repo.
- **Notebook experiments (`00-experiments` and similar)** — no harness; validate by executing cells and inspecting outputs. If assertions become necessary, extract the logic into a `.py` module in that worktree and pytest it as above.
- **Nothing at the repo root of any branch** — no runner, no test config, no test directory exists today; introducing one is a planning-line decision (a new pattern worktree), never a corpus change.
