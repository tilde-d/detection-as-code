# ADR 0001 - Detection source of truth: Sigma-first with a native KQL escape hatch

- **Status:** Accepted
- **Date:** 2026-07-29

## Context

Every detection-as-code pipeline has to answer one question before anything else:
*what does a detection author actually write?* Everything downstream (validation,
testing, deployment, coverage reporting) is shaped by that answer.

This repo targets the Microsoft stack (Defender XDR and Sentinel), so the deployed
artifact is always KQL. The question is whether KQL is the **source** or the **output**.

Three options were considered.

### Option A: Native KQL in YAML wrappers

Author KQL directly, wrap it in YAML carrying the metadata envelope.

Fastest to build. No transpiler to fight. Honest about the stack. But it removes an
entire testable stage from the pipeline and reduces the project to a Sentinel
deployment tool. It also doubles down on single-vendor lock-in, which is the exact
weakness this repo exists to counter.

### Option B: Pure Sigma, no exceptions

Sigma as the only permitted input format.

Cleanest narrative and the strongest portability story. Single code path. But Sigma's
data model is fundamentally *one event, one table, field-to-value matching*. Sigma
correlations exist but are thin, and the pySigma Kusto backend does not render
arbitrary self-joins.

The practical consequence is the disqualifying one: **purity would force the detection
library to be selected by what the transpiler can express.** Any detection requiring a
multi-table join or a self-join gets dropped, and those are precisely the detections
with the most engineering substance. A repo full of trivially portable single-table
rules proves the tool works and proves nothing about judgment.

### Option C: Sigma-first, with a declared native KQL escape hatch

Sigma is the default and expected format. The schema additionally permits a
`type: native_kql` rule that carries **the same metadata envelope, the same test
block, the same CI gates, and the same deployment path**. The only difference is that
the transpile stage is a pass-through instead of a conversion.

## Decision

**Option C.**

The deciding argument is not convenience, it is what the artifact demonstrates.
Option B demonstrates that the author can use a tool. Option C demonstrates that the
author knows precisely where their abstraction stops holding and designed the system
to degrade gracefully at that boundary. The second is a materially stronger signal,
and it is the one real detection engineering teams have to make.

The escape hatch is deliberately constrained so it cannot become the path of least
resistance:

- A `native_kql` rule **must** populate a `native_kql_rationale` field explaining why
  Sigma could not express the logic. CI fails without it.
- `native_kql` rules are subject to identical test requirements. Skipping the
  transpiler does not buy an exemption from proving the logic works.
- The count of `native_kql` rules is surfaced in the coverage report as a tracked
  metric. Growth in that number is a signal that something needs revisiting.

## Consequences

**Accepted costs**

- Two code paths through the transpile stage, both requiring test coverage.
- The portability claim becomes conditional and must be stated honestly: *most*
  detections here are vendor-portable, and the repo says exactly which are not and why.
- Risk of escape-hatch creep, mitigated by the three constraints above.

**Benefits**

- Detections are chosen on threat-detection merit, not on transpiler capability.
- The `native_kql_rationale` fields accumulate into a concrete, evidence-backed
  document of Sigma's expressive limits, which is useful output in its own right.
- The metadata envelope becomes the real contract, with the query language as an
  implementation detail beneath it. That is the correct architectural boundary.
