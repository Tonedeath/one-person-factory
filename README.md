# One-person factory: starter skills

Five skills for building software with AI coding agents, from the TalTech guest lecture "One-person factory" (15 December 2026).

A skill is a folder with a `SKILL.md` file: instructions an agent loads when the task matches its description. Use these as a starting point, then make them yours.

## The flow

| Step | Skill | What it gives you |
|---|---|---|
| 1 | [`kickoff`](skills/kickoff/SKILL.md) | A one-page brief: users, purpose, done, constraints, KPIs. Not the stack. |
| 2 | [`plan-with-three-labs`](skills/plan-with-three-labs/SKILL.md) | Blind plans from several AI labs, blended, reviewed in fresh chats, split into tasks. |
| 3 | [`hidden-exam`](skills/hidden-exam/SKILL.md) | A score the agents can't game, written before the work starts. |
| 4 | [`cross-lab-review`](skills/cross-lab-review/SKILL.md) | Review by a model from a different lab than the author, with evidence. |
| 5 | [`deposit`](skills/deposit/SKILL.md) | Every bug, failure and repeated prompt becomes a test, a ledger entry, a skill or a check. |

## Install

- **Claude Code:** copy the folders in `skills/` to `~/.claude/skills/` (all projects) or to `.claude/skills/` inside one project.
- **Other agents (Codex, Gemini CLI and others):** tell the agent to read the matching `SKILL.md` before the task, or reference it from your `AGENTS.md` or `GEMINI.md`.

## Get a frontier model

Google gives students a year of Google AI Plus for free: [gemini.google/students](https://gemini.google/students/). You need to be 18 or older, a payment method is required at sign-up, and the offer must be redeemed by 31 December 2026. It costs €4.99 a month afterwards unless you cancel.

## Go further

These skills follow ideas from Jeffrey Emanuel's Agent Flywheel. They are written in our own words and are not copies of his work.

- The method: [agent-flywheel.com](https://agent-flywheel.com)
- His full library of paid skills: [jeffreys-skills.md](https://jeffreys-skills.md)
- His open-source tools: [github.com/Dicklesworthstone](https://github.com/Dicklesworthstone)

## Status

Version 0. Written from one person's working factory, not yet tested with evaluations. When an agent gets something wrong, add a line to the skill's "Gotchas" section. That is how a skill gets better.

## License

MIT. See [LICENSE](LICENSE).
