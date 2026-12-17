# AGENTS.md

> Component of the Drycc Workflow platform. `../workflow/AGENTS.md` defines
> the platform-wide rules — Language, commit format, design and test
> discipline, the Controller API contract, CI-injected build variables
> (DEV_REGISTRY/CODENAME), and the integration architecture — and they
> apply in full here. This file adds only the rules specific to this
> repository; update it in the same commit that changes them.

## Project Overview

Drycc Pkg is a shared Go utility library for Drycc projects. Its module path is `github.com/drycc/pkg`. The repository contains library packages only, with no executables. Prioritize downstream compatibility when changing public APIs or existing behavior.

## Tech Stack and Layout

- Go Modules; `go.mod` targets Go 1.27.
- Direct dependencies: `github.com/Masterminds/cookoo` and `github.com/stretchr/testify`.
- `env/`: Cookoo-based environment variable lookup, expansion, and assignment.
- `log/`: Terminal-oriented logging built on this repository's `prettyprint` package.
- `prettyprint/`: ANSI colors, template rendering, and text formatting.
- `time/`: Drycc time types and JSON/text marshaling.
- `.woodpecker/`: CI configuration.

The four packages are small and keep tests beside their source files, so they do not need nested `AGENTS.md` files.

## Development Conventions

- Follow the existing Go style. Run `gofmt` on changed files and add or update same-directory `*_test.go` files for fixes and new behavior.
- Keep changes minimal. Do not include unrelated refactoring or dependency upgrades.
- Give new exported identifiers clear names and GoDoc comments. Avoid unnecessary public APIs.
- `env` mutates process-wide environment variables, and `log.DefaultLogger` is mutable global state. Do not add `t.Parallel()` casually to related tests, and prevent state leaks.
- `log` and `time` conflict with standard library package names. Use meaningful aliases such as `pkglog` when downstream code imports both.
- Treat `go.mod` as the source of truth for dependencies. The `dep ensure` instructions in `README.md` are obsolete; do not reintroduce `dep`.

## Build and Test

Run locally:

```sh
go build ./...
go test ./...
go test -race -cover -coverprofile=coverage.txt -covermode=atomic ./...
go vet ./...
```

Check formatting:

```sh
test -z "$(gofmt -l .)"
```

CI runs `make bootstrap test`. The Makefile uses Podman and `${DEV_REGISTRY}/drycc/go-dev` to run builds, `lint`, and tests. Podman, `DEV_REGISTRY`, and the image's `lint` command must be available. Do not change the CI build approach merely to simplify local testing.

`make bootstrap` generates `vendor/` and the coverage command generates `coverage.txt`; both are local artifacts, never committed (No Committed Local State in `../workflow/AGENTS.md`).

## Downstream Dependencies and Mandatory Synchronization

The mandatory downstream search, update, and verification requirements are defined by `../workflow/AGENTS.md` (Downstream Synchronization) and apply in full here; this section records only the pkg-specific mechanics.

Discover which repositories consume `github.com/drycc/pkg` before starting and again before claiming completion:

```sh
find .. -maxdepth 4 -name go.mod -type f -readable \
  -exec grep -lF 'github.com/drycc/pkg' {} +
```

For each repository that already depends on this module, run the following once the target commit is available:

```sh
go get github.com/drycc/pkg@<target-commit-or-version>
go mod tidy
go test ./...
```

Use a temporary Go workspace to test unpublished local changes.

## Completion Checklist

1. Build, tests, formatting checks, and `go vet` pass in this repository.
2. Review compatibility for all public API, output format, time parsing, and logging behavior changes.
3. Repeat the downstream search and complete every required dependency update and test run.
4. Inspect `git diff` and `git status --short` to ensure there are no generated artifacts or unrelated changes.
