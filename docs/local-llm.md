# Local LLM

[Back to overview](../README.md)

A small model running on home hardware handles the high-volume, low-stakes calls that
would otherwise burn paid tokens.

## Good fits

- **Summaries.** Turning a long test log or agent transcript into three lines.
- **Triage.** "Is this failure the same as the known flaky test, or something new?"
- **Routine yes/no checks.** "Does this pull request description include the test
  command and its result?"
- **Status notes.** Rolling up what happened overnight into a short morning summary
  and suggesting which cards look ready next.

## Poor fits

- Writing or reviewing non-trivial code. That stays with the cloud agents and a human.
- Anything irreversible. A local model can recommend, but it never merges, deploys or
  deletes.
- Decisions that need context it does not have. If the model is unsure, it says so and
  hands the question to a person.

## Setup notes

- Any local inference server with an OpenAI-compatible API works (for example
  [Ollama](https://ollama.com/), [llama.cpp](https://github.com/ggerganov/llama.cpp)
  server, or [LM Studio](https://lmstudio.ai/)), so the same client code can point at
  a local or a hosted model.
- Small instruction-tuned models (roughly 7B to 14B parameters) are plenty for
  classification and summarising; pick the size your GPU can hold comfortably.
- Every decision is logged with its input and answer, so it can be audited and so
  bad calls can be turned into test cases.
- Keep a fallback: if the local model is offline, the task waits or goes to a person
  instead of failing silently.
