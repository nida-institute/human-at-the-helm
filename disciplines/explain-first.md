# Explain Before Implementing

## The Discipline

Every non-trivial change begins with the AI describing what it plans to do, which files it will modify, and its interpretation of the task — before any file is touched.

## Why It Matters

An explanation commits the AI to a specific interpretation. A committed interpretation can be evaluated. An already-modified file is harder to argue with — and a committed change in a fast-moving session is harder still.

The most common failure mode in AI collaboration is not the AI producing wrong output. It is the AI producing confident, well-formatted output that addresses a slightly different problem than the one you had. If the AI explains first, this surfaces before anything is changed. If it does not explain first, the misunderstanding becomes a commit, and the commit becomes the baseline for the next session.

## The Scope Declaration

Explanation is not just about intent — it is about scope. Before touching any file, the AI should state:

- Which files it will change
- What specifically will be modified in each
- Which files it will *not* change, even if they seem related
- What the change will not do

This is the authorization step. The human reviews the declared scope and confirms it before work begins. If the scope is wrong, the cost is one exchange. If the scope is not declared and turns out to be wrong, the cost is everything that followed.

## The Human Remains the Architect

Explanation also keeps the human in the position of architect rather than reviewer. When the AI explains first, the human is evaluating a plan. When the AI implements first, the human is auditing an outcome. These are not the same role. The first requires judgment about what should be done. The second requires only the ability to recognize what was done.

A team that has stopped evaluating plans and started only auditing outcomes has ceded architectural authority to the AI. It may not feel that way — the human is still reading and approving. But approval of an outcome is not the same as ownership of a design.

## This Matters Most When Sessions Are Rushed

The explain-first discipline is most valuable under pressure, which is exactly when it is most often skipped. When there is a deadline, when the fix seems obvious, when the AI is already halfway through an explanation and it seems faster to just say "go ahead" — these are the moments when silent misunderstandings become expensive commits.

The discipline is not bureaucracy. It is the minimum investment that keeps the human genuinely in command.

## Connection to Flourishing

Humans who stop making decisions and start only approving them are not being helped — they are being managed. The explain-first discipline protects the decision-making act. The human who has reviewed a plan and said "yes, do that" has exercised judgment. The human who has reviewed an implementation and said "I suppose that's fine" has not. The difference matters — not just for the quality of the work, but for the formation of the person doing it.
