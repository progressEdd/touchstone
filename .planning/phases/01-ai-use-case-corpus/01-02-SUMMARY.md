---
status: complete
duration: ~10min
key-files:
  created:
    - invoice-field-extraction/readme.md
    - invoice-field-extraction/assets/expected-fields.json
    - invoice-field-extraction/assets/invoices/invoice-alpha.txt
    - invoice-field-extraction/assets/invoices/invoice-beta.txt
    - invoice-field-extraction/assets/invoices/invoice-gamma.txt
  modified: []
requirements-completed:
  - UC-03 (self-contained use-case folder — invoice-field-extraction)
  - UC-04 (OKF v0.3 concept doc)
  - UC-05 (reference depth: task + inputs + evaluation criteria)
  - UC-06 (gold extraction schema + per-invoice gold values)
key-decisions:
  - "One atomic commit for the whole folder, exactly per the plan's Task 2 commit block (`feat(01-02): invoice-field-extraction concept doc and synthetic invoice assets`) — Task 1's action defines no commit, so both tasks share hash de86026."
  - "EXECUTION-DATE filled with the execution day, 2026-12-18, as a quoted RFC 3339 full-date (`at: \"2026-12-18\"`)."
  - "GitHub mirror flips for T1 and T2 succeeded (issue #20); the script was run from the primary checkout because the phase branch carries no `.agents/` machinery (CONTEXT decision 8 — master is content-only)."
deviations:
  - "Mirror invocation note only (never-block): the relative script path `.agents/skills/shippEdd/scripts/gh-mirror.sh` does not exist inside the implement worktree (no `.agents/` on this branch), so the identical script was run with cwd at the primary checkout — `git rev-parse --show-toplevel` then resolved `.planning` correctly; both progress flips ([01-02] T1 ✓, T2 ✓ on issue #20) succeeded with exit 0."

# Plan 01-02 Summary: Document invoice-field-extraction with synthetic invoice assets

The corpus's first use-case folder landed complete and self-contained: an OKF v0.3 concept doc at reference depth plus three deliberately varied synthetic invoices and the gold extraction schema — a harness run can be launched and judged from the folder alone.

## Accomplishments

- `invoice-field-extraction/` exists on the phase branch with exactly five tracked files (readme + four assets) — no container directory, per CONTEXT decisions 1/9.
- The readme carries the working OKF v0.3 frontmatter contract (`type: Use Case` + `title`/`description`/`tags`/`generated`, actor `human:progressEdd`) and the fixed body skeleton Problem → Task → Inputs → Evaluation criteria (CONTEXT decision 11), with seven numbered, judgeable criteria (UC-05 reference depth).
- Three synthetic invoices encode the intended variance without smoothing it: alpha clean/canonical; beta with `Reference #` labeling, vendor only in the sender address block, `DD Mon YYYY` dates, and a quantity-less line item; gamma with OCR noise (`|`, doubled spaces, `Invoice no..`), a `DD|MM|YYYY` due date, a wrapped description, a word-form total, and `VAT` tax labeling.
- `assets/expected-fields.json` holds the target schema plus gold extraction per invoice; `python3 -m json.tool` parses it and its arithmetic is internally consistent (line items → subtotal; subtotal + tax → total for all three invoices).
- GitHub mirror tasklist lines T1 and T2 flipped on plan issue #20.

## Task commits

1. **Task 1: Write the invoice-field-extraction concept doc** — `de86026` feat(01-02): invoice-field-extraction concept doc and synthetic invoice assets (shared commit — the plan places the atomic commit in Task 2's action and commits the whole folder)
2. **Task 2: Author the synthetic invoice assets** — `de86026` feat(01-02): invoice-field-extraction concept doc and synthetic invoice assets

## Files created/modified

- `invoice-field-extraction/readme.md` — OKF v0.3 concept doc: Problem, Task (with extraction rules), Inputs (four asset paths), Evaluation criteria (7 numbered).
- `invoice-field-extraction/assets/invoices/invoice-alpha.txt` — clean invoice, canonical labels, ISO dates (the baseline).
- `invoice-field-extraction/assets/invoices/invoice-beta.txt` — relabeled fields, vendor only in sender block, `DD Mon YYYY` dates, one quantity-less line item.
- `invoice-field-extraction/assets/invoices/invoice-gamma.txt` — OCR-style noise, wrapped description, `15|02|2026` due date, total also in words, `VAT` label.
- `invoice-field-extraction/assets/expected-fields.json` — target schema (`schema` key) + gold extraction per invoice (`expected` key); gold descriptions are clean, not copies of gamma's OCR noise.

## Decisions & deviations

- Followed the plan as written, verbatim content for all five files. The plan's commit structure was honored exactly: Task 1's action carries no commit; Task 2's action carries the single `git add invoice-field-extraction && git commit` block covering the whole folder, so Tasks 1 and 2 share one atomic commit (`de86026`).
- Deviation: none affecting implementation. The only note is the mirror invocation cwd (frontmatter deviations; never-block, both flips succeeded).

## Next phase readiness

- The phase's wave-2 dependency (01-01 corpus root) and this plan land together on `shippedd/implement/phase-01-ai-use-case-corpus`; UC-03/04/05/06 are covered for the first seed use case.
- Remaining seed use-case plans can clone this folder's shape (readme + assets, gold-consistent arithmetic); the bundle-root `index.md` (CONTEXT decision 17) remains for whichever plan owns it.
- The phase's verification gate can merge this branch when its wave completes.
