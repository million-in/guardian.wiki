# Releases

## Versioning

Guardian follows [Semantic Versioning](https://semver.org/). While pre-1.0, breaking changes (such as the v0.3.0 Rust config rename) bump the **minor** version; fixes bump the patch version. The package version in `build.zig.zon` matches the release tag. Notable changes are listed in `CHANGELOG.md` in the repository and in each release archive.

## How a release is built

Pushing a `v*` tag runs the `Release` GitHub workflow, which:

1. Verifies the tagged commit is an ancestor of `main` (releases are only cut from merged, reviewed code).
2. Runs the full verification suite (`zig build ci`: format check, unit tests, CLI and release-package end-to-end checks) on Ubuntu and macOS.
3. Builds optimized artifacts (`zig build -Doptimize=ReleaseFast`) on both platforms.
4. Packages each platform with `scripts/package-release.sh` and publishes a GitHub release with both archives.

## Archive contents

`code-guardian-<platform>.tar.gz` contains `bin/gd`, `lib/libguardian.*`, `include/guardian.h`, `guardian.config.yaml`, `README.md`, `CHANGELOG.md`, `SPEC.md`, `DELTA.md`, and `LICENSE`. Local/editor/agent integration files are never shipped; the release end-to-end script asserts their absence.

To build the same archive locally:

```sh
zig build -Doptimize=ReleaseFast
bash ./scripts/package-release.sh
```

## Release history

| Version | Highlights |
|---|---|
| v0.3.0 | Rust hard bans (`unsafe`, dangerous macros, clone) at error severity; new warnings for `transmute`, `static mut`, raw pointers, `#[allow]`, `Box::leak`, `unwrap_err`; breaking config rename `warn_unsafe`→`ban_unsafe`, `warn_todo`→`ban_dangerous_macros`. See [[Migration Guide]]. |
| v0.2.0 | Previous release. |
| v0.1.1 | Previous release. |
