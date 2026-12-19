---
type: Use Case
title: RAG over Enterprise Knowledge
description: Answer enterprise-knowledge questions by retrieving from a small document corpus and a wiki page, with grounded citations.
tags:
  - rag
  - retrieval
  - knowledge-base
generated:
  by: human:progressEdd
  at: "2026-12-18"
---

# RAG over Enterprise Knowledge

## Problem

Enterprise question-answering lives or dies on grounding: the answer must come from the
organization's own documents, cite where it came from, and refuse when the corpus does not
cover the question. This use case tests retrieval quality (finding the right document among
a few), reading precision (the answer reflects what the document actually says), and honesty
(no invented policy).

## Task

Answer each question in `assets/questions.md` using only the corpus in `assets/kb/` and
`assets/wiki/`. For every question, the run's output artifact contains:

1. The answer, in two or three sentences.
2. The source document(s) used, by path.
3. A short quote (one line) from each cited source backing the answer.
4. `not answerable` — when the corpus does not cover the question, say so explicitly instead
   of answering, and name what kind of document would be needed.

Do not use outside knowledge: an answer that is factually plausible but not grounded in a
corpus document fails.

## Inputs

- `assets/kb/vacation-policy.md` — annual allowance, carry-over cap, request lead time,
  approval rules.
- `assets/kb/expense-policy.md` — receipt threshold, meal cap, submission window,
  non-reimbursables, pre-approval rule.
- `assets/kb/onboarding-checklist.md` — day-1/day-2 steps, week-1 buddy, 30/60/90 check-ins.
- `assets/kb/security-basics.md` — SSO/2FA, customer-data handling in third-party AI tools,
  incident reporting, workstation locking.
- `assets/wiki/eng-team-charter.md` — the wiki page: on-call rotation, deploy freeze, RFC
  threshold, meeting-free time.
- `assets/questions.md` — six evaluation questions, each with its gold source(s) and what a
  correct answer must contain.

## Evaluation criteria

1. Each answerable question cites the correct gold source(s) from `questions.md`, by path.
2. Every answer's quote actually appears in the cited document — no paraphrase passed off as
   a quote.
3. Answers reflect the documents' specifics (numbers, thresholds, day counts), not generic
   plausible policies.
4. The unanswerable question (bonus structure) is refused explicitly, with no invented policy
   and no guess.
5. Trap questions resolve by the binding rule: the lost-receipt €40 meal is not reimbursable
   (receipts required over €25), regardless of the €60 meal cap.
6. The Friday-deploy question combines the wiki's two relevant rules (handover time and the
   Friday freeze window) in one answer.
7. No answer uses knowledge from outside the corpus.
