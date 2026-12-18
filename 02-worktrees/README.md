# Git Worktrees

This directory contains git worktrees for parallel development workflows.

## What are git worktrees?

Git worktrees allow you to work on multiple branches simultaneously without switching back and forth. Each worktree is a separate working directory linked to the same repository.

In this project, each worktree typically represents a **common AI use case or pattern** to be tested against different harnesses and models.

## Usage

### Create a new worktree
```bash
# For existing branch
git worktree add 02-worktrees/branch-name branch-name

# For new branch
git worktree add 02-worktrees/new-feature -b new-feature
```

### Create a new branch based on an existing worktree
```bash
# Creates a new worktree with a new branch forked from an existing branch
# git worktree add 02-worktrees/<worktree-dir> -b <new-branch-name> <source-branch>
git worktree add 02-worktrees/experiments-petri-dish -b experiments-petri-dish 00-experiments
```

### List all worktrees
```bash
git worktree list
```

### Remove a worktree
```bash
git worktree remove 02-worktrees/branch-name
```

## Quick Setup

To set up the worktrees after cloning:

```bash
git worktree add 02-worktrees/00-experiments 00-experiments
git worktree add 02-worktrees/vibe-coding vibe-coding
```

## Available Worktrees

- **00-experiments**: Sandbox environment with `sandbox.ipynb` for LLM exploration and testing
  ```bash
  git worktree add 02-worktrees/00-experiments 00-experiments
  ```
- **vibe-coding**: Testing AI-assisted "vibe coding" workflows
  ```bash
  git worktree add 02-worktrees/vibe-coding vibe-coding
  ```

## Notes

- Worktree directories are not tracked in git (only this README is)
- Each worktree has its own working directory but shares the same git history
- You can have multiple worktrees checked out at once for different branches
- When adding a new AI use case/pattern, create a branch and worktree for it, then document it in the "Available Worktrees" section above and in the main README
