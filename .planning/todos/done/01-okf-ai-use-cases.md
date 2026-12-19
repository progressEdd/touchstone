---
name: okf-ai-use-cases
captured: 2026-12-18
what: "document touchstone's AI use cases using the Open Knowledge Format (OKF); SKOS/SHACL were recommended but relevance to this use case is unclear"
severity: low
context: "Pick the documentation format for touchstone's AI-use-case corpus: adopt OKF v0.3 (Markdown + YAML frontmatter), and settle whether SKOS/SHACL (RDF-stack tools) add anything here or are overkill."
files: none
---

## Problem

Touchstone's whole purpose is codifying common AI use cases and documenting harness/model experiences (per README), but that knowledge has no defined documentation format. OKF is the candidate; a recommendation of SKOS and SHACL arrived alongside it with no check of whether they actually fit touchstone's use case.

## Solution

Adopt OKF for the corpus: a knowledge bundle — a directory of Markdown concept files with YAML frontmatter — documenting each AI use case, with the format decision made only after confirming whether SKOS/SHACL apply.

## Research

- OKF spec (v0.3): https://github.com/open-knowledge-format/open-knowledge-format/blob/main/SPEC.md — verified: a bundle is a directory tree of Markdown files with YAML frontmatter; one concept per `.md` file, concept ID = file path; frontmatter makes provenance, trust, freshness, lifecycle, and attestation first-class; no schema registry, no central authority, no required tools ("if you can `cat` a file, you can read OKF"). Explicit non-goals: no fixed taxonomy of concept types, and it does not replace domain-specific schemas.
- SKOS reference: https://www.w3.org/TR/skos-reference/ — verified: W3C common data model for sharing and linking knowledge organization systems (thesauri, classification schemes) via the Web; built on RDF/RDFS/OWL.
- SHACL: https://github.com/w3c/data-shapes — W3C Data Shapes WG repo; SHACL is a constraints/shapes language for validating RDF graphs.
- Comparison in hand: SKOS and SHACL are RDF-stack tools (vocabularies and graph validation); OKF is plain Markdown + YAML with no tooling beyond git. Touchstone's stated needs — human-readable, diffable, per-use-case docs living in a git repo of worktrees/submodules — map directly onto OKF; SKOS/SHACL would only pay off if an RDF knowledge graph with formal vocabulary alignment and shape validation were a goal.

## Decisions

none
