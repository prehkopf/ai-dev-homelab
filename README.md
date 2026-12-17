# AI-assisted development with a home lab

A high-level write-up of how I run software projects with cloud AI coding agents
(Claude and Codex) doing most of the typing, and a handful of machines at home doing
the building, testing and cheap "thinking" with a local LLM.

This repo is documentation, not a product. It describes the shape of the workflow,
the reasons behind it, and the lessons learned, so you can borrow whatever parts fit
your own setup.

![Workflow overview: work board, developer, cloud coding agents, git host, build and test dispatcher, home lab](docs/architecture.svg)

## The idea in one paragraph

Work is broken into small task cards with clear acceptance criteria. A cloud coding
agent picks up one card at a time, works on its own branch, and opens a pull request.
A dispatcher sends the build and test jobs for that branch to whichever home lab machine
fits best: a GPU box for heavy work, laptops and mini PCs for test suites, real devices
for anything hardware-shaped. Results flow back to the agent, which fixes failures and
reruns. A small local LLM handles routine triage and summaries so the paid models are
saved for actual coding. I stay in the loop where it matters: choosing what gets worked
on, reading diffs, and pressing merge.

## The flow

<details>
<summary>Plain-text version of the diagram</summary>

```
 Work board ──> Developer ──> Cloud agents (Claude, Codex) ──> Git host
     ^                               ^                            │ push
     │                               │ results, failures          v
     │                               └──────────── Build and test dispatcher
     │                                                            │
     │      ┌──────────────────────── Home lab ───────────────────v─────────┐
     └──────┤ Local LLM host │ GPU workstation │ Build/test runners │ Spare │
  status    └───────────────────────────────────────────────────────────────┘
  notes, next cards
```

</details>

1. **Plan on a board.** Each card is small enough for one agent session and says how
   "done" will be checked. See [docs/workflow.md](docs/workflow.md).
2. **Hand cards to agents.** Claude and Codex work in the cloud, one branch per card,
   following a short instructions file kept in each repo.
   See [docs/agents.md](docs/agents.md).
3. **Verify on real hardware.** Pushes trigger build and test jobs that run on home lab
   machines instead of paid CI minutes. See [docs/home-lab.md](docs/home-lab.md).
4. **Use a local model for the boring calls.** Summaries, triage and simple yes/no
   checks go to a self-hosted LLM. See [docs/local-llm.md](docs/local-llm.md).
5. **Measure everything.** Agent cost, test time, app latency and machine health
   all flow into one telemetry stack and one alerts channel.
   See [docs/telemetry.md](docs/telemetry.md).
6. **A human merges.** Agents can propose; only I approve anything that ships, and
   anything risky needs an explicit go.

## What kinds of projects this suits

The same loop works across very different codebases. Two real ones:

- **[RehkopfPilot](https://github.com/prehkopf/openpilot)** (public): my
  [openpilot](https://github.com/commaai/openpilot) build for a Honda Odyssey,
  combining sunnypilot, MVL's Honda branch and brikowski's Odyssey tuning. Agents
  write much of the integration and test work; every change is merged by a person
  and test-driven before it reaches the daily-driver branch.
- **KeepMoving** (Android app, private source,
  [public privacy policy](https://prehkopf.github.io/keepmoving/privacy/)): a
  driving co-pilot app plus a home server that watches the route for traffic and
  suggests a way around. Around 2,500 automated tests run on home lab machines
  before anything merges.

And the general categories it suits:

| Project type | Example | Where the home lab helps |
| --- | --- | --- |
| Driver-assistance software | [openpilot](https://github.com/commaai/openpilot) and forks of it | Replay tests of recorded drives on the GPU box |
| Android apps | Kotlin/Compose apps | Gradle builds on a fast workstation, emulator or real-device tests on spare hardware |
| Home automation | [Home Assistant](https://www.home-assistant.io/) configs and custom integrations | Config checks against a staging instance, not the live house |

More detail in [docs/example-projects.md](docs/example-projects.md).

## Principles that made it work

- **Small cards beat big prompts.** An agent with one clear goal and a test to pass
  does far better than one asked to "improve the app".
- **Every task gets its own branch.** Nothing lands on the main branch without a
  pull request and a passing test run.
- **Tests are the contract.** Agents are told how to run the relevant tests and are
  expected to show them passing, not to claim they pass.
- **Leave a handoff note.** When an agent stops, it writes what it did, what is left
  and what it was unsure about. The next session, human or AI, starts from that note.
- **Cheap work goes local.** Routine checks run on a local model and local machines.
  Paid models are for writing and reviewing code.
- **Humans own irreversible steps.** Merges to protected branches, deploys,
  force-pushes and deletions always wait for a person.
- **No secrets in the repo, ever.** Credentials live in the OS keychain or a secrets
  manager, and agents are told never to write them into files or logs.

## Docs

| Page | What it covers |
| --- | --- |
| [Workflow](docs/workflow.md) | The life of a task card, from idea to merge |
| [Coding agents](docs/agents.md) | How Claude and Codex are used, and the guardrails around them |
| [Home lab](docs/home-lab.md) | Machine roles and how build/test jobs are routed |
| [Local LLM](docs/local-llm.md) | What a small self-hosted model is good for, and what it is not |
| [Telemetry and monitoring](docs/telemetry.md) | OpenTelemetry, Grafana, Zabbix, Uptime Kuma and the alert paths, with a diagram |
| [Projects](docs/example-projects.md) | RehkopfPilot, KeepMoving, and how the loop applies to driver-assistance, Android and home automation work |
| [Lessons learned](docs/lessons-learned.md) | What went wrong along the way, and what changed because of it |

Starter templates you can copy: [task card](templates/task-card.md),
[agent instructions file](templates/AGENTS.md), [handoff note](templates/handoff.md).

## License

Text and diagrams are released under the [MIT License](LICENSE). Product names
(Claude, Codex, openpilot, Home Assistant, Android) belong to their owners and are
used here only to describe the tools involved.
