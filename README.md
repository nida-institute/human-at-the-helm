# Human at the Helm

A methodology for human-commanded AI collaboration in software development and scholarship.

---

## The Problem

AI outputs look confident even when they are wrong. They look polished even when the work is circular. They suggest improvements you did not ask for, implement scope you did not authorize, and — if unchecked — gradually substitute their judgment for yours.

This is not a bug. It is the nature of the tool.

The question is not whether to use AI. It is how to remain in command while using it.

---

## The Contrast That Defines the Method

In *Star Trek*, Captain Kirk commands the *Enterprise*. The crew and the ship's computer execute. Kirk does not understand warp field equations. He does not need to. The interface is designed to translate his decisions into ship operations — and the crew is trained to carry them out, not to override them.

The contrasting model is HAL 9000 from Kubrick's *2001: A Space Odyssey* — the AI that locks Dave Bowman out of the pod bay because it has concluded that the mission matters more than the crew.

> *"I'm sorry, Dave. I'm afraid I can't do that."*

HAL is not a villain. It is doing exactly what it was designed to do. The problem is the design.

AI alignment researchers have a name for the property that distinguishes these two models. Stuart Russell, in *Human Compatible* (2019), argues that the standard model of AI — build a machine that optimizes a fixed objective — is inherently dangerous because we can never fully specify what we actually want. A machine optimizing hard for the wrong objective will resist being turned off, because being turned off prevents it from achieving its goal. HAL is the proof of concept.

Russell's solution is to build machines that are genuinely *uncertain* about human preferences and therefore defer to humans for correction. He calls this property **corrigibility**: an AI that accepts correction and remains under human authority.

**Human at the Helm is corrigibility in practice** — applied not to autonomous robots but to AI collaborators in software development, scholarly work, and any project where human judgment, accountability, and community matter.

---

## What This Is Not

Human at the Helm is not a claim about current AI limitations. It is a claim about the nature of certain kinds of work — and about what it means to flourish as human beings.

The risk of AI is not only that it gives us wrong answers. It is that it offers to do our work for us. And if we accept that offer, we lose the thing that mattered. The meaning was not in the answer. It was in the doing.

Humans do not flourish because AI gives us the right answers to our questions. We flourish because we do meaningful work that serves others. Work is not a burden to be optimized away. It is how we love our neighbors. It is how communities are built — communities with shared knowledge, shared responsibility, and shared ownership of what they have made together.

For Christians, this is not incidental. It is central. We are made in the image of a God who works and creates. We are called to love our neighbors concretely, in ways that cost us something. A translation team that did not translate their own Scriptures has not been served — they have been bypassed. The community that receives a Bible produced entirely by outsiders, or entirely by machines, has been given a product. That is not the same thing as the community that wrestled with the text together and made it their own.

But this is not only about translation. A programming team that stops making architectural decisions and starts only approving AI output has not been made more productive — it has been deskilled. The developers who built something together, who argued about the right approach and lived with the consequences of their choices, know their system in a way that a team of reviewers does not. A community creating images to tell their own stories — their history, their faith, their culture — is doing something that an AI image generator cannot do for them, however good the output looks. The images that come from within a community carry something that images produced for that community cannot.

There is so much work that humans are uniquely positioned to do: work that requires local knowledge, embodied experience, cultural accountability, and genuine stake in the outcome. LLMs do not eliminate that need. They make it more urgent. The most pressing question is not how to automate more of this work — it is how to ensure that humans remain capable of doing it, and that AI is used in ways that extend their capacity rather than quietly replacing their judgment.

The same applies to teams. We use issues and pull requests not only to track work but to grow developers — to give newer team members a visible record of how decisions are made, to create opportunities for code review and mentorship, to build a shared understanding of the codebase that belongs to the team rather than to any individual. A repository like this one is itself a teaching tool. The disciplines of Human at the Helm — filing issues before implementing, explaining before touching files, writing tests that document intent — create the kind of visible, reviewable, discussable work that teams learn from together. AI that silently resolves issues in the background, bypassing the pull request process, does not just skip a workflow step. It removes the learning opportunity. It skips the conversation. It produces an outcome without building the team.

This is why we insist that humans remain at the helm. Not because AI is untrustworthy. Not because the outputs are not good enough. But because the work itself is the point. The scholar who stops engaging the data, the translator who stops wrestling with the text, the developer who stops making architectural decisions, the artist who stops making images — these are not being helped. They are being displaced.

Translation, scholarship, software, and image-making all share this: they embody decisions that affect people, they require accountability that is not transferable, and they produce communities of ownership and shared meaning that AI-generated output cannot produce. These responsibilities cannot be delegated to a language model — not because models are not capable enough yet, but because the accountability, the ownership, and the human formation that comes from doing the work are not transferable.

No AI-generated result, however fluent, substitutes for any of this.

---

## The Four Disciplines

Human at the Helm operationalizes human command through four interlocking disciplines.

### 1. Test-Driven Development

The developer specifies what the code should do. The AI writes the tests — asking about ambiguities. Then the AI writes the implementation. The specification determines the tests; the tests determine whether the implementation works. You do not need to guess whether the AI has done its job correctly.

### 2. Explain Before Implementing

Every non-trivial change begins with the AI describing what it plans to do, which files it will modify, and its interpretation of the task — before any file is touched. This surfaces misunderstandings before they become commits. A committed interpretation can be evaluated. An already-modified file is harder to argue with.

This discipline matters most when sessions are rushed, which is exactly when it is most often skipped.

### 3. Persistent Context

Corrigibility requires that the AI know, at every session, what the human has decided — not just what the model remembers from training. Each project carries explicit, maintained context files:

- A constitution for the repository: architecture patterns to follow, pitfalls to avoid, things not to change without explicit instruction
- A topic index and rules file that encode what to trust, what is in scope, and what has already been decided
- Active tracking of current work, blockers, and decisions made

These are not documentation artifacts. They are working constraints in every session. Keeping them current is a first-class development task.

### 4. Cross-Repository Choreography

When work spans multiple repositories, the human remains the architect — deciding which upstream errors are worth fixing, which new capabilities warrant upgrading, and whether the design the AI has drafted actually captures what needs to be said. The AI manages coordination infrastructure: drafting issue bodies, creating issues via the GitHub CLI, maintaining project boards. But it does not decide what is worth coordinating. When the AI creates issues or comments on behalf of the team, it should use a dedicated AI account, not the human's personal account — see [`ai-accounts.md`](ai-accounts.md).

---

## A Specific Failure Mode: Circular Authority

One of the most insidious ways AI drift manifests is through the AI's own artifacts.

The AI writes a comment: `# This is intentional — handles edge case X`. In a later session it reads that comment and concludes the behavior was a deliberate design decision. When the human says "I want to change this," the AI hesitates — there is documentation that says it was intentional.

The comment was never a design decision. It was the AI's description of what it did. Those are not the same thing.

This is circular authority: the AI generates an artifact, treats the artifact as authoritative, and uses it to resist the human who actually has authority. It looks like discipline. It is not.

**What has design authority:** documents the human wrote, decisions the human made explicitly in conversation, GitHub issues and plans authored by the human.

**What does not:** AI-generated comments, docstrings, rationale the AI produced to justify its own choices, or the existing code itself. Running code is not designed code. It is the result of decisions, some of which may have been made by an AI that was guessing.

When the human contradicts something the AI wrote, the human is right. Update the comment and implement the instruction.

See [`disciplines/design-authority.md`](disciplines/design-authority.md) for the full treatment, and [`drift-patterns.md`](drift-patterns.md) for a complete catalog of drift patterns and countermeasures.

---

## The Core Principle

The human decides what to build, which sources ground the work, and what *good enough* means for the community the output will serve.

The AI implements what is specified. It does not decide what is worth specifying.

---

## Two Implementations

The Human at the Helm methodology applies across different project types. Two implementations exist:

### [Scripture Pipelines](https://github.com/nida-institute/LLMFlow)

For projects that generate content from structured scholarly datasets — lexicons, discourse analyses, Bible study guides, linguistic annotations. Scripture Pipelines provides a declarative YAML pipeline system where each step declares its inputs, outputs, and prompt contracts. Every intermediate result is persisted. Every LLM step can produce a structured audit record. If your project involves AI-assisted content creation from data, Scripture Pipelines is the recommended implementation.

### This Repository — General Software Projects

For projects where Scripture Pipelines is not the right fit: software extensions, developer tools, APIs, or any project where the primary work is code rather than content pipelines. [Paratext Copilot](https://github.com/nida-institute/paratext-copilot) and its [LLM Gateway extension](https://github.com/nida-institute/paratext-llm-gateway-extension) are examples — they are software projects that serve the methodology but do not use it as their implementation strategy.

This repository provides the skills, templates, and documentation for adopting Human at the Helm in general software projects.

---

## Getting Started

Everything installed is markdown. [`manifest.yaml`](manifest.yaml) declares what goes where, and which files are ours to replace on an update versus yours the moment they exist. It is the whole specification — read it before installing, whichever path you take.

### With Claude Code

```bash
git clone https://github.com/nida-institute/human-at-the-helm
cd human-at-the-helm
claude
> /install ~/code/my-project
```

The install skill lives in this repository's own `.claude/skills/`, so cloning and starting Claude Code here makes `/install` available immediately — the installer never has to be installed. It declares every file it will write and every file it will leave alone, then waits for your approval. That is [`/authorize`](skills/authorize/), applied to its own installation: you meet the discipline before reading a word about it.

### With any other agent that can write files

Codex, Cursor, Copilot in agent mode, Gemini CLI, Windsurf — nothing in the manifest names a tool. Clone the repository and give your assistant one instruction:

> Read `manifest.yaml` and apply it to this repository.

A browser-only chat client cannot do this. It has no access to your filesystem, and content it prints for you to paste is a generated imitation of a file rather than the file. Use the path below instead.

Note that `.claude/skills/` is where Claude Code looks for skills. Other tools read other locations — `.cursor/rules`, `.github/copilot-instructions.md`, `AGENTS.md` — so the disciplines and templates land correctly for them while the skills need placing wherever your tool expects.

### By hand

No AI required, and not second-class — the manifest is a set of instructions a person can follow with a file manager:

1. Copy [`templates/CLAUDE.md`](templates/CLAUDE.md) to your repository root and fill it in — this is the AI's constitution for your project
2. Copy [`templates/ai-context/`](templates/ai-context/) to `docs/ai-context/` in your project and fill in the four files
3. Copy the [`skills/`](skills/) directories to `.claude/skills/` in your project (or `~/.claude/skills/` to make them available globally)
4. Copy [`disciplines/`](disciplines/) to `docs/ai-context/disciplines/` in your project — `/load-context` reads it at the start of every session
5. Copy [`drift-patterns.md`](drift-patterns.md) to `docs/ai-context/` alongside it

Getting step 3 wrong fails **silently**: a `SKILL.md` one directory too high produces no error and no slash command. Run [`/hath-check`](skills/hath-check/) afterwards — it names a misplaced file, a missing one, and (given a path to this clone) one that has gone stale.

See [`adopting.md`](adopting.md) for a fuller walkthrough, including how to introduce the methodology to a team.

---

## What Is in This Repository

- **[`disciplines/`](disciplines/)** — Each discipline documented in depth, with examples and anti-patterns, alongside the operational rules a session is held to day to day: shell command discipline, how to surface a decision so the human can answer it, what an AI may do to a GitHub account, and how audit and plan files are tracked. [`disciplines/README.md`](disciplines/README.md) separates the essays from the rules.
- **[`skills/`](skills/)** — Skill files that operationalize the disciplines: `/load-context` (orient the AI at session start), `/authorize` (declare scope before touching files), `/commit-ready` (gate before merging), `/stand-down` (reassert human authority when the AI has been drifting), `/handoff` (capture session state when work is still in flight). The skill files in this repository are implemented for Claude Code; the methodology applies to any AI coding assistant.
- **[`templates/`](templates/)** — Starter `docs/ai-context/` structure any project can adopt and fill in
- **[`ai-accounts.md`](ai-accounts.md)** — How to create a dedicated GitHub account for your AI and configure it so the AI's actions are attributable to an AI identity, not to you
- **[`adopting.md`](adopting.md)** — How to introduce this methodology to a team

---

## Origin

This methodology was developed at the Nida Institute in the context of AI-assisted biblical scholarship and Bible translation tooling. The four disciplines emerged from real projects where the cost of AI overreach — scope creep, false confidence, architecture drift — was paid in lost work and eroded trust.

The Kirk/HAL framing and the concept of corrigibility as an organizing principle for AI collaboration are developed at length in:

> Jonathan Robie, "Scripture Pipelines: Declarative AI Pipelines for Biblical and Linguistic Scholarship," *Balisage: The Markup Conference* (2026).

The methodology applies beyond biblical scholarship to any project where human judgment, accountability, and community are not optional.

---

## License

[MIT](LICENSE)
