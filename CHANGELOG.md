# Changelog

All notable changes are listed here, newest first. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the versions follow [Semantic Versioning](https://semver.org/).

## Versioning

The upstream [@actions/toolkit](https://github.com/actions/toolkit) packages are at `@actions/core` 3.1.0, `@actions/github` 9.1.1 and `@actions/tool-cache` 4.0.0. A Go module at v2 or later must put `/vN` in its import path, so tagging `v3.1.0` would force every user onto `github.com/actions-go/toolkit/v3`. Until the API is declared stable, releases stay on `v0` and the minor and patch numbers copy the `@actions/core` major and minor: `v0.3.1` tracks `@actions/core` 3.1.x. A later release that only fixes bugs without moving upstream bumps the patch number as usual.

The exact upstream commit that was backported is in [`.actions-toolkit-sha`](.actions-toolkit-sha).

## [0.3.1] - 2026-11-23

First tagged release. The repository had no tags or releases before; this entry covers everything on `main` up to commit `6d8aafe`.

Parity is measured against `@actions/core` 3.0.1, `@actions/github` 9.1.1 and `@actions/tool-cache` 4.0.0 by running the same scenarios through Node.js and Go on Linux, macOS and Windows. Known differences are listed in `parity/known-divergences.json`, `parity/cache/known-divergences.json` and `parity/github/known-divergences.json`. See [docs/goals/js-parity.md](docs/goals/js-parity.md) for what the comparison found and what it could not cover.

### Breaking changes

Anyone who used the unreleased `main` before this tag should check these.

- `github`: go-github moved from v42 to v74 (`github.com/google/go-github/v74/github`). Types returned by the client change import path. The client now sends `Authorization: token <t>` instead of `Bearer`, and go-github v74 sends the `X-GitHub-Api-Version` header.
- `github`: `GITHUB_REPOSITORY` takes precedence over `payload.repository` when building the context.
- `cache`: `CacheFile` on a directory returns an error.
- `cache`: `RUNNER_TOOL_CACHE` and `RUNNER_TEMP` are read at each call, not once at start-up.
- `core`: commands and file commands end with the platform line ending (`\r\n` on Windows), as `os.EOL` does in the reference. Output on Windows changes.

### Added

- `cache`: `Extract7z` and `ExtractXar`, plus tar and zip extraction and tool manifest reading, matching `@actions/tool-cache`. `Extract7z` works only on Windows and `ExtractXar` only on macOS, as in the reference. The port does not bundle `7zdec`.
- `core`: `DeclareArtifact`, matching `declareArtifact` from `@actions/core` 3.1.0. It needs runner 2.336.0 or later.
- A parity suite (`parity/`) that compares `core`, `github` and `cache` with the JavaScript packages, run in CI on all three operating systems.

### Fixed

- `core`: inputs are trimmed and blank lines in multi-line inputs are kept, as `@actions/core` does.
- `core`: multi-line file command values use a random delimiter. The fixed one let a value forge extra outputs.
- `core`: `GetIDToken` sends the request and reports errors with the reference messages.
- `core`: platform names, empty command names and missing-tool errors match the reference.
- `core`: summary HTML attributes render in a stable order with the reference messages.
- `core`: the missing event file message ends with the platform line ending.
- `cache`: downloads behave like `@actions/tool-cache`.
- `cache`: extraction keeps the mode `tar` gives a cut file, and forwards `xar` and `7z` stderr into the step log.
- `cache`, Windows: missing executables and targets that escape the destination behave as in the reference.

### Changed

- The minimum Go version is 1.23.0 (`go.mod` said 1.25.0). CI tests the last four Go releases (1.23 to 1.26) with `GOTOOLCHAIN=local`.
- Dependencies are at the newest versions that build on Go 1.23: go-github v74, `golang.org/x/oauth2` 0.30.0, `Masterminds/semver` 3.5.0, `testify` 1.12.1. CI actions were bumped to `actions/checkout` 7.0.1, `actions/setup-go` 7.1.0 and `actions/setup-node` 7.

### Known gaps

- `cache`: download retries are not ported (`TODO` in `DownloadTool`).
- `AddPath` with no `PATH` set returns `<dir>`; the reference returns `<dir>:undefined`. Kept on purpose.
- Executable lookup differs from the reference in a documented edge case; the reference uses `findInPath`, the port uses `exec.LookPath`. See "Accepted gap" in `docs/goals/js-parity.md`.

[0.3.1]: https://github.com/actions-go/toolkit/releases/tag/v0.3.1
