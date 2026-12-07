# Changelog

Versions follow [semver](https://semver.org). The minor version tracks the major version of `@actions/core` that the port is checked against (`v0.3.x` for `@actions/core` 3.x). A Go module with major version 2 or more must change its import path (`.../toolkit/v3`), which would break every importer, so the major stays at 0 until that is worth doing.

## v0.3.0 (2026-12-07)

First tagged release. Before it, users depended on pseudo-versions of `main`.

### Reference versions

This release is compared, scenario by scenario, with the real JavaScript packages (pinned in `parity/js/package.json`):

| Go package | JavaScript reference |
|---|---|
| `core` | `@actions/core` 3.0.1 |
| `github` | `@actions/github` 9.1.1 |
| `cache` | `@actions/tool-cache` 4.0.0 |

The scenarios are 291 for `core`, 70 for `github` and 217 for `cache`, and run on Linux, macOS and Windows in CI. Differences that were kept on purpose are listed with a reason in `parity/known-divergences.json`. The last backported upstream commit is in `.actions-toolkit-sha`.

### Added

- `cache`: `ExtractTar`, `ExtractZip`, `Extract7z` and `ExtractXar`. They read the archive in Go instead of running `tar` or `unzip`, except `ExtractXar` (runs `xar`) and `Extract7z` (runs `7zr`). `ExtractTar` supports gzip and bzip2 but not xz or zstd. Without a path, `Extract7z` looks for `7z` then `7zr` in `PATH` because no `7zdec.exe` is bundled.
- `cache`: `GetManifestFromRepo`, `FindFromManifest`, `IsExplicitVersion`, `EvaluateVersions` and `OSVersion` to pick a tool release from a `versions-manifest.json`. `ManifestAPIURL` replaces the host the reference hard-codes, so tests can point it elsewhere.
- `core`: `DeclareArtifact` (needs runner 2.336.0 or later).

### Changed (may affect callers)

- Commands, file commands and `Info` end with the platform EOL (`\r\n` on Windows) like `os.EOL`, where they used `\n`. Code or tests that compare output byte for byte on Windows need the same change.
- `GetInput` trims its value and keeps blank lines in `GetMultilineInput`, like `@actions/core`.
- Annotation properties come out in a stable order. Command messages no longer escape `:` and `,`. `AddPath` also updates the `PATH` of the running process.
- `GetIDToken` really sends the request and returns the errors the reference reports. Platform names, empty command names and missing tools give the same errors as the reference.
- Multi-line values in file commands use a random delimiter. Summary HTML attributes are rendered in a fixed order with the reference messages.
- `cache.DownloadTool` follows `@actions/tool-cache` 4.0.0. `RUNNER_TOOL_CACHE` and `RUNNER_TEMP` are read at each call, not once at start-up.
- `CacheFile` strips `..` from its target on Windows too, so the file stays inside the tool folder.
- The `github` client uses `go-github` v74 and `golang.org/x/oauth2` v0.30.0.

### Fixed

- Errors for a missing executable carry the Windows hint on Windows.
- `ExtractTar` keeps the mode `tar` gives a file cut short by a truncated archive when run as a regular user.
- The stderr of `xar` and `7z` goes to the step log, as `@actions/exec` does.

### Build and support

- Supported Go: the last four releases, 1.23 to 1.26. `go.mod` declares `go 1.23.0`, and CI sets `GOTOOLCHAIN=local` so each leg runs its own release. Every dependency is at the newest version that still builds on 1.23.
- CI: unit tests on Linux, macOS and Windows, plus a parity job against the JavaScript packages.

### Known gaps

- `cache.DownloadTool` does not retry (`TODO` in the code).
- `ExtractTar` and `ExtractZip` refuse symbolic links that point outside the destination, where `tar` and `unzip` follow them. This is deliberate and recorded in `parity/known-divergences.json`.
- `AddPath` without a `PATH` variable gives `<dir>`, where the reference gives `<dir>:undefined`.
- `core` does not expose a failed status, so the exit status is not compared with the reference.
- The `cache` and `github` unit tests need `GITHUB_TOKEN` and network. `TestEnsureDestDir` fails when run as root.
