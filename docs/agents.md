# Cloud coding agents

[Back to overview](../README.md)

I use two cloud coding agents side by side:

- **[Claude Code](https://www.anthropic.com/claude-code)** from Anthropic
- **[Codex](https://openai.com/codex/)** from OpenAI

Both can read a repository, run commands in a sandbox, push a branch and open a pull
request. Running two vendors is useful in practice: they have different strengths,
one can review the other's work, and if one is rate-limited or down the queue keeps
moving.

## How an agent is briefed

Each repo has a short instructions file at its root (see the
[template](../templates/AGENTS.md)). It tells any agent, from any vendor:

- how to build and how to run the tests, including the fast subset;
- the branch naming rule (one branch per card);
- what "done" means and what the pull request description must include;
- what it must never do without a human (see below);
- where to write its handoff note.

Keeping these rules in the repo, rather than in each prompt, means every session
starts from the same baseline and the rules change in one reviewed place.

## Guardrails

Agents are fast and confident, so the guardrails are about limiting blast radius:

| Allowed on their own | Needs a human go |
| --- | --- |
| Create a branch, commit, push it | Merge into a protected branch |
| Open or update a pull request | Force-push or rewrite history |
| Run tests and builds | Delete branches or someone else's work |
| Write notes and handoffs | Deploy, or change anything live |
| Propose new cards | Touch credentials or access settings |

Other habits that help:

- **Show, don't claim.** A pull request says which test command ran and what it
  printed.
- **Stay in scope.** If an agent finds an unrelated problem, it writes a new card
  instead of fixing it in the same branch.
- **Ask early.** When a requirement is ambiguous, the agent picks the most likely
  reading, says which one, and keeps going, rather than stalling for hours.

## Splitting work between vendors

There is no fixed rule, but a pattern that has worked:

- One agent writes the change; the other reviews the pull request.
- Long, mechanical refactors go to whichever agent has more capacity that day.
- Anything subtle (concurrency, safety logic, data migrations) gets a human review
  regardless of which agent wrote it.
