# Detection-as-Code

A detection engineering pipeline that treats detection logic as software: version
controlled, schema validated, **automatically tested against a real query engine**,
gated in CI, and deployed to Microsoft Sentinel without stored credentials.

> **Status: in progress.** Being built phase by phase. Reproduction steps, verified
> as each phase completes, are in [RUNBOOK.md](RUNBOOK.md).

## Why this exists

Most detection-as-code repositories stop at "detections live in YAML in Git." That
is version control, not engineering. The parts that are actually hard — proving a
detection fires on the behaviour it targets, proving it stays quiet on the benign
activity that looks like it, and enforcing both on every change — are usually
skipped, and the projects that skip them substitute assertions that the generated
query contains certain substrings. Those tests pass for a rule that is logically
inverted, references a column that does not exist, or matches nothing at all.

This repository is an argument that the hard parts are tractable.

## Approach

- **Sigma is the authoring format**, with a declared and constrained escape hatch for
  detections whose logic Sigma cannot express. See
  [ADR 0001](docs/adr/0001-detection-source-of-truth.md).
- **Tests execute real KQL against the Kusto engine**, running as a container locally
  and as a CI service container — no mock, no cloud, no credentials. See
  [ADR 0002](docs/adr/0002-test-harness.md).
- **Every tuned false positive becomes a permanent regression test.** Tuning
  knowledge stops living in a ticket comment and becomes a contract CI enforces.
- **Decisions are recorded as ADRs**, including the options that were rejected.

## Target layout

Directories are created as the phase that needs them arrives, rather than as empty
scaffolding.

```
detections/        source of truth — one YAML per rule, tests embedded alongside logic
schema/            JSON Schema for the detection metadata envelope
tests/tables/      full-fidelity Defender/Sentinel table schemas for the emulator
tests/fixtures/    shared synthetic events
tools/             the pipeline: validate, transpile, test, deploy, coverage
docs/adr/          architecture decision records
.github/workflows/ CI
out/               generated KQL — build output, gitignored, never hand-edited
```

## License

TBD before this repository is made public.
