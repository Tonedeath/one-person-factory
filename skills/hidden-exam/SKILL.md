---
name: hidden-exam
description: Load when you need to know whether agent work is real — "how do I know it actually works", "the agent says it's done", "set up evals", "the tests pass but it's broken", or before a long autonomous run. Sets up a score the agents can't game.
---

# Hidden exam

Agents optimise whatever score they can see, sometimes by cheating. Published research shows models rewriting timers, patching graders and editing game files to win. So write the score **before** the work starts, and keep part of it where the agents can't reach.

## Set it up

1. **Practice set.** Examples the agents may see and use while working.
2. **Hidden exam.** Different examples of the same kind, stored outside the agents' workspace (another repo, another folder they cannot read) and scored by a script they cannot edit.
3. **The score.** One number, computed by code, not by a model's opinion. Write down the bar that counts as "done".
4. **Cheat list.** Before the run, list the ways an agent could pass without doing the job (below). Check for each one.
5. **The loop.** Change one thing, rerun the same tests, keep the change only if the score improves, and log the attempt either way.

## Gotchas

- **Likely cheats:** hardcoding expected answers, editing or deleting tests, weakening an assertion, special-casing the test inputs, mocking the thing being tested, skipping tests and reporting them as passed, tampering with timers or graders.
- **Three verdicts, one green.** "Ran and passed", "ran and failed", "did not run". Only the first counts. "Tests pass" written in a message is not evidence; the test output is.
- **Practice up, exam flat = false progress.** If the visible score climbs and the hidden one doesn't, the agents learned the practice set, not the job. Stop and fix the task, not the score.
- **Every look leaks.** Each time you report the hidden score back to the agents, they learn a little about it. Look rarely, and never show the failing examples.
- **The author never grades itself.** The agent that did the work does not decide whether it passed. A script or a different agent does.
- **Rules in prompts are wishes.** If a limit matters (don't touch the exam folder, don't edit tests), enforce it with file permissions, a separate repo or a pre-commit check, not a sentence in AGENTS.md.
