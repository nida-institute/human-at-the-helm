# Test-Driven Development

## The Discipline

The developer specifies what the code should do. The AI writes the tests — asking about ambiguities. Then the AI writes the implementation. The specification determines the tests; the tests determine whether the implementation works.

This is not primarily a quality assurance technique. It is a discipline of human authority.

## Why It Matters

When the AI writes code without a prior specification and prior tests, you are in the position of reviewing output you did not design. You can read it, run it, and accept it — but you did not make the decisions. The AI did. Your review is approval, not authorship.

Test-driven development reverses this. The specification is yours. The tests are derived from your specification. The implementation either satisfies your specification or it does not. You do not need to guess whether the AI has done your work faithfully — the tests tell you. The AI's job is execution. Yours is judgment.

## The Human Formation Argument

There is something more at stake than catching bugs. The act of specifying — of deciding what the code should do, what edge cases matter, what the acceptable behavior is — is intellectual work that forms you as a developer. It requires you to think through the problem before you solve it. To articulate what you actually want. To discover what you do not yet understand.

An AI that writes code before you have specified is not helping you develop. It is making decisions on your behalf and presenting you with the result. Over time, this atrophies the capacity it was meant to support.

## In Practice

1. State what the code should do — in plain language if necessary
2. Ask the AI to write tests that capture that specification, and to ask about any ambiguities
3. Verify that the tests fail (they should — nothing is implemented yet)
4. Ask the AI to implement against the tests
5. Verify that the tests pass

For bug fixes: write a test that reproduces the bug before fixing it. The test proves the bug existed. The fix proves the test passes. Both are yours.

## What Not to Do

- Do not accept an implementation before the tests exist
- Do not write the tests after the implementation to "document" what was built — that is not TDD
- Do not let the AI decide what the tests should cover without your input on what matters

## Connection to Flourishing

Specifying is thinking. Thinking through a problem before solving it is how you learn, how you grow, how you stay capable. A developer who stops specifying and starts only reviewing AI output is not flourishing as a developer — even if the output is good. The output is not the point. The work is.
