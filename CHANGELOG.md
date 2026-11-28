# Changelog

## [1.3.0](https://github.com/next-gen-infrastructure/github-workflows/compare/v1.2.0...v1.3.0) (2026-11-28)


### Features

* **docker-build:** build on a remote BuildKit when builder-endpoint is set ([6d34ab3](https://github.com/next-gen-infrastructure/github-workflows/commit/6d34ab3326142c4eae720268c5165b5597849abd))
* **docker-build:** pick the runner's BUILDKIT_HOST and fall back when it is down ([3bd0d60](https://github.com/next-gen-infrastructure/github-workflows/commit/3bd0d60c2c0fad3d7fc70418b760a6c00dce2cbd))

## [1.2.0](https://github.com/next-gen-infrastructure/github-workflows/compare/v1.1.0...v1.2.0) (2026-11-27)


### Features

* let a listed sibling repo name the paths to stage ([d475fcc](https://github.com/next-gen-infrastructure/github-workflows/commit/d475fcc716351db0acaf937adb7f494209f62383))

## [1.1.0](https://github.com/next-gen-infrastructure/github-workflows/compare/v1.0.2...v1.1.0) (2026-11-27)


### Features

* derive the docker build's sibling repos from pyproject.toml ([f2a4591](https://github.com/next-gen-infrastructure/github-workflows/commit/f2a4591ca5903651820138f61297847fd20706fc))
* run python tests in parallel with serial re-runs and coverage ([2504e6d](https://github.com/next-gen-infrastructure/github-workflows/commit/2504e6dbbdae9bd1fd7a4035e07c58f1baf47e37))

## [1.0.2](https://github.com/next-gen-infrastructure/github-workflows/compare/v1.0.1...v1.0.2) (2026-11-27)


### Bug Fixes

* keep the uv cache on the workspace filesystem ([#12](https://github.com/next-gen-infrastructure/github-workflows/issues/12)) ([ec96005](https://github.com/next-gen-infrastructure/github-workflows/commit/ec9600520b07891908624be300f989c785a2d58d))

## [1.0.1](https://github.com/next-gen-infrastructure/github-workflows/compare/v1.0.0...v1.0.1) (2026-11-26)


### Bug Fixes

* keep the dependency token out of the test step ([93f0af2](https://github.com/next-gen-infrastructure/github-workflows/commit/93f0af2a04f2f5fc6375e1a4114d427ff34e16a5))

## [1.0.0](https://github.com/next-gen-infrastructure/github-workflows/compare/v1.0.0...v1.0.0) (2026-11-26)


### Features

* add reusable workflows and actions for Python, Node, Go and Docker ([7cf65f8](https://github.com/next-gen-infrastructure/github-workflows/commit/7cf65f84805459e54b0d2e7b62e92a3fb81a8c71))


### Bug Fixes

* rename the release-please app variable and secret ([d1e0943](https://github.com/next-gen-infrastructure/github-workflows/commit/d1e09437667aa4d89585fe9b1bad8c87009b23c5))
* rename the release-please app variable and secret ([067ca3b](https://github.com/next-gen-infrastructure/github-workflows/commit/067ca3bb0818cdb6c161f11d86be80c600147a2d))


### Miscellaneous Chores

* release 1.0.0 as the first version ([abd1288](https://github.com/next-gen-infrastructure/github-workflows/commit/abd1288e0ec5fb90f71c6884888dcdef637689c4))


### Continuous Integration

* use client-id for the release-please app token ([6f598bf](https://github.com/next-gen-infrastructure/github-workflows/commit/6f598bfb70247f25531b4bb5db492ed68ef618de))

## 1.0.0 (2026-11-26)


### Features

* add reusable workflows and actions for Python, Node, Go and Docker ([7cf65f8](https://github.com/next-gen-infrastructure/github-workflows/commit/7cf65f84805459e54b0d2e7b62e92a3fb81a8c71))


### Bug Fixes

* rename the release-please app variable and secret ([d1e0943](https://github.com/next-gen-infrastructure/github-workflows/commit/d1e09437667aa4d89585fe9b1bad8c87009b23c5))
* rename the release-please app variable and secret ([067ca3b](https://github.com/next-gen-infrastructure/github-workflows/commit/067ca3bb0818cdb6c161f11d86be80c600147a2d))


### Miscellaneous Chores

* release 1.0.0 as the first version ([abd1288](https://github.com/next-gen-infrastructure/github-workflows/commit/abd1288e0ec5fb90f71c6884888dcdef637689c4))
