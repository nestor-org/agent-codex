# Nestor Agent Codex (`nestor-org/agent-codex`)

`nestor-org/agent-codex` is Nestor's public Rust fork of [`openai/codex`](https://github.com/openai/codex), serving as the out-of-process agent execution runtime supervised by Nestor's Go host (`internal/codexhost`).

## Role & Integration Contract

- **Binary target**: `nestor-agent-codex` (built from `codex-rs/app-server` with `--listen stdio://`).
- **Transport**: Newline-delimited JSON messages over `stdio` without a `"jsonrpc": "2.0"` field (`initialize` → `initialized` → `thread/start` → `turn/start` / `turn/steer` / `turn/interrupt`).
- **Zero-exposure model gateway**: Nestor starts a loopback-only OpenAI Responses API proxy (`http://127.0.0.1:<port>/v1/responses`) authenticated by a random bearer token (`NESTOR_CODEX_LOOPBACK_TOKEN`). Upstream provider API keys stay inside Nestor's `internal/vault` and never enter the `nestor-agent-codex` process.
- **Security isolation**:
  - **Default isolated threads**: Nestor's `Main Agent` and domain `subagents` start with `isolatedDynamicTools: true`, `ephemeral: true`, `environments: []`, explicit `baseInstructions` and `developerInstructions`, and only Nestor-declared dynamic tools (`item/tool/call`). Host shell and filesystem tools are omitted.
  - **Opt-in coding sandbox**: Subagents with `enable_local_sandbox: true` start with `isolatedDynamicTools: false`, `cwd: <workspace_root>`, `sandbox: "workspace-write"`, and `approvalPolicy: "on-request"`, routing `item/commandExecution/requestApproval` and `item/fileChange/requestApproval` requests back to the Nestor host.

## Build

```bash
cd codex-rs
CARGO_PROFILE_RELEASE_LTO=off CARGO_PROFILE_RELEASE_CODEGEN_UNITS=16 CARGO_PROFILE_RELEASE_OPT_LEVEL=2 \
  cargo build --release -p codex-app-server --bin nestor-agent-codex
```

The resulting binary is installed at `bin/nestor-agent-codex` (or referenced via `NESTOR_CODEX_BIN`).

## Upstream Sync Policy

Track `openai/codex` via the `upstream` remote (`https://github.com/openai/codex.git`), keeping Nestor-specific deltas minimal and localized to `codex-rs/app-server/Cargo.toml`, `codex-rs/rust-toolchain.toml`, and Nestor documentation so rebases remain straightforward.
