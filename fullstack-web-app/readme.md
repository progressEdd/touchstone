---
type: Use Case
title: Fullstack Web App
description: Build a complete fullstack web application from a distilled specification, exercising models and harnesses in three testing modes.
tags:
  - fullstack
  - scaffolding
  - spec-driven
sources:
  - id: lande
    resource: https://github.com/progressEdd/LAND.E.git
    title: LAND.E
    author: human:progressEdd
generated:
  by: human:progressEdd
  at: "2026-12-18"
---

# Fullstack Web App

## Problem

The hardest common ask: build a whole application from a written specification — a
long-horizon task that exercises planning, scaffolding, cross-layer consistency (data model,
backend, frontend), and follow-through. This use case grounds that task in a real, finished
project so the spec is genuine and the target is judgeable: the primary reference is **LAND.E**[^lande],
a public fullstack project with a documented architecture. NeuroNarrate, the in-progress
sibling project by the same owner, is noted as a sibling exemplar of the same mode.

## Task

Build the application described in [`spec.md`](spec.md) from a clean assay worktree.
`spec.md` is the single shared input: it is self-contained, and the run must not need
anything beyond it and this document. The deliverable is the working application plus a
short build log (what was built, what was skipped, any spec deviations).

## Inputs

- `spec.md` — the distilled specification (distilled from the LAND.E repo[^lande]; provenance
  in its frontmatter `sources`).
- The LAND.E repository is the origin of the spec — reference for intent, not a dependency:
  the run builds from the spec, not from the repo.

## Evaluation criteria

The same spec exercises models and harnesses differently. Three testing modes share one
evaluation basis — the spec's own acceptance criteria — and differ in what is under test.

### Mode 1 — model-direct

Hand `spec.md` to the model alone (no harness, no tools beyond the model's own) and judge
the result: scope fidelity against the spec's numbered functional requirements, whether the
delivered project runs, and code quality. Under test: the model.

### Mode 2 — harness-workflow

Build the project intentionally with shippEdd in the harness under test (define → implement
→ review on the assay branch, plans in `.planning/`). Judge the process artifacts as well as
the result: phase artifacts, task commits, and the final tree against the spec. Under test:
the harness.

### Mode 3 — agent-mediated (future)

An LLM agent holding the spec context directs the model or the harness. Parked as future
work; when it runs, judging extends the model-direct criteria with the agent's direction
quality. Under test: the agent.

### Universal criteria

1. The delivered project runs — the start command is documented in the build log.
2. Scope fidelity: every numbered functional requirement in `spec.md` is addressed; no
   invented features beyond it.
3. `spec.md` is treated as fixed — deviations are logged in the build log, never silently
   made.
4. Judging is possible from this doc plus `spec.md` alone.

[^lande]: LAND.E — https://github.com/progressEdd/LAND.E.git
