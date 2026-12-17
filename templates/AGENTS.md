# Instructions for coding agents

These rules apply to every AI agent working in this repository.

## Build and test
- Build: `<build command>`
- Quick tests while working: `<fast subset command>`
- Full suite (runs on the home lab before merge): `<full command>`

## Branches and pull requests
- One branch per card: `task/<card-id>-<short-name>`.
- Never commit directly to the main branch.
- The pull request description must include: what changed, the exact test command
  you ran and its result, and anything you were unsure about.

## Ask a human before you
- merge, force-push, or rewrite history;
- delete branches or files you did not create;
- deploy or change anything live;
- read, write or move credentials.

## Never
- Put secrets, tokens or passwords in files, commits or logs.
- Fix unrelated problems in the same branch. Write a new card instead.

## When you stop
Write a handoff note (see `templates/handoff.md`) and release any claim on the card.
