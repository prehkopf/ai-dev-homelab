# Example projects

[Back to overview](../README.md)

The workflow is project-agnostic. These are illustrative categories of work it
suits, with notes on what changes for each. None of this describes private code.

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
