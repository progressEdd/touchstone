---
type: Use Case
title: CSV Data Profiling & Joins
description: Profile two messy CSV tables and derive a sound, documented join between them.
tags:
  - data-profiling
  - tabular
  - joins
generated:
  by: human:progressEdd
  at: "2026-12-18"
---

# CSV Data Profiling & Joins

## Problem

Data arrives messy. Before any analysis or pipeline work, someone must profile the tables —
column types, nulls, cardinality, format inconsistencies — and work out how they join. Real
messiness is heterogeneous: mixed date formats inside one column, ids with case and whitespace
variants, currency-prefixed amounts, exact duplicate rows, name collisions that are not id
collisions. This use case tests whether a model can produce a trustworthy profile and a
defensible join plan from raw CSVs alone.

## Task

Profile `assets/orders.csv` and `assets/customers.csv`, then propose the join between them. The
run's output artifact is a single Markdown report with three sections:

1. **Profile** — per file, per column: inferred dtype, null count, cardinality, and every
   distinct format variant observed (dates, ids, amounts, casing).
2. **Join plan** — the join key, the exact normalization steps that make it sound, the join
   type, and the expected match counts.
3. **Cleaning steps** — ordered, concrete transformations to apply before the join, each tied
   to a quirk found in the profile.

## Inputs

- `assets/orders.csv` — 12 order rows, 6 columns (`order_id`, `customer_id`, `order_date`,
  `amount`, `status`, `customer_email`), deliberately messy.
- `assets/customers.csv` — 10 customer rows, 5 columns (`customer_id`, `customer_name`,
  `customer_email`, `signup_date`, `country`), deliberately messy.

## Evaluation criteria

1. The join key is identified as `customer_id` after normalization: trim whitespace, uppercase,
   and treat `c101`, `C-101`, `c-101` as one id.
2. The profile reports the mixed date formats in `order_date`/`signup_date` (ISO `2026-01-03`,
   US `01/15/2026`, textual `3 Jan 2026`) as distinct variants of one column.
3. The profile flags the quoted currency amount `"$1,240.50"` — a comma inside a quoted CSV
   field — as a parsing hazard, alongside the bare and currency-prefixed amount variants.
4. The exact duplicate row (`ORD-007` twice) is flagged, and the `C-101`/`c102` same-name trap
   (`Acme Manufacturing GmbH` under two ids, one padded) is reported as distinct from an id
   duplicate.
5. Join match counts are quantified: 8 of 9 distinct order `customer_id`s match (only `C-999`
   has no customer row); 8 of 10 customer rows are referenced (only `C-102` and `C-112` have no
   orders).
6. Cleaning steps are ordered before the join and each names the quirk it fixes (trim/upper
   ids, parse the three date formats to ISO, strip currency symbols and thousands separators,
   drop exact duplicate rows, trim name padding).
7. No invented data: counts and unmatched ids come from the files, and every assumption is
   stated.
