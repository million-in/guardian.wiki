# Migration Guide: v0.2.x → v0.3.0

v0.3.0 expands the Rust rules ([[Rust Rules]]) and contains one breaking config change. Nothing else changed: CLI commands, JSON output, and the C ABI are unchanged, and no other language's config keys moved.

## 1. Rename the Rust config keys (required)

| v0.2.x | v0.3.0 |
|---|---|
| `rust.warn_unsafe` | `rust.ban_unsafe` |
| `rust.warn_todo` | `rust.ban_dangerous_macros` |

This applies everywhere the keys can appear: the main `rust:` section **and** inside per-path `overrides:` patches, in YAML and legacy JSON configs alike.

The loader rejects unknown fields, so a config that still contains an old key does not silently fall back to defaults — every command fails to load it:

```text
error: error.UnknownField
```

Fix by renaming the keys. The new keys default to `true`, so you only need to write a key at all if you want it disabled; a config that omits the Rust section entirely loads with all checks on.

## 2. Expect new errors in existing Rust code

These constructs are now `error` severity, so files that passed v0.2.x (possibly with warnings) can now report `pass: false`:

- `unsafe` — was a warning under `warn_unsafe`
- `panic!()`, `unreachable!()` — were broad-audit warnings
- `todo!()`, `unimplemented!()` — were warnings under `warn_todo`
- `dbg!()` — was a broad-audit debug-output warning
- `.clone()`, `.clone_from()`, `Clone::clone()` — only clone-in-a-loop was flagged, as a warning

And these are new warnings (they do not change `pass`): `.unwrap_err()`, `transmute`/`transmute_copy`, `static mut`, `*const`/`*mut`, `#[allow(...)]`/`#![allow(...)]`, `Box::leak()`.

Migration order that works well:

1. Upgrade the binary and rename config keys, then run `gd folder <rust-dir> --raw-json` to inventory the new findings.
2. Fix errors in application code (borrow/move instead of `clone`, return errors instead of `panic!`, finish `todo!` paths).
3. For code that legitimately needs a banned construct (an FFI boundary crate, generated bindings), disable only that flag for only those paths with an override — see [[Configuration]] — and document why at the override.
4. Re-run until `error_count` is 0; only then enforce v0.3.0 in CI.

## 3. Behavior notes

- Disabling `ban_dangerous_macros` silences Rust panic-path reporting completely; the v0.2.x audit-level `panic_usage`/`dbg!` warnings and the clone-in-a-loop warning were removed so each construct is reported exactly once, by its ban. `audit.warn_panic_paths` still applies to the other languages.
- `println!`/`eprintln!` remain warnings under `audit.warn_debug_output`, as before.
