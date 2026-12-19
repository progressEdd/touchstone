---
map-impact: planned   # none | drift | planned — CONTEXT decisions 1/5/6/8 rebuild master into the flat corpus, re-architecting what codebase/architecture.md + conventions.md describe
---

# Phase 01-ai-use-case-corpus Research

**Researched:** 2026-12-18 — background run inline

## Question

Four open questions parked from grilling (`.planning/phases/01-ai-use-case-corpus/01-CONTEXT.md` "Open questions"):

1. What exactly does OKF v0.3 require per concept file — the complete frontmatter field list (required vs optional, each field's format), and how do concept IDs relate to file paths?
2. How do OKF's bundle mechanics map onto the settled layout (one self-contained folder per use case, `readme.md` as the concept doc, assets alongside)? Does the spec expect any bundle-level manifest or index?
3. What lightweight, non-RDF validation options exist for OKF-style Markdown+YAML frontmatter — does the spec require any validation at all, and what is the simplest sound check?
4. Does OKF v0.3 carry provenance/attestation fields suited to citing LAND.E (the public repo behind the distilled `spec.md`, per CONTEXT decision 13 / UC-07) as the origin of derived content?

**Source of truth:** OKF v0.3 `SPEC.md`, re-verified live today from `https://raw.githubusercontent.com/open-knowledge-format/open-knowledge-format/main/SPEC.md` (943 lines; header reads "Version 0.3"; no git tags/releases exist in that repo — `main` is the only reference). All § references below point into that document. The OKF repo's own tooling was read from `main` the same day.

## Findings

### Q1 — Per-concept frontmatter: the complete field list

**Frontmatter syntax rules (§4, applies to every frontmatter block):**
- File MUST start with a line that is exactly `---`; the block ends at the next line exactly `---`.
- The frontmatter MUST parse as a **YAML 1.2 mapping with the core schema**.
- MUST NOT contain duplicate keys (consumers MAY reject).
- SHOULD quote values that look like numbers or booleans (`okf_version: "0.3"`).
- SHOULD NOT use custom YAML tags; a producer modifying a file SHOULD NOT re-serialize values it did not change (keeps diffs small).

**Required fields — exactly one:**
- `type`: a short string identifying the kind of concept. No central registry of type values; consumers MUST accept unknown types (treated as generic concepts). "A concept that has only `type` is fully conformant" (§4.1, §11).

**Optional core fields (§4.1):**

| Field | Format |
|---|---|
| `title` | display name for humans; if absent, consumers MAY derive one from the filename |
| `description` | one sentence (used by index generators, search snippets) |
| `resource` | URI identifying the underlying asset the concept describes; abstract ideas have none; a path field (§6.2 resolution rules) |
| `tags` | YAML list of short strings (§11.2: a scalar is one tag — consumers MUST NOT split on commas; a single item may be written as a bare scalar or one-item list) |

**Optional provenance / trust / lifecycle families (§5, all optional; absence is meaningful but never rejected):**

| Field | Format |
|---|---|
| `sources` | list of entries. Per entry: `resource` **REQUIRED in the entry** — an absolute URL, a bundle path, or an unfollowable scope descriptor ("all queries in project X"); optional `id` (stable key; SHOULD be present when the body cites the source), `title`, and credibility signals `author` (actor), `usage_count` (number, read over `usage_window`), `last_modified` (timestamp) |
| `usage_window` | sibling written once per concept: `{ from, to }`; a single `sources` entry MAY carry its own override |
| `generated` | `{ by, at }` — `by` REQUIRED within `generated` (an actor); `at` = timestamp of the last *meaningful* content change (trivial edits don't bump it) |
| `verified` | list of events (a bare `{ by, at }` mapping MUST be treated as a one-item list); each event requires `by` AND `at`; events missing either are ignored by consumers |
| `status` | `draft` \| `stable` \| `deprecated`; absent = `stable`; any unknown value is *not* stable (filtered out of "current knowledge") |
| `superseded_by` | one path (§6.2); has meaning only with `status: deprecated`; retirement pattern = keep a deprecated stub at the old path pointing at the new one (§5.4) |
| `stale_after` | absolute instant; stale when `now >= stale_after`; empty/null = absent; an unparseable value is never treated as fresh |

**Computation fields — only for `type: Attested Computation` (§10.2):** `runtime` (REQUIRED for this type), `parameters` (list of `{ name, type, required }`; `name`+`type` REQUIRED per entry, `required` defaults false), `computation` (path to the computation file, alternative to an inline fenced block under a `# Computation` heading), `executor` (`{ resource, receipt }`), `attester` (`{ resource }` — deterministic, no LLM). Not applicable to the four seed use-case docs unless a use case later wants attestable numbers.

**Extension keys (§4.1):** permitted at any level, including inside spec-defined mappings; consumers MUST NOT reject unknown keys; future OKF versions will never define keys starting `x-`; producers SHOULD name custom keys `x-<producer>-<name>`.

**Cross-cutting formats:**
- *Timestamps* (§5): RFC 3339 only — `date-time` with offset (`"2026-06-30T14:00:00Z"`) or `full-date` (`"2026-06-30"`, = start of that day UTC). Quoted string or YAML-native both accepted. A date-time without an offset is invalid (§13.2).
- *Actors* (§7): `<producer>/<version>` for agents/tools (`reference_agent/gemini-2.5-pro`) or `<scheme>:<id>` — defined schemes `human:`, `team:`, `process:`; custom schemes allowed and treated as non-human. Only `human:` actors earn the human-reviewed trust tier.
- *Body* (§4.2): CommonMark + GFM tables + `[^label]` footnotes. **No body sections are required** — so the CONTEXT decision-11 skeleton (Problem → Task → Inputs → Evaluation) is fully compatible; OKF only gives *conventional* meaning to `# Schema`, `# Examples`, `# Computation`.
- *Per-claim attribution* (§5.1): Markdown footnotes whose label is a `sources[].id` — the footnote label is a join key, not prose.

**Concept ID ↔ file path (§2):** "Concept ID: The path of the concept's file within the bundle, with the `.md` suffix removed." The mapping is 1:1 by construction — `tables/orders.md` is concept ID `tables/orders`; a file at the bundle root is a root-level ID. Renaming/moving a file *changes* the ID; §5.4's guidance is to leave a deprecated stub with `superseded_by` at the old path so links survive. Paths are case-sensitive and space/reserved characters must be percent-encoded (§6).

### Q2 — Bundle mechanics vs the settled layout (one folder per use case, `readme.md` + assets)

**What a bundle is (§2, §3):** a self-contained hierarchical directory of Markdown concept files plus assets — "Producers organize concepts in the way that is best for the knowledge." The domain-independent structure is a plain directory tree; subdirectories are just groups. A bundle MAY be distributed as a git repo (RECOMMENDED), a tarball/zip, or — key for touchstone — **"a subdirectory in a larger repository"** (§3). "A bundle-root `index.md` with frontmatter (§8.1) identifies the bundle root when the bundle is a subdirectory of a larger repository" (§2, Bundle root).

**How the settled layout maps (facts, not a decision):**
- Non-`.md` files are **assets** (§3.2 rule 3): not concepts, but valid link/path targets and embeddable (images). So assets alongside a use-case doc are first-class bundle citizens — no manifest for them, they're just files.
- `.md` files **without frontmatter or without a non-empty `type` are NOT concepts** — consumers skip them and they don't affect conformance. The spec explicitly blesses this: "This rule lets a bundle contain files such as `README.md`, `AGENTS.md`, `CONTRIBUTING.md`, and `SKILL.md`" (§3.2 rule 2). A lowercase `readme.md` with a non-empty `type` IS a concept; `readme.md` is not a reserved name (§3.1 reserves only `index.md` and `log.md`).
- Two conformant mappings exist, and the spec leaves the choice to the producer:
  - **(A) repo root = one bundle.** Each use-case folder is a subdirectory holding its concept doc + assets; the library `README.md` (no concept frontmatter) is skipped as a non-concept; bundle metadata (`okf_version`, bundle `title`/`description`/`license`) would live in a bundle-root `index.md` (§8.1) — a small extra file at repo root, or none (see below).
  - **(B) each use-case folder = its own bundle.** `readme.md` is the bundle's sole concept, assets alongside; each folder is independently clonable/shippable (it already is, per CONTEXT constraint "self-contained"). Bundle metadata would need a per-folder `index.md` — again optional.
- One asymmetry worth knowing: **bundle metadata keys are only defined for bundle-root `index.md`** (§8.1: `okf_version`, `title`, `description`, `license`). There is no spec slot for `okf_version` in a `README.md` — if the README carries concept frontmatter it becomes a concept, not the bundle-metadata carrier.

**Does the spec expect a manifest or index?** No manifest exists anywhere in OKF. `index.md` MAY sit in any directory, is always optional, and §8 defines it as a human/agent-facing listing (title-link + description entries under headings) for progressive disclosure — a *navigation convention*, not a registry. §11.1 defines bundle conformance as exactly two checks: (1) every frontmatter block in `.md` files under the bundle root parses as a YAML mapping; (2) reserved files (`index.md`, `log.md`) agree with §8/§9 **when present**. §11.2: consumers MUST NOT reject a bundle because of "Missing optional frontmatter fields. Unknown `type` values. Unknown extension keys. Broken links. Missing `index.md` files." The only index-adjacent normative nudge: producers **SHOULD** put a bundle-root `index.md` with `okf_version` in each bundle (§8.1). Tags need no collecting file either: "OKF does not specify a file format that collects documents by tag" — tag views are generated by scanning frontmatter at read time (§3.1).

**Related conveniences:** `references/` is a conventional (non-required) home for copies of external material and run instructions (§6.3); `log.md` is an optional per-scope change history, no frontmatter, ISO `YYYY-MM-DD` headings newest-first (§9) — optional adjuncts a use-case folder could adopt, never required.

### Q3 — Validation: what the spec requires, and the simplest sound check

**The spec requires no validation at all.** §1: "OKF has no schema registry, no central authority, and no required tools. If you can `cat` a file, you can read OKF." Conformance (§11.1) is declarative and tiny (the two checks listed under Q2), and consumers are aggressively liberal (§11.2 — must accept unknown keys/types, missing optionals, broken links, absent indexes). Nothing in OKF v0.3 touches RDF, SKOS, or SHACL — consistent with CONTEXT decision 2.

**Simplest sound check** = exactly §11.1, implementable in ~50 lines: walk tracked `.md` files (skip dot-paths, §3.2 rule 4); for each file starting with `---`, parse the frontmatter as a YAML mapping and fail on parse error, non-mapping result, or duplicate keys; warn on `.md` files with no frontmatter or empty `type` (§3.2 rule 2 says validators SHOULD warn — they're not concepts); if `index.md`/`log.md` exist, check their §8/§9 shapes. Field-shape checks beyond that (RFC 3339 timestamps, actor syntax, `status` vocabulary, `verified` events carrying `by`+`at`) are cheap additions but are *shape* hygiene, not conformance.

**Official tooling already exists (verified today in the OKF repo):**
- `skills/okf-generate/scripts/validate.py` — single-file, stdlib + PyYAML only, Apache-2.0 (Copyright 2026 Google LLC). Usage: `validate.py BUNDLE_ROOT [--json] [--strict] [--now DATETIME]`; exit 0/1/2. Its own docstring: "Errors are conformance failures under SPEC.md section 11.1. Warnings are values that do not follow the other sections" — e.g. `E002` frontmatter not a YAML mapping, `E007` duplicate keys, `E005`/`E006` log.md format, `W120` "not a concept: no frontmatter / no non-empty type", `W125` missing bundle-root `index.md` with `okf_version`. It also validates timestamps, actors, `status`, tags, `generated`/`verified` shapes, SPDX `license`, and computation fences. `--strict` promotes warnings to failures.
- `skills/okf-consume/scripts/scan.py` — consumer-side scanner (346 lines, same deps): `scan.py BUNDLE_ROOT [--type] [--tag] [--grep] [--current] [--stale] [--deprecated] [--unverified] [--json]`, applying the §3.2/§5.3/§5.4/§5.5/§11.2 rules — useful for building the README's per-use-case view from frontmatter.
- Caveat: the OKF repo has **no git tags or releases** (GitHub tags API returns empty) and the spec is pre-1.0 — "Before 1.0, a minor version MAY contain breaking changes" (§12). If the validator is adopted, pin/fork a copy rather than tracking `main`.

**Repo-side constraint (from the codebase map, `.planning/codebase/stack.md` + `testing.md`):** no Python tooling or test runner exists at the repo root, and UC-01 pins new-`master` to README + LICENSE + `.gitignore` + use-case folders only — so a committed validator has no machinery home on the corpus branch. Any validation would be run ad hoc (script lives elsewhere or is vendored transiently), which the spec's zero-tooling stance fully permits.

### Q4 — Provenance/attestation fields for citing LAND.E

**Yes for provenance; "attestation" is a different mechanism and does not apply.** OKF v0.3 has no `derived_from` field — "Deeper lineage (an explicit external `derived_from`, or data lineage) is out of scope for v0.3" (§5.1). `sources` is the one provenance mechanism, and it is purpose-built for exactly the LAND.E case:

- `sources[].resource` (REQUIRED per entry) takes an **absolute URL** — the public LAND.E repo (or the specific tree/paths the spec was distilled from) — or an in-bundle path to the distilled `spec.md` itself (`sources[].resource` is a path field, §6.2; external and internal sources may be recorded side by side).
- `sources[].id` + **footnote attribution** (§5.1): the use-case doc's claims about LAND.E can carry `[^lande]`-style footnotes whose labels join into the `sources` entry — per-claim citation without a body citations list.
- `sources[].title`, `.author` (actor — e.g. the LAND.E maintainer as `human:<id>`), `.last_modified` are the optional credibility signals; `usage_count`/`usage_window` fit live dashboards, not a static repo cite (§5.1 says read `usage_count` as liveness/trend).
- Trust fields record the *derivation act*: `generated: { by, at }` names who/what wrote the distilled spec (actor convention §7: `human:<id>` or `<producer>/<version>`), and `verified` records who confirmed the distillation against LAND.E — a current `human:` verification (at ≥ `generated.at`) makes the doc human-reviewed (§5.3).
- **Attested Computation (§10) is not this.** It attests that a numeric computation ran via a sanctioned `computation`/`executor`/`attester` chain — irrelevant to citing a source repo. The right families for LAND.E are `sources` (provenance) + `generated`/`verified` (trust).

**One nuance for the executor:** `fullstack-web-app/spec.md` ends in `.md`, so it is either (a) a non-concept — no frontmatter, consumers skip it, explicitly permitted (§3.2 rule 2) — or (b) a typed concept, e.g. `type: Reference` (an example value in §4.1), which makes it a first-class node with its own provenance/trust frontmatter. Both are conformant; UC-07's "provenance linked" works either way (from the readme's `sources`, or from the spec's own frontmatter in option b).

## Recommendation

For the planner: treat §4.1 + §5 as the corpus's working schema — `type` (required) plus the working set `title`, `description`, `tags`, `sources`, `generated`/`verified` on every use-case readme, everything else held in reserve; CONTEXT's decision-11 body skeleton needs no OKF concessions since no body sections are required. The bundle-granularity question (repo root as one bundle vs one bundle per use-case folder) is a genuine open choice the spec delegates to the producer — it only affects where `okf_version`-bearing `index.md` can live; either mapping is conformant and both keep `readme.md` as a legitimate concept file. For validation, the simplest sound check is the OKF project's own single-file `validate.py` (PyYAML-only) run ad hoc from outside the corpus branch — or a ~50-line YAML-parse + non-empty-`type` script if zero external code is preferred; nothing in the spec mandates either. For LAND.E, cite via `sources` (repo URL + in-bundle `spec.md` path, per-claim footnotes keyed on `sources[].id`) with `generated`/`verified` recording the distillation — and skip §10 attestation machinery entirely.

## Risks / unknowns

- **LAND.E URL is not on file anywhere.** Grepped `.planning/`, `README.md`, `00-dev-log/`, todos: the repo names "LAND.E" (`.planning/REQUIREMENTS.md` UC-07, CONTEXT decision 13) but records no URL, and likewise nothing for NeuroNarrate (sibling exemplar). The executor must mint the canonical repo URL(s) when writing `sources[].resource` — this research could not verify them from the repo.
- **Bundle granularity is an open choice.** One bundle (repo root) vs one bundle per use-case folder both conform; they differ in where `okf_version`/bundle metadata can live (bundle-root `index.md` only, §8.1) and in whether the library README index doubles as the §8-style index. Spec gives no preference beyond a SHOULD for a bundle-root `index.md` with `okf_version`.
- **OKF is pre-1.0 with no releases/tags.** `main` is the only reference; §12 allows breaking changes in any pre-1.0 minor (v0.3 itself shipped two). Pin the spec copy and any adopted scripts; don't track `main` blindly.
- **No committed validator home on the corpus branch.** UC-01 excludes machinery from new-`master`; validation runs ad hoc unless the planner decides otherwise (e.g. tool stays on the `00-dev-starter` line).
- **`sources[].resource` as scope descriptor** is legal but unfollowable — for LAND.E use a concrete URL so consumers can actually check the origin (§5.1's two resource forms).
