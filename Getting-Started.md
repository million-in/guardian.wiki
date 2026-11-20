# Getting Started

## Install from a release archive

Download `code-guardian-<platform>.tar.gz` for your platform from the [releases page](https://github.com/million-in/guardian/releases) and extract it. The archive contains:

- `bin/gd` — the CLI
- `lib/libguardian.*` — the C ABI library
- `include/guardian.h` — the C ABI header
- `guardian.config.yaml` — the default config (used as fallback when no config is found near the target)
- `README.md`, `CHANGELOG.md`, `SPEC.md`, `DELTA.md`, `LICENSE`

Putting `bin/` on your `PATH` is your choice; Guardian works from any location.

## Build from source

Requirements: Zig `>= 0.16.0` (and `jq` for the shell end-to-end tests).

```sh
git clone https://github.com/million-in/guardian.git
cd guardian
zig build                  # -> zig-out/bin/gd, zig-out/lib/libguardian.*, zig-out/include/guardian.h
zig build -Doptimize=ReleaseFast   # optimized build, as used for releases
zig build ci               # formatting check + unit tests + CLI/release end-to-end checks
```

Or with Nix: `nix develop -c zig build ci`.

## First scan

```sh
./zig-out/bin/gd analyze samples/rs_bad.rs     # fails: banned Rust constructs, error severity
./zig-out/bin/gd analyze samples/rs_clean.rs   # passes clean
./zig-out/bin/gd folder samples --raw-json | jq .
./zig-out/bin/gd audit samples --raw-json | jq .score
```

Rule violations at `error` severity make the result `pass: false`; warnings alone still pass. Fix every `error` before shipping; fix each `warn` or be able to explain why it is intentional and bounded.

## Next steps

- Tune rules per project or per path: [[Configuration]]
- Understand a specific Rust finding: [[Rust Rules]]
- Full command and output reference: [[CLI Reference]]
