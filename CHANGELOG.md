# Changelog

Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). Versions follow [semver](https://semver.org/).

## v0.3.0 - 2026-12-21

First tagged release. Until now the module was only consumable as a pseudo-version.

### Versioning

The release tracks the upstream JavaScript packages it is compared against (`@actions/core` 3.0.1, `@actions/github` 9.1.1, `@actions/tool-cache` 4.0.0). The upstream major cannot be used as is: Go requires a module path ending in `/v3` for a `v3.x.y` tag, and the module path here is `github.com/actions-go/toolkit`. Renaming it would break every importer, so the first release is `v0.3.0` (upstream major 3 as the minor, `0.x` meaning the API may still change). A `/v3` path can be adopted later as a deliberate breaking change.

Upstream commit last backported: see `.actions-toolkit-sha`.

### Added

- `cache`: `ExtractTar`, `ExtractZip`, `Extract7z` and `ExtractXar`, matching `@actions/tool-cache`.
- `cache`: `GetManifestFromRepo`, `FindFromManifest`, `OSVersion`, `IsExplicitVersion` and `EvaluateVersions`, so setup-style actions can resolve tool versions from a manifest.
- A parity suite (`parity/`) that runs the Go packages and the reference JavaScript packages on the same scenarios and compares results. Coverage: `core` (291 scenarios), `github` (70), `cache` (363), on Linux, macOS and Windows. Known divergences are listed in `parity/*/known-divergences.json` and `docs/goals/js-parity.md`.

### Fixed

`core`:
- Commands and file commands end with the platform EOL; the missing-event-file message too.
- Multi-line file command values use a random delimiter.
- `GetInput` trims inputs and keeps blank lines in multiline inputs.
- `GetIDToken` sends the request and reports errors like `@actions/core`.
- Platform names, empty command names and missing tools are reported with the reference messages.
- Job summary HTML attributes render in a stable order.

`cache`:
- `DownloadTool` retries, sets file modes and reports errors like `@actions/tool-cache`.
- Extraction keeps the mode tar gives a cut file, refuses symlinks that escape the destination, and forwards `xar` and `7z` stderr into the step log.
- Missing executables and escaping targets behave like the reference on Windows.
- `RUNNER_TOOL_CACHE` and `RUNNER_TEMP` are read at each call instead of at init.

### Changed

- Supported Go versions: the last four releases (1.23 to 1.26). `go.mod` declares `go 1.23.0`; CI sets `GOTOOLCHAIN=local` so each matrix leg runs its own release.
- Dependencies raised to the newest versions that build on Go 1.23: `go-github` v42 to v74, `golang.org/x/oauth2` 0.30, `semver` 3.5 and `testify` 1.12.1.
- GitHub client requests now carry `X-GitHub-Api-Version` (from `go-github` v74).

### Known gaps

- Executable lookup differs from the reference in an accepted corner case; see `docs/goals/js-parity.md`.
- `TestEnsureDestDir` in `cache` fails when run as root.

### Internal

- CI matrix reduced from 12 to 6 jobs; GitHub Actions pins updated (`setup-go` 7.1.0, `checkout` 7.0.1, `setup-node` 7).
