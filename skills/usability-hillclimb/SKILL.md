---
name: usability-hillclimb
description: Load when comparing a current user flow with disposable alternatives through repeated blind browser trials and an independent visual design council. Use for product discovery or a usability hillclimb. Use the project's usual reviewer for a single PR.
---

# Usability hillclimb

Use real interactions to find what helps someone complete a job. Preserve a clean copy of the current experience so the council can recommend keeping it. Keep edits inside disposable prototypes unless the user explicitly authorizes product work.

## Set up a fair comparison

- Pin the build and seed isolated synthetic cases. Write a plain-language job, starting state, allowed evidence, and answer key for each task before observing a run. Keep separate practice cases and unseen final cases.
- Give the runner only the user's role, starting facts and goal. Keep route names, action hints, source code, test IDs, prior runs, and the answer key out of its context. Use visible controls or the accessibility tree. Inspect persisted results separately after the attempt.
- Capture the current journey first. Record the first wrong turn, its consequence, and the screen where it happened. Stop a trial at the frozen action limit. Log a tool or environment failure separately.
- Follow the journey to the saved result. Compare what the screen promises with what the app actually permits, stores, and displays after reload. Replay missing inputs, correction, retry, and handoff where they can change the outcome. Distinguish a confusing but correct flow from a reproducible logic defect.
- Match the test to the claim. Replay a logic defect from clean state. For a narrow change compare the baseline with one alternative. For a substantive design choice compare the baseline with two alternatives that address different explanations. Match visual fidelity, data, viewport and available actions.

## Run two reviews

**Visual review.** Borrow Theo's screenshot comparison and category scoring. Use the project's own design references. Capture the same meaningful states for each version. Randomize neutral labels. Give fresh read-only reviewers the same packet separately. With Theo's council skill, record which providers actually respond. When fewer than three participate, name the missing provider and describe the panel as partial. The council's role here ends at critique. Keep the target, author, previous scores and other reviewers' feedback out of the packet.

Score each category 1–10. Use 3 for a concrete impediment to the task, 6 for usable with visible friction, and 9 for consistently clear across the supplied states. Cite a screen and element for each score. Use “unobserved” when the packet lacks evidence.

| Criterion | What to look for |
| --- | --- |
| Hierarchy and layout | Can the reader find the case state, primary action and supporting evidence in the right order? |
| Typography and legibility | Can they scan labels, long values and dense text without losing their place? |
| Spacing and grouping | Do related facts and controls read together at realistic density? |
| Color, contrast and focus | Can they distinguish status, selection and keyboard focus, including without color alone? Verify contrast and focus on the rendered UI where available. |
| Icons, labels and consistency | Can they recognize actions and distinguish similar controls across screens? |
| Feedback and state changes | Does the interface show what happened after save, error, wait, return or retry? |

**Task review.** Use fresh browser runners and matched cases. Counterbalance presentation order. Give each runner a fresh case to avoid teaching them the answer. Record correct completion and retained state, wrong entity or decision, unnecessary inputs, repeated entry, backtracks, and ability to resume or explain the outcome. Show counts with denominators and one reproducible example. Agent duration is a diagnostic. Claims about human time, comprehension or preference need human testing.

## Decide what survives

- Iterate only on practice cases. Freeze the finalists before the final comparisons. A replayable wrong decision, lost state, or blocked keyboard path defeats a higher visual score. If a flaw also exists in the baseline, report it separately and check whether the candidate worsens it.
- Recommend a change only when the intended improvement recurs on unseen cases and the comparison exposes no new material harm. Keep visual preference separate from task evidence. Report ties, split verdicts, missing coverage and no-winner outcomes.
- For a time-boxed campaign, measure the cost of one complete trial early. Rank new opportunities as results arrive. Group recurring symptoms by cause and retain links to each affected flow. Give the owner a short reading order and the full register of tested opportunities, bugs, inconclusive results, and leads.
- Deliver a before/after the owner can try, observed task differences, and a short decision for each finalist. Route product edits and issue creation through the owner's stated approval policy.
- For cross-provider review, use the installed harness or a configured second-opinion transport. Label multiple runs from one provider as same-provider trials. Keep all diagnostic packets synthetic.

Method source: [Theo's recorded experiment](https://www.youtube.com/watch?v=xq0eB8vxeqk&t=822s) and [tstack council](https://github.com/t3dotgg/tstack/tree/1085050f3baed1ac724caa4a8166145fb2ac88af/skills/council).
