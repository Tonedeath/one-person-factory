---
name: plan-with-three-labs
description: Load when turning a kickoff brief into a build plan — "plan this", "how should we build it", "make the tasks", "break this into tickets". Plans blind with models from several AI labs, blends them, reviews in fresh chats, then writes self-contained tasks.
---

# Plan with three labs

Do the hard thinking while the whole design still fits in one model's context. A fix in the plan costs a sentence; the same fix in code means redoing everything built on it. Expect to spend most of your time here.

Input: `KICKOFF.md` (see the `kickoff` skill). Output: `PLAN.md` and a task list.

## The flow

1. **Blind plans.** Give the same kickoff to models from two or three different labs (for example Claude, GPT and Gemini). Each writes a full plan without seeing the others.
2. **Blend.** One lead model reads all plans and writes the final one. The prompt and its intent are in `references/prompts.md`.
3. **Fresh-eyes rounds.** A new chat that has not seen earlier rounds reviews the plan and proposes changes. Repeat. A simple plan settles in about five rounds; a serious one may need eight to ten.
4. **Tasks.** Turn the plan into small tasks that one agent can finish alone (fields below). Then review the tasks the same way as the plan.

Each task carries: context (why it exists and what it touches), the decision and what was rejected, acceptance criteria, the tests that prove it, and which tasks it waits for. A task that needs the agent to reopen the plan is too vague.

## Gotchas

- **Blind means blind.** If model B sees model A's plan, you get one perspective twice. Count perspectives by lab, not by product: two models from the same lab share blind spots.
- **The lead favours its own plan.** Tell it to be honest about what the others did better, and to say where each idea came from.
- **Stop when changes turn trivial,** or when the plan starts to look like code. Don't wait for a round with zero changes.
- **Fresh chat every round.** A model re-reading its own work in the same chat defends it instead of checking it.
- **Cut ceremony tasks.** Tasks whose only output is a status report, a sign-off or a certificate feel like progress and produce nothing. Delete them at creation.
- **Wide, not deep.** Tasks that wait on long chains of other tasks can't run in parallel. Remove dependencies that aren't real, and split big tasks, so more agents can work at once.
- **Push back on shrinking.** If a reviewer cuts scope to "keep v1 simple", check the kickoff. Scope is the human's call.
