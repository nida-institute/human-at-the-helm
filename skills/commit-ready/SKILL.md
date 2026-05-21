---
name: commit-ready
description: |
  **WORKFLOW SKILL** — Gate every commit against the definition of done:
  GitHub issue exists, TDD tests written and passing, full test suite clean,
  CHANGELOG updated, commit message properly formatted, GitHub Actions passing,
  branch merged and cleaned up.
  USE FOR: before committing; before merging a branch; before closing an issue.
  DO NOT USE FOR: auditing code quality; reviewing prompts or pipeline contracts.
applyTo:
  - "**/*"
---

# Commit-Ready Skill

## Core Principle: Every Gate Must Pass Before Merging

Work through the checklist in order. Stop at any blocker and report it clearly.
Do not declare work done until every gate has been verified — not assumed.

Gates 1–5 happen before the commit. Gate 6 (Actions) requires the push.
Gate 7 (merge + cleanup) comes last.

---

## Gate 1: Issue & Documentation

Verify a GitHub issue exists for this work:

```bash
gh issue view <N>
```

- [ ] A GitHub issue exists for this work
- [ ] For non-trivial work: a design document or plan exists and has been shared with the human
- [ ] If the work required a plan (new feature, architectural change), confirm it was approved before implementation began

**What counts as "non-trivial":** new features, architectural changes, schema changes, API contract changes. Bug fixes with a clear root cause do not require a design document.

---

## Gate 2: Test-Driven Development

- [ ] Tests were written *before* or *alongside* the implementation (not after)
- [ ] There is a test that would have failed before this change and passes after
- [ ] New tests have descriptive names

For bug fixes:

- [ ] A test reproducing the bug exists and is included in this commit

For features:

- [ ] Tests cover the new behavior, not just the happy path

---

## Gate 3: Full Test Suite

Run the full test suite — not just the new tests:

```bash
npm test         # or: hatch run pytest / pytest / cargo test
```

- [ ] All tests pass (0 failures, 0 errors)
- [ ] Skipped tests are pre-existing
- [ ] Test count is at or above the previous baseline (no tests silently deleted)

Record the result for the commit body:

```text
Tests: N passed, M skipped (Z new tests added)
```

---

## Gate 4: CHANGELOG

- [ ] `CHANGELOG.md` entry added at the top for this change:

```markdown
## X.X.X — YYYY-MM-DD

- **Short title** — description. (Issue #XX)
```

- [ ] Issues referenced in the CHANGELOG entry

---

## Gate 5: Commit Message

**Subject line format:**

```text
feat: description (#93)
fix: description (#97)
chore: description
docs: description
```

**Body format:**

```text
- Key change 1 (file:line or module)
- Key change 2
- Key change 3

Tests: N passed (Z new tests added)

Closes #XX
```

Checklist:

- [ ] Subject line under 72 characters
- [ ] Issue number(s) in subject line where applicable
- [ ] Key changes listed
- [ ] `Closes #XX` or `Fixes #XX` for each issue being resolved
- [ ] Commit created and branch pushed to origin

---

## Gate 6: GitHub Actions

After pushing:

```bash
gh run list --branch $(git branch --show-current) --limit 5
gh run view <run-id>
```

- [ ] All workflow jobs pass (not just tests — linting, type checking, build)
- [ ] No new warnings introduced that weren't present before

If Actions fail: fix and push. Do not declare done with failing CI.

---

## Gate 7: Merge and Cleanup

- [ ] PR exists and links to the issue
- [ ] PR has been reviewed (or human has approved skipping review for this change)
- [ ] Branch merged into main (or target branch)
- [ ] Feature branch deleted after merge:

```bash
git branch -d <branch-name>
git push origin --delete <branch-name>
```

- [ ] Issue closed (either automatically via `Closes #XX` or manually)

---

## Blockers vs. Non-Blockers

**Blockers** (do not merge until resolved):

- Test failures
- GitHub Actions failures
- No GitHub issue
- Missing `Closes #XX` in commit
- Failing lint or type check

**Non-blockers** (note and continue):

- Design document not yet posted as issue comment
- Skipped test count increased with explanation
- Branch not yet deleted (can do after merge)

---

## Related Skills

- `/authorize` — Run before starting any work; declares scope and gets approval
- `/load-context` — Orient the AI at session start
