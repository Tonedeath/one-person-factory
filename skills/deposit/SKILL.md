---
name: deposit
description: Load after fixing a bug, after a failed attempt, or when the same problem keeps coming back — "this bug is back", "we already tried that", "I keep typing the same prompt". Turns each lesson into a test, a ledger entry, a skill or a check.
---

# Deposit

Every turn of work should leave something behind so the next turn starts higher. Without it, the project is a treadmill: the same bug class returns, agents retry ideas that already failed, and you retype the same instructions.

## After each turn, deposit one of these

- **A bug → a test for the whole class.** Fix the bug, add a test that stops that kind of bug from shipping again, then search the code for other bugs that "rhyme" with it and fix those too.
- **A failed attempt → a ledger entry.** Append to `LEDGER.md`: what was tried, the result, and why it failed. Agents read the ledger before trying something new.
- **A prompt you typed twice → a skill.** Put it in a skill folder with a clear "Load when…" description, so it loads by itself next time.
- **Mechanical work → a tool or a check.** If a step is the same every time, make it a script, a pre-commit hook or a CI check, not an instruction.

## Gotchas

- **If it matters, make it code.** A rule in AGENTS.md or another .md file is a wish: agents skip it, especially in long sessions. A check in code (a hook, a CI gate, a command guard) is a law. Move every rule that matters out of prose.
- **Test the class, not the instance.** A test that only covers the exact input from the bug report stops one bug. Ask what family the bug belongs to.
- **Log failures, not just wins.** Without the ledger, a fresh agent will confidently propose the same dead end you rejected last week.
- **Deposits rot.** Delete rules, skills and ledger entries that no longer apply. Stale instructions are worse than none.
- **Don't turn deposits into ceremony.** A deposit must change what happens next time. A report that nobody reads is not a deposit.
