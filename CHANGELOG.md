# Changelog

Versions follow [semantic versioning](https://semver.org). A Go module can only use the plain import path `github.com/actions-go/toolkit` for v0 and v1, so the major version cannot track the JavaScript packages (`@actions/core` 3, `@actions/github` 9, `@actions/tool-cache` 4). The reference versions each release was compared against are listed below.

## v1.0.0 - 2026-12-14

First tagged release. Covers everything on `main` at `6d8aafe`.

Reference versions, pinned in [`parity/js/package.json`](parity/js/package.json) and compared scenario by scenario with `go test ./parity/...`:

| Go package | Reference | Version | Scenarios |
|---|---|---|---|
| `core` | `@actions/core` | 3.0.1 | 291 |
| `github` | `@actions/github` | 9.1.1 | 70 |
| `cache` | `@actions/tool-cache` | 4.0.0 | 217 |

The remaining differences are listed with a reason in the `known-divergences.json` files under [`parity/`](parity). Example: `AddPath` with no `PATH` set gives `<dir>` in Go and `<dir>:undefined` in JavaScript.

### Added

- `cache`: `ExtractTar`, `ExtractZip`, `Extract7z` and `ExtractXar`, like `@actions/tool-cache`.
- `cache`: tool manifests: `GetManifestFromRepo`, `FindFromManifest`, plus `IsExplicitVersion`, `EvaluateVersions` and `OSVersion`.
- Parity test suite comparing `core`, `github` and `cache` with the real JavaScript packages, run in CI on Linux, macOS and Windows.

### Changed

- Go support: the last four releases (1.23 to 1.26). `go.mod` declares `go 1.23.0` and CI runs with `GOTOOLCHAIN=local` so each matrix leg uses its own release. Dependencies were raised to the newest versions that build on 1.23.
- `core.Platform` now holds Node.js platform names (`win32`, `darwin`, `linux`) and architectures like `@actions/core` instead of the raw `GOOS`. Code that compares it with `"windows"` must switch to `"win32"`.
- `core`: new `Status` and `ResetStatus` expose the failed state set by `SetFailed`, like `process.exitCode`.
- `cache`: `RUNNER_TOOL_CACHE` and `RUNNER_TEMP` are read at each call, not once at start.
- CI build matrix shrunk from 12 to 6 jobs.

### Fixed

- `core`: commands, file commands and `Info` end with the platform line ending (`\r\n` on Windows), like the reference.
- `core`: multi-line file command values use a random delimiter; inputs are trimmed and blank lines in multi-line inputs are kept.
- `core`: `GetIDToken` sends the request and reports errors with the reference messages.
- `core`: platform names, empty command names and missing tools are reported like `@actions/core`.
- `core`: summary HTML attributes are rendered in a stable order.
- `core`: removed warnings and debug lines that `@actions/core` does not emit.
- `cache`: `DownloadTool` retries, destination handling and error messages match `@actions/tool-cache`.
- `cache`: `tar` keeps the mode of a cut file without the archive permissions; stderr of `xar` and `7z` is forwarded to the step log.
- Windows: missing executables and escaping targets behave like the reference.
- `github`: `Context` and the user agent follow `@actions/github`.

### Known gaps

- Executable lookup uses Go's `exec.LookPath` and differs from `@actions/io` in a few edge cases; accepted and recorded in `docs/goals/js-parity.md`.
- `cache` `TestEnsureDestDir` fails when run as root; `github` `TestClient` needs `GITHUB_TOKEN`.

### Dependencies

`go-github` v42 to v74, `golang.org/x/oauth2` 0.13.0 to 0.30.0, `Masterminds/semver` 3.2.1 to 3.5.0, `testify` 1.12.1, plus GitHub Actions bumps (`checkout` 7.0.1, `setup-go` 7.1.0, `setup-node` 7).
