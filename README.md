# Detection-as-Code

A detection engineering pipeline that treats detection logic as software: version
controlled, schema validated, **automatically tested against a real query engine**,
gated in CI, and deployed to Microsoft Sentinel without stored credentials.

> **Status: in progress.** Being built phase by phase. Reproduction steps, verified as
> each phase completes, are in [RUNBOOK.md](RUNBOOK.md).

## Why this exists

Most detection-as-code repositories stop at "detections live in YAML in Git." That is
version control, not engineering. The parts that are actually hard are proving a
detection fires on the behaviour it targets, proving it stays quiet on the benign
activity that resembles it, and enforcing both on every change. Those parts are usually
skipped, and projects that skip them substitute assertions that the generated query
contains certain substrings. Such tests pass for a rule that is logically inverted, one
that references a column which does not exist, or one that matches nothing at all.

This repository is an argument that the hard parts are tractable.

## Approach

- **Sigma is the authoring format**, with a declared and constrained escape hatch for
  detections whose logic Sigma cannot express. See
  [ADR 0001](docs/adr/0001-detection-source-of-truth.md).
- **Tests execute real KQL against the Kusto engine**, running as a container locally
  and as a CI service container. No mock, no cloud, no credentials. See
  [ADR 0002](docs/adr/0002-test-harness.md).
- **Every tuned false positive becomes a permanent regression test.** Tuning knowledge
  stops living in a ticket comment and becomes a contract that CI enforces.
- **Decisions are recorded as ADRs**, including the options that were rejected.

## Target layout

Directories are created by the phase that needs them, rather than committed up front as
empty scaffolding.

```
detections/        source of truth: one YAML per rule, tests embedded alongside logic
schema/            JSON Schema for the detection metadata envelope
tests/tables/      full-fidelity Defender and Sentinel table schemas for the emulator
tests/fixtures/    shared synthetic events
tools/             the pipeline: validate, transpile, test, deploy, coverage
docs/adr/          architecture decision records
.github/workflows/ CI
out/               generated KQL. Build output, gitignored, never hand-edited.
```

## Repository configuration

Branch protection for `main` is stored as a ruleset definition in
[`.github/rulesets/main.json`](.github/rulesets/main.json) rather than being clicked
into the GitHub settings UI. Repository configuration is part of the pipeline, and
configuration that exists only as UI state cannot be reviewed, diffed, or recreated.

## License

MIT. See [LICENSE](LICENSE).
