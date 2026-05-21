# AI Accounts: Keeping the AI's Identity Separate from Yours

## The Problem

When an AI assistant uses your personal GitHub account, everything it does appears to
come from you: issues it files, comments it posts, pull requests it opens. External
collaborators cannot tell what you decided from what the AI generated. You cannot tell
either, months later, looking at the history.

This is an accountability problem. The AI is not you. When it acts under your name,
the record lies about who made the decision.

It is also a risk problem. If the AI makes a mistake — files a poorly-worded issue
upstream, posts a comment that misrepresents your intent, merges something that should
not have been merged — that action appears to be yours.

---

## The Principle

The AI should have its own identity for actions that create a permanent record or
affect other people. When the AI creates an issue, comments on a PR, or pushes a
commit, that action should be attributable to an AI account — not to the human who
authorized it.

The human reviews and approves. The AI account acts. The record reflects what actually
happened.

---

## Setting Up a Dedicated GitHub Account

### 1. Create the account

GitHub requires a unique email address for each account. Options:

- **Email aliasing**: Gmail and many providers support `yourname+ai@gmail.com` as a
  distinct address that delivers to your inbox. Use this if you don't want a separate
  email.
- **Dedicated email**: Create a separate email for the AI account. Better for
  organizational use.

Choose a name that makes the account's nature clear. `jonathan-ai`, `nida-bot`, or
`your-org-ai-assistant` are all readable conventions. GitHub requires accounts to be
disclosed as automated under their Terms of Service — the name should make this obvious.

### 2. Add it as a collaborator

Go to each repository's Settings → Collaborators and add the AI account with the
appropriate role. For most work:

- **Write access**: to push branches, create PRs
- **Triage access**: if the AI only needs to manage issues

For organization repositories, add the account as an outside collaborator or create
a team for it.

### 3. Create a Personal Access Token (PAT)

Log into the AI account and create a fine-grained Personal Access Token:

- GitHub → Settings → Developer settings → Personal access tokens → Fine-grained tokens
- Scope it to the specific repositories the AI works in
- Grant only the permissions actually needed:
  - **Contents**: read and write (for pushing branches)
  - **Issues**: read and write (for creating and commenting on issues)
  - **Pull requests**: read and write (for opening PRs)
  - **Metadata**: read (required)
- Set an expiration date — 90 days is reasonable. Calendar a reminder to rotate it.

Store the token somewhere secure (a password manager, not a dotfile).

---

## Configuring Claude Code to Use the AI Account

Claude Code uses the `gh` CLI for GitHub operations. The `gh` CLI respects the
`GH_TOKEN` environment variable — setting it causes `gh` to authenticate as the
token's owner regardless of your local `gh auth` session.

Add this to your shell profile (`.zshrc`, `.bashrc`, or equivalent):

```bash
export GH_TOKEN=ghp_your_ai_account_token_here
```

Verify it is working:

```bash
gh auth status
```

The output should show the AI account name, not your personal account. If it still
shows your account, the environment variable may not be loaded — open a new shell
and check again.

**Note:** This sets the AI account as the default for all `gh` commands in that
shell session. If you need to perform GitHub actions as yourself (approving a PR,
merging, interacting with external repos), use a different shell session or temporarily
unset `GH_TOKEN`.

### Per-project configuration

If you want the AI account active only in specific directories, use
[direnv](https://direnv.net/) to set `GH_TOKEN` in a `.envrc` file at the project
root:

```bash
# .envrc
export GH_TOKEN=ghp_your_ai_account_token_here
```

Run `direnv allow` once in that directory. The variable will be set automatically
when you enter the directory and unset when you leave.

### Commit authorship

`GH_TOKEN` controls which account `gh` uses — it does not change the Git author on
commits. To have commits attributed to the AI account, configure the AI's git
identity in the same environment:

```bash
export GIT_AUTHOR_NAME="Your Name (AI)"
export GIT_AUTHOR_EMAIL="yourname+ai@gmail.com"
export GIT_COMMITTER_NAME="Your Name (AI)"
export GIT_COMMITTER_EMAIL="yourname+ai@gmail.com"
```

Or set this in the repository's `.git/config`:

```bash
git config user.name "Your Name (AI)"
git config user.email "yourname+ai@gmail.com"
```

---

## Configuring Other AI Tools

The `gh` CLI's `GH_TOKEN` variable is the Claude Code path. Other tools work differently:

- **GitHub Copilot** (in VS Code, JetBrains): operates as your authenticated GitHub
  user and provides no mechanism to change this. If you use Copilot, be aware that
  any GitHub actions it takes will appear as yours.
- **Cursor**: same situation as Copilot — uses your authenticated account.
- **Gemini Code Assist**: check your organization's policy. Enterprise configurations
  may support service accounts.

For tools without separate account support, the best available mitigation is to
restrict what GitHub operations the tool can perform — avoid granting it terminal
access to run `gh` commands, or review everything before it executes.

---

## What the AI Account May Do

With its own account configured, the AI may:

- Create issues in repositories where it has write access, after human authorization
- Comment on issues with findings or summaries
- Push branches and open pull requests for human review
- Create and update project board entries

---

## What the Human Must Still Do

Even with a dedicated AI account, these actions remain human-only:

- **Merge pull requests** — merging is a decision, not a task
- **Approve pull requests** — approval is human judgment
- **Create issues on external repositories** — you are responsible for what your AI
  says to other teams; review and authorize each one
- **Assign issues to people** — assigning work is a management decision
- **Push directly to main** — the AI uses branches and PRs

These limits apply regardless of what the AI account's permissions technically allow.
Technical ability is not authorization.

---

## Why This Matters Beyond Accountability

When an AI posts under a human's name, the human must read everything the AI produced
before it went out to decide whether it represents them accurately. That review happens
after the fact, if it happens at all. When the AI posts under its own account, the
record correctly shows that a human reviewed and a separate agent acted — and the
human's direct actions (merging, approving, assigning) remain visibly theirs.

This also matters for communities. A team that cannot tell, from the git history and
issue tracker, what the developers decided from what the AI generated has lost its
institutional memory. The decisions that shaped the project are obscured. New team
members cannot learn from what was actually decided — they can only see the outputs.

Keeping the AI's identity separate is how you preserve the record of human judgment.
