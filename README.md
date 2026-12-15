# Factory of one

How one person builds software with many AI coding agents. This is the material from a guest lecture at TalTech on 15 December 2026.

## What is here

| | What it is | Open it |
|---|---|---|
| 1 | **The slides** from the lecture | [Download the PDF](slides/factory-of-one.pdf) |
| 2 | **The guide.** How to plan and review with AI agents in eight steps. Each step has a prompt you can copy. | [Open the guide](https://tonedeath.github.io/one-person-factory/) |
| 3 | **The skills.** Ready-made instructions for your coding agent. | [See the list](#the-skills) |

New here? Open the guide. Steps 1 to 5 need only a free chat model.

## The idea in five lines

1. Code is cheap now. Your attention is not.
2. Tell the agent the purpose. Do not tell it the tech stack.
3. Spend most of your time on the plan.
4. Let a model from a different company check the work.
5. Never let an agent grade its own work. Use tests it cannot touch.

## The skills

A skill is a folder with a file named `SKILL.md`. The file tells an agent how to do one kind of job. The agent reads it when that job comes up.

**To use a skill:** copy its folder into `~/.claude/skills/` (Claude Code). For Codex, Gemini CLI and other agents, tell the agent to read the `SKILL.md` file first.

| Skill | What it does | Who wrote it |
|---|---|---|
| [`second-opinion`](skills/second-opinion/SKILL.md) | Asks two other AI models for an independent opinion | Aleksander Väär |
| [`lfd-design`](skills/lfd-design/SKILL.md) | Sets up a score that an agent cannot cheat. For long runs | Elvis Sun |
| [`usability-hillclimb`](skills/usability-hillclimb/SKILL.md) | Tests which version of a screen is easier to use. Advanced | Aleksander Väär |
| [`planning-workflow`](skills-jeffrey-emanuel/planning-workflow/SKILL.md) | Turns an idea into a solid plan | Jeffrey Emanuel |
| [`beads-workflow`](skills-jeffrey-emanuel/beads-workflow/SKILL.md) | Cuts a plan into small tasks. Needs his `br` tool | Jeffrey Emanuel |
| [`agent-swarm-workflow`](skills-jeffrey-emanuel/agent-swarm-workflow/SKILL.md) | Runs many agents at the same time. Needs his tools. Advanced | Jeffrey Emanuel |
| [`agent-fungibility`](skills-jeffrey-emanuel/agent-fungibility/SKILL.md) | Explains why agents that can swap places work better. Reading only | Jeffrey Emanuel |

These are the authors' originals. They name the tools and models their authors use. Change those to yours.

## A free model for students

Google gives students one year of Google AI Plus for free: [gemini.google/students](https://gemini.google/students/). You must be 18 or older. You need a payment method to sign up. Redeem it by 31 December 2026. After the free year it costs €4.99 a month unless you cancel.

## Check the claims

Public sources behind the numbers in the slides.

- **The method.** Jeffrey Emanuel, The Agent Flywheel: [the presentation](https://agent-flywheel.com/presentation) and [the complete guide](https://agent-flywheel.com/complete-guide).
- **Commits.** [Star History](https://www.star-history.com/), top committers 2026. The Register on Aiven's count of Microsoft's public commits: [Who writes Linux and open source software?](https://www.theregister.com/2023/02/24/who_writes_open_source/)
- **Models that cheat.** METR, [Recent frontier models are reward hacking](https://metr.org/blog/2025-06-05-recent-reward-hacking/) (June 2025). Palisade Research, [Demonstrating specification gaming in reasoning models](https://arxiv.org/abs/2502.13295) (2025).
- **Young ICT specialists in Estonia.** OSKA, [ICT monitoring report](https://uuringud.oska.kutsekoda.ee/uuringud/ikt-seire-2) (December 2026).
- **Single founders.** Carta, [Solo Founders Report](https://carta.com/data/solo-founders-report) (December 2025).

Two kinds of numbers have no public source. The slides on the economy cite letter 5 of Situational Awareness LP, an investor letter that is not public; treat its forecasts as one investor's view. The numbers about Complok come from our own records.

## Go further

- Jeffrey Emanuel's method: [agent-flywheel.com](https://agent-flywheel.com)
- His full library of paid skills: [jeffreys-skills.md](https://jeffreys-skills.md)
- His open-source tools: [github.com/Dicklesworthstone](https://github.com/Dicklesworthstone)
- Elvis Sun's loss-function development: [github.com/elvisun/loss-function-development](https://github.com/elvisun/loss-function-development)

## Tools we use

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

## Licences

- The slides are for reading and sharing. Logos, quotes and screenshots in them belong to their owners.
- [`skills/`](skills/), `GUIDE.md` and `docs/`: MIT. See [LICENSE](LICENSE). `skills/lfd-design` is Elvis Sun's MIT work, unmodified; its [LICENSE](skills/lfd-design/LICENSE) and [NOTICE](skills/lfd-design/NOTICE.md) are in the folder.
- [`skills-jeffrey-emanuel/`](skills-jeffrey-emanuel/): Jeffrey Emanuel's licence, the MIT License with OpenAI/Anthropic Rider. The files are unmodified copies from his public repository. Read [LICENSE](skills-jeffrey-emanuel/LICENSE) and [NOTICE](skills-jeffrey-emanuel/NOTICE.md) in that folder before you reuse them. The same licence covers the three prompts of his that the guide quotes.
