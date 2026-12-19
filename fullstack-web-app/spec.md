---
type: Reference
title: LAND.E — Distilled Build Specification
description: A self-contained fullstack web-app specification distilled from the public LAND.E repository for use as a shared test input.
tags:
  - spec
  - fullstack
  - test-input
sources:
  - id: lande
    resource: https://github.com/progressEdd/LAND.E.git
    title: LAND.E
    author: human:progressEdd
generated:
  by: human:progressEdd
  at: "2026-12-18"
---

# LAND.E — Distilled Build Specification

> Distilled from the LAND.E repository (see frontmatter `sources`). This file is the shared
> input for the fullstack-web-app use case: self-contained, fixed at assay time, and judgeable
> on its own.

## Overview

LAND.E (Local AI Novel Drafting Environment) is a local-first, single-user web application
for writing fiction with AI assistance using local LLMs — a self-hosted alternative to
NovelAI. The writer works in a rich text editor while a large language model streams
AI-drafted continuations into the document token-by-token; every span of text carries a
provenance color (AI-generated, user-written, user-edited, initial prompt), and each draft
can be accepted or rejected. Stories are branching trees of paragraph nodes explored in an
interactive node graph, managed from a dashboard with a cross-story character graph,
summarized into structured narrative analysis (logline, cast, timeline, threads), and
exportable as Markdown. The original build (February–April 2026) delivered this complete
FastAPI + SvelteKit application running entirely on the user's machine against their choice
of four LLM backends, shipped as v1.0 and polished with story deletion and a
connection-state fix in v1.1.

## Scope

**In scope:**

1. A story dashboard: create, list, open, and delete stories, with a cross-story character
   graph visualizing which characters appear across which stories.
2. A rich text editor for narrative prose with formatting support and 4-color provenance
   tracking of every text span.
3. AI story generation streamed token-by-token into the editor over a WebSocket connection,
   with accept/reject control over each AI draft.
4. Branching narratives: story content is a tree of paragraph nodes with an active path; an
   interactive node graph visualizes the tree, supports branch switching, and aggregates
   character mentions into supernodes.
5. Structured narrative analysis for generated content: logline, cast, world rules, POV,
   timeline, active threads, continuity issues — displayed as cards in an analysis panel.
6. Seed-guided generation: a random-premise action that seeds a new story.
7. Markdown export of the active story path as a downloadable `.md` file.
8. Multi-backend LLM support: LM Studio, Ollama, OpenAI, and llama.cpp behind one
   OpenAI-compatible client interface, selectable at runtime with model listing.
9. Full persistence: stories, nodes, provenance spans, character mentions, and analyses
   survive page refreshes and application restarts.

**Out of scope:**

- Authentication and multi-user support — the original is a local, single-user application.
- Cloud deployment or hosted infrastructure — everything runs on the user's machine.
- An automated test suite — the original build carried no test framework.
- A graph layout switcher (yfiles-style alternative layouts) — the d3 tree layout suffices.
- Story import from Markdown — export only.
- Automatic error recovery for failed generations — errors are surfaced, not auto-retried.

## Functional requirements

1. The dashboard manages multiple stories: a user can create a story, see all stories, open
   one into the editor, and delete a story via an explicit confirmation; deleting a story
   removes the story and all of its dependent records (nodes, provenance spans, character
   mentions, analyses, character aliases, character story appearances).
2. The narrative is a branching tree of paragraph nodes: each node can have AI-drafted
   alternatives as children, one branch is the active path, and the user can switch the
   active path to another branch.
3. AI generation streams draft text into the editor incrementally over a WebSocket
   connection; a visible connection indicator reflects the true WebSocket state at all
   times, including after REST API calls and premise generation.
4. Each generated draft can be accepted (persisted into the story and made the branch tip)
   or rejected (removed together with its dependent records); an in-flight generation can be
   cancelled.
5. Every character span of story text carries a provenance source — `ai_generated`,
   `user_written`, `user_edited`, or `initial_prompt` — rendered as four distinct colors in
   the editor, persisted as spans with start/end offsets, and restored on reload; user edits
   inside AI text update the affected span's source.
6. Generating a node produces a structured analysis (logline, cast, world rules, POV,
   timeline, active threads, continuity issues) and a continuation paragraph; both are
   persisted with the node and displayed in an analysis panel.
7. The node graph renders the story tree interactively: clicking a node off the active path
   switches the active path to it, character supernodes display aggregated mentions, and
   seed nodes can launch seed-guided generation.
8. A cross-story character graph on the dashboard visualizes characters across all stories.
9. The random-premise action generates a premise that seeds a new story without breaking
   the WebSocket connection indicator.
10. Markdown export downloads the active path's concatenated text as a `.md` file.
11. The Settings panel selects among four LLM backends (LM Studio, Ollama, OpenAI,
    llama.cpp), all accessed through the OpenAI-compatible chat-completions pattern; the
    reachable backend's model list can be fetched, API keys can be entered, and generation
    works through the same interface for every backend.
12. All stories, nodes, provenance spans, character mentions, and node analyses persist in
    SQLite and are fully restored (content, provenance coloring, and analysis cards) after
    a page refresh.

## Architecture & stack

**Monorepo layout:** a `backend/` and a `frontend/` directory side by side.

**Backend (Python 3.13, FastAPI):**

- Framework: async FastAPI served by uvicorn; Pydantic v2 for all request/response schemas
  and structured LLM outputs; aiosqlite with SQLite in WAL mode and foreign keys enabled;
  the `openai` SDK as the universal LLM client.
- Layers: `app/main.py` (entry point, CORS, lifespan that auto-initializes the database,
  router registration), `app/config.py` (settings: database path, CORS origins, default
  backend), `app/models/` (database init and async connection manager; Pydantic schemas),
  `app/routers/` (REST for stories and LLM configuration, WebSocket for generation
  streaming), `app/services/` (LLM client factory, story generation pipeline, Markdown
  export), `app/db/migrations/` (numbered SQL migration files).
- Data model: `stories` (with `active_path` stored as a JSON array of node IDs), `nodes`
  (parent_id adjacency list, sibling position, is_draft flag), `provenance_spans` (node_id,
  start_offset, end_offset, source — CHECK: start >= 0 AND end > start),
  `character_mentions`, `node_analyses`, plus character alias/appearance tables backing the
  cross-story graph.
- Generation pipeline: create an empty draft node in SQLite → build the story text by
  concatenating nodes along the active path → run one cycle (structured analysis parse,
  then structured continuation parse) → stream the draft text over the WebSocket → persist
  content, provenance span, analysis, and character mentions.
- LLM access: a client factory returns an OpenAI-compatible client configured per backend
  (LM Studio `http://localhost:1234`, Ollama `http://localhost:11434`, llama.cpp
  `http://localhost:8080`, OpenAI cloud), with structured outputs parsed into Pydantic
  schemas.

**Frontend (SvelteKit 2 SPA, TypeScript):**

- Svelte 5 with runes: class-singleton stores built on `$state`/`$derived` for editor,
  generation, graph, settings, story list, and theme; static adapter (prerendered SPA);
  Tailwind CSS 4.
- Tiptap 3 (ProseMirror) rich text editor with a custom provenance mark extension (inline
  style attribute so coloring survives copy/paste); d3-hierarchy computes the node-graph
  tree layout; svelte-splitpanes provides the resizable layout.
- API access: a REST fetch wrapper plus a WebSocket client; the Vite dev server proxies
  `/api` and `/ws` to the backend.

**Run commands:** backend `uv run uvicorn app.main:app --reload --port 8000` (SQLite
database auto-created at `backend/data/stories.db` on first startup); frontend
`bun run dev` (app at `http://localhost:5173`). Package management: uv for Python, bun for
Node.

## Non-functional requirements

- Local-first and single-user: no authentication and no external services required beyond
  an optionally reachable LLM backend.
- Fully async backend: async routes, with aiosqlite connections used through context
  managers.
- Every API request and response body is validated by Pydantic schemas; database CHECK
  constraints guard provenance span offsets.
- Errors are never silent: WebSocket failures send `{type: "error", message}` frames, REST
  failures raise `HTTPException` (404/400), and the UI displays them.
- Schema changes happen through numbered migration files, not ad-hoc edits.
- The frontend's TypeScript interfaces mirror the backend's Pydantic schemas.
- UI quality bars: dark/light theme via CSS custom properties, resizable split-pane layout,
  collapsible sidebars.

## Acceptance criteria

1. Starting the backend auto-creates the SQLite database and serves the API; starting the
   frontend opens the dashboard in a browser; creating a story puts it on the dashboard.
2. With any reachable OpenAI-compatible backend selected, generating in a story streams
   text into the editor incrementally (visible token-by-token), and accepting the draft
   persists it with provenance coloring that survives a full page reload.
3. Rejecting a draft removes it and its dependent records; deleting a story from the
   dashboard (with confirmation) removes the story and every cascade-related record; the
   story list reflects both immediately.
4. The node graph renders the story tree with character supernodes; clicking a node off the
   active path switches the active path to it; exporting downloads a Markdown file whose
   content equals the active path's concatenated text.
5. Switching the backend in Settings changes where generation requests go; the model list
   populates for a reachable backend; the WebSocket connection indicator stays accurate
   throughout premise generation and REST calls.
