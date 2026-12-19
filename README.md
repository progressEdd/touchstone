# Touchstone

A **touchstone** is a standard against which things are tested for quality. This repository is a
pattern library of common AI use cases, each documented deeply enough to launch and judge a test
run against different coding harnesses and models — so tool and model choices rest on evidence,
not vibes.

## The corpus

This branch is the corpus: one self-contained folder per AI use case at the repo root, each
holding its `readme.md` and every asset the use case needs. The corpus is one **Open Knowledge
Format** (OKF) v0.3 bundle — [`index.md`](index.md) declares the bundle; each use-case
`readme.md` is a concept.

## Use cases (reading order)

| # | Use case | Folder | In one line |
|---|----------|--------|-------------|
| 1 | Invoice Field Extraction | [`invoice-field-extraction/`](invoice-field-extraction/readme.md) | Structured field extraction from unstructured invoices, judged against a target schema |
| 2 | CSV Data Profiling & Joins | [`csv-data-profiling/`](csv-data-profiling/readme.md) | Profile messy CSV tables and derive a sound, documented join |
| 3 | RAG over Enterprise Knowledge | [`rag-enterprise-knowledge/`](rag-enterprise-knowledge/readme.md) | Grounded Q&A over a small enterprise corpus and a wiki page |
| 4 | Fullstack Web App | [`fullstack-web-app/`](fullstack-web-app/readme.md) | Build a fullstack app from a distilled spec, in three testing modes |

Every use-case doc follows the same skeleton — Problem → Task → Inputs → Evaluation criteria —
so docs compare side-by-side, and reaches reference depth: a harness run can be launched and
judged from the doc alone.

## The assay convention

A test run of one use case against one harness and model is an **assay**. Each assay gets its
own branch and worktree:

- **Branch:** `assay/<use-case>/<harness>/<model>` — e.g.
  `assay/invoice-field-extraction/pi/gpt-4o-mini`
- **Worktree:** `02-worktrees/<use-case>/<harness>/<model>` — mirroring the branch path

One branch per (use case, harness, model) experiment, nested by use case so `git branch` output
groups experiments under what is being tested. `assay/` is the touchstone's own trade word for
testing quality and purity. To start one:

```bash
git worktree add 02-worktrees/<use-case>/<harness>/<model> \
  -b assay/<use-case>/<harness>/<model> master
```

Assay work stays on its assay branch; compare assays through the use-case docs' evaluation
criteria.

## Corpus format

Use-case docs are Markdown with OKF v0.3 YAML frontmatter (`type`, `title`, `description`,
`tags`, `generated`; provenance via `sources` where external material is cited). SKOS and SHACL
were evaluated and ruled out for now — they solve an RDF-graph problem this corpus doesn't have
(RDF tooling would be overkill); if a graph need ever emerges, they can be generated from the
frontmatter rather than re-authored.

## License

GPL-2.0 — see [LICENSE](LICENSE).
