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

Claude Code runs `gh` and `git` inside shells it spawns for its own tool use. The
`gh` CLI authenticates as whoever owns the `GH_TOKEN` environment variable, so the job
is to put the bot account's token into the environment of *Claude Code's* shells — and
only those, so your own terminal keeps acting as you.

### The workable method: `settings.json` `env`

Claude Code injects the `env` block from its settings file into every shell it runs
Bash commands in. Put the bot's token and git identity there:

```json
{
  "env": {
    "GH_TOKEN": "github_pat_your_bot_token",
    "GIT_AUTHOR_NAME": "Your Name (AI)",
    "GIT_AUTHOR_EMAIL": "yourname+ai@gmail.com",
    "GIT_COMMITTER_NAME": "Your Name (AI)",
    "GIT_COMMITTER_EMAIL": "yourname+ai@gmail.com"
  }
}
```

This does two jobs at once: `gh` acts as the bot for API actions (issues, PRs), and
commits are authored by the bot identity. (`GH_TOKEN` alone would not change the Git
author — the `GIT_*` variables do that.)

**Which settings file — this matters:**

- **`~/.claude/settings.json`** — applies to all your projects. *Recommended for a
  single-user machine* — but see "If you version `~/.claude`" below before putting a
  token in it.
- **`.claude/settings.local.json`** — inside a specific repository, gitignored by
  default. Use this when you want the bot active only in that project.
- **Do not** use `.claude/settings.json` (the committed, shared project file) — it
  works, but it would commit your token into the repository.
- **Do not** use `~/.claude/settings.local.json` (user-level local) — as of July 2026 a
  bug ([anthropics/claude-code#35703](https://github.com/anthropics/claude-code/issues/35703))
  means environment variables set there are not injected into the Bash tool on macOS.
  Use `~/.claude/settings.json` instead.

### If you version `~/.claude` — put the token somewhere else

`~/.claude` is where an AI session can grant itself permissions and write memories, so
putting it under version control is worth doing: it turns an unreviewed change into a diff.
The moment you do, though, **`settings.json` is a file in a repository**, and a token in it
is a token you will have to rotate.

Keep the *path* in settings and the *token* outside it. `gh` stores credentials in whatever
directory `GH_CONFIG_DIR` names, so give the bot its own:

```bash
mkdir -p ~/.config/gh-agent
GH_CONFIG_DIR=~/.config/gh-agent gh auth login    # log in as the BOT, once
```

```json
{
  "env": {
    "GH_CONFIG_DIR": "/absolute/path/to/.config/gh-agent",
    "GIT_AUTHOR_NAME": "Your Name (AI)",
    "GIT_AUTHOR_EMAIL": "yourname+ai@gmail.com",
    "GIT_COMMITTER_NAME": "Your Name (AI)",
    "GIT_COMMITTER_EMAIL": "yourname+ai@gmail.com"
  }
}
```

A path is not a secret, and the `GIT_*` variables are not secrets either — those belong in
settings whether you version it or not. Only the credential moves.

Two things worth adding once the directory exists: keep it out of any versioned tree, and
deny the AI read access to the credential file itself, so a session can *use* the token
without being able to print it:

```json
"permissions": { "deny": ["Read(//absolute/path/to/.config/gh-agent/**)"] }
```

**Secure whichever file holds the token.** It sits in plain text, so keep the blast radius
small:

```bash
chmod 600 ~/.claude/settings.json          # if the token is here
chmod -R go-rwx ~/.config/gh-agent         # if it is here
```

Scope the Personal Access Token to only the repositories the bot works in, and give it
an expiration date.

**Verify.** Inside a Claude Code session (so the setting is in effect), have it run:

```bash
gh auth status   # should show the BOT account, not yours
```

Your own terminal — where `GH_TOKEN` is not set — continues to use your personal `gh`
login. There is nothing to switch and nothing to unset.

> **Literal values only.** Claude Code's settings `env` values are literal strings; they
> do not expand `${OTHER_VAR}`. The token string itself goes in the file (in one of the
> uncommitted locations above), not a reference to a shell variable.

### Fallback: the shell environment

If you cannot use the settings file, export the token in the shell *before* launching
Claude Code:

```bash
export GH_TOKEN="github_pat_your_bot_token"
claude
```

This works, but it makes every `gh` command in *that shell* — including ones you run
yourself — act as the bot. The `settings.json` method above is preferred because it
scopes the token to Claude Code's own shells.

---

## The Same Principle for Other Terminal Agents

Any AI agent that runs `gh` / `git` in a shell can be pointed at the bot account the
same way: put `GH_TOKEN` (and the git identity) where that tool reads its environment.
Only the location differs.

**As of 2026-07-29** — these tools change quickly, so verify against each vendor's
current documentation before relying on this:

| Tool | Config location | Where `GH_TOKEN` goes | Scoped to the agent's shells only? |
|---|---|---|---|
| Claude Code | `~/.claude/settings.json` | `env` block in that file | Yes |
| OpenAI Codex CLI | `~/.codex/config.toml` | the shell you launch `codex` from | No — shell-wide |
| Google Gemini CLI | `~/.gemini/settings.json` | a `.gemini/.env` file | Yes (gemini-specific) |

IDE-embedded assistants are the exception — they act as your authenticated GitHub user
with no separate-account mechanism (see below).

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
