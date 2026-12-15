# How to plan and review with AI agents, step by step

This is the working method from the lecture "Factory of one" (TalTech, 15 December 2026). It takes you from an idea to reviewed, tested code. You can do steps 1 to 5 on free plans. Step 6 needs a coding agent, which usually costs about $20 a month.

There is a page version with copy buttons: [docs/index.html](docs/index.html).

## Words used in this guide

- **Model:** the AI you talk to, such as Claude, GPT or Gemini.
- **Lab:** the company that makes a model: Anthropic, OpenAI or Google. Two models from one lab make the same mistakes. So count opinions by lab.
- **Agent:** a model that can use tools: read files, run commands, write code.
- **Prompt:** the message you send to a model.
- **Plan:** one markdown file that says what you build, for whom, and how.
- **Task:** a piece of the plan that one agent can finish alone.
- **Skill:** a folder with a `SKILL.md` file. An agent loads it when the work matches.
- **KPI:** a number that defines success, such as "a search answers in under half a second".

## What you need

| What | Why | Cost |
|---|---|---|
| Two or three chat models from different labs | Plans and reviews from different labs | Free plans work |
| One coding agent: Claude Code, Codex or Gemini CLI | Step 6, the build | About $20 a month. Check the current plans |
| A git repository | Every change is saved and can be undone | Free |

## The eight steps

| Step | You do | Skill in this repo |
|---|---|---|
| [1](#step-1-write-the-kickoff-brief) | Write the kickoff brief | [`planning-workflow`](skills-jeffrey-emanuel/planning-workflow/SKILL.md) |
| [2](#step-2-get-plans-from-two-or-three-labs-blind) | Get plans from two or three labs, blind | [`planning-workflow`](skills-jeffrey-emanuel/planning-workflow/SKILL.md) |
| [3](#step-3-blend-the-plans) | Blend the plans | [`planning-workflow`](skills-jeffrey-emanuel/planning-workflow/SKILL.md) |
| [4](#step-4-review-with-fresh-eyes-until-the-changes-turn-trivial) | Review with fresh eyes until the changes turn trivial | [`planning-workflow`](skills-jeffrey-emanuel/planning-workflow/SKILL.md) |
| [5](#step-5-turn-the-plan-into-small-tasks) | Turn the plan into small tasks | [`beads-workflow`](skills-jeffrey-emanuel/beads-workflow/SKILL.md) |
| [6](#step-6-build-then-let-another-lab-review-every-change) | Build, then let another lab review every change | [`second-opinion`](skills/second-opinion/SKILL.md), [`agent-swarm-workflow`](skills-jeffrey-emanuel/agent-swarm-workflow/SKILL.md) |
| [7](#step-7-write-tests-the-agent-cannot-touch) | Write tests the agent cannot touch | [`lfd-design`](skills/lfd-design/SKILL.md), [`usability-hillclimb`](skills/usability-hillclimb/SKILL.md) |
| [8](#step-8-deposit-what-you-learned) | Deposit what you learned | None. It is a habit |

Spend most of your time on steps 1 to 5. A mistake costs little to fix in a plan. The same mistake costs much more in code, because everything built on it must change too.

---

## Step 1. Write the kickoff brief

**Where:** your own head first, then any chat model. **How often:** once for each project. **Time:** about 30 minutes.

You state the purpose. The model finds the mechanism. On technical detail the model is better than you. On what the user needs, you are better.

### Do this

1. Write who uses it. Name one real person if you can.
2. Write what it is for: the problem that goes away.
3. Write what "done" looks like, from the side of the user.
4. Write the hard limits: money, time, laws, data you may not touch.
5. Write the KPIs.
6. Leave the tech stack open. Let the model choose and give its reasons.

### Prompt: the kickoff

```
I want to build [one sentence].

Who uses it: [the person, their job, the moment they use it]
What it is for: [the problem that goes away]
What done looks like: [what the user can do at the end, step by step]
Hard limits: [money, time, laws, data we may not touch, devices]
KPIs: [numbers that define success]

Do not assume a tech stack. Choose the stack, the architecture and the data model yourself. Give one sentence of reason for each choice.

First tell me where this brief is unclear. Then write a complete plan in markdown: goals, user workflows, architecture, tasks with their dependencies, and how we test each part. Be ambitious. Plan the version that is ten times better than a first version, not the smallest one.
```

### You are done when

- The brief fits on one page.
- A friend can read it and tell you who the user is and how you will know it works.

### If

| This happens | Do this |
|---|---|
| The model says "this is too much for a first version" | Tell it you want the ambitious version. Models learned caution from human projects |
| The model asks which framework to use | Answer: "You choose. Give your reason." |
| You cannot name a user | Stop. Talk to one person who has the problem |

---

## Step 2. Get plans from two or three labs, blind

**Where:** Claude, ChatGPT and Gemini, each in a new chat. Free plans work. **How often:** once for each model.

"Blind" means that no model sees the plan of another model. You get different ideas only if they work alone.

### Do this

1. Paste the same kickoff from step 1 into each model. Do not change a word.
2. Do not show one model the plan of another.
3. Save each answer as a file: `plan-claude.md`, `plan-gpt.md`, `plan-gemini.md`.

### You are done when

- You have two or three plan files that were written without sight of each other.

### If

| This happens | Do this |
|---|---|
| You have only one model | Run the same kickoff in two separate chats. This is weaker: both plans share the blind spots of one lab |
| A plan is short | Ask in the same chat: "Make this plan much more detailed. Do not remove anything." |

---

## Step 3. Blend the plans

**Where:** one model that you make the lead. Take the one whose plan you like most. **How often:** once.

The lead reads the other plans and takes what they did better. You tell it to be honest about that.

### Do this

1. Open the chat of the lead model, where its own plan is.
2. Send the blend prompt with the other plans pasted at the end.
3. Send the integrate prompt. The lead updates its plan.
4. Save the result as `plan.md`.

### Prompt: the blend

By Jeffrey Emanuel, from his public skill `planning-workflow`. Copied word for word.

```
I asked 3 competing LLMs to do the exact same thing and they came up with pretty different plans which you can read below. I want you to REALLY carefully analyze their plans with an open mind and be intellectually honest about what they did that's better than your plan. Then I want you to come up with the best possible revisions to your plan (you should simply update your existing document for your original plan with the revisions) that artfully and skillfully blends the "best of all worlds" to create a true, ultimate, superior hybrid version of the plan that best achieves our stated goals and will work the best in real-world practice to solve the problems we are facing and our overarching goals while ensuring the extreme success of the enterprise as best as possible; you should provide me with a complete series of git-diff style changes to your original plan to turn it into the new, enhanced, much longer and detailed plan that integrates the best of all the plans with every good idea included (you don't need to mention which ideas came from which models in the final revised enhanced plan):

[Paste competing plans here]
```

### Prompt: integrate the revisions

By Jeffrey Emanuel, from his public skill `planning-workflow`. Copied word for word. "ultrathink" asks the model to think for longer. The last line is a placeholder: paste the revisions there.

```
OK, now integrate these revisions to the markdown plan in-place; use ultrathink and be meticulous. At the end, you can tell me which changes you wholeheartedly agree with, which you somewhat agree with, and which you disagree with:

[Pasted text from GPT Pro]
```

### You are done when

- One file, `plan.md`, holds the best ideas of all plans.

---

## Step 4. Review with fresh eyes until the changes turn trivial

**Where:** a new chat for each round. Use a different lab from the lead if you can. **How often:** four or five rounds. **Time:** this is where most of your time goes.

A reviewer that did not write the plan reads it fresh. A new chat has no memory of the earlier rounds, so it cannot defend old decisions.

### Do this

1. Open a new chat. Paste the review prompt and the whole plan.
2. Give the answer to the lead model with the integrate prompt from step 3.
3. Run the four checks below.
4. Repeat with a new chat.
5. Stop when a round changes only words, not structure.

### Prompt: the plan review

By Jeffrey Emanuel, from his public skill `planning-workflow`. Copied word for word.

```
Carefully review this entire plan for me and come up with your best revisions in terms of better architecture, new features, changed features, etc. to make it better, more robust/reliable, more performant, more compelling/useful, etc. For each proposed change, give me your detailed analysis and rationale/justification for why it would make the project better along with the git-diff style change versus the original plan shown below:

<PASTE YOUR EXISTING COMPLETE PLAN HERE>
```

### The four checks between rounds

From the same skill, in short form.

1. **Can it stand alone?** Paste the most obscure task of the plan into a new chat. Ask: "Can you build this as written?"
2. **Is the graph clean?** Draw which task waits for which. Look for circles, and for tasks that nothing needs.
3. **Is there a reason?** Pick five design decisions. Each needs a sentence that says why.
4. **Is it steady?** Compare this round with the last one. Large changes mean one more round.

### You are done when

- The last round changed only wording.
- All four checks pass.

### If

| This happens | Do this |
|---|---|
| The reviewer always finds something | That is normal. You decide when to stop. Stop when the structure no longer moves |
| The reviewer wants to cut features to make the plan simpler | Say no. Ask it to improve the plan without removing anything |
| The plan is too long for a free chat | Review it one chapter at a time, with the goals pasted first |

---

## Step 5. Turn the plan into small tasks

**Where:** the lead model, or your coding agent. **How often:** once, then two or three polish rounds.

A task is small enough for one agent to finish alone. Each task says what it waits for. Those links make a graph. The graph tells you two things: how many agents can work at the same time, and which chain of tasks is the longest.

### Do this

1. Send the task prompt. You get `TASKS.md`.
2. Send the polish prompt in a new chat. Repeat until little changes.
3. Find the tasks that wait for nothing. Those are ready.

### Prompt: plan to tasks

```
Read all of plan.md. Turn it into a task list in TASKS.md. Each task must be small enough for one agent to finish alone.

For each task write:
- an id and a title
- context: why it exists and what it touches
- acceptance: what must be true when it is done
- tests: which tests to write
- blocked by: the ids of the tasks it waits for

Put everything a new agent needs inside the task, so that nobody must open the plan again. Do not simplify the plan. Do not drop features.
```

### Prompt: polish the tasks

```
Read TASKS.md with fresh eyes. Check each task. Does it make sense? Is it complete? Can an agent build it as written? Are the "blocked by" links right? Are there circles, or tasks that nothing needs? Fix what you find. Do not simplify. Do not drop features. Then list the tasks that are ready now, which means blocked by nothing.
```

If you use Jeffrey Emanuel's task tool `br`, use his exact prompts in [`beads-workflow/references/PROMPTS.md`](skills-jeffrey-emanuel/beads-workflow/references/PROMPTS.md). He calls a task a "bead".

### You are done when

- Each task has context, acceptance, tests and "blocked by".
- You can draw the graph, and it has no circles.
- At least one task is ready.

---

## Step 6. Build, then let another lab review every change

**Where:** a coding agent builds. A model from a different lab reviews. **How often:** once for each task.

The author cannot see its own blind spots. So the reviewer comes from another lab than the agent that wrote the code.

### Do this

1. Give the agent one ready task. Use a new session for each task.
2. Let it work on a git branch. Let it run the tests.
3. Run `git diff main` and copy the output.
4. Paste the review prompt, the task and the diff into a model from another lab.
5. Give real defects back to the coding agent. Then review again.
6. Use the product yourself before you merge. A screen can be correct and still confuse a person.

### Prompt: the cross-lab review

```
You are reviewing a change that another AI model wrote. Do not trust its summary. Below are the task it had to do and the diff.

Find real defects: wrong behaviour, cases from the acceptance criteria that are missing, security problems, tests that test nothing. For each defect give the file and line, what goes wrong, and an input that shows it.

Do not rewrite the code. Do not comment on style. If you find nothing, say "no defects found" and say what you checked.

TASK:
[paste the task]

DIFF:
[paste the output of git diff]
```

### You are done when

- The tests pass.
- The reviewer finds no defects, or you fixed them.
- You used the result yourself.

### If

| This happens | Do this |
|---|---|
| The reviewer and the author are from the same lab | It is not an independent review. Use another lab |
| The reviewer suggests commands to run | Treat them as ideas. Check them like your own |
| You want one command that asks the other models for you | Use the skill [`second-opinion`](skills/second-opinion/SKILL.md) |
| You want many agents at the same time | Read [`agent-swarm-workflow`](skills-jeffrey-emanuel/agent-swarm-workflow/SKILL.md) and [`agent-fungibility`](skills-jeffrey-emanuel/agent-fungibility/SKILL.md) |

---

## Step 7. Write tests the agent cannot touch

**Where:** a different chat from the one that writes the code. **When:** before the agent starts the work.

Give a model a score, and it may game the score. The research lab METR saw a model rewrite a timer to look faster, and change a grader to mark all answers correct ([METR, June 2025](https://metr.org/blog/2025-06-05-recent-reward-hacking/)). So the tests must be out of the agent's reach.

### Do this

1. Ask a different model to write test cases: inputs and the expected answers.
2. Split them into a practice set and a hidden set. The agent may see the practice set. It never sees the hidden set.
3. Keep the hidden answers in a folder outside the repository.
4. Use a score script that prints one number only. If it prints which cases failed, the agent can learn the answers one at a time.
5. Tell the coding agent that it may not edit tests.
6. Look at the hidden score rarely. Each look leaks a little.

### Prompt: tests first

```
I am building [feature]. Write 40 test cases as input and expected output. Cover normal use, edge cases and wrong input.

Mark 20 as PRACTICE and 20 as HIDDEN. Both sets must have the same mix of difficulty.

Then write a small script score.sh. It runs the product on one set and prints one line only: the number passed and the total. It must not print which cases failed.
```

### You are done when

- The hidden answers are not in the repository.
- The score script prints one number.
- The practice score and the hidden score are close.

### If

| This happens | Do this |
|---|---|
| The practice score is high and the hidden score is low | The agent learned the practice set by heart. Write more cases and change the feedback |
| The agent edited a test or the score script | The run does not count. Undo the change and start that task again |
| You want to run an agent for days against a score | Use the skill [`lfd-design`](skills/lfd-design/SKILL.md). Read its "cheat museum" first |
| You want to compare versions of a user flow | Use the skill [`usability-hillclimb`](skills/usability-hillclimb/SKILL.md) |

---

## Step 8. Deposit what you learned

**Where:** the session you worked in, before you close it. **How often:** at the end of each work session.

A team that writes nothing down tries the same failed idea again. Each session must leave something behind, so that the next one starts ahead.

### Do this

1. Send the deposit prompt.
2. Read the list. Approve what is useful.
3. Commit the new tests, notes and skills.

### Prompt: the deposit

```
Before we close this session, write down what we learned.

1. For each bug we hit: propose one test that catches the whole class of that bug.
2. For each approach that failed: write one line for NOTES.md with what we tried and why it failed, so that nobody tries it again.
3. For each instruction I gave you more than once: propose a skill (a folder with a SKILL.md file) or a line for AGENTS.md.
4. For each mechanical step we did by hand: propose a small script.

Show me the list first. Apply only what I approve.
```

### You are done when

- New tests, notes and skills are committed.

A rule in a text file is a wish. A check in code is a law. If something must never happen, make a test or a script that stops it.

---

## Credit and licences

- The method follows Jeffrey Emanuel's Agent Flywheel: [agent-flywheel.com](https://agent-flywheel.com). His public skills are in [`skills-jeffrey-emanuel/`](skills-jeffrey-emanuel/) under his licence. His paid library is at [jeffreys-skills.md](https://jeffreys-skills.md).
- The three prompts marked "By Jeffrey Emanuel" are copied from his public skill and stay under his licence: [`skills-jeffrey-emanuel/LICENSE`](skills-jeffrey-emanuel/LICENSE).
- `lfd-design` is by Elvis Sun (MIT), unmodified.
- `usability-hillclimb` borrows its scoring method from Theo's council experiment, which the skill links.
- All other text in this guide: MIT. See [LICENSE](LICENSE).
