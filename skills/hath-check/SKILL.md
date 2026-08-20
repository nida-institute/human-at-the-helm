---
name: hath-check
description: |
  **WORKFLOW SKILL** — Verify that Human at the Helm is installed correctly in this
  repository: every declared file present, every skill where the tool actually reads it,
  and nothing silently stale.
  USE FOR: after installing or re-copying; when a slash command does not exist; when you
  are not sure what version of the methodology this project has.
  DO NOT USE FOR: installing or repairing — this skill only reports. It never writes.
---

# HATH Check Skill

## Why This Exists

The install is a set of file copies, and one of its failure modes is **silent**: a skill at
`.claude/skills/SKILL.md` instead of `.claude/skills/authorize/SKILL.md` produces no error, no
warning, and no slash command. Nothing tells you. You simply type `/authorize` and it is not
there.

This skill turns that silence into a line naming the defect.

**It reports; it never writes.** Fixing means re-running the install, which is the human's
call.

---

## Step 1: Find the Manifest

The install copies its own manifest in, so this check reads what the installer declared rather
than a list of its own:

```bash
cat docs/ai-context/hath-manifest.yaml
```

**If it is absent**, say so and stop with one question: either Human at the Helm was never
installed here, or it was installed by hand from a clone before the manifest existed. Offer the
two ways forward — run `/install` from a clone, or point this skill at a clone's
`manifest.yaml` — and let them choose.

Never substitute a remembered list of files for a missing manifest. A check whose expectations
come from the model rather than from the project is a check that passes when it should fail.

---

## Step 2: Expand What Should Be Here

For each group and file in the manifest, resolve the concrete target paths. Groups expand from
what the *source* repository contains, which this repository is not — so for a target-only
check, the manifest's own copy of the expanded set is what you have: the files listed under
`docs/ai-context/disciplines/`, `.claude/skills/`, and the named single files.

State plainly which of the two situations you are in:

- **Target-only check** — no clone available. Presence and placement can be verified;
  staleness cannot.
- **Full check** — a path to a Human at the Helm clone was given. Content can be compared too.

Say which. A presence-only check reported as a clean bill of health is not a hypothetical
failure: a sibling project's setup checker called a machine healthy while that machine was
running a stale 790-byte copy of a 3404-byte document, because presence was the only thing it
looked at.

---

## Step 3: Check Placement — the Silent Failure First

```bash
ls -d .claude/skills/*/ 2>/dev/null
ls .claude/skills/*.md 2>/dev/null
find . -name SKILL.md -not -path "./.git/*"
```

Report, each with the correct path beside it:

- **A `SKILL.md` directly in `.claude/skills/`** — the classic mistake. Claude Code reads
  `.claude/skills/<name>/SKILL.md`; a file one level up is invisible. Name the skill it should
  be, from its own `name:` field.
- **A skill directory somewhere else** — `skills/`, `docs/skills/`, `.claude/`. Name it and
  where it belongs.
- **A skill directory with no `SKILL.md`** in it.
- **A `SKILL.md` whose `name:` field disagrees with its directory name.** The directory wins
  for invocation, so this is a command that exists under a name nobody expects.

---

## Step 4: Check Presence

For every target the manifest declares:

- **Present** — nothing to say beyond the count.
- **Missing** — name it, name its source path, and say which policy it falls under. A missing
  `create-only` file (`CLAUDE.md`, the four `docs/ai-context/` templates) may be missing
  because the project deliberately has none — say that rather than calling it a fault.
- **Present but empty** — a zero-byte file is worse than a missing one, because every presence
  check passes.

---

## Step 5: Check Staleness — Only With a Clone

Skip this step, and say you are skipping it, when no clone path was given.

With one, compare each `create-or-replace` target against its source, byte for byte:

```bash
diff -q <clone>/drift-patterns.md docs/ai-context/drift-patterns.md
```

Report three outcomes separately, because they mean different things:

- **Identical** — current.
- **Differs** — either the methodology moved on or someone edited the local copy. Report the
  fact, not a guess about which; `git log -1 --format=%cs <file>` in each repository often
  tells them.
- **Present locally, absent from the clone** — a file from an older version of the methodology,
  or one this project added itself. Name it as unaccounted for rather than as stale.

`create-only` targets are **not** stale when they differ. They are supposed to differ: the
project filled them in. Never report a filled-in `rules.md` as drift.

---

## Step 6: Report

Facts and counts. No verdict — "correctly installed" or "healthy" is the human's conclusion to
draw, not this skill's to announce.

```
Human at the Helm — install check
  Manifest:     docs/ai-context/hath-manifest.yaml (version 1)
  Mode:         target-only (no clone given — staleness not checked)

  Skills:       5 of 6 present at .claude/skills/<name>/SKILL.md
                MISPLACED  .claude/skills/SKILL.md — should be
                           .claude/skills/hath-check/SKILL.md (invisible where it is,
                           so /hath-check does not exist as a command)
  Disciplines:  9 of 9 present at docs/ai-context/disciplines/
  Root files:   drift-patterns.md present; hath-manifest.yaml present
  Templates:    3 of 4 present — docs/ai-context/github-workflow.md absent
                (create-only: absent may be deliberate)

  Not checked:  whether any file is stale. Re-run with a path to a clone.
```

Then the remedies, in order of what they cost:

- misplaced or missing → re-run `/install <this repo>` from a clone; `create-only` files
  already filled in are not at risk
- stale → the same re-run; local edits to `create-or-replace` files will be lost, so name those
  files before recommending it
- unaccounted-for → nothing automatic. It is the human's call whether the file is theirs.

---

## Related Skills

- `/load-context` — reads the disciplines this skill verifies are present
- `/authorize` — the gate before any repair actually writes anything
