---
name: cross-lab-review
description: Load when code or a plan needs reviewing before it lands — "review this", "is this PR ok", "check my agent's work", "second opinion". Has a model from a different lab than the author review it, with evidence required for every finding.
---

# Cross-lab review

A model shares its own blind spots, so it is a weak reviewer of its own work. Use a model from a **different lab** than the one that wrote the code (Claude code → GPT or Gemini reviews, and the other way round).

## Brief the reviewer

Give the reviewer the kickoff or task (purpose and acceptance criteria), the diff, and how to run the tests. Do **not** give it the author's explanation of why the code is right; that anchors it.

Ask for findings in this shape: what is wrong, where (file and line), why it matters, and the evidence (a failing test, a reproduction, or the exact input that breaks it). Ask the reviewer to run the tests itself and report one of: ran and passed, ran and failed, did not run.

## Decide

- A finding with evidence blocks the merge until it is fixed or disproved.
- A finding without evidence is a question, not a blocker. Ask for the evidence or drop it.
- The fix goes back to an agent, and the review runs again on the new diff.

## Gotchas

- **Never the author.** The agent that wrote the change never approves it, even if it is "obviously fine".
- **Same lab, same blind spots.** Two models from one lab often miss the same bug. Switch labs, not just models.
- **Reviewers drift to style.** Long lists of naming and formatting comments hide the one real bug. Ask for correctness, security and acceptance first; style last, if at all.
- **"Looks good" is not a review.** If the reviewer didn't run anything, the verdict is "did not run".
- **Tests decide, not opinions.** When the reviewer and the author disagree, write the test that settles it.
