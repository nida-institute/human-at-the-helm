# [Project Name] — GitHub Workflow

## Issues

- All non-trivial work starts with a GitHub issue
- Issue title format: `type: short description` (e.g. `feat:`, `fix:`, `chore:`, `docs:`)
- The issue body describes the problem and acceptance criteria — not the implementation

## Branches

- Branch from `main` (or `develop` if this project uses a develop branch)
- Branch naming: `feat/short-description`, `fix/short-description`, `chore/short-description`
- One issue per branch where practical

## Commits

Subject line format:

```text
feat: description (#N)
fix: description (#N)
chore: description
docs: description
```

- Subject line under 72 characters
- Issue number in parentheses where applicable
- `Closes #N` in the body to auto-close the issue on merge

## Pull Requests

- PR title matches the commit subject line
- PR body links to the issue
- All CI checks must pass before merging
- Delete the branch after merging

## What the AI May Do Without Being Asked

- Read issues, PRs, code, project boards
- Create GitHub issues
- Comment on issues or PRs
- Create branches and push commits
- Create pull requests for completed, tested work

When the AI creates issues, comments, or pushes commits, it should use a dedicated
AI account — not the human's personal account. See
[`ai-accounts.md`](https://github.com/nida-institute/human-at-the-helm/blob/main/ai-accounts.md)
in the Human at the Helm repository for setup instructions.

## What the AI Must NOT Do Without Explicit Per-Action Instruction

- Merge or apply a pull request
- Approve a pull request
- Assign an issue to any person
- Push to `main` directly (unless this project explicitly allows it)
- Close an issue not created in the current session
