# CLI Reference

```text
gd analyze <file> [--json] [--raw-json] [--config path]
gd batch <file> <file> [...] [--json] [--raw-json] [--config path]
gd folder <dir> [--json] [--raw-json] [--config path]
gd audit <dir> [--run-proofs] [--proof-report path] [--score-threshold n] [--json] [--raw-json] [--config path]
```

- `analyze` — one file. `batch` — an explicit file list, each resolved against its own config/overrides. `folder` — every scannable file under a directory (honors `scan.extensions` and `scan.ignored_dirs`). `audit` — folder scan plus category summaries, a deterministic 0–100 health score, and proof status.
- `--json` keeps human-readable colored output on a terminal and emits JSON when piped; `--raw-json` always emits JSON.
- `--config path` selects a config file instead of discovery (see [[Configuration]]).
- `audit --run-proofs` additionally executes the explicit argv arrays in the config's `proof:` section (timeout and output capped). Without it, audit is static only.

## JSON output

Single-file results report `file_path`, `language`, `line_count`, `error_count`, `warn_count`, `pass` (`false` iff any violation has `severity: "error"`), and `violations` with `line`, `column`, `end_line`, `rule`, `severity`, `message`, and `excerpt`. Batch/folder results wrap per-file results with aggregate counts. Audit adds `score`, category penalties, `proof_status`, proof evidence, and the static payload under `static`.

## C ABI

`libguardian` (`include/guardian.h`) mirrors the CLI and returns owned JSON strings; release them with `guardian_free_string`:

```c
char *guardian_analyze_file_json(const char *file_path, const char *config_path, int severity_filter);
char *guardian_analyze_folder_json(const char *folder_path, const char *config_path, int severity_filter);
char *guardian_analyze_source_json(const char *file_path, const char *source, const char *config_path, int severity_filter);
char *guardian_audit_folder_json(const char *folder_path, const char *config_path, int score_threshold);
void guardian_free_string(char *value);
```

Severity filters: `GUARDIAN_SEVERITY_ALL`, `GUARDIAN_SEVERITY_ERRORS_ONLY`, `GUARDIAN_SEVERITY_WARNINGS_ONLY`, `GUARDIAN_SEVERITY_CLEAR_ERRORS`. The audit ABI is static/report-only; proof command execution is CLI-only.

The Zig root module exposes the same surface as `analyzeSourceJson`, `analyzeFileJson`, `analyzeBatchJson`, `analyzeFolderJson`, and `auditFolderJson`.

## Checks that run on every language

Beyond per-language type safety (see [[Rust Rules]] for Rust), every scan includes: nesting depth, cyclomatic complexity, cohesion limits (imports, functions per file, function length), design rules (too many arguments/fields, hidden and temporal coupling, boolean state machines, ambiguous lifecycle ownership), broad runtime-risk heuristics (ignored errors, risky conversions, unpaired resources/locks, `eval`/`exec`, dynamic SQL, debug output), and formatting (line length, tabs/spaces, indent style, trailing whitespace).
