---
status: complete
duration: ~5min
key-files:
  created:
    - .gitignore
    - LICENSE
  modified:
    - README.md
requirements-completed:
  - "UC-02 — starter mint verified at the pre-phase master tip (branch == master tip, zero tree diff; plan's scope; final verification at ship)"
  - "UC-01 — corpus tree base + chrome staged on the implement branch (rewritten README and use-case folders arrive in plans 01-02…01-06)"
key-decisions:
  - "Corpus base taken exactly per CONTEXT decision 5: the 00-experiments tree minus its four sandbox files, readme kept; .gitignore NOT restored from 00-experiments — Task 3 writes a fresh lean one per decision 8."
  - "Commit graph follows shippEdd's one-merge-per-phase law: the implement branch (forked from master at 3eea014) receives the corpus tree as ordinary commits; master gets it through the phase's single landing PR, no ref force-move."
  - "The 00-dev-starter mint treated as a precondition per the plan: verified, never created by this executor."
deviations:
  - "Task 1 acceptance enumeration vs repo reality: .planning/ and .pi/ are NOT tracked at the master tip (they persist as untracked working files in the primary checkout and are tracked on progressedd only), so no branch ls-tree can list them. The task's verify command passed exactly as written (exit 0) and the substantive criterion holds — 00-dev-starter == master tip with an identical tree (zero diff), i.e. the old master's tracked full shape is preserved by construction. No action taken: the mint is a precondition and the plan forbids substituting another mechanism."
  - "gh-mirror invoked from the primary checkout (~/Documents/development_projects/progressEdd_projects/touchstone) rather than the worktree: the script and the .planning state dir live there — the worktree never had .planning, and Task 2's rebuild deleted .agents from it, so the assignment's repo-relative command resolves only from the primary checkout. Task 1's line was also flipped (verify-only task, no commit trigger) to keep issue #19's tasklist accurate; all three flips succeeded (T1 ✓ T2 ✓ T3 ✓, never-block, exit 0)."
---

# Plan 01-01 Summary: Rebuild the corpus root (00-experiments base, master chrome)

The phase's implement branch now carries the corpus root: the `00-experiments` tree cut down to its readme, topped with the library chrome (GPL-2.0 LICENSE + lean gitignore) — a three-file tree staged for the phase's single merge to master.

## Accomplishments

- **UC-02 precheck verified:** branch `00-dev-starter` exists at the pre-phase master tip (`3eea014` = `master` = `00-dev-starter`, zero tree diff) — the previous master's tracked full shape is preserved by construction; `progressedd` untouched throughout.
- **Corpus base rebuilt (CONTEXT decision 5):** the implement branch's entire tree replaced by the `00-experiments` tree minus its four sandbox files (`.python-version`, `pyproject.toml`, `uv.lock`, `sandbox.ipynb`), keeping the readme — one atomic rebuild commit, `git ls-tree -r --name-only HEAD` = `README.md` alone.
- **Library chrome added (CONTEXT decision 8):** GPL-2.0 LICENSE restored byte-identical from the master tip and a fresh lean `.gitignore` (assay worktrees, env secrets, OS/editor junk — no Python boilerplate) committed on top.
- **GitHub mirror kept current:** tasklist lines T1/T2/T3 flipped on issue #19 (progressEdd/touchstone).

## Task commits

1. **Task 1: Verify the 00-dev-starter branch mint (UC-02 precheck)** — no commit (verify-only; nothing changed)
2. **Task 2: Rebuild the tree to the corpus base cut from 00-experiments** — `a949e3d` rebuild(01-01): corpus root cut from 00-experiments minus sandbox files
3. **Task 3: Add the library chrome — LICENSE and lean gitignore** — `9dd6a3e` chore(01-01): library chrome on the corpus root — LICENSE and lean gitignore

## Files created/modified

- `README.md` — modified: the rebuild replaced master's readme with `00-experiments`' readme (template stub, byte-identical to the branch tip), the one kept file of the corpus base.
- `.gitignore` — created: lean library gitignore per decision 8 (`02-worktrees/`, `.env`/`.env.*` with `!.env.sample`, OS and editor junk); replaces the old generic Python boilerplate.
- `LICENSE` — created (on the corpus tree): GPL-2.0 restored unchanged from the master tip.
- (58 machinery paths — `.agents/`, `.foam/`, `.gitmodules`, `00-dev-log/`, `00-supporting-files/`, `01-dev-onboarding` gitlink, `02-worktrees/README.md`, `AGENTS.md`, old `.gitignore`/`LICENSE`/`README.md` — deleted by the rebuild commit.)

## Decisions & deviations

Decisions: followed the plan as written — corpus base exactly per decision 5 (sandbox files cleared by omission, readme kept), chrome exactly per decision 8 (LICENSE unchanged, lean gitignore replacing the Python boilerplate, README rewrite deferred to 01-06), one-merge-per-phase commit graph (no ref force-move).

Deviations: two, both recorded in the frontmatter — (1) `.planning`/`.pi` are untracked at the master tip so they cannot appear in any branch's ls-tree; Task 1's verify passed as written and the starter's zero-diff equality with master satisfies the preservation intent; (2) the gh-mirror calls ran from the primary checkout (script + state dir live there) and Task 1's line was flipped despite its having no commit. No other deviations.

## Next phase readiness

The implement branch `shippedd/implement/phase-01-ai-use-case-corpus` carries exactly the corpus root — `.gitignore`, `LICENSE`, `README.md` — as two 01-01 commits on the fork point `3eea014`, with a clean working tree. Ready for plans 01-02…01-06 to add the OKF bundle `index.md`, the four use-case folders, and the rewritten library README; the phase-end PR then lands the corpus tree on master. `00-dev-starter` (at `3eea014`) and `progressedd` (at `f1fdc39`) are untouched and await the ship-time verification of UC-01/UC-02.
