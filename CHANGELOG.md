# Changelog

All notable changes are listed here. The project follows [semantic versioning](https://semver.org).

## Versioning against @actions/toolkit

This module ports three upstream packages that carry different versions: `@actions/core`, `@actions/github` and `@actions/tool-cache` (the Go `cache` package). A single Go module cannot mirror all three, and Go requires a `/vN` module path suffix from v2 on, which would break every import of `github.com/actions-go/toolkit`. So the module stays on v1 and the upstream versions it was compared against are recorded for each release below.

## v1.0.0 - 2026-11-30

First tagged release. Before it, the module was only usable by pinning a commit.

Compared against the upstream releases: `@actions/core` 3.0.1, `@actions/github` 9.1.1, `@actions/tool-cache` 4.0.0 (npm versions pinned in `parity/js/package.json`). Upstream `@actions/core` is at 3.1.0 on `main` and is not covered yet.

The public Go API is unchanged from the pre-release state. Where the JavaScript API cannot be mirrored without breaking it, the difference is recorded with its reason in [`parity/known-divergences.json`](parity/known-divergences.json).

### Added

- `cache`: `Extract7z` and `ExtractXar`, plus tar and zip extraction and tool manifest reading, as in `@actions/tool-cache`.
- Parity suite (`parity/`): runs the same scenarios against the real npm packages under node and against the Go code, and fails on any difference not listed in `known-divergences.json`. It has 291 `core`, 70 `github` and 363 `cache` scenarios and runs on Linux, macOS and Windows in CI (some `cache` scenarios skip on Windows or macOS; see `docs/goals/js-parity.md`).
- `scripts/verify`: gofmt, build, vet and tests for `core/` and `parity/`.

### Changed

- Supported Go versions are the last four releases (1.23 to 1.26). `go.mod` declares `go 1.23.0` and CI sets `GOTOOLCHAIN=local` so each matrix leg runs its own release. The CI matrix went from 12 jobs to 6.
- Every dependency is at its newest version that builds on Go 1.23, including `go-github` v74, `golang.org/x/oauth2` and `golang.org/x/crypto`.
- `cache` reads `RUNNER_TOOL_CACHE` and `RUNNER_TEMP` at each call instead of once.
- GitHub Actions used in CI were updated (`checkout` 7.0.1, `setup-go` 7.1.0, `setup-node` 7).

### Fixed

Behaviour now matches the JavaScript packages:

- `core`: commands and file commands end with the platform EOL, including the missing event file message.
- `core`: multi-line file command values use a random delimiter.
- `core`: inputs are trimmed and blank lines in multi-line inputs are kept.
- `core`: `GetIDToken` sends the request and reports errors.
- `core`: platform names, empty command names and missing tools are reported with the upstream messages.
- `core`: job summary HTML attributes render in a stable order.
- `core`: `AddPath` updates `PATH`; extra warnings and debug lines that upstream does not emit were removed; messages are no longer over-escaped; annotation properties print in a fixed order.
- `cache`: `DownloadTool` follows `@actions/tool-cache`.
- `cache`: the stderr of `xar` and `7z` goes into the step log.
- `cache`: the mode `tar` gives a cut file is kept.
- `cache`: on Windows, missing executables and targets escaping the destination (`..`) are handled like the reference.

### Known gaps

- `cache`: download retries are not ported (`TODO` in `DownloadTool`).
- Executable lookup uses Go's `exec.LookPath`, not a port of `@actions/io`'s `findInPath`. The two differ on execute-bit checks, `PATHEXT` handling, relative names and empty `PATH` entries (details in `docs/goals/js-parity.md`).
- `TestEnsureDestDir` in `cache` fails when run as root.
