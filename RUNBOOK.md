# Detection-as-Code Runbook

The clean, ordered sequence to recreate this pipeline in another environment.
No dead ends and no narrative; that lives in the build journal, kept locally.

This file is rewritten as phases complete. Steps here have been executed and verified.

---

## Phase 0: Environment baseline

### Required toolchain

| Tool | Why it's needed | Minimum |
|------|-----------------|---------|
| Git | Version control, the substrate of the whole pipeline | 2.40+ |
| GitHub CLI (`gh`) | Repo creation, PR workflow, CI log retrieval from the terminal | 2.40+ |
| Python | pySigma transpiler and the test runner | 3.11+ |
| Docker Desktop | Runs the Kusto emulator for the test harness (ADR 0002) | any current |
| Azure CLI (`az`) | Phase 7 onward only: subscription, workspace, Sentinel, OIDC setup | 2.60+ |
| Go | Optional, only if CLI tooling is written in Go | 1.22+ |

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

`docker ps` matters more than `docker --version`. The second only proves the client is
installed; the first proves the daemon is actually running.

### Recorded versions (this build)

| Tool | Version | Notes |
|------|---------|-------|
| git | 2.54.0.windows.1 | pre-installed |
| gh | 2.97.0 | `winget install --id GitHub.cli`, then reopen the shell (PATH is stale) |
| Python | 3.14.6 | verified compatible with the pySigma toolchain, see below |
| Docker | 29.5.2 | daemon confirmed running via `docker ps` |
| Go | 1.26.4 | pre-installed, unused unless tooling is written in Go |
| az | *not installed* | deferred to Phase 7, nothing earlier requires it |

Tooling is installed by the phase that needs it. Installing everything up front hides
which stage actually depends on what, and this pipeline claims to run its core stages
with no cloud dependency. That claim is only credible if it was never quietly propped
up by an already-installed CLI.

### Verifying Python compatibility before committing to a version

Do not assume a new Python release breaks the toolchain, and do not assume it works.
Check the two things that actually decide it:

1. `Requires-Python` on the direct dependencies (`pysigma`, `pysigma-backend-kusto`).
2. A wheel matching your exact interpreter and platform tag for every transitive
   dependency carrying a **C extension**. Pure-Python packages install anywhere; the
   compiled one three levels down is what breaks.

For this toolchain the only compiled dependency is `jq`. To check without installing:

```bash
pip download jq --no-deps -d /tmp/jq --python-version 3.14 --platform win_amd64 --only-binary=:all:
```

A successful download of `jq-<ver>-cp314-cp314-win_amd64.whl` confirms the wheel
exists. Repeat for any dependency in question.

### Pin the interpreter version

Whatever version is chosen, record it in a `.python-version` file at the repo root and
have CI read that file rather than declaring its own version. Local and CI running
different interpreters produces transpiler output that differs between the environment
where a detection was tested and the environment that ships it.

Added in Phase 2, once there is Python code to run.

---

## Phase 1: Repository foundation

### Initialize with the correct default branch

```powershell
git init -b main
```

`-b main` is not cosmetic. Git still defaults to `master` and only prints a hint about
it, while GitHub defaults to `main`. Skipping the flag leaves you with a local `master`
while every workflow file and branch protection rule written later assumes `main`.

### Authenticate the CLI

```powershell
gh auth login
```

Select GitHub.com, HTTPS, yes to authenticating Git, then browser login. HTTPS makes
`gh` the credential helper, so Git credentials never need separate handling. SSH is
still used below, but only for signing, which keeps the two concerns separate.

### Set a per-repository identity

Public repositories store the author email in every commit permanently. Use the GitHub
noreply address so the real address is never published, while commits still attribute
to the profile and count toward the contribution graph.

```powershell
gh api user --jq '"\(.id)+\(.login)@users.noreply.github.com"'
git config --local user.name "<name>"
git config --local user.email "<address from the command above>"
git var GIT_AUTHOR_IDENT
```

`--local` rather than `--global`: a global identity is a silent landmine when work and
personal repositories share a machine, and the failure is only discovered after a
commit lands under the wrong name.

`git var GIT_AUTHOR_IDENT` resolves the identity the same way a real commit will, which
is a stronger check than reading the config file back.

### Configure SSH commit signing

```powershell
ssh-keygen -t ed25519 -C "git signing key" -f "$env:USERPROFILE\.ssh\id_ed25519_signing"
git config --local gpg.format ssh
git config --local user.signingkey "C:\Users\<user>\.ssh\id_ed25519_signing.pub"
git config --local commit.gpgsign true
git config --local tag.gpgsign true
Test-Path (git config --local user.signingkey)
```

`gpg.format ssh` (Git 2.34+) removes the need for GPG entirely.

An empty passphrase is reasonable for a signing-only key on a personal machine: the key
grants no access, so a leak means forged attribution rather than repository write, and
revoking it on GitHub invalidates it immediately. With `commit.gpgsign true`, a
passphrase prompts on every commit, and the predictable result is that signing gets
disabled. In a work environment, use a passphrase with an agent, or a hardware key.

`Test-Path` on the configured value is the step people skip. Setting config and reading
it back only proves the string was stored, not that it points at a file that exists. A
mistyped path surfaces later as an opaque signing failure.

Upload the key to GitHub **as a signing key**:

```powershell
gh auth refresh -h github.com -s admin:ssh_signing_key
gh ssh-key add "$env:USERPROFILE\.ssh\id_ed25519_signing.pub" --type signing --title "signing key"
gh ssh-key list
```

`--type signing` matters. Uploaded as an authentication key instead, GitHub accepts it
and commits still show Unverified, with nothing in the local configuration looking
wrong.

Optionally let Git verify signatures locally as well:

```powershell
$sig = Get-Content "$env:USERPROFILE\.ssh\id_ed25519_signing.pub"
$email = git config --local user.email
"$email $sig" | Out-File -Encoding ascii "$env:USERPROFILE\.ssh\allowed_signers"
git config --local gpg.ssh.allowedSignersFile "$env:USERPROFILE\.ssh\allowed_signers"
```

### Set the line-ending policy before the first commit

This must be done before anything is committed. Fixing it afterward requires a
renormalization commit that touches every file.

Create `.gitattributes` with `* text=auto eol=lf`, plus explicit `binary` markers for
image and archive types. Then:

```powershell
git config --local core.autocrlf false
```

Plain `text=auto` stores LF in the repository but still gives Windows a CRLF working
tree, so files bind-mounted into a Linux container carry CR. `eol=lf` forces LF on disk
too, so the bytes being edited are the bytes the container reads.

The loud failure is a shell script that dies on Linux with `bad interpreter: /bin/bash^M`.
The dangerous one is quiet: a synthetic test event whose field value ends in `\r` fails
a KQL equality comparison, nothing errors, and the test reports that the detection did
not fire. Debugging starts on the query and the schema, and the actual cause is an
invisible byte.

`core.autocrlf false` is redundant given `.gitattributes`, but leaving a contradictory
setting in place costs the next person an hour.

`.gitattributes` also carries two settings that pay off later:

- `linguist-generated=true` on `out/**` collapses generated KQL in pull request diffs.
  A one-line rule change can regenerate hundreds of lines; if that fills the diff,
  reviewers stop reading and the CI gate becomes decorative.
- `linguist-detectable=false` on `detections/**` keeps GitHub's language bar reflecting
  the pipeline code rather than the volume of rule YAML.

### Keep local-only files out of a public repository

Use a **pattern**, not a filename list:

```
*.local.md
```

A pattern protects the next local file by default. A filename list protects it only if
you remember to add it, and this class of leak is exactly a failure of remembering.
Note that `.gitignore` only helps for files never committed; once content is in
history, removing it requires rewriting history.

Applies here to personal context files and the build journal, which accumulates
positioning notes over a long build and is better published selectively at the end.

### First commit and remote

Verify staging before committing. Local-only files must not appear.

```powershell
git status
git add .
git status
git commit -m "chore: initialize repository with ADRs, runbook, and line-ending policy"
git log --show-signature -1
```

Commit messages follow [Conventional Commits](https://www.conventionalcommits.org):
`feat`, `fix`, `test`, `ci`, `docs`, `chore`, `refactor`. No terminal punctuation on
the subject line.

```powershell
gh repo create <name> --public --source=. --remote=origin --push --description "<description>"
```

`--source=.` creates the remote from the existing local repository, avoiding an
unrelated-histories merge.

**The repository must be public if it is on the GitHub Free plan and needs enforced CI
gating.** Branch protection rules and rulesets are public-repository-only on Free;
private repositories require Pro or Team. Required status checks are configured through
those, so a private free repository can display a failing check but cannot prevent the
merge. Public repositories also get unlimited Actions minutes, against 2,000 per month
for private repositories on Free, which matters once a container-based test suite runs
on every push.

### Verify the push

```powershell
git remote -v
gh api repos/<owner>/<repo> --jq '{visibility, default_branch, license: .license.spdx_id}'
gh api repos/<owner>/<repo>/commits/main --jq '.commit.verification'
```

The last command is the real check: `"verified": true` with `"reason": "valid"`
confirms GitHub accepted the signature. `unverified` with reason `unknown_key` means
the key was uploaded with the wrong type.
