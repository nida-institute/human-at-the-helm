# Disciplines

Two kinds of document live here, and they read differently on purpose.

**The disciplines proper** explain a failure mode and why the practice answers it. They are
essays; read them once, in full, before adopting the methodology. They are what the
[README](../README.md) means by the four disciplines.

- [`tdd.md`](tdd.md) — the specification determines the tests; the tests determine whether the
  implementation works
- [`explain-first.md`](explain-first.md) — every non-trivial change begins with the AI stating
  what it plans to do, before a file is touched
- [`persistent-context.md`](persistent-context.md) — the AI knows at every session what the human
  has decided, from maintained files rather than from training
- [`cross-repo-choreography.md`](cross-repo-choreography.md) — when work spans repositories, the
  AI is the correspondent and the human is the architect
- [`design-authority.md`](design-authority.md) — the human is the designer; AI artifacts carry no
  design authority

**The operational rules** are what a session is held to, day to day. They are short, checkable,
and meant to be consulted rather than read through.

- [`workflow.md`](workflow.md) — shell command discipline, audit evidence, and which files belong
  to the human
- [`surface-decisions.md`](surface-decisions.md) — name a genuine decision and stop; how to ask so
  the human can actually answer
- [`working-for-a-person.md`](working-for-a-person.md) — ask what the work is for and who it serves
  before choosing an approach; spend the machine's resources rather than the human's
- [`github-authority.md`](github-authority.md) — what an AI may do to a GitHub account without
  asking, and what is a hard stop every time
- [`project-tracking.md`](project-tracking.md) — one rolling audit file and one rolling plan file
  per subsystem

The split is a difference in genre, not in authority. An essay you have read and a rule you have
agreed to are both binding.
