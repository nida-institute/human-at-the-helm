---
name: install
description: |
  **COMMAND SKILL** — Install Human at the Helm into another repository, exactly as
  `manifest.yaml` declares. Declares the full scope first and waits for approval before
  writing anything.
  USE FOR: adopting the methodology in a project; re-running to update an existing install.
  DO NOT USE FOR: modifying this repository; deciding what a project's context files should
  say.
---

# Install Skill

This skill lives in Human at the Helm's own `.claude/skills/`, so cloning the repository and
starting Claude Code here makes it available immediately. The installer never has to be
installed.

```
git clone https://github.com/nida-institute/human-at-the-helm
cd human-at-the-helm
claude
> /install ~/code/my-project
```

## The Rule That Governs This Skill

**`manifest.yaml` decides what is copied. You decide nothing.**

This is a methodology about not letting an AI perform unreviewed writes. An installer that
improvised would undermine the thing it installs. So every path comes from the manifest, and a
copy you cannot point to an entry for is a bug to report rather than a judgement to make.

If the manifest does not cover something the destination appears to need, say so and stop. Do
not fill the gap.

---

## Step 1: Establish the Destination

The argument is the destination repository. With no argument, ask for one — never guess, and
never default to the current directory, which is this repository.

```bash
ls -d <destination>                     # it must already exist
git -C <destination> rev-parse --show-toplevel
git -C <destination> status --short --branch
```

Report, and stop if any of these is true:

- **The path does not exist.** Creating it is not this skill's job; a destination that has to
  be created is not the "existing programming project" this installs into.
- **It is not a git repository.** Installing into a directory with no history means the person
  cannot see what changed or undo it. Say so and ask.
- **The working tree is dirty.** An install mixed into uncommitted work cannot be reviewed as
  a diff. Recommend committing or stashing first; proceed only if they say to.
- **It is this repository.** Refuse.

---

## Step 2: Read the Manifest

```bash
cat manifest.yaml
```

Expand every group against what the repository actually contains — `ls skills/`,
`ls disciplines/`, `ls templates/ai-context/`. Do not work from a list you remember or from
this file. Groups exist so that adding a skill needs no edit anywhere; reading them from disk
is what makes that true.

For every entry, resolve the concrete source and target paths.

---

## Step 3: Declare the Scope and Wait

This is `/authorize`, applied to its own installation. The person meets the discipline before
reading a word about it.

Present four lists, with counts:

1. **Files that will be created** — target does not exist.
2. **Files that will be overwritten** — target exists, policy is `create-or-replace`. Name
   every one. If a target differs from what this repository ships, say so explicitly: local
   edits to those files will be lost.
3. **Files that will be left alone** — target exists, policy is `create-only`. Name them, and
   say why: they belong to the project now.
4. **Directories that will be created.**

Then state plainly:

> Nothing outside `<destination>` will be written. Nothing in this repository will be modified.

**Wait for explicit approval.** "Proceed", "go", "yes" — an answer to a different question is
not approval. If the answer is qualified ("skip CLAUDE.md"), restate the amended scope and
wait again.

---

## Step 4: Copy

Work entry by entry, in manifest order.

- `create-or-replace` — copy, overwriting.
- `create-only` — copy **only if the target does not exist**. If it exists, skip it and record
  the skip. Never merge, never append, never rewrite "just the outdated part".

Create parent directories as needed. Copy files byte for byte: no reformatting, no line-ending
conversion, no "improving" a document on the way past. `drift-patterns.md` in particular must
stay byte-identical to what this repository ships — a vendored copy drifting is the failure the
whole methodology exists to end.

---

## Step 5: Report What Happened

Per entry: created, replaced, or skipped-because-present. Then the counts, and the total.

Report failures as failures. A file that could not be written is not "installed with a
warning".

Finally, tell them what to do next:

```
Next:
  1. Fill in docs/ai-context/{index,rules,overview,github-workflow}.md — they are templates
  2. Fill in CLAUDE.md
  3. Start a session and run /load-context
  4. Run /hath-check to verify the install
```

---

## Not This Skill's Job

- **Filling in the templates.** They are the project's own context, written by the people who
  know the project. An AI-authored `rules.md` is exactly the circular authority this
  methodology warns about — the AI would later read its own guesses as the human's decisions.
- **Editing an existing `CLAUDE.md`.** It is `create-only`. If theirs predates the install,
  point at `templates/CLAUDE.md` and let them merge by hand.
- **Installing anything not in the manifest.**
- **Committing in the destination.** Show them the diff; the commit is theirs.

---

## Installing Without Claude Code

`manifest.yaml` names no tool. Any assistant that can write local files can be pointed at it —
"read `manifest.yaml` and apply it to this repository" is the whole instruction. A
browser-only chat client cannot: it has no access to the filesystem, and content it prints for
copying is a generated imitation of the file rather than the file.

For anyone without an agent, the manifest is also a set of instructions a person can follow
with a file manager. That path is documented in the README and is not second-class.

---

## Related Skills

- `/hath-check` — verifies an install: names a misplaced skill, a missing file, a stale one
- `/authorize` — the discipline this skill is an instance of
