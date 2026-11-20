# Configuration

## Discovery

Guardian looks for `guardian.config.yaml` by walking up from the target path. If no config is found near the target, it falls back to a packaged config next to the executable. Legacy `guardian.config.json` remains readable. Pass `--config <path>` to use a specific file.

The loader rejects unknown fields: a typo or a renamed key fails the load with `error.UnknownField` instead of being silently ignored. Fields with defaults may be omitted — the Rust flags below all default to `true`.

## Rust section

```yaml
rust:
  ban_unsafe: true            # error: any `unsafe`
  ban_dangerous_macros: true  # error: panic! / unreachable! / todo! / unimplemented! / dbg!
  ban_clone: true             # error: .clone() / .clone_from() / Clone::clone()
  warn_unwrap: true           # warn: .unwrap()
  warn_expect: true           # warn: .expect()
  warn_unwrap_err: true       # warn: .unwrap_err()
  warn_transmute: true        # warn: transmute / transmute_copy
  warn_static_mut: true       # warn: static mut
  warn_raw_pointer: true      # warn: *const / *mut
  warn_allow: true            # warn: #[allow(...)] / #![allow(...)]
  warn_box_leak: true         # warn: Box::leak()
  extra_banned_patterns: []   # additional per-language text patterns, checked after masking
```

See [[Rust Rules]] for what each flag catches and why.

## Other key sections

```yaml
limits:
  max_nesting: 3
  cyclomatic_complexity_warn: 6
  cyclomatic_complexity_error: 8
  max_imports: 15
  max_functions_per_file: 16
  max_function_lines: 80
  max_function_arguments: 3
  max_type_fields: 12
scan:
  extensions: [".go", ".ts", ".tsx", ".py", ".rs", ".zig"]
  ignored_dirs: [".git", ".zig-cache", "zig-out", "node_modules", "vendor", "dist", "build", "__pycache__"]
audit:
  warn_ignored_errors: true
  warn_unpaired_resources: true
  warn_eval: true
  score_threshold: 70
```

Folder scans honor `scan.extensions` and `scan.ignored_dirs`. Zig, Go, TypeScript, and Python rule sections follow the same shape as `rust:` (boolean `warn_*`/`ban_*` flags plus `extra_banned_patterns`); the shipped `guardian.config.yaml` lists every field.

## Per-path overrides

Overrides apply a partial config patch to matching files. They can match on `path_prefixes`, `path_suffixes`, `path_contains`, `extensions`, and detected `roles` (`test`, `fixture`, `sample`, `generated`). Later overrides win, and batch/folder scans resolve overrides per file.

Typical Rust use: keep the bans everywhere, but relax one for a reviewed boundary. For example, an FFI crate directory keeps every warning but is allowed `unsafe` under review, and tests are allowed `clone`:

```yaml
overrides:
  - path_contains: ["/ffi/"]
    rust:
      ban_unsafe: false
  - roles: ["test"]
    rust:
      ban_clone: false
```

(The exact override envelope matches the shipped config schema; override patches accept the same field names as the main sections, all optional.)

## Proof commands (`gd audit`)

`gd audit` never executes commands unless `--run-proofs` is passed, and then only runs explicit argv arrays from the `proof:` section, with per-command `timeout_ms` and `max_output_bytes` caps. The C ABI audit API is static/report-only; command execution is a CLI-only boundary.
