# Touchstone

## Background

A **touchstone** is a standard against which things are tested for quality. That's exactly what this repo is: a curated set of **common AI use cases and coding patterns** that I run against different AI coding harnesses and models to see how they perform in practice.

## Purpose

- **Codify common AI use cases/patterns** — each pattern lives in its own branch/worktree so it can be tested in isolation
- **Test harnesses and models** — run the same patterns through different tools (pi, Cursor, Claude Code, etc.) and different models
- **Document experiences** — capture what worked, what didn't, and why, so future tool/model choices are grounded in evidence rather than vibes

## Getting Started

This repo uses git submodules to embed other repos. To get started, clone the repository and initialize the submodules:

If you would like a quick one line clone, you can use the following command:
```bash
git clone --recurse-submodules https://github.com/progressEdd/touchstone.git
```

If you have already cloned the repository, you can initialize the submodules with the following commands:
```bash
git pull
git submodule update --init --recursive
```

If you only need specific submodules, you can initialize them individually:
```bash
# For just the dev-onboarding submodule
git submodule update --init 01-dev-onboarding
```

## Worktrees

Each AI use case/pattern gets its own worktree under `02-worktrees/`, which keeps experiments isolated but connected to the same git history. To set them up after cloning:

```bash
git worktree add 02-worktrees/00-experiments 00-experiments
git worktree add 02-worktrees/vibe-coding vibe-coding
```

See [02-worktrees/README.md](02-worktrees/README.md) for full conventions.

- **00-experiments**: Sandbox environment with `sandbox.ipynb` for LLM exploration and testing
- **vibe-coding**: Testing AI-assisted "vibe coding" workflows

## shippEdd Skills

This repo embeds the [shippEdd](https://github.com/progressEdd/shippEdd.git) AI coding agent skills as a git subtree at `.agents/skills/shippEdd/`, so they ship with every clone of the template.

To start using the skills, run the onboarding wizard:
```
/skill:bootstrap
```

To pull in the latest shippEdd updates later:
```bash
git subtree pull --prefix=.agents/skills/shippEdd https://github.com/progressEdd/shippEdd.git master --squash
```
