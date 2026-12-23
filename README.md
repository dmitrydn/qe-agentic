# Agentic QE: an experiment

Can an AI agent write, run and judge its own API tests, and how far can you trust the result? This repository holds the code, the raw results and the review of one experiment, run in June and July 2026 on an open-source banking demo app (Cypress Real World App).

> **Read this first:** several numbers published in July 2026 were withdrawn or restated after a review. See [CORRECTIONS.md](CORRECTIONS.md).

## If you came from LinkedIn

| You want | Go to |
|---|---|
| The overview in one page | [Evidence dashboard](https://dmitrydn.github.io/qe-agentic/evidence-dashboard/) |
| What was corrected, and why | [CORRECTIONS.md](CORRECTIONS.md) |
| The demo: write a test, break the app, catch it | [Recording](agentic-qe-sandbox/demo/recordings/demo-20260702-141935.gif) and [script](agentic-qe-sandbox/demo/run-demo.js) |
| The story behind the numbers | [MAKE-THE-CASE.md](agentic-qe-sandbox/MAKE-THE-CASE.md) |
| Why more knowledge of the code didn't help | [Knowledge-graph experiment](docs/design/graphify-decision-memo.md) and [first principles](docs/design/requirements-first-principles.md) |

## What the experiment found

- **The loop works end to end.** From a written requirement it generates a test, runs it three times, and reports a defect injected into the app.
- **Requirements matter more than code knowledge.** Giving the agent a map of the code showed no detectable improvement. The code can say what an app does, but not what it should do.
- **An AI judging its own results is not proof.** Some of the project's best numbers came from exactly that and had to be withdrawn.

## What is in here

| Folder | Content |
|---|---|
| [`agentic-qe-sandbox/`](agentic-qe-sandbox/) | The code, prompts, generated tests and all result reports. Start with its [README](agentic-qe-sandbox/README.md) |
| [`docs/design/`](docs/design/) | Design notes and experiment memos |
| [`docs/guide/`](docs/guide/) | How to install and run it |
| [`docs/review/`](docs/review/) | The critical review of October 2026 |
| [`docs/specs/`](docs/specs/), [`docs/build-prompts/`](docs/build-prompts/) | The original proposal, specifications and build prompts |
| [`evidence-dashboard/`](evidence-dashboard/) | Source of the dashboard page |
| [`PROGRESS.md`](PROGRESS.md), [`STAGE10-COMMIT-LOG.md`](STAGE10-COMMIT-LOG.md) | Project log |

## Try it

The unit tests need Node.js 18.18 or newer and a copy of the demo app's source, which some tests read:

```bash
git clone --depth 1 https://github.com/cypress-io/cypress-realworld-app.git sandbox-eval/cypress-realworld-app
cd agentic-qe-sandbox
npm ci
npm test
```

Last checked on 23 December 2026 with the app at commit `0729f68`: all 311 tests pass.

The full loop also needs a container runtime and an OpenRouter API key. See the [user guide](docs/guide/user-guide.md).

## Status

This is a personal research project. The repository is kept as the record of the experiment.
