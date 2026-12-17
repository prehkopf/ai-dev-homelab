# Home lab

[Back to overview](../README.md)

The agents write code in the cloud, but checking that code runs on machines I own.
That keeps CI costs near zero, lets tests use real hardware, and means long test
suites can run in parallel on spare boxes instead of queueing.

## Machine roles

The exact hardware does not matter much; roles do.

| Role | Typical machine | Used for |
| --- | --- | --- |
| GPU workstation | Desktop with a recent consumer GPU | Heavy builds, model inference, simulation and replay tests |
| Build/test runners | Laptops and mini PCs, often running Linux or WSL | Unit and integration test suites, linting, packaging |
| Local LLM host | Any machine with enough VRAM or RAM for a small model | Triage, summaries, routine decisions (see [local-llm.md](local-llm.md)) |
| Spare compute | Old laptops, single-board computers, test phones | Device tests, emulators, overflow jobs, staging services |

## My current setup

Nothing exotic, mostly hardware I already had:

| Machine | Role |
| --- | --- |
| Gaming desktop with an RTX 3090 | Main workstation, GPU jobs, local LLM (Ollama with 12B to 14B models), Android builds |
| Recent laptop (Core Ultra 7, 64 GB RAM) | Test runner: isolated, non-root WSL 2 Ubuntu instances run test suites over SSH |
| Old i7-4790K desktop, repurposed | Ubuntu Server build box for light, code-only checks |
| Small always-on VM hosts | Home Assistant, monitoring (Zabbix, Uptime Kuma) |
| NAS | Backups and shared storage |
| Pixel phone and a comma four | Real-device testing for the Android app and the openpilot build |

Machines reach each other over a private [Tailscale](https://tailscale.com/)
network, and the infrastructure itself lives in its own repo, where agents may
propose changes but never apply them to live machines.

## The dispatcher

A small dispatcher sits between the git host and the machines. Its job is simple:

1. Notice a new push (webhook or polling).
2. Decide which jobs that change needs: a quick subset for a small change, the full
   suite before merge.
3. Pick a machine based on what the job needs (GPU, a specific OS, a device attached)
   and what is idle.
4. Run the job, collect the log, and report pass or fail back to the pull request.

Useful extras that paid off:

- **Fast first pass, slow second pass.** Run the quick tests first and only start the
  long suite if they pass.
- **Skip what is already proven.** If the exact same tree already passed on that
  machine, do not run it again.
- **Route by need.** A change that only touches platform-specific code runs on that
  platform; everything else can run anywhere.
- **Time everything.** Recording how long each stage takes shows where the real
  bottleneck is, which is often not where you would guess.

Off-the-shelf options cover most of this: self-hosted GitHub Actions runners, GitLab
runners, Buildkite agents, or a short script that listens for webhooks. Start with
whatever your git host already supports.

## Networking and safety

- Runners connect out to the git host; nothing at home is exposed to the internet.
- Each runner has its own narrowly scoped token, stored in the OS keychain.
- Jobs run in containers or throwaway WSL/VM instances, so a bad change cannot
  damage the host.
- Anything that talks to real devices or a live service (a car, a phone, the house)
  uses a staging setup, never production.
