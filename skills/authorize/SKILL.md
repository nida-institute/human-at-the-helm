---
name: authorize
description: |
  **WORKFLOW SKILL** — Authorization workflow. Declare scope before touching any file.
  Verify authorization, state exactly what will change and what will not, and
  get explicit approval before implementation begins.
  USE FOR: before starting any non-trivial task; before touching a file that wasn't
  explicitly named; whenever tempted to "improve" something adjacent to the task.
  DO NOT USE FOR: read-only tasks (research, answering questions, audits).
applyTo:
  - "**/*"
---

# Authorization Workflow

## Core Principle: Human Decides, AI Implements

Design decisions belong to the human. They live in GitHub issues, plans, and documents.
The AI's job is to implement exactly what is specified — nothing more, nothing added
"while I'm in here." Every change to every file requires prior authorization.

Run this skill **before opening any file to edit**.

---

## Step 1: State the Authorization

Identify what authorizes this work. One of:

- **GitHub issue:** `gh issue view <N>` — quote the relevant requirement
- **Explicit human instruction:** quote the exact instruction from this session
- **Approved plan:** name the plan document and the specific item

If no authorization exists: **stop**. Do not proceed. Say:
> "I don't have authorization for this change. Should I file an issue first?"

---

## Step 2: Declare the Scope

State exactly:

**What will change:**

- File: `path/to/file.ts` — what specifically will be modified (function, behavior, lines)
- File: `path/to/other.json` — what specifically will be modified

**What will NOT change** (name things that might be tempting but are out of scope):

- Any file not listed above
- Any behavior not explicitly requested
- Any "while I'm in here" cleanup or improvements

**What the change will NOT do:**

- Will not add features beyond what was asked
- Will not refactor surrounding code
- Will not fix adjacent issues noticed during implementation

---

## Step 3: Ask About Written Record

Ask the human:
> "Should I create a plan file, a GitHub issue, or neither before we proceed?"

Wait for the answer. If a plan or issue is requested, create it and show it before asking for sign-off.

---

## Step 4: Get Sign-Off

Present the scope declaration and wait for explicit confirmation before touching any file.

---

## Step 5: Write the Failing Test First

Before touching any implementation file:

- **If testable:** write the failing test first, confirm it fails, then implement.
- **If not testable** (e.g. configuration, documentation): state explicitly why before proceeding.

Do not skip this step silently.

If during implementation you discover something worth fixing that wasn't in scope:
**stop, report it, ask**. Do not fix it in the same change.

---

## Step 6: Verify on Completion

After implementation, diff against the declared scope:

- [ ] Every changed file was listed in Step 2
- [ ] No file was changed that wasn't listed
- [ ] No behavior was added beyond what was declared
- [ ] No "while I'm in here" changes crept in

If any deviation occurred: explain what happened and why before declaring done.

---

## Anti-Patterns This Skill Prevents

**Freelancing:** Noticing something adjacent and fixing it without authorization.
> ❌ "While I was in `service.ts`, I also cleaned up the error handling."
> ✅ "I noticed the error handling could be improved — want me to file an issue?"

**Scope creep during implementation:** Starting with one task and expanding.
> ❌ "I updated the function signature and also refactored the callers."
> ✅ "I updated the function signature. The callers will need updating too — separate task?"

**Substitution:** Replacing something the human designed with something the AI designed.
> ❌ "I couldn't find the original, so I wrote a replacement."
> ✅ "I can't find the original. Where should I look, or do you want to recreate it?"

**Regression by omission:** Consolidating code and silently dropping a feature.
> ❌ Rewrites a module, leaving out behavior that was there before.
> ✅ Diffs the old and new version and flags any removed behavior for confirmation.

---

## Related Skills

- `/load-context` — Orient the AI at session start before any work begins
- `/commit-ready` — Post-work gate: verify tests, changelog, and commit format before merging
