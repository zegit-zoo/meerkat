# Contributing to meerkat

meerkat is a single-binary Go CLI (`mk`) with a handful of local gates
that CI also enforces. Nothing here is optional — a PR that skips a
step below will fail CI. Run the gates locally first; it's faster than
the round-trip.

## Build and run

If you're not a maintainer, fork the repo on GitHub first and clone
your fork — see "Pull request flow" for why. Maintainers can clone
this repo directly.

```bash
git clone https://github.com/<you>/meerkat.git
cd meerkat
git remote add upstream https://github.com/zegit-zoo/meerkat.git   # optional, keeps main in sync
make build       # -> bin/meerkat (+ bin/mk symlink)
./bin/mk version
```

`make build` depends on `make sync`, which populates the embedded
content dirs from `content-source.yaml`. There's no `content-source.yaml`
in this repo by default, so `sync` falls back to the committed empty
placeholders — that's fine for building and running the test suite.

To exercise the binary against real content, point it at a knowledge
base **at runtime** — `./bin/mk --kb-dir ../your-kb-repo search foo`, or
a `content-source.yaml` — exactly as an installed meerkat does. That is
the path users take, so it's the one to test against. Embedding content
at build time is a separate, optional path (copy
`content-source.example.yaml` to `content-source.yaml` at the repo
root); both are described in the README's "Loading content".

## One-time setup: install the hooks

This repo uses [pre-commit](https://pre-commit.com/) to run the same
checks locally that CI runs. Install **both** hook types — installing
only the first silently skips the push-time gates (tests, docs-check,
govulncheck):

```bash
brew install pre-commit                    # or: pipx install pre-commit
pre-commit install --install-hooks         # gates `git commit`
pre-commit install --hook-type pre-push    # gates `git push`
```

`--install-hooks` builds the hook environments up front. Do the same
with `pre-commit install-hooks` after pulling a change to a `rev:` in
`.pre-commit-config.yaml`: in a linked worktree, an environment built
during `git commit` can overwrite that worktree's index (the commit
fails with `fatal: unable to read <sha>`; `git read-tree HEAD` repairs
it).

That is the whole setup. You do **not** install `golangci-lint` or the
scanners by hand, and you do **not** set `GOTOOLCHAIN`: every gate runs
through the `Makefile`, which pins each tool, installs it on first use
into `.tools/<name>@<version>/`, invokes it from there by absolute path
(`$PATH` is never consulted), and exports `go.mod`'s `toolchain` line so
the gates typecheck against the pinned Go rather than whatever your
package manager last shipped. `make clean` deliberately leaves `.tools/`
alone; `make clean-tools` removes it.

What each hook stage runs:

- **commit-time**: hygiene (end-of-file newline, trailing whitespace,
  YAML syntax, merge markers, files over 2 MiB); `gitleaks` (secrets
  scan, per `.gitleaks.toml`); `markdownlint` (per `.markdownlint.yaml`,
  with `--fix`; content fixtures are excluded in `.markdownlintignore`);
  `make lint` — the pinned `golangci-lint`, and only when the commit
  touches Go files (per `.golangci.yml`: errcheck, govet, staticcheck,
  unused, gosec, misspell, unconvert, unparam, prealloc, whitespace,
  bodyclose, plus gofmt/goimports); and `make lint-config`, which
  validates `.golangci.yml` against that same binary's schema, and runs
  only when `.golangci.yml` itself changes.
- **push-time**: `make docs-check` (generated docs in sync), `make test`
  (full suite, race detector), `make vuln` (govulncheck).

Note: `gosec` runs both inside `golangci-lint` (low-severity,
low-confidence — commit-time) and as its own high-severity-only target,
`make gosec`, which is a CI job of its own and part of the release gate
(`make pre-release`).

Do not bypass these with `git commit --no-verify`, `git push --no-verify`,
or `SKIP=<hook>`. If a hook is wrong, fix the hook, don't bypass it — a
repo hook blocks commands containing `--no-verify` or `SKIP=` outright.

## What CI runs

Every push and PR runs these jobs. Run the equivalent `make` target
locally before you push:

| CI job | Local equivalent | What it checks |
|---|---|---|
| Lint | `make lint` | golangci-lint: govet, staticcheck, errcheck, gosec, unused, misspell, unconvert, unparam, prealloc, whitespace, bodyclose, gofmt/goimports |
| Lint → tidy check | `go mod tidy` (then `git diff --exit-code -- go.mod go.sum`) | `go.mod`/`go.sum` must already be tidy — drift fails CI |
| Lint → docs check | `make docs-check` | `docs/CLI.md` is **generated** from the cobra command tree; if it's stale, CI fails |
| Lint → lint config | `make lint-config` | `.golangci.yml` validates against the pinned golangci-lint's schema (the commit hook only runs when that file changes) |
| Lint → toolchain pins | `make toolchain-check` | the Dockerfile's `ARG GO_VERSION` equals `go.mod`'s `toolchain` — bump both, and the golang base-image digest, together |
| Lint → operator CRDs check | `make crds-check` | the operator's CRDs, deep-copy methods, ClusterRole (`deploy/operator/rbac/`) and `ValidatingWebhookConfiguration` (`deploy/operator/webhook/`) are **generated** by `make crds` from `internal/operator` and `cmd/meerkat-operator`, and copied into `charts/meerkat/files/operator/` for the chart; if any is stale, CI fails |
| Hygiene | `make hygiene` | the commit-stage hygiene hooks (end-of-file, trailing whitespace, YAML syntax, merge markers, files over 2 MiB) over the whole tree, so a commit made without hooks is still checked |
| Test | `make cover-check` | full test suite with `-race` (needs `CGO_ENABLED=1`), then fails if total coverage drops below the floor in `Makefile` (`COVERAGE_MIN`, currently `48`) |
| Operator envtest | `make test-envtest` (downloads a pinned kube-apiserver and etcd into `.tools/envtest`) | the KnowledgeBase reconciler and the validating webhook against a real API server, with the generated CRDs and webhook configuration; `make test` skips this test without `KUBEBUILDER_ASSETS` |
| Vulnerability scan | `make vuln` | govulncheck against the actual import graph |
| gosec | `make gosec` | gosec's own high-severity pass over our code (HIGH severity + medium confidence fails); `release.yml`'s `verify` job runs this same target as a release gate |
| gitleaks | `make gitleaks` | scans history + working tree for committed secrets, per `.gitleaks.toml` |
| Helm chart | `make chart-check` (needs `helm` and `kubeconform` on `PATH`; skips without them) | `charts/meerkat` passes `helm lint --strict`, and its render for the defaults and each `charts/meerkat/ci/*-values.yaml` passes `kubeconform -strict` against Kubernetes 1.31; `values.schema.json` rejects an invalid `server.mode` |
| Markdown lint | `npx markdownlint-cli@0.45.0 --config .markdownlint.yaml '**/*.md'` (or the pre-commit hook) | every `*.md` outside `.markdownlintignore` passes `markdownlint` |
| Object store conformance (garage) | `eval "$(scripts/garage-up.sh)"`, then `go test -race -count=1 -run S3Conformance ./internal/contentsource/ ./internal/memory/` (the script exports `MEERKAT_TEST_S3_*`; `scripts/garage-up.sh down` stops it) | replays the object-store assumptions the unit-test fakes encode (ETags, `If-Match`, conditional writes, pagination) against a real [Garage](https://garagehq.deuxfleurs.fr/) |
| Object store conformance (versitygw) | `eval "$(scripts/versitygw-up.sh)"`, then the same test command | the same conformance suite against a real [Versity Gateway](https://github.com/versity/versitygw); the two providers are one `fail-fast: false` matrix, so a drift in one still reports the other. Skipped when `MEERKAT_TEST_S3_ENDPOINT` is unset, so a plain `make test` is unaffected |

A convenience target runs the fast subset in one shot:

```bash
make pre-push   # lint + test + docs-check — the fast local gate
```

It is not identical to the pre-push hook stage, which runs `docs-check`,
the race test suite and `govulncheck` (lint is a commit-stage hook, so
`git push` doesn't repeat it).

Security scans (`vuln`, `gosec`, `gitleaks`) run in CI as separate jobs
and, apart from `vuln` on push, aren't part of the local gates since
they're slower; run them individually with `make vuln` / `make gosec` /
`make gitleaks`, or run every CI gate that needs no external service
with `make pre-release` before tagging a release: lint, the test suite
with the coverage floor, docs-check, lint-config, toolchain-check,
hygiene and the three scans. See `docs/SECURITY.md` for what each scanner catches
and how to fix findings.

### If `docs/CLI.md` is out of sync

Any change to a cobra command (`internal/cli/*.go`) changes the
generated reference. Regenerate it and commit the result:

```bash
make docs
git add docs/CLI.md
```

### If coverage drops below the floor

`COVERAGE_MIN` in the `Makefile` is a ratchet — it only moves up. Add
tests to cover the new code rather than lowering the floor. If you
genuinely believe the floor should move, that's a discussion for the
PR, not a silent Makefile edit.

### If `go.mod`/`go.sum` are out of sync

Run `go mod tidy` and commit whatever it changes.

## Tests

```bash
make test         # go test -race -count=1 ./...
make test-cover    # same, plus a coverage summary
```

The race detector requires cgo: `CGO_ENABLED=1`. If tests pass locally
without it but fail in CI, that's the likely cause — CI sets it
explicitly for the test job.

## Commit messages: Conventional Commits

This repo follows [Conventional Commits](https://www.conventionalcommits.org/)
(`type(scope): summary`, e.g. `fix(cli): correct --json flag help text`).
This isn't a style preference — `.goreleaser.yaml` generates release
notes from the commit log and filters by these prefixes (`docs:`,
`test:`, and `chore:` commits are excluded from the changelog). A
commit that doesn't follow the convention either pollutes the release
notes or silently disappears from them.

Common types used in this repo: `feat`, `fix`, `docs`, `test`, `chore`,
`ci`. Scope is optional but encouraged for anything touching a specific
package or subsystem (e.g. `feat(ingest): ...`).

## Pull request flow

The default branch is `master`. It was renamed from `main` on
2026-09-28; GitHub redirects the old name, and CI runs on pushes to
either. By convention nothing is pushed to it directly and every change
arrives through a pull request. That is practice, not enforcement: the
`master` ruleset (see "Branch and tag protection") requires signed
commits and blocks force-pushes and deletion, but it requires neither a
pull request nor a review, so a maintainer's direct push would land.

Write access to this repo is limited to the maintainers (the org's
default member permission is read). If you're not a maintainer, you
cannot create a branch in this repo — GitHub rejects the push outright
— and maintainers won't create one on your behalf. All non-maintainer
contributions come from a branch in your own fork. Any branch that does
exist in this repo is a maintainer working branch or a dependabot PR,
not a landing spot for outside work.

**An outside pull request waits until an owner accepts it.** Anyone may open
one. An owner of the project then reads what it is about and either adds the
label `accepted` or closes it with a reason. Until the label is there, nobody
reviews the change, our automated reviewers leave it alone, and CI may not
start. The label means we will review the change; it does not promise a
merge. Before a larger change, open an issue first and ask, so you don't
spend time on something we can't take.

1. Fork the repo (see "Build and run") if you haven't already.
2. Branch from `master` in your fork.
3. Make your change, with tests.
4. Confirm the local gates pass: `make pre-push` (and `make pre-release`
   if you touched anything security-sensitive).
5. If you changed CLI commands, run `make docs` and commit the updated
   `docs/CLI.md`.
6. If you changed dependencies, run `go mod tidy` and commit the result.
7. Push to your fork and open a PR against `zegit-zoo/meerkat:master`. Use
   Conventional Commits for your commit messages (see above) —
   squash-worthy commit history helps but isn't required; the PR
   title/commits feed the changelog.

CI must pass (lint, test+coverage, vuln, gosec, gitleaks, markdown lint,
Helm chart, object-store conformance) before a PR is merged. Maintainers hold to
that by hand: no required status check enforces it yet.

## Branch and tag protection

Write access to this repo is limited to the maintainers, so branch
creation here is closed to outside contributors by GitHub's permission
model, not by a ruleset — there's nothing to bypass because there's no
access to begin with. The fork-PR route described above is the
supported path for everyone else.

`master` is protected by a repository ruleset with no bypass, so it applies
to maintainers too:

- **Commits must be signed.** Set signing up before your first push —
  `git config gpg.format ssh`, `git config user.signingkey <your-key.pub>`,
  `git config commit.gpgsign true`. An unsigned commit is rejected at push
  time, not at review time.
- **No force-push, no branch deletion.** History on `master` is append-only.

Release tags (`v*`) are protected separately: the commit they point at
must be signed, the name must match `vX.Y.Z` exactly, and once pushed a
tag can never be deleted or moved. The ruleset does not require the tag
itself to be signed, and it does not restrict who may create one. The
release workflow refuses to build a tag whose commit is not on `master`
(see [docs/RELEASE.md](docs/RELEASE.md#tag-protection)).

That last rule is not bureaucracy. The release workflow signs whatever a
`v*.*.*` tag points at, using the repository's own OIDC identity, and
`mk update` verifies that signature against a certificate identity regexp
pinned to `refs/tags/v<major>.<minor>.<patch>`. A tag shaped like `v1.0`
or `v1.0.0-rc1` would therefore produce a release whose signature
`mk update` refuses; the pattern rule rejects it at push time instead.
And since moving a tag would yield a *validly signed* release with
different bytes, immutability is what makes a pinned version mean
anything.

## Repo layout

See the "Repo layout" section in `README.md` for a package-by-package
map of `cmd/` and `internal/`.
