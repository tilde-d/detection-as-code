# Architecture Decision Records

Each ADR captures one decision, the context that forced it, the alternatives that were
rejected, and the consequences accepted. Format follows Michael Nygard's template.

ADRs are immutable once accepted. If a decision is reversed, write a new ADR that
supersedes the old one rather than editing history — the reasoning trail is the point.

| ADR | Title | Status |
|-----|-------|--------|
| [0001](0001-detection-source-of-truth.md) | Detection source of truth: Sigma-first with a native KQL escape hatch | Accepted |
| [0002](0002-test-harness.md) | Test detections against a real Kusto engine, not a mock | Accepted |
| [0003](0003-language-split.md) | Python for the pipeline, Go for the CLI | Accepted |
