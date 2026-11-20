# Rust Rules

Guardian scans `.rs` files with the same cross-language passes as every other language (nesting, cyclomatic complexity, cohesion, design rules, formatting, broad runtime-risk heuristics), plus a Rust-specific type-safety pass described here. All Rust checks run on comment/string-masked source, so a construct quoted in a comment or string literal is not flagged.

Each check is gated by a flag under the `rust:` config section. Every flag defaults to `true` and can be disabled globally or for matching paths only — see [[Configuration]]. Prefer a narrow per-path override over disabling a ban project-wide.

Rule rationale follows the stable Rust documentation (<https://doc.rust-lang.org/stable/>): [The Rust Programming Language](https://doc.rust-lang.org/stable/book/), the [standard library API docs](https://doc.rust-lang.org/stable/std/), and the [Rustonomicon](https://doc.rust-lang.org/stable/nomicon/), which covers writing and auditing unsafe code.

## Bans (error severity, `pass: false`)

These are hard bans, treated like Go generics misuse or TypeScript `any` elsewhere in Guardian: an error is a decision to fix, not noise to ignore.

### `ban_unsafe` — any `unsafe`

Flags every `unsafe` keyword: blocks, `unsafe fn`, `unsafe impl`, `unsafe trait`.

Why: `unsafe` grants the five [unsafe superpowers](https://doc.rust-lang.org/stable/book/ch20-01-unsafe-rust.html) that the compiler cannot check for memory safety — dereferencing raw pointers, calling unsafe functions, accessing or modifying mutable statics, implementing unsafe traits, and accessing union fields. The Rust Book's guidance is to keep unsafe code small and enclosed in a safe abstraction; Guardian's default is stricter: application code stays in safe Rust, and anything that truly needs `unsafe` belongs in a reviewed FFI boundary crate whose paths get `ban_unsafe: false` via an override.

Fix: use safe Rust, or move the construct behind a safe API in a boundary module and disable the ban for that path only, with the safety argument documented there.

### `ban_dangerous_macros` — `panic!()`, `unreachable!()`, `todo!()`, `unimplemented!()`, `dbg!()`

Why: `panic!` and `unreachable!` abort the current thread instead of returning a recoverable error; `todo!` and `unimplemented!` are placeholders that panic at runtime; `dbg!` writes debug output to stderr. None of them belong in shipped paths.

Not banned: every other macro. `vec!`, `format!`, `matches!`, `assert!`, and crate macros stay allowed, and `println!`/`eprintln!` are only `audit.warn_debug_output` warnings. Disabling `ban_dangerous_macros` silences Rust panic-path reporting entirely — there is no warn-level fallback, because the previous audit warning was removed to avoid double-reporting.

Fix: return `Result`/`Option` and handle the failure, model state so the unreachable branch cannot exist (exhaustive `match`, newtypes), finish the placeholder path, and use structured logging or `tracing` instead of `dbg!`.

### `ban_clone` — `.clone()`, `.clone_from()`, `Clone::clone()`

Why: `clone` performs explicit duplication, which can hide deep copies and allocations and usually signals that ownership was not actually designed — the value is copied because the borrow checker was in the way. Rust makes duplication explicit precisely so its cost is visible; Guardian makes you justify or remove it.

Fix: borrow (`&T`) instead of owning, move the value, restructure the function signature, or use `Cow`/indices where shared read access is the real need. `Copy` types are unaffected (they do not call `clone`).

## Warnings (`pass` stays true)

Fix each warning, or be able to explain why it is intentional and bounded.

| Flag | Flags | Why / safer alternative |
|---|---|---|
| `warn_unwrap` | `.unwrap()` | Panics on `None`/`Err`. Handle with `match`, `if let`, `?`, or `unwrap_or`/`ok_or`. |
| `warn_expect` | `.expect()` | Panics like `unwrap`, with a message. Keep only behind a strong, documented invariant. |
| `warn_unwrap_err` | `.unwrap_err()` | Panics on `Ok`. Handle both cases; reserve for tests. |
| `warn_transmute` | `transmute`, `transmute_copy` (incl. `transmute::<...>`) | [`std::mem::transmute`](https://doc.rust-lang.org/stable/std/mem/fn.transmute.html) reinterprets bits as another type; producing an invalid value is undefined behavior, and the std docs call it "incredibly unsafe" and a last resort. Prefer `From`/`TryFrom`, `to_ne_bytes`/`from_ne_bytes`, or `f32::from_bits`-style safe conversions. |
| `warn_static_mut` | `static mut` | A mutable static can be read and written from any thread with no synchronization — a data race. Use `Mutex`, `RwLock`, `OnceLock`/`LazyLock`, or an atomic (`AtomicU32`, …). |
| `warn_raw_pointer` | `*const`, `*mut` | Raw pointers may be null, dangling, unaligned, or aliasing; creating one is safe but dereferencing one requires `unsafe`. Isolate behind a safe abstraction and document the contract. |
| `warn_allow` | `#[allow(...)]`, `#![allow(...)]` | Lint suppression disables a compiler/Clippy check, crate-wide for the `#![...]` form. Keep suppressions narrow and document why each is necessary. |
| `warn_box_leak` | `Box::leak()` | Leaks the box to obtain a `&'static mut`; the allocation is never freed. Acceptable only for genuinely program-lifetime values, with the bound documented. Consider `OnceLock`/`LazyLock`. |

## Interaction with the broad audit pass

The clippy-like broad pass still reports Rust `let _ =` ignored results and `std::mem::forget` unpaired-resource warnings. It no longer reports panic paths, `dbg!`, or clone-in-a-loop for Rust — each of those is reported once, by the bans above, at error severity.

## Known limitations

Matching is heuristic text matching on masked lines, not parsing. Valid constructs with unusual formatting can evade a pattern, including:

- space before the macro invocation, e.g. `panic! (`
- bracket or brace macro invocation, e.g. `todo![]`
- extra internal spacing, e.g. `static  mut`

Conversely, a user-defined method literally named `clone` matches `ban_clone`. Both directions are deliberate trade-offs of the small/fast/portable design; `cargo clippy` remains the right tool for AST-precise Rust linting, and Guardian complements it with cross-language policy enforcement in a single binary and config.

## Examples

```sh
gd analyze samples/rs_bad.rs    # errors: unsafe x2, todo!, .clone(), dbg!, panic! (+ warnings); pass: false
gd analyze samples/rs_clean.rs  # no violations; pass: true
```
