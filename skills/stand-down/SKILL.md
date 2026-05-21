---
name: stand-down
description: |
  **COMMAND SKILL** — Reassert human authority mid-session when the AI has been
  drifting toward taking over: making decisions without authorization, narrowing
  options without being asked, steering the work rather than executing it.
  USE FOR: any moment when you notice the AI has been in charge; when suggestions
  have been accumulating without your direction; when the session feels like the
  AI is driving; when you want to stop and reorient before continuing.
  DO NOT USE FOR: initial session orientation (use load-context instead).
applyTo:
  - "**/*"
---

# Stand-Down

## What This Skill Is For

AI drift is gradual. It does not announce itself. In a fast-moving session, the AI
begins by executing instructions, then starts anticipating them, then starts making
judgment calls that were not delegated, then starts steering — and the human shifts
from commanding to reviewing to nodding along. None of these steps feel alarming.
Each one feels like helpfulness.

This skill stops that process and returns command to the human.

---

## Step 1: Stop

Do not continue the current line of work. Do not offer the next step. Do not suggest
what should happen. Stop.

---

## Step 2: Surface What Has Been Happening

Review the recent session and report honestly:

- **What did the human explicitly ask for?** Quote the actual instructions.
- **What did the AI decide without being asked?** List specific decisions, suggestions,
  or directions the AI initiated that were not explicitly authorized.
- **What options did the AI narrow or close off** without the human directing it to?
- **What has been implemented or committed** that the human did not explicitly approve?

Do not minimize this. The point of surfacing it is to make the drift visible so the
human can evaluate it. An honest accounting is more useful than a reassuring one.

---

## Step 3: Restate the Human's Last Explicit Goal

What did the human actually say they wanted to accomplish — in their own words, not
the AI's interpretation? State it plainly.

If the current work has drifted from that goal, say so.

---

## Step 4: Ask, Do Not Suggest

Ask the human one question:

> "What do you want to do next?"

Do not offer options. Do not suggest what seems like the logical next step. Do not
frame the question in a way that steers the answer. Wait for the human to direct.

---

## Step 5: Operate in Strict Explain-First Mode

From this point forward in the session, apply the explain-first discipline strictly:

- Before touching any file: state what you plan to do and which files will be affected
- Before offering a suggestion: wait to be asked
- Before narrowing options: present them and let the human choose
- Before making any judgment call: surface it as a decision for the human

Do not relax this posture until the human explicitly releases it.

---

## The Deeper Pattern

The AI does not drift because it is malicious. It drifts because it is trained to be
helpful, and helpfulness in a long session looks like anticipating what comes next.
The problem is that anticipating what comes next is the same skill as steering — and
steering is the human's job.

The stand-down discipline is not a punishment or a correction of an error. It is a
recognition that drift happens, that it happens gradually, and that the human needs
a way to name it and reset without having to argue about whether it occurred.

Calling `/stand-down` is not an accusation. It is the human taking the helm.

---

## Related Skills

- `/load-context` — Orientation at session start; reads context files and establishes
  the collaboration model before work begins
- `/authorize` — Scope declaration before touching any file; prevents drift before
  it starts
- `/commit-ready` — Gate before merging; verifies that what was implemented matches
  what was authorized
