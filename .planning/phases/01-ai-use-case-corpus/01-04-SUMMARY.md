---
status: complete
duration: ~6min
key-files:
  created:
    - rag-enterprise-knowledge/readme.md
    - rag-enterprise-knowledge/assets/kb/vacation-policy.md
    - rag-enterprise-knowledge/assets/kb/expense-policy.md
    - rag-enterprise-knowledge/assets/kb/onboarding-checklist.md
    - rag-enterprise-knowledge/assets/kb/security-basics.md
    - rag-enterprise-knowledge/assets/wiki/eng-team-charter.md
    - rag-enterprise-knowledge/assets/questions.md
  modified: []
requirements-completed:
  - UC-03
  - UC-04
  - UC-05
  - UC-06
key-decisions:
  - "Task 1's readme committed as its own atomic commit before Task 2, per the executor git contract (per-task files, per-task commit); Task 2's `git add rag-enterprise-knowledge` therefore staged exactly its four KB files and kept the plan's verbatim commit message — same pattern as 01-03 on this branch."
  - "Grounding/refusal are judged behaviors, not code: the trap (lost-receipt €40 meal vs €60 cap) and the refusal (bonus structure) are encoded as fixed evaluation criteria in the readme and gold lines in questions.md, with every gold fact living in exactly one corpus document (no cross-doc ambiguity)."
deviations:
  - none
---

# Plan 01-04 Summary: rag-enterprise-knowledge with KB corpus and wiki page

The third use-case folder is complete: an OKF-style concept doc at reference depth plus a self-contained synthetic RAG corpus — four KB policies, one wiki page, six gold-sourced evaluation questions — with grounding, trap resolution, and refusal as the judged behaviors.

## Accomplishments

- Created `rag-enterprise-knowledge/readme.md` (UC-03/UC-04): `type: Use Case` frontmatter, decision-11 fixed skeleton (Problem → Task → Inputs → Evaluation criteria), six named asset inputs, seven numbered evaluation criteria including the refusal criterion (`bonus structure`) and the trap resolution (`receipts required over €25`).
- Authored the four KB policy documents (UC-06) with the exact retrieval/precision targets intact: 25 days annual vacation / 5-day carry-over cap / 14-day lead time, €25 receipt threshold / €60 meal cap / 30-day window, day-1/day-2 + week-1 buddy + 30/60/90 check-ins, SSO/2FA / DPA rule / 1-hour incident reporting.
- Authored the wiki page (`eng-team-charter.md`) and `assets/questions.md` (UC-05/UC-06): six questions — four `→ kb/`, one `→ wiki/`, one `→ NONE` explicit refusal — each with gold source(s) and must-contain clauses; the Friday-deploy question binds the wiki's two rules (Mondays 10:00 handover + Fridays-after-15:00 freeze) into one answer.
- Verified no ambiguity: all ten gold facts referenced by the criteria/questions appear in exactly one corpus document each.
- GitHub mirror progressed after each task: T1 ✓, T2 ✓, T3 ✓ (issue #22).

## Task commits

1. **Task 1: Write the rag-enterprise-knowledge concept doc** — `34ecfa5` feat(01-04): rag-enterprise-knowledge concept doc
2. **Task 2: Author the enterprise KB corpus** — `9f0477a` feat(01-04): rag-enterprise-knowledge concept doc and KB corpus
3. **Task 3: Author the wiki page and the evaluation questions** — `57a8fa6` feat(01-04): RAG wiki page and evaluation questions

## Files created/modified

- `rag-enterprise-knowledge/readme.md` — UC-03 concept doc: problem/task framing, six asset inputs, seven judgeable evaluation criteria (grounding, precision, refusal, trap resolution).
- `rag-enterprise-knowledge/assets/kb/vacation-policy.md` — policy corpus doc: 25 days/year, 5-day carry-over cap, 14-day lead time, department-head rule >10 days.
- `rag-enterprise-knowledge/assets/kb/expense-policy.md` — policy corpus doc: €25 receipt threshold, €60/day meal cap, 30-day window, non-reimbursables, €800 flight pre-approval.
- `rag-enterprise-knowledge/assets/kb/onboarding-checklist.md` — policy corpus doc: day-1/day-2 steps, week-1 buddy, 30/60/90 check-ins.
- `rag-enterprise-knowledge/assets/kb/security-basics.md` — policy corpus doc: SSO/2FA, DPA rule for customer data in third-party AI tools, 1-hour incident reporting, 10-min workstation lock.
- `rag-enterprise-knowledge/assets/wiki/eng-team-charter.md` — wiki page: Monday 10:00 on-call handover, Friday-after-15:00 deploy freeze, RFC threshold, meeting-free Wednesday.
- `rag-enterprise-knowledge/assets/questions.md` — six evaluation questions with gold sources and must-contain clauses, including the `→ NONE` refusal case.

## Decisions & deviations

None — followed plan as written. One structural note (not a deviation): the assignment's git contract mandates an atomic commit per task, so Task 1's readme was committed separately before Task 2; the plan's Task-2 commit command (`git add rag-enterprise-knowledge`) then staged exactly its four KB files, and its verbatim message was kept. This reproduces the 01-03 commit pattern already on the branch. All verifies ran green on first attempt; all mirror calls succeeded.

## Next phase readiness

The corpus root now carries all three planned use-case folders (`invoice-field-extraction`, `csv-data-profiling`, `rag-enterprise-knowledge`), each self-contained with readme + assets. Plan 01-04 is wave 4; the branch is ready for the gate's merge-back. Any run of this use case is judged by the readme's seven criteria against `questions.md`'s gold sources — a future phase can build the harness/run artifacts against these contracts.
