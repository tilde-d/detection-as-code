# ADR 0002 - Test detections against a real Kusto engine, not a mock

- **Status:** Accepted
- **Date:** 2026-07-29

## Context

The central claim of this repo is that detection logic is *tested*, automatically, on
every pull request. That claim is only worth making if the tests actually execute the
detection. The question is what executes it.

This is the decision that quietly kills most detection-as-code projects. They reach
this point, discover there is no obvious way to run KQL in CI, substitute something
weaker, and ship a pipeline whose "tests" do not test anything.

Four options were considered.

### Option A: String assertions against generated KQL

Assert that the transpiled query contains certain substrings.

This is what most public DaC repos do. It is worthless. It verifies that the
transpiler emitted text, not that the detection detects. A rule that is logically
inverted, that references a nonexistent column, or that never matches any event will
pass every one of these tests. It also breaks on cosmetic transpiler changes, which
trains the team to ignore the suite. **Rejected as actively misleading.**

### Option B: A hand-written KQL interpreter or Python emulation

Reimplement enough of KQL to evaluate the queries.

Infeasible. KQL's surface area is enormous and the semantics that matter for detections
(`join` kinds, time windows, `summarize` with `bin()`, string operators, dynamic column
handling) are exactly the hard parts. Any subset would diverge from the real engine, and
divergence in a *test harness* is worse than no harness because it produces confident
false results. **Rejected.**

### Option C: A live Azure Data Explorer free cluster

Real engine, free tier, roughly 100 GB.

Genuine KQL execution, so the fidelity is right. But it requires an Azure principal, a
network round trip, and shared mutable state across concurrent CI runs. Tests become
flaky and credential-dependent, and the repo cannot be cloned and tested by a stranger
without them provisioning cloud resources. **Rejected for CI**, though it remains a
reasonable manual exploration surface.

### Option D: The Kusto emulator (`kustainer-linux`) as a container

Microsoft publishes the Kusto query engine as a Linux Docker image
(`mcr.microsoft.com/azuredataexplorer/kustainer-linux`). It is free under the Microsoft
Software License Terms, requires no Azure subscription, no authentication, and no
internet connectivity. Microsoft's own documentation names automated testing as a
primary supported scenario and states it is better suited to it than the free cluster
because it provisions faster and needs no Azure principal.

It runs the real query engine. It supports table creation and inline ingestion
commands. It exposes a query endpoint over HTTP.

## Decision

**Option D.** The Kusto emulator runs as a GitHub Actions service container and as a
local `docker run` during development, using the same harness in both places.

A detection test is defined as:

1. Reset the emulator database to a known-clean state
2. Create the target tables using **full-fidelity** Defender and Sentinel schemas
3. Ingest the test case's synthetic events inline
4. Execute the **actual transpiled KQL** produced by the pipeline
5. Assert on the real result set against the test's `should_alert` expectation

Test cases come in two kinds, and both are mandatory:

- `should_alert: true`, a true positive the detection must catch
- `should_alert: false`, benign activity the detection must ignore

The second kind is the one that matters most. **Every false positive tuned out of a
detection is added first as a `should_alert: false` case, then fixed.** This is
test-driven development applied to detection engineering: tuning knowledge stops living
in an analyst's head or a ticket comment and becomes an executable regression contract
that CI enforces forever.

Full-fidelity table schemas are required rather than minimal ones containing only the
referenced columns. A minimal schema lets a query that references a misspelled or
nonexistent column fail in production while passing in test, which is a false pass and
the worst possible outcome for a test harness.

## Consequences

**Accepted costs**

- Docker becomes a hard prerequisite for running the test suite locally.
- Emulator startup is a fixed cost per CI run, mitigated by a single container reused
  across tests with per-test database reset rather than per-test container restart.
- Table schemas must be maintained by hand against Microsoft's published schemas, and
  will drift as Microsoft adds columns. Drift is a known, accepted maintenance burden.
- The emulator is provided as-is with no support, and its license forbids benchmarking.
  Neither constraint affects this use.
- Emulator behaviour is not guaranteed identical to the production service in every
  edge case. This is a far smaller gap than any alternative, but it is not zero, and
  the repo should not claim otherwise.

**Benefits**

- The tests genuinely test the detection. The core claim of the repo is true.
- No credentials, no cloud, no cost, no network. Anyone can clone this repo and run the
  full suite offline.
- Test cases double as executable documentation of each detection's intended true and
  false positive behaviour.
