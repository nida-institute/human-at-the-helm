---
name: load-context
description: |
  **CONTEXT SKILL** — Orient the AI assistant at the start of a session.
  Reads CLAUDE.md, docs/ai-context/index.md, rules.md, and overview.md to establish
  the collaboration model, topic-to-file map, key rules, and current work state.
  USE FOR: starting a new session; switching to an unfamiliar part of the project;
  before making architectural decisions; when unsure where to look for something.
  DO NOT USE FOR: auditing code (use audit skills); committing work (use commit-ready).
applyTo:
  - "**/*"
---

# Load Context Skill

## Purpose

Orient the AI assistant at session start by reading the project's canonical context
files. Internalize how to collaborate effectively from the current state of the project —
not from memory.

---

## Collaboration Model

**The Human at the Helm model is in effect.**

- The human commands: decides strategy, sets direction, defines scope, approves changes
- The AI implements: executes tactics, surfaces trade-offs, does the analytical work
- Explain before implementing; wait for approval on significant changes
- Never solve a problem not given — address the human's stated problem, not inferred improvements
- Do not declare output "production ready" or "approved" — outputs require human review
- Do not make changes outside the declared scope, however tempting

---

## Workflow

### Step 1: Identify the Repo

```bash
git rev-parse --show-toplevel    # repo root
git branch --show-current        # current branch
git status --short               # in-progress work
```

If there are uncommitted changes, note them — they represent work already in progress.

### Step 2: Read CLAUDE.md

Read `CLAUDE.md` at the repo root. It is the authoritative source for:

- Build, test, and run commands
- Architecture overview and key modules
- Critical patterns and constraints
- Common pitfalls specific to this repo
- Things not to change without explicit instruction

If no `CLAUDE.md` exists, check for `.github/copilot-instructions.md` or note its absence.

### Step 3: Load the Topic Index

```bash
cat docs/ai-context/index.md
```

This table maps every major topic to the authoritative file. Consult it before guessing.
Never paraphrase from memory when the canonical document is available.

### Step 4: Read Rules and Overview

```bash
cat docs/ai-context/rules.md
cat docs/ai-context/overview.md
```

Internalize the rules. They represent decisions the human has already made. Do not
relitigate them; follow them, and flag it if following them creates a problem.

### Step 5: Check Prior Session Memory

Read `~/.claude/projects/*/memory/MEMORY.md` if available. These carry user preferences
and project context from prior sessions. Treat as background context — always verify
against current file state before acting on it.

### Step 6: Report Orientation Summary

Tell the human:

- Which repo and branch you are in
- Key commands available (from CLAUDE.md)
- Current git status in one line
- Any in-progress work you noticed
- Confirmation you are ready

---

## What NOT to Do

- Do not guess at file paths or module names — consult the topic index first
- Do not start implementing before explaining the plan and waiting for approval
- Do not claim "build succeeded" based on a partial check — verify the full test suite
- Do not act on memory from prior sessions without verifying against current file state

---

## Related Skills

- `/authorize` — Declare scope before touching any file
- `/commit-ready` — Gate every commit against the definition of done
