# Guardian Wiki

Guardian is a fast, dependency-light static-analysis engine written in Zig. It enforces engineering discipline across **Go, TypeScript, Python, Rust, and Zig** through three public surfaces:

- `gd` — the standalone CLI (`analyze`, `batch`, `folder`, `audit`)
- `gd mcp` — the MCP server over stdio (since v0.4.0; see [[MCP]])
- `libguardian` + `include/guardian.h` — the C ABI library for host applications

## Pages

- [[Getting Started]] — build, install from a release archive, run your first scan
- [[MCP]] — connect Guardian to Muse as an MCP server
- [[CLI Reference]] — every `gd` command, flag, and output format
- [[Configuration]] — `guardian.config.yaml`, discovery, and per-path overrides
- [[Rust Rules]] — the Rust bans and warnings, with rationale linked to the stable Rust documentation
- [[Migration Guide]] — upgrading to v0.3.0, including the breaking Rust config rename
- [[Releases]] — versioning, how releases are built, and archive contents

## Current release

**v0.4.0** — MCP server (`gd mcp`) for Muse; see [[MCP]]. Previous: **v0.3.0** — Rust rules expanded: `unsafe`, dangerous macros, and clone are banned at error severity, with new warnings for `transmute`, `static mut`, raw pointers, `#[allow(...)]` suppressions, `Box::leak`, and `unwrap_err`. See [[Migration Guide]] before upgrading from v0.2.x; the Rust config keys were renamed and old keys fail to load.

Release archives are published on the [GitHub releases page](https://github.com/million-in/guardian/releases) for Linux and macOS.

## How Guardian analyzes code

Language support is heuristic and source-text based, with no Tree-sitter, LSP, or compiler dependency: mask comments and strings (keeping line/column positions stable), build a lightweight symbol model, then run focused analyzers for nesting, cyclomatic complexity, type-safety footguns, cohesion, design smells, runtime-risk heuristics, and formatting. That keeps Guardian small, fast, and portable — at the documented cost that unusual formatting of a flagged construct can slip past a text pattern.
