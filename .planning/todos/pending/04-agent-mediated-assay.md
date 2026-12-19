---
name: agent-mediated-assay
captured: 2026-12-18
what: "an LLM agent holding the project-spec context that tests models/harnesses by instructing them — telling the model under test what it wants built"
severity: low
context: "raised during phase 01 (ai-use-case-corpus) grilling, in the LAND.E distilled-spec discussion — a future testing mode beyond model-direct and harness-workflow"
files: none
---

## Problem

The corpus's testing modes start as model-direct (hand a distilled spec to a model, judge output) and harness-workflow (build the project intentionally with shippEdd in the harness under test). No mode exists yet where an LLM agent — holding the project specs as context — runs the assay by telling the model/harness under test what it wants.

## Solution

An LLM agent carrying the corpus spec as context that directs the model/harness under test via natural-language tasking, and evaluates the result. Shape beyond that: not stated.

## Research

none

## Decisions

none
