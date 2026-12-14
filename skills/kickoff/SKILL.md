---
name: kickoff
description: Load when starting a new project or feature with agents — "I want to build X", "help me start this app", "write the brief", or before any planning. Produces a one-page purpose brief the agents can build from.
---

# Kickoff brief

Write a one-page brief that states the **purpose**, not the mechanism. It is the input to every plan that follows. Save it as `KICKOFF.md` in the repo root.

The brief answers five things:

1. **Who uses it.** Real people, in one or two sentences each. "Students" is too vague; "a first-year student who has 10 minutes between lectures" is useful.
2. **What it is for.** The job it does for them, and why that matters.
3. **What done looks like.** The end state, described from the user's side.
4. **Hard constraints.** Only true limits: budget, law, data that must stay private, a system it must run on, a deadline.
5. **KPIs.** Numbers a test or a script could check later: response time, accuracy on a test set, cost per user, steps to finish a task.

Leave open: the tech stack, frameworks, algorithms, data structures and architecture. The planning models choose those.

## Gotchas

- **Don't name the stack unless it is a hard constraint.** "Use React and Postgres" limits the model to what you already know. If the course or a client really requires a technology, list it under hard constraints and say why.
- **KPIs must be checkable.** "Fast" and "user-friendly" are not KPIs. "95% of searches answer in under 500 ms" is. If you can't imagine the test, rewrite the KPI.
- **Push back on caution.** Models learned caution from human work and will say a goal is "too much for a first version" or "will take months". Ask: what would the version ten times more ambitious look like? Aim at that. If it fails, the three-times version is still there.
- **One page.** If the brief grows past a page, you are writing the plan. Stop and move on to planning.
- **Ask the human, don't guess.** If who the users are or what done looks like is unclear, ask before writing. A wrong purpose costs more than any bug.
