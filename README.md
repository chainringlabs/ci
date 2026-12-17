# ci

Shared reusable GitHub Actions workflows (`workflow_call`) for chainringlabs
repositories. Each repository keeps a short caller file; the logic lives here.

This repository is public because public repositories cannot call a reusable
workflow that lives in a private one.

## Workflows

| Workflow | What it does | Permissions the calling job must grant |
|---|---|---|
| `ghcr-retention.yml` | Prunes the calling repository's GHCR package: keeps `latest` and the 5 most recent tagged versions, deletes untagged manifests. Optional inputs: `packages` (comma-separated, for a repository that publishes more than one; default is the package named after the repository), `keep-n-tagged`, `exclude-tags`. | `packages: write` |
| `docker-publish.yml` | Builds the calling repository's image (`linux/amd64`). On pull requests it only builds, in a job (`Build`) whose token can only read the repository. Otherwise a second job (`Publish`) builds without the Actions build cache, so a published image never includes a layer an earlier run could have written, and pushes to `ghcr.io/<owner>/<repo>` (`latest` on the default branch, semver on `v*` tags, `sha-<short sha>`), signs with cosign keyless, and attaches an SPDX SBOM and build provenance. Optional inputs: `context`, and `build-args` (one `NAME=value` per line; never a secret, since build arguments are recorded in the image and its provenance). | `contents: read`, `packages: write`, `id-token: write`, `attestations: write`, `artifact-metadata: write` |
| `supply-chain.yml` | Scans the calling repository's locked dependencies, choosing steps by the lockfiles it finds (`package-lock.json`, `Cargo.lock`, `uv.lock`). Socket on every event. On pull requests, OSV fails only on vulnerabilities the pull request introduces. On every other event (push, schedule, manual), OSV fails on any known vulnerability and `cargo audit` / `pip-audit` also run. npm installs run without scripts and package signatures are verified. Node and Python versions come from the calling repository (see [Runtime versions](#runtime-versions)). Ignore lists stay in the calling repository (see [Ignoring an advisory](#ignoring-an-advisory)). | `contents: read`; pass `SOCKET_SECURITY_API_KEY` by name (optional). Only the Socket step can read it. |
| `workflow-lint.yml` | Lints the calling repository's workflows: actionlint for syntax, expression and shell errors, zizmor for security (injection, excess permissions, unpinned actions, credential persistence). Also fails when a Dockerfile's Node, Go, Python or Rust differs from the version the repository pins (see [Runtime versions](#runtime-versions)). | `contents: read` |
| `codex-review.yml` | Posts an advisory AI review of a pull request. The review of each new commit is a new comment, and the earlier reviews are collapsed as outdated. A read-only job runs OpenAI's Codex action against the pull request's merge commit in a sandbox with no network, sending its requests to OpenRouter; a second job, the only one that can write to the pull request, posts the result. Draft pull requests, bot-authored ones and ones from forks are skipped. Optional inputs: `model` (an OpenRouter slug; default `~openai/gpt-sol-latest`) and `instructions` (extra guidance appended to the prompt). It gates nothing: do not make its checks required. | `contents: read`, `pull-requests: write`; pass `OPENROUTER_API_KEY` by name. Only the Codex step can read it. |

## Calling a workflow

Pin to a full commit SHA (the organization requires it) with the release tag
in a trailing comment, so Renovate can raise the pin:

```yaml
name: GHCR retention

on:
  workflow_dispatch:
  schedule:
    - cron: '0 6 * * 1' # Mondays 06:00 UTC

permissions: {}

jobs:
  prune:
    permissions:
      packages: write
    uses: chainringlabs/ci/.github/workflows/ghcr-retention.yml@<commit-sha> # v1.0.0
```

The check a caller reports is named `<caller job> / <reusable job>`, for
example `prune / Prune old GHCR versions`.

## Least privilege in callers

- Set `permissions: {}` at the top of the caller file and grant each job only
  what the table above lists. The grant on a calling job is a ceiling: the
  jobs in the reusable workflow each take less where they can.
- Pass secrets by name. `secrets: inherit` gives the called workflow every
  secret the caller can see:

  ```yaml
  supply-chain:
    permissions:
      contents: read
    uses: chainringlabs/ci/.github/workflows/supply-chain.yml@<commit-sha> # vX.Y.Z
    secrets:
      SOCKET_SECURITY_API_KEY: ${{ secrets.SOCKET_SECURITY_API_KEY }}
  ```

- In a caller's own jobs, check out with `persist-credentials: false` unless
  a later step pushes with git.
- `docker-publish.yml` reports `<caller job> / Build` on pull requests and
  `<caller job> / Publish` on every other event; the other of the two shows as
  skipped. Require the `Build` check in branch protection.

## Reviewing pull requests

`codex-review.yml` is called from a `pull_request` workflow. It decides for
itself which pull requests to skip, so the caller carries no condition:

```yaml
name: Codex review

on:
  pull_request:
    types: [opened, reopened, ready_for_review, synchronize]

permissions: {}

# A new commit cancels the whole review of the one before it.
concurrency:
  group: codex-review-${{ github.event.pull_request.number }}
  cancel-in-progress: true

jobs:
  review:
    permissions:
      contents: read
      pull-requests: write
    uses: chainringlabs/ci/.github/workflows/codex-review.yml@<commit-sha> # vX.Y.Z
    secrets:
      OPENROUTER_API_KEY: ${{ secrets.OPENROUTER_API_KEY }}
```

The checks are `review / Review` and `review / Comment`. The workflow's own
concurrency group covers only its `Review` job, so the caller sets the one
above to cancel the comment job too. A review of a commit that is no longer
the pull request's head, as when an older run is re-run, is not posted. The
review of each new commit is a new comment, so it notifies and sits below the
commits it reviews; the earlier ones are collapsed as outdated, not edited or
deleted, and stay one click away. A re-run for the same commit replaces that
commit's review instead of posting a second one. A pull request that
edits the caller file runs its own edited version, so the review is only as
trustworthy as the people who can push branches to the repository. An
`AGENTS.md` in the checkout is not loaded as instructions; the reviewer reads
it as material, like the rest of the repository. The sandbox has no network,
but the model's own web search stays on. It runs at the provider, outside the
sandbox, and what it may reach is the provider's to decide: search queries,
which can quote the code under review, leave with it. It is how the reviewer
looks up documentation and the source of pinned actions.

This repository reviews its own pull requests through `review.yml`, which
calls the workflow by path: a change to it runs on its own pull request
before any release carries it.

## Runtime versions

A repository pins its runtimes in files at its root, each to an exact `x.y.z`:

| Runtime | File |
|---|---|
| Node | `mise.toml`, under `[tools]` |
| Go | `go.mod`, on the `toolchain` line (`setup-go` reads it), or `mise.toml` |
| Rust | `rust-toolchain.toml` |
| Python | `.python-version` |

- `supply-chain.yml` installs Node and Python at those versions. Without a pin
  it uses Node 26 and Python 3.14. The `node-version` and `python-version`
  inputs override both.
- `workflow-lint.yml` compares the pins with the `FROM` lines of every
  Dockerfile: the major for Node, `major.minor` for the others. A tag must name
  that much of the version, and `FROM` must name the image itself, not a build
  argument. The `ghcr.io/chainringlabs/base/*` images have no
  version in their tag, so the check runs the image to ask. A runtime with no
  pin is not checked.

## Ignoring an advisory

`supply-chain.yml` reads ignore lists from the calling repository. For a
Python repository, one `osv-scanner.toml` beside `uv.lock` (in `python-dir`)
covers both OSV and pip-audit:

```toml
[[IgnoredVulns]]
id = "GHSA-xxxx-xxxx-xxxx"   # any ID or alias: GHSA, PYSEC, CVE
ignoreUntil = 2026-12-31     # optional; after this date the finding counts again
reason = "No fixed release yet; the affected code path is not used."
```

Entries whose `ignoreUntil` has passed are dropped for both scanners, and
the run logs a notice for each. A malformed entry fails the run rather than
being skipped.

The export that feeds pip-audit and Socket runs on the Python version
described in [Runtime versions](#runtime-versions); it must satisfy the
project's `requires-python`.

## Verifying a published image

Images published through `docker-publish.yml` are signed by that workflow,
not by the application repository. The signing certificate carries two
separate facts, and a verification must check both:

- **Signer**: `https://github.com/chainringlabs/ci/.github/workflows/docker-publish.yml@<commit>`
- **Source repository**: the repository that called it, e.g. `chainringlabs/postgenerator`

Checking the signer alone would accept any chainringlabs image as any other,
because they all share the signer.

Attestations (SBOM and build provenance), with the GitHub CLI:

```sh
gh attestation verify oci://ghcr.io/chainringlabs/<repo>:latest \
  --repo chainringlabs/<repo> \
  --signer-workflow chainringlabs/ci/.github/workflows/docker-publish.yml
```

`--repo` alone fails, because the signer is outside that repository. Checked
on postgenerator's first shared publish (2026-11-21): the command above
passes, and the same command naming a different `--repo` fails.

The cosign signature:

```sh
cosign verify ghcr.io/chainringlabs/<repo>:latest \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  --certificate-identity-regexp '^https://github\.com/chainringlabs/ci/\.github/workflows/docker-publish\.yml@' \
  --certificate-github-workflow-repository chainringlabs/<repo>
```

Checked on vanillamd (2026-12-04, cosign 3.1.6, no registry credentials):
the command above passes, and the same command naming a different
`--certificate-github-workflow-repository` fails. The signer string includes
the pinned commit, so match it with a pattern; it changes with every release
of this repository. Images published
before a repository switched to the shared workflow are signed by that
repository's own workflow.

## Releasing

Merge to `main`, then tag the merge commit `vX.Y.Z`. Callers pin the tag's
commit SHA. A change that alters inputs, permissions or check names is a new
major version.
