# Lessons learned

[Back to overview](../README.md)

- **Most of the time is waiting, not coding.** Once timings were recorded, test runs
  and queueing dwarfed the time agents spent writing code. Moving suites onto idle
  home machines was the biggest speed-up.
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
