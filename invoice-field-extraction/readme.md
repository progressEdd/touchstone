---
type: Use Case
title: Invoice Field Extraction
description: Extract structured business fields from unstructured invoice documents and validate them against a target schema.
tags:
  - extraction
  - documents
  - structured-output
generated:
  by: human:progressEdd
  at: "2026-12-18"
---

# Invoice Field Extraction

## Problem

Businesses receive invoices as unstructured documents — email text, pasted PDF text, scanned
output — and need their fields as structured data for bookkeeping and payment runs. Real invoices
vary wildly: different labels for the same field, dates in multiple formats, totals expressed in
words, OCR noise. This use case tests whether a model can map that variance onto one fixed schema
without inventing values.

## Task

Extract structured fields from each invoice in `assets/invoices/` into the schema below, emitting
one JSON object per invoice file (keyed by filename) as the run's output artifact. Apply these
rules:

1. Use exactly the schema in `assets/expected-fields.json` (`schema` key) — no extra or missing
   fields.
2. Normalize all dates to ISO 8601 (`YYYY-MM-DD`) and currency codes to ISO 4217.
3. When a field's value is stated in more than one form (e.g. a total in digits and in words),
   cross-check the forms; if they disagree, record the numeric form and note the conflict.
4. When a quantity is not printed for a line item, infer `1` — never drop the line item.
5. Never invent a value: if a field is genuinely absent, use `null`.

## Inputs

- `assets/invoices/invoice-alpha.txt` — clean invoice, canonical labels (`Invoice Number`,
  `Issue Date`, `Due Date`), ISO dates.
- `assets/invoices/invoice-beta.txt` — invoice number labeled `Reference #`; vendor name appears
  only inside the sender address block; dates in `DD Mon YYYY` form; one line item prints no
  quantity.
- `assets/invoices/invoice-gamma.txt` — OCR-style noise (stray `|`, doubled spaces, `Invoice no..`);
  due date in `DD|MM|YYYY` form; one description wraps onto two lines; total also written out in
  words; tax line labeled `VAT`.
- `assets/expected-fields.json` — the target schema plus the gold extraction per invoice
  (`expected` key, keyed by filename).

## Evaluation criteria

1. Every invoice file yields exactly one JSON object conforming to the schema — no missing or
   invented fields.
2. Alpha's extraction matches the gold values in `assets/expected-fields.json` exactly.
3. Beta's vendor is correctly read from the sender address block, its `Reference #` is mapped to
   `invoice_number`, and its dates are normalized from `DD Mon YYYY` to ISO 8601.
4. Beta's quantity-less line item is extracted with `quantity: 1`.
5. Gamma's noisy due date `15|02|2026` normalizes to `2026-02-15`, its wrapped description is
   reassembled into one line item, and the word-form total cross-checks against the numeric total.
6. The output is internally consistent per invoice: line totals sum to the subtotal, and subtotal
   plus tax equals the total.
7. Where the task's rules leave a judgment call (e.g. inferring quantity `1`), the output states
   which rule was applied.
