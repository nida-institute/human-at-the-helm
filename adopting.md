# Adopting Human at the Helm

## Starting Point

Human at the Helm is a set of practices, not a framework to install. Adopting it means changing how you work with AI — not adding a new tool.

The minimum viable adoption for a software project is three things:

1. A `CLAUDE.md` (or `.github/copilot-instructions.md`) that is the AI's constitution for your repository
2. A `docs/ai-context/` directory with at least `index.md` and `rules.md`
3. The habit of asking the AI to explain before it implements

Everything else in this repository — the skills, the templates, the fuller disciplines — builds on that foundation.

## For a Team

The hardest part of introducing this methodology to a team is not the tooling. It is convincing people that the discipline is worth the friction.

The argument that works in practice: **AI overreach is invisible until it is expensive.** Scope creep looks like progress. Architecture drift looks like initiative. False confidence looks like a clear answer. The disciplines exist because these failures compound across sessions and across contributors in ways that are hard to see and hard to undo.

Start with one project. Use the templates. Run a few sessions with the authorize and commit-ready skills. The discipline becomes its own argument once the team has experienced catching a misunderstanding before it became a commit.

## What to Set Up

### 1. Repository Constitution

Every repository should have a file the AI reads at the start of every session. In Claude Code this is `CLAUDE.md`; in GitHub Copilot it is `.github/copilot-instructions.md`. This file should cover:

- What the project is and what it is not
- Build, test, and run commands
- Architecture: the layers, how they communicate, what belongs where
- Import constraints or module boundaries
- Things not to change without explicit instruction
- Common pitfalls

Use the [CLAUDE.md template](templates/CLAUDE.md) as a starting point.

### 2. AI Context Directory

Copy the [`templates/ai-context/`](templates/ai-context/) directory into your project's `docs/` directory and fill it in:

- `index.md` — topic map: what concept lives in which file
- `rules.md` — the constraints that must hold across every session
- `overview.md` — architecture and workflow in plain prose
- `github-workflow.md` — how issues, branches, PRs, and commits work in this project

### 3. Skills

Copy the skills you want to use into your project's `.claude/skills/` directory, or install them globally in `~/.claude/skills/`. The five core skills are:

- [`skills/load-context/`](skills/load-context/) — Orient the AI at the start of every session
- [`skills/authorize/`](skills/authorize/) — Declare scope before touching any file
- [`skills/commit-ready/`](skills/commit-ready/) — Gate every commit against the definition of done
- [`skills/stand-down/`](skills/stand-down/) — Reassert human authority when the AI has been drifting
- [`skills/handoff/`](skills/handoff/) — Capture session state when work is still in flight

### 4. Disciplines

Copy [`disciplines/`](disciplines/) into `docs/ai-context/disciplines/`. The essays explain the failure modes the methodology answers; the operational rules are what a session is held to day to day. [`disciplines/README.md`](disciplines/README.md) separates the two.

`load-context` reads this directory at the start of every session, so a rule that lives here is a rule the AI has actually seen.

### 5. The Habit

The skill files matter less than the habits. The core habit is: **before the AI touches a file, it tells you what it is going to do and why.** If that explanation reveals a misunderstanding, the cost is one exchange. If it does not, you proceed with confidence. Either way you win.
