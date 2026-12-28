# Changelog

# v0.3.0

First tagged release of the Go port of [actions/toolkit](https://github.com/actions/toolkit). Until now the module could only be used as a pseudo-version.

```bash
go get github.com/actions-go/toolkit@v0.3.0
```

The changes below are relative to [`3973644`](https://github.com/actions-go/toolkit/commit/3973644) (October 2023). If your pseudo-version is from 2023 or earlier, read **Upgrading** first.

## Version

| Go package | Compared against |
|---|---|
| `core` | `@actions/core` 3.0.1 |
| `github` | `@actions/github` 9.1.1 |
| `cache` | `@actions/tool-cache` 4.0.0 |

Upstream is backported up to `0c3a9c3`. A `v3.x.y` tag would require renaming the module to `github.com/actions-go/toolkit/v3` and changing every import, so the upstream major 3 of `@actions/core` is carried as the minor: `v0.3.0`. As with any `v0`, the API may still change.

## Upgrading

**Code that may stop compiling**
- `github.GitHub`, `github.NewClient()` and the `github.WebhookPayload` fields now use `go-github` **v74** (was v42). Update your own `go-github` imports.
- `WebhookPayload.Pusher` is now a `*github.CommitAuthor` (was `*github.User`).
- `core.Error` and `core.Warning` accept optional `AnnotationProperties`. Calls are unchanged, but assigning either to a `func(string)` variable no longer compiles.
- Go **1.23** or later is required (was 1.19).

**Behaviour changes**
- `core.GetBoolInput` accepts only `true`, `True`, `TRUE` as true. Other casings such as `tRue` are now false.
- On 32-bit x86, cache paths using JavaScript names (the default) now use `ia32` as Node.js does (was `x32`), so tools cached under `x32` are not found.
- `cache.CacheFile` returns an error when the source is a directory.
- `cache.FindVersion` matches ranges like `node-semver`.
- The GitHub client sends `Authorization: token …` (was `Bearer`) and honours `GITHUB_API_URL`.
- `GITHUB_REPOSITORY` takes precedence over the repository in the event payload.

## Security
- `SetOutput`, `ExportVariable` and `SaveState` use a random delimiter for multi-line values. With the previous fixed delimiter, a value containing it (for example text from an issue title) could inject further outputs or environment variables.

## Added

**`core`**
- Job summary builder: `JobSummary`, `Summary`.
- OIDC: `GetIDToken`.
- Annotations: `Notice`, `Noticef`, file/line/column/title properties.
- `DeclareArtifact`, `GetMultilineInput`, `SetCommandEcho`, `Status`, `ResetStatus`.
- Paths and platform: `ToPosixPath`, `ToWin32Path`, `ToPlatformPath`, `Platform`, `Arch`, `IsLinux`, `IsMacOS`, `IsWindows`, `GetDetails`.

**`cache`**
- Extraction: `ExtractTar`, `ExtractZip`, `Extract7z`, `ExtractXar`.
- Version manifests: `GetManifestFromRepo`, `FindFromManifest`, `OSVersion`, `IsExplicitVersion`, `EvaluateVersions`.

**`github`**
- Context fields: `RefName`, `RefType`, `Job`, `RunAttempt`, `RunNumber`, `RunID`, `ApiUrl`, `ServerUrl`, `GraphqlUrl`.
- `ACTIONS_ORCHESTRATION_ID` in the user agent (`UserAgentWithOrchestrationID`).

## Fixed
- Commands and file commands end with the platform end of line (CRLF on Windows).
- `GetInput` and `GetMultilineInput` trim like `@actions/core`.
- `DownloadTool` retries up to three times, leaves no empty file behind on failure and reports errors like `@actions/tool-cache`.
- `CacheDir`/`CacheFile`/`FindVersion`: default architecture applied before the folder is computed, empty directories kept, `.complete` marker required.
- `CacheFile` targets can no longer escape the tool folder on Windows.
- `ParseActionEnv` no longer panics on a payload with only a top-level number.
- `RUNNER_TOOL_CACHE` and `RUNNER_TEMP` are read at each call.

## Testing
A new suite in `parity/` runs the Go packages and the reference JavaScript packages on the same scenarios, on Linux, macOS and Windows. Accepted differences are listed with their reason in `parity/**/known-divergences.json` and `docs/goals/js-parity.md`. CI tests Go 1.23 to 1.26.

## Known gaps
- `Extract7z` does not bundle `7zdec.exe`; pass a path or have `7z`/`7zr` in `PATH`.
- `ExtractTar` does not support xz or zstd.
- Two README statements are out of date in this tag: the client is `go-github` v74 (not v42), and `DownloadTool` retries are implemented.

**Full history:** https://github.com/actions-go/toolkit/commits/v0.3.0
