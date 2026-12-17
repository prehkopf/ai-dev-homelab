# Workflow: the life of a task card

[Back to overview](../README.md)

## 1. Write the card

Every piece of work starts as a card on a simple board (any tracker works: GitHub
Issues, a Kanban tool, or Markdown files in a repo). A good card is:

- **Small.** One agent session should be able to finish it. If it needs a design
  discussion first, the design is its own card.
- **Checkable.** It says how "done" is verified: a test that should pass, a command
  that should succeed, a screen that should look a certain way.
- **Scoped.** It names the area of the code it touches and anything it must not
  touch.

See the [task card template](../templates/task-card.md).

## 2. Pick what runs next

I set priorities; agents do not choose their own work. Cards move through a few plain
states:

```
Backlog -> Ready -> In progress -> In review -> Done
                         |
                         +-> Blocked (needs a human answer)
```

When several agents run at once, each one claims its card before starting, so two
sessions never edit the same files at the same time.

## 3. Agent does the work

The agent creates a branch for the card, reads the repo's instructions file, makes the
change, and runs the tests that cover it. While iterating it runs a fast subset; the
full suite runs later on home lab hardware.

## 4. Verify

On push, the dispatcher queues the build and test jobs for that branch and sends them
to a suitable machine (see [home-lab.md](home-lab.md)). Failures go back to the agent
with the log, and the agent fixes and pushes again. Flaky tests are flagged rather
than silently retried forever.

## 5. Review and merge

The agent opens a pull request with a short summary: what changed, how it was tested,
and anything it was unsure of. I read the diff. Routine changes that pass the full
suite merge with little ceremony; anything touching safety-critical behaviour,
deploys, or shared infrastructure waits for an explicit go.

## 6. Handoff

Whether the card is finished or not, the session ends with a
[handoff note](../templates/handoff.md): what was done, what is left, and open
questions. That note is what lets the next session start in minutes rather than
rediscovering everything.

## Keeping things moving

A coordinator (sometimes me, sometimes an agent with a narrow brief) periodically
looks for stalled cards, unanswered questions and unclaimed work, and either nudges or
starts the next session. The aim is a steady trickle of small, reviewed changes rather
than occasional giant ones.
