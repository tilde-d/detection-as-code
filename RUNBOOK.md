# Detection-as-Code — Runbook

The clean, ordered sequence to recreate this pipeline in another environment.
No dead ends, no narrative — that lives in the build journal, kept locally.

This file is rewritten as phases complete. Steps here have been executed and verified.

---

## Phase 0 — Environment baseline

### Required toolchain

| Tool | Why it's needed | Minimum |
|------|-----------------|---------|
| Git | Version control — the substrate of the whole pipeline | 2.40+ |
| GitHub CLI (`gh`) | Repo creation, PR workflow, CI log retrieval from the terminal | 2.40+ |
| Python | pySigma transpiler and the test runner | 3.11+ |
| Docker Desktop | Runs the Kusto emulator for the test harness (ADR 0002) | any current |
| Azure CLI (`az`) | Phase 7+ only — subscription, workspace, Sentinel, OIDC setup | 2.60+ |
| Go | Optional; only if CLI tooling is written in Go | 1.22+ |

### Verification

Run each and record the version. Anything missing gets installed before proceeding.

```powershell
git --version
gh --version
python --version
docker --version
docker ps
az version
go version
```

`docker ps` matters more than `docker --version` — the second only proves the client
is installed, the first proves the daemon is actually running.

### Recorded versions (this build)

| Tool | Version | Notes |
|------|---------|-------|
| git | 2.54.0.windows.1 | pre-installed |
| gh | 2.97.0 | `winget install --id GitHub.cli` — reopen the shell after, PATH is stale |
| Python | 3.14.6 | verified compatible with the pySigma toolchain, see below |
| Docker | 29.5.2 | daemon confirmed running via `docker ps` |
| Go | 1.26.4 | pre-installed; unused unless tooling is written in Go |
| az | *not installed* | deferred to Phase 7 — nothing earlier requires it |

### Verifying Python compatibility before committing to a version

Do not assume a new Python release breaks the toolchain, and do not assume it works.
Check the two things that actually decide it:

1. `Requires-Python` on the direct dependencies (`pysigma`, `pysigma-backend-kusto`).
2. A wheel matching your exact interpreter + platform tag for every transitive
   dependency carrying a **C extension**. Pure-Python packages install anywhere;
   the compiled one three levels down is what breaks.

For this toolchain the only compiled dependency is `jq`. To check without installing:

```bash
pip download jq --no-deps -d /tmp/jq --python-version 3.14 --platform win_amd64 --only-binary=:all:
```

A successful download of `jq-<ver>-cp314-cp314-win_amd64.whl` confirms the wheel
exists. Repeat for any dependency in question.

### Pin the interpreter version

Whatever version is chosen, record it in a `.python-version` file at the repo root
and have CI read that file rather than declaring its own version. Local and CI
running different interpreters produces transpiler output that differs between the
environment where a detection was tested and the environment that ships it.

Added in Phase 2, once there is Python code to run.
