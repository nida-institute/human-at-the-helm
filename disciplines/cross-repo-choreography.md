# Cross-Repository Choreography

## The Discipline

When work spans multiple repositories, the human remains the architect. The AI manages coordination infrastructure — drafting issue bodies, creating issues via the GitHub CLI, maintaining project boards, tracking what is blocked and what is in progress. But it does not decide what is worth coordinating, what errors are worth fixing, or what the design should be.

## The Problem

Complex projects live in ecosystems. A pipeline consumes upstream datasets. A software extension depends on a platform. A translation tool integrates a gateway service. When something goes wrong, the failure may be in any layer. When something changes, the change may need to propagate across repositories. Without discipline, this coordination becomes invisible — known only to the person who happened to notice, unrecorded, untracked, and lost when that person moves on.

AI can manage this coordination efficiently. It can draft a well-formed upstream issue with evidence and counts. It can file it via the GitHub CLI. It can record the issue number where it will be found. It can track what is open, what is resolved, and what is blocked. This is real value.

The risk is that the AI starts making the decisions that should belong to the human. Which upstream error is worth the cost of filing an issue? Which new capability warrants upgrading a dependency? Is the design the AI has drafted actually what needs to be said, or is it a plausible version of it that misses something important? These are judgment calls. They belong to the human.

## The Division of Labor

**The AI does:**

- Draft issue bodies with evidence, counts, and specific examples
- Create issues via `gh issue create`
- Comment on existing issues with updated findings
- Create and update project board cards
- Track what is open, in progress, blocked, or resolved
- Cross-reference related issues across repositories

**The human does:**

- Decide whether an upstream error is worth filing an issue
- Decide whether a new engine capability warrants upgrading
- Review and approve the design of any issue before it is filed
- Decide what the priority ordering is across multiple open items
- Decide whether to accept a change from an upstream dependency

The line is: the AI is the correspondent; the human is the architect.

When the AI takes actions on GitHub — creating issues, commenting on PRs, pushing
branches — it should do so under a dedicated AI account, not the human's personal
account. Actions taken under the human's name cannot be distinguished from the human's
own decisions. See [`ai-accounts.md`](../ai-accounts.md).

## Why This Matters for Communities

Cross-repository work is not just a coordination problem. It is a community problem. When the AI files an issue on an upstream repository, it is initiating a conversation with other people — people who will read the issue, respond to it, and potentially make changes to their work based on it. The human is responsible for that conversation. The AI's draft must reflect what the human actually wants to say, not a plausible version of it.

This is where the stewardship framing is most visible. The human who authorizes an issue is putting their name — or their organization's name — on a claim. The claim should be accurate, the request should be appropriate, and the relationship with the upstream community should be handled with care. The AI can draft. Only the human can be responsible.

## Connection to Flourishing

Coordination across communities is one of the ways humans build something larger than any individual can build alone. The scholar who files a well-formed issue on an upstream dataset, the developer who coordinates a dependency upgrade across repositories, the translation team that works with an external data provider — these are acts of community building. They require judgment, relationship, and accountability.

When AI manages this coordination well and humans remain responsible for it, the work scales without the community dissolving. When AI manages it without human oversight, the correspondence becomes noise — plausible-sounding but not genuinely accountable. Communities built on accountability rather than on automated process are communities that last.
