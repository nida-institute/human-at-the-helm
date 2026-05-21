# Persistent Context

## The Discipline

Every project carries explicit, maintained context files that the AI reads at the start of every session. These files encode what has been decided, what the architecture is, what the rules are, and what is currently in progress. Keeping them current is a first-class development task.

## The Problem They Solve

AI has no memory between sessions. Each conversation starts from scratch. Without persistent context files, the AI in a new session does not know what was decided last week, what the architecture is supposed to be, or what the human has already ruled out. It will make reasonable-sounding guesses — and some of those guesses will contradict decisions already made.

This is not a failure of the AI. It is a failure of infrastructure. The solution is to make the human's decisions durable — to write them down in a form the AI can read and internalize.

## What Belongs in Context Files

**The repository constitution** (`CLAUDE.md` or `.github/copilot-instructions.md`):

- What the project is and what it is not
- Architecture: layers, how they communicate, what belongs where
- Things not to change without explicit instruction
- Common pitfalls and the reasons behind them
- Build and test commands

**The topic index** (`docs/ai-context/index.md`):

- A map from every major concept to the authoritative file
- The AI consults this before guessing where something lives

**Rules** (`docs/ai-context/rules.md`):

- Constraints that must hold across every session
- Decisions already made that are not up for renegotiation

**Overview** (`docs/ai-context/overview.md`):

- Architecture and workflow in plain prose
- Key design decisions and why they were made

## These Are Not Documentation

The context files are not documentation in the traditional sense — written once, rarely updated, mostly describing what the code does. They are working constraints. They are the human's voice in the session, present and authoritative even when the human cannot explain every decision in real time.

When the architecture changes, the context files change. When a decision is made that will shape future work, it goes in the context files. When a pitfall is discovered, it goes in the context files. Keeping them in sync with the actual state of the project is how AI collaboration remains trustworthy across the many sessions a project requires.

If the context files fall out of date, the AI will operate on stale information. The human will spend sessions correcting drift that could have been prevented. The context files are not overhead — they are the infrastructure that makes every session productive.

## The Human's Decisions, Made Durable

There is a theological resonance here worth naming. The context files are a record of stewardship — of the decisions a person has made, the constraints they have accepted, the direction they have set. They are a way of saying: this is what I have decided, and I want that decision to remain in force even when I am not in the room.

Maintaining that record is an act of responsibility. It is how you ensure that the work you have done remains yours — that a new session does not slowly replace your decisions with the AI's defaults.

## Connection to Flourishing

A human whose decisions persist is a human who remains in command across time, not just within a single session. The context files are how the human's voice stays present in the work — how the accumulated judgment of many sessions is not lost when the conversation window closes. Without them, each session starts over. The human must re-establish what they have already established. The AI must be corrected again for things it was corrected for before. This is not collaboration. It is repetition.

Persistent context is what makes AI collaboration cumulative rather than circular.
