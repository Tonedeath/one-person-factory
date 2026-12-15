# Factory of one: skills and guide

Material from the TalTech guest lecture "Factory of one" (15 December 2026): how one person builds software with many AI coding agents.

**Start here: [GUIDE.md](GUIDE.md).** It shows how to plan and review with AI agents in eight steps, with prompts you can copy. The same guide as a page with copy buttons: [tonedeath.github.io/one-person-factory](https://tonedeath.github.io/one-person-factory/).

## The skills

A skill is a folder with a `SKILL.md` file: instructions an agent loads when the task matches its description. These are the versions we run, not simplified copies. They name our tools and models. Change those to yours.

| Skill | What it does | Author | Licence |
|---|---|---|---|
| [`second-opinion`](skills/second-opinion/SKILL.md) | Asks the models of the other labs for an independent view, then shows where they agree and disagree | Aleksander Väär | MIT |
| [`usability-hillclimb`](skills/usability-hillclimb/SKILL.md) | Compares versions of a user flow with blind browser trials and a visual review | Aleksander Väär. Scoring method from Theo's council, linked in the skill | MIT |
| [`lfd-design`](skills/lfd-design/SKILL.md) | Designs a score that an agent cannot game, for long optimization runs. Includes a "cheat museum" | Elvis Sun. See its [NOTICE](skills/lfd-design/NOTICE.md) | MIT |
| [`planning-workflow`](skills-jeffrey-emanuel/planning-workflow/SKILL.md) | The planning method: plan, review in rounds, blend plans from several models | Jeffrey Emanuel | MIT with rider |
| [`beads-workflow`](skills-jeffrey-emanuel/beads-workflow/SKILL.md) | Turns a plan into small tasks with dependencies | Jeffrey Emanuel | MIT with rider |
| [`agent-swarm-workflow`](skills-jeffrey-emanuel/agent-swarm-workflow/SKILL.md) | Runs many agents on the tasks at the same time | Jeffrey Emanuel | MIT with rider |
| [`agent-fungibility`](skills-jeffrey-emanuel/agent-fungibility/SKILL.md) | Why agents that can swap places work better than agents with fixed roles | Jeffrey Emanuel | MIT with rider |

## Licences

- [`skills/`](skills/), `GUIDE.md` and `docs/`: MIT. See [LICENSE](LICENSE). `skills/lfd-design` is Elvis Sun's MIT work; its own [LICENSE](skills/lfd-design/LICENSE) and [NOTICE](skills/lfd-design/NOTICE.md) are in the folder.
- [`skills-jeffrey-emanuel/`](skills-jeffrey-emanuel/): Jeffrey Emanuel's licence, the MIT License with OpenAI/Anthropic Rider. The files are unmodified copies from his public repository. Read [LICENSE](skills-jeffrey-emanuel/LICENSE) and [NOTICE](skills-jeffrey-emanuel/NOTICE.md) in that folder before you reuse them. The same licence covers the three prompts of his that `GUIDE.md` quotes.

## Install

- **Claude Code:** copy a skill folder to `~/.claude/skills/` (all projects) or to `.claude/skills/` inside one project.
- **Other agents (Codex, Gemini CLI and others):** tell the agent to read the matching `SKILL.md` before the task, or reference it from your `AGENTS.md` or `GEMINI.md`.

## Get a frontier model

Google gives students a year of Google AI Plus for free: [gemini.google/students](https://gemini.google/students/). You need to be 18 or older, a payment method is required at sign-up, and the offer must be redeemed by 31 December 2026. It costs €4.99 a month afterwards unless you cancel.

## Go further

- Jeffrey Emanuel's method: [agent-flywheel.com](https://agent-flywheel.com)
- His full library of paid skills: [jeffreys-skills.md](https://jeffreys-skills.md)
- His open-source tools: [github.com/Dicklesworthstone](https://github.com/Dicklesworthstone)
- Elvis Sun's loss-function development: [github.com/elvisun/loss-function-development](https://github.com/elvisun/loss-function-development)

## Projects we use

Open-source projects that shaped how we work. Check each project's own licence before you reuse it.

**Coding agents**

- [Claude Code](https://github.com/anthropics/claude-code): Anthropic's coding agent for the terminal.
- [Codex](https://github.com/openai/codex): OpenAI's coding agent for the terminal.
- [Gemini CLI](https://github.com/google-gemini/gemini-cli): Google's coding agent for the terminal.

**Skills and methods**

- [Anthropic skills](https://github.com/anthropics/skills): examples of the skill format these files use.
- [Compound Engineering](https://github.com/EveryInc/compound-engineering-plugin): plan, work, review, then "compound" the lessons so each piece of work makes the next one easier.
- [BMAD Method](https://github.com/bmad-code-org/BMAD-METHOD): structured product planning with agents, from brief to stories.

**Running many agents**

- [Orca](https://github.com/stablyai/orca): run a fleet of agents on your own subscriptions, across worktrees, terminals and remote machines.
- [NTM](https://github.com/Dicklesworthstone/ntm): spawn and coordinate agents in tmux.

**Jeffrey Emanuel's flywheel tools**

- [beads_rust](https://github.com/Dicklesworthstone/beads_rust) (`br`): tasks with dependencies, stored in your repo. A port of Steve Yegge's [beads](https://github.com/gastownhall/beads).
- [beads_viewer](https://github.com/Dicklesworthstone/beads_viewer) (`bv`): a graph view of your tasks: critical path and what to do next.
- [Agent Mail](https://github.com/Dicklesworthstone/mcp_agent_mail_rust): messages and file reservations between agents, so they don't overwrite each other.
- [Destructive command guard](https://github.com/Dicklesworthstone/destructive_command_guard) (`dcg`): blocks destructive commands, such as `rm -rf`, before they run. A rule enforced in code, not in a prompt.
- [Ultimate bug scanner](https://github.com/Dicklesworthstone/ultimate_bug_scanner) (`ubs`): static analysis with over 1,000 bug patterns.
- [Coding agent session search](https://github.com/Dicklesworthstone/coding_agent_session_search) (`cass`): search the history of your past agent sessions.
- [Agentic coding flywheel setup](https://github.com/Dicklesworthstone/agentic_coding_flywheel_setup): turns a fresh Ubuntu server into a multi-agent development machine.
