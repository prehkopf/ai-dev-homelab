# Projects

[Back to overview](../README.md)

The workflow is project-agnostic. First, two real projects that run through it
(one fully public, one with a public summary), then general notes by project type.

## Real project: RehkopfPilot (public)

**Repo:** [prehkopf/openpilot](https://github.com/prehkopf/openpilot) (default
branch `ody-next`), with matching car code in
[prehkopf/opendbc](https://github.com/prehkopf/opendbc).

RehkopfPilot is my personal openpilot build for a 2022 Honda Odyssey on a comma
four. It merges three people's work on top of
[comma.ai's openpilot](https://github.com/commaai/openpilot):
[sunnypilot](https://github.com/sunnypilot/sunnypilot) for the feature set,
[MVL's Honda branch](https://github.com/mvl-boston/openpilot), and
[brikowski's Odyssey tuning](https://github.com/brikowski/openpilot/tree/ody-op).
Almost all of the driving logic is theirs; my part is the integration, the
Odyssey-specific fixes that make the three agree, a few on-device screen features,
and the testing.

How the workflow shows up there (all visible in the public commit history):

- **One branch per card.** Each piece of work lands as its own merge, and many of
  the commits are written by a coding agent and then merged by me.
- **Human merge, sometimes from the phone.** Merge commits record whether a change
  was approved remotely or merged at the keyboard after the full test run.
- **Tests before the car.** Changes go through lint, unit tests and replay
  comparisons of recorded drives on home lab machines before any test drive.
- **Two-stage release.** New builds sit on a test branch for real test drives and
  are only promoted to the daily-driver branch after driving well.

## Real project: KeepMoving (Android app, private source)

KeepMoving is a driving co-pilot: an Android app plus a small server I run at home.
During a trip the server watches the route for traffic problems and the app offers
a faster way around, by voice. Its public
[privacy policy](https://prehkopf.github.io/keepmoving/privacy/) describes what it
does with data. The source is private, but the shape of the work is a good example
of the loop:

- **Two codebases, one board.** A Kotlin/Jetpack Compose Android app and a Python
  backend, each with its own cards and test commands.
- **Big automated test suites.** Roughly 1,800 backend tests, 500+ Android unit
  tests and about 170 screenshot comparisons run before a change merges, all on
  home lab machines.
- **Replay before roads.** Route and traffic logic is checked against simulated
  "fake jam" scenarios and an offline routing engine before it is tried on a real
  drive.
- **Local model first.** The in-app co-pilot answers questions with a model on the
  home server; a cloud model is an optional fallback that is off by default.
- **Feature flags for risky work.** New behaviour ships default-off and is turned
  on only after a real-world check.
- **Freeze windows.** Before planned road trips, merges to the app pause so the
  version on the phone stays known-good.

## Driver-assistance software (openpilot-style)

[openpilot](https://github.com/commaai/openpilot) is an open-source driver-assistance
system, and a good example of a codebase where verification matters more than typing
speed.

- **Agents:** well suited to tooling, tests, UI and refactors; anything touching
  control or safety logic gets careful human review.
- **Home lab:** the GPU workstation runs replay and simulation tests on recorded
  drives, which are too slow and heavy for free CI tiers.
- **Guardrails:** changes are tested on the bench or in simulation first. Nothing
  reaches a vehicle without a person deciding it should, and the project's own
  safety guidelines always take priority.

## Android apps

- **Agents:** good at UI screens, view models, Gradle housekeeping and unit tests.
- **Home lab:** Gradle builds benefit hugely from a fast desktop with a warm build
  cache. Emulators or old phones on the spare-compute shelf run instrumented tests.
- **Guardrails:** signing keys never leave the machine that signs releases, and
  agents never upload to an app store.

## Home automation (Home Assistant)

[Home Assistant](https://www.home-assistant.io/) configuration and custom
integrations are a natural fit: lots of small, well-defined changes.

- **Agents:** write automations, dashboards and custom integration code, and keep
  YAML tidy.
- **Home lab:** a staging Home Assistant instance on spare hardware runs config
  checks and integration tests before anything touches the real house.
- **Guardrails:** agents never get credentials for the live instance; promotion
  from staging to live is a human step.

## Other things that fit

- Personal websites and small web apps
- Scripts and CLI tools for the home lab itself
- Infrastructure-as-code for the home network (with the same staging rule)
