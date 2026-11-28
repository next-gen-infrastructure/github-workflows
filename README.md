# GitHub Workflows

Reusable GitHub Actions workflows and actions for Python, Node and Go repositories, with Docker builds to
GHCR. Workflows whose name starts with `self-` run this repository's own CI and release automation.

Each section has one example. Every input is described in the `inputs:` block of the linked file. Pin
`@v1`: it moves to every 1.x release, and a breaking change gets `v2`. The caller always keeps its own
triggers, `concurrency` and test gate (`needs:`).

## Setup

The private-dependency and release workflows authenticate through a GitHub App you own, installed on the
organisation. Pass the secrets with `secrets: inherit`, as the examples below do:

| Secrets | Used by | App permissions |
|---|---|---|
| `DEPS_READER_APP_ID`, `DEPS_READER_PRIVATE_KEY` | `python-test`, `docker-build` | Contents: read |
| `RELEASE_APP_ID`, `RELEASE_APP_PRIVATE_KEY` | `python-dev-tag`, `python-release` | Contents: write |

**Callers in another organisation.** `secrets: inherit` only passes secrets to workflows in the caller's own
organisation or enterprise, so across organisations the called workflow gets nothing and fails with
"Secret ... is required, but not provided". Replace `secrets: inherit` with an explicit mapping:

```yaml
    secrets:
      DEPS_READER_APP_ID: ${{ secrets.DEPS_READER_APP_ID }}
      DEPS_READER_PRIVATE_KEY: ${{ secrets.DEPS_READER_PRIVATE_KEY }}
```

This repository's own release needs the repository variable `RELEASE_PLEASE_CLIENT_ID` and the secret `RELEASE_PLEASE_PRIVATE_KEY`.

## Python tests

[`python-test.yml`](.github/workflows/python-test.yml) clones the `../<name>` siblings (derived from
`[tool.uv.sources]`; set `sibling-prefix` to clone only names starting with it), runs `uv sync`, then
pytest through [`run-pytest`](.github/actions/run-pytest/action.yml).

```yaml
jobs:
  test:
    uses: next-gen-infrastructure/github-workflows/.github/workflows/python-test.yml@v1
    secrets: inherit
```

By default the tests run in parallel with pytest-xdist (one worker per CPU of the job's quota, at most 8),
failures are re-run serially so order-dependent tests only warn, and line coverage is shown in the job
summary. It never fails the job unless the caller sets `coverage-fail-under`. xdist and pytest-cov must be
in the project's test dependencies; without them the run is serial and coverage is skipped, with a notice.
The test log and `coverage.json` are uploaded as `python-test-artifacts`, also when the tests fail.

`pytest-args` takes one argument per line when the value has a newline, so arguments with spaces work;
without a newline it splits on spaces:

```yaml
    with:
      pytest-args: |
        tests/unit
        -m
        not integration and not tooling
      coverage-fail-under: '85'
```

## Python lint (changed files)

[`python-lint-changed.yml`](.github/workflows/python-lint-changed.yml) runs on pull requests only: per
changed `.py` file, ruff findings must not rise versus the target branch. Ruff runs through `uvx` at the
version in `uv.lock`, so no sync and no sibling clone.

```yaml
jobs:
  lint:
    uses: next-gen-infrastructure/github-workflows/.github/workflows/python-lint-changed.yml@v1
```

## Node tests

[`node-test.yml`](.github/workflows/node-test.yml) runs type check (`npx tsc --noEmit`), lint and format
(`npm run lint`, `npm run format:check`) in one job, and the unit tests (`npm run test:run`) in a second,
parallel job. Needs a `package-lock.json`.

```yaml
jobs:
  test:
    uses: next-gen-infrastructure/github-workflows/.github/workflows/node-test.yml@v1
    with:
      codecov: true
    secrets: inherit   # CODECOV_TOKEN
```

## Go tests

[`go-test.yml`](.github/workflows/go-test.yml) runs `go build`, `go vet` and `go test`, with the Go version
from `go.mod`. On a pull request, the `image_inputs_changed` output tells the caller whether to build its
Docker image.

```yaml
jobs:
  test:
    uses: next-gen-infrastructure/github-workflows/.github/workflows/go-test.yml@v1
```

## Python dev tag and release

[`python-dev-tag.yml`](.github/workflows/python-dev-tag.yml) tags every change on dev as a release
candidate (`vX.Y.ZrcN`). [`python-release.yml`](.github/workflows/python-release.yml) cuts a final
`vX.Y.Z` from main, for members of the release team, and publishes a GitHub Release with the wheel.

```yaml
jobs:
  test:
    uses: ./.github/workflows/test.yml
    secrets: inherit
  release:
    needs: test
    uses: next-gen-infrastructure/github-workflows/.github/workflows/python-release.yml@v1
    with:
      version: ${{ inputs.version }}
    secrets: inherit
```

**Test gate (required).** These workflows do not run the repository's tests, because a local `./` path
would resolve in the caller's checkout. The calling repository runs them in its own job and the release
job `needs` it, as above. Without that job, a release is published untested.

**Release convention (required).** The package version comes from git tags, never from a hand-written
number. Use `hatch-vcs` in `pyproject.toml`, as the example below does:

```toml
[build-system]
requires = ["hatchling", "hatch-vcs"]
build-backend = "hatchling.build"

[project]
dynamic = ["version"]

[tool.hatch.version]
source = "vcs"
fallback-version = "0.0.0"
tag-pattern = '^v(?P<version>\d+\.\d+\.\d+(?:rc\d+)?)$'
```

Both workflows build the package and fail unless its filename carries the tag's version, so a repository
that does not follow this convention cannot use them.

## Trigger downstream build

[`trigger-downstream.yml`](.github/workflows/trigger-downstream.yml) sends a `repository_dispatch` to each
listed repository.

```yaml
jobs:
  trigger-downstream:
    uses: next-gen-infrastructure/github-workflows/.github/workflows/trigger-downstream.yml@v1
    with:
      repositories: '["my-other-app"]'
    secrets: inherit
```

The dispatch payload:

```json
{ "source_repo": "<current repo>", "branch": "<current branch>" }
```

## Docker build

[`docker-build.yml`](.github/workflows/docker-build.yml) builds and pushes `ghcr.io/<owner>/<image-name>`.
Tags are `latest` and `sha-<sha>` on main, `dev-<sha>` on dev, and `pr-<n>` on a pull request (built, not
pushed). After a dispatch from a dependency, `-<dependency sha>` is appended to the sha tags. Images are
built for `dev` and `main` only: a push or dispatch on any other branch fails with "refusing build
environment".

```yaml
jobs:
  build:
    needs: test
    uses: next-gen-infrastructure/github-workflows/.github/workflows/docker-build.yml@v1
    with:
      image-name: my-app
    secrets: inherit
```

**Sibling repos (`siblings`).** For an image that needs other repos next to the app, the build takes the
siblings its project files name (today the `../<name>` path dependencies in `[tool.uv.sources]` of a
`pyproject.toml`, and each one's own), clones them at the build branch and passes them to the build as the
named context `siblings`. Siblings the files don't name go in `sibling-repos` or `sibling-repos-file` (one
per line, `#` comments; `name path path` takes only those paths of that repo); the lists add to what the files
name. No repo list is kept in the Dockerfile. There is no fallback to another
branch: a main build never takes dev code. `sibling-files` keeps only the given paths of each sibling. The
runner needs Python 3.11+, which the Ubuntu 24.04 images have.

```dockerfile
# An empty stub, so a plain local `docker build` still parses; the workflow replaces it.
FROM scratch AS siblings

FROM python:3.12-slim AS builder
WORKDIR /app
COPY . /app/
# /<repo>/..., where the editable `../<repo>` paths point
COPY --from=siblings / /
RUN uv sync --frozen

FROM python:3.12-slim AS runtime
COPY --from=builder /app /app
COPY --from=siblings / /
```

The context stays out of `COPY . /app/`. For a local build, pass `--build-context siblings=<dir>`.

**Private git dependencies (`mirror-git-sources`).** A build has no credentials, so git dependencies on private
repos would fail to fetch. With the flag, the action reads the lock file (today `uv.lock`; it fails when none
of the supported ones exists), bare-clones each `github.com` source and passes the mirrors as the named context
`git-mirrors`. The Dockerfile points git at them:

```dockerfile
FROM scratch AS git-mirrors

FROM python:3.12-slim AS builder
RUN --mount=type=bind,from=git-mirrors,target=/git-mirrors \
    GIT_CONFIG_COUNT=1 GIT_CONFIG_KEY_0=url./git-mirrors/.insteadOf GIT_CONFIG_VALUE_0=https://github.com/ \
    uv sync --frozen
```

**Build secret file (`BUILD_ENV_FILE`).** For an image that needs build-time settings from a `.env` file
(for example a front-end image), store the whole `.env` as one secret named `BUILD_ENV_FILE` in a GitHub
environment, and pass that environment's name as `environment`. The build receives it as the secret file
`env`, written to the runner's temp directory, never into the build context. A repository without such a
file leaves `environment` unset. If the named environment has no `BUILD_ENV_FILE`, the build runs without
it.

**Remote builder (`builder-endpoint`).** By default the build runs in the runner's own Docker and caches layers in
the GitHub Actions cache, which takes about a minute to export for a mid-size image and holds 10 GB per repo.
A self-hosted runner fleet can run a BuildKit daemon and announce it with `BUILDKIT_HOST=tcp://buildkitd:1234` in
the runner's environment (or a caller passes `builder-endpoint`, which wins). The build then runs on that daemon, and
the layers, base images and cache mounts stay there between builds, so the GitHub cache is not used. The `siblings`
and `git-mirrors` contexts and the build secret file reach the builder as usual. Without a builder, or when it does
not answer, the build falls back to the runner's Docker with the GitHub cache and prints a warning.

## GHCR cleanup

[`ghcr-cleanup`](.github/actions/ghcr-cleanup/action.yml) is an action, not a workflow. It keeps the
newest main (`latest`, `sha-*`) and dev (`dev-*`) versions of a package and deletes the rest. Repositories
that build with `docker-build` get it by passing `cleanup: true`. To run it by hand or on a schedule, call
it from a job that grants `packages: write`:

```yaml
on:
  schedule:
    - cron: '0 7 * * 0'
  workflow_dispatch:
    inputs:
      dry_run: { type: boolean, default: true }
jobs:
  cleanup:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
    steps:
      - uses: next-gen-infrastructure/github-workflows/.github/actions/ghcr-cleanup@v1
        with:
          package: my-app
          dry-run: ${{ github.event_name == 'workflow_dispatch' && inputs.dry_run }}
```
