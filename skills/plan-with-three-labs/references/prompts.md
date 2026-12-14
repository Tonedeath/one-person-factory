# Prompts for planning (adapt them; they are starting points)

## Blind plan (send to each lab separately)

Read KICKOFF.md. Write a complete plan to build it: architecture, data, main flows, risks, and how we will test that it meets the KPIs. Choose the stack yourself and justify it against the constraints. Be ambitious: plan the best version, not the smallest one.

## Blend (send to the lead model with all plans attached)

You wrote one of these plans; models from other labs wrote the others. Read all of them with an open mind. Be honest about what the others did better than you. Write one final plan that keeps the best ideas from each, and for every major decision say which plan it came from and why it won. Keep everything that serves the kickoff; do not cut scope to make the plan shorter.

## Fresh-eyes review (new chat each round)

Review this plan as if you were seeing it for the first time. Look for: things that won't work, missing pieces, contradictions, edge cases, security and data risks, and places where a simpler design does the same job. For each proposed change, give the reason and the exact edit. Do not shrink the scope.

## Tasks

Turn the plan into tasks that one agent can finish alone without reopening the plan. Each task: context, the decision and what was rejected, acceptance criteria, the tests that prove it, and the tasks it depends on. Remove dependencies that are not real. Delete tasks that produce only reports or sign-offs.
