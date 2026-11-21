# MCP (Muse)

Since **v0.4.0**, Guardian ships an MCP server in the same `gd` binary. In v0.3.0 and earlier there was no MCP surface — `gd mcp` failed with usage output — so upgrade first.

## How Muse connects to MCP servers

Muse manages MCP servers with `muse mcp`:

- `muse mcp add <name> -- <command> [args]...` registers a **stdio** server (user settings by default; `--project` writes `.mcp.json` in the repository instead).
- `muse mcp add <name> --url <URL>` registers a streamable-HTTP server.
- `muse mcp list`, `muse mcp get <name>`, and `muse mcp remove <name>` inspect and remove registrations.

Guardian uses the stdio form: Muse launches `gd mcp`, sends newline-delimited JSON-RPC 2.0 (`initialize`, `tools/list`, `tools/call`, `ping`), and closes stdin to stop it. No port, daemon, plugin bundle, or marketplace entry is involved.

## Setup

Download the v0.4.0 release archive from the [releases page](https://github.com/million-in/guardian/releases), put `bin/gd` on your `PATH` (or use its absolute path), then:

```sh
muse mcp add guardian -- gd mcp
muse mcp list   # shows "guardian"
```

From a source build: `zig build -Doptimize=ReleaseFast`, then `muse mcp add guardian -- "$PWD/zig-out/bin/gd" mcp`.

Then ask Muse to use it, for example: "Use guardian_analyze on src/main.rs" or "Run guardian_audit on this repo and explain the score."

## Tools

| Tool | Arguments | Returns |
|---|---|---|
| `guardian_analyze` | `path`, optional `config_path` | Single-file JSON report (same as `gd analyze --raw-json`) |
| `guardian_analyze_source` | `path` (extension selects language), `source`, optional `config_path` | Report for source text not on disk |
| `guardian_batch` | `paths[]`, optional `config_path` | Aggregate report for several files |
| `guardian_folder` | `path`, optional `config_path` | Aggregate report for a directory |
| `guardian_audit` | `path`, optional `config_path`, `score_threshold` | Audit JSON with 0-100 score and categories |

Notes:

- Tool results are MCP text content blocks containing Guardian's JSON; errors return `isError: true` with the error name.
- Paths are resolved relative to the working directory Muse launched the server from. Prefer absolute paths.
- `guardian_audit` over MCP is static-only: unlike `gd audit --run-proofs`, it never executes proof commands.
- Config discovery matches the CLI: `guardian.config.yaml` is found by walking up from the target path unless `config_path` is given.

## Manual smoke test

```sh
printf '%s\n' \
  '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{}}' \
  '{"jsonrpc":"2.0","id":2,"method":"tools/list"}' \
  | gd mcp
```

Expect `serverInfo.name == "guardian"` and five tools in the second response.

## Removing

```sh
muse mcp remove guardian
```
