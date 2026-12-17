# Lessons learned

[Back to overview](../README.md)

- **Most of the time is waiting, not coding.** Once timings were recorded, test runs
  and queueing dwarfed the time agents spent writing code. Moving suites onto idle
  home machines was the biggest speed-up.
- **A busy desktop is a slow test runner.** One project's full suite took anywhere
  from 17 to 60 minutes on the main desktop while it was also building and running
  models. The same suite took about 30 seconds in a clean WSL instance on the laptop.
  Spreading work across idle machines beat buying faster hardware.
- **Two sessions, one file, bad day.** Without a claim or lock step, parallel agents
  happily edited the same file. A simple "claim before you start" rule fixed it.
- **Agents will say tests pass.** Requiring the actual command and output in the pull
  request removed a whole class of surprises.
- **Handoffs compound.** Sessions that start from a good handoff note are productive
  within minutes; sessions that start cold spend their first stretch rediscovering
  context.
- **Rules belong in the repo.** Instructions repeated in every prompt drift. One
  reviewed instructions file per repo does not.
- **Keep the human gate narrow but firm.** Asking for approval on everything gets
  rubber-stamped. Asking only for irreversible or risky steps keeps approvals
  meaningful.
- **Local models are a cost valve, not a replacement.** They are great for triage and
  summaries and poor at real code changes; treat them accordingly.
