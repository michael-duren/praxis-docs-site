---
icon: lucide/plug
---

# Providers

A **provider** is Praxis's adapter to one underlying AI coding agent or model
backend — Anthropic's API, the Claude Code CLI, OpenAI's Codex CLI, opencode,
Pi, a local OpenAI-compatible inference server. Praxis writes its projected
context files through an [adapter](#adapters), hands the agent a prompt, and
streams the reply back through the provider boundary.

!!! note "Praxis is not the agent loop"
    Tool calling, MCP routing, and the agent loop itself are the underlying
    agent's responsibility. The provider never surfaces tool calls — see
    [`internal/provider/provider.go`](https://github.com/michael-duren/praxis/blob/main/internal/provider/provider.go).
    A "supports tools" capability is intentionally absent for the same reason.

Providers are stateless per call: every [`Send`](#the-provider-interface)
receives the full `Interaction`. Long-lived agent sessions are keyed off
`Interaction.SessionID` when the underlying agent supports session affinity.

## The Provider interface

The contract every adapter satisfies lives in `internal/provider/provider.go`:

```go
type Provider interface {
    Name() string
    Capabilities() Capabilities
    Send(ctx context.Context, in Interaction) (Response, error)
    Close() error
}
```

Optional behaviour is declared through `Capabilities`, never through extra
methods — callers query the descriptor and dispatch:

| Capability       | Meaning                                                                       |
| ---------------- | ----------------------------------------------------------------------------- |
| `Streaming`      | `Response.Next` delivers events incrementally instead of one buffered chunk.  |
| `Reasoning`      | The provider surfaces an agent's reasoning trace as `EventKindReasoning`.     |
| `LocalExecution` | The interaction never leaves the user's machine.                              |

A provider returns a `Response` stream the caller iterates with `Next` until
`EventKindDone`. Failures are translated into a provider-neutral `*Error`
(`ErrorKindAuth`, `ErrorKindRateLimit`, `ErrorKindContextWindow`, …) so
callers above the boundary never sniff a concrete provider type.

## Selecting a provider

`praxis.yaml` pins the active provider with the top-level `provider:` key:

```yaml
apiVersion: 1
kind: Config
provider: claude-code
```

The string must match the ID a built-in provider registers under (see the
table below). A provider's per-instance settings — model id, credential env,
options — are carried by the `provider.Config` struct in
[`internal/provider/config.go`](https://github.com/michael-duren/praxis/blob/main/internal/provider/config.go):

```go
type Config struct {
    Name          string            `yaml:"name"`
    Model         string            `yaml:"model,omitempty"`
    CredentialEnv string            `yaml:"credential_env,omitempty"`
    Options       map[string]string `yaml:"options,omitempty"`
}
```

The credential itself is never stored — only the name of the environment
variable that holds it — so secrets stay out of files Praxis writes. The env
var is read on every `Send`, so rotating a key never requires a restart.

## Built-in providers

| ID              | Backend                                | Credential env (typical)   | Notes                                                                                          |
| --------------- | -------------------------------------- | -------------------------- | ---------------------------------------------------------------------------------------------- |
| `anthropic-api` | Anthropic Messages API                 | `ANTHROPIC_API_KEY`        | Default model `claude-sonnet-4-5`. Streaming + reasoning.                                      |
| `claude-code`   | Anthropic Claude Code CLI subprocess   | `ANTHROPIC_API_KEY`        | Wraps the `claude` binary on `$PATH`; streaming + thinking.                                    |
| `codex`         | OpenAI Codex CLI subprocess            | (managed by `codex` CLI)   | Wraps the `codex` binary; auth lives in `~/.codex/config.toml`.                                |
| `opencode`      | opencode CLI subprocess                | (managed by `opencode` CLI) | Wraps the `opencode` binary; auth lives in `~/.config/opencode/`.                              |
| `pi`            | Pi coding-agent subprocess             | optional (e.g. `PI_API_KEY`) | `credential_env` is optional — most Pi installs auth themselves.                               |
| `local`         | OpenAI-compatible local server         | optional (bearer token)    | `options.endpoint` required (Ollama, llama.cpp, LM Studio). Sets `LocalExecution`.             |
| `stub`          | In-process test stub                   | —                          | Development only — returns canned text for tests.                                              |

### `anthropic-api`

Source: [`internal/provider/anthropic/anthropic.go`](https://github.com/michael-duren/praxis/blob/main/internal/provider/anthropic/anthropic.go).

Talks to `https://api.anthropic.com/v1/messages` directly. `credential_env`
is **required** at config time; the env var is read on every `Send`, so
rotating the key never requires a restart.

```yaml
# provider.Config shape
name: anthropic-api
model: claude-sonnet-4-5
credential_env: ANTHROPIC_API_KEY
```

### `claude-code`

Source: [`internal/provider/claudecode/claudecode.go`](https://github.com/michael-duren/praxis/blob/main/internal/provider/claudecode/claudecode.go).

Runs the Anthropic Claude Code CLI as a subprocess and parses its
`stream-json` output. The binary defaults to `claude` on `$PATH`; override
with `options.binary`.

```yaml
name: claude-code
credential_env: ANTHROPIC_API_KEY
options:
  binary: claude
```

### `codex`

Source: [`internal/provider/codex/codex.go`](https://github.com/michael-duren/praxis/blob/main/internal/provider/codex/codex.go).

Wraps the OpenAI `codex` CLI. The CLI owns its own auth at
`~/.codex/config.toml`; Praxis does not pass a credential env. Project-level
context is read from `AGENTS.md` and `.codex/`.

### `opencode`

Source: [`internal/provider/opencode/opencode.go`](https://github.com/michael-duren/praxis/blob/main/internal/provider/opencode/opencode.go).

Wraps the `opencode` CLI. Auth and config live under
`~/.config/opencode/opencode.json`; project context is read from `AGENTS.md`
and `.opencode/`.

### `pi`

Source: [`internal/provider/pi/pi.go`](https://github.com/michael-duren/praxis/blob/main/internal/provider/pi/pi.go).

Drives the Pi coding-agent CLI as a subprocess. `credential_env` is optional
— most Pi installs handle auth themselves. The agent-context file is passed
to Pi through the `PI_AGENT_FILE` env var. Capability flags `streaming` and
`reasoning` default to true.

### `local`

Source: [`internal/provider/local/local.go`](https://github.com/michael-duren/praxis/blob/main/internal/provider/local/local.go).

For a user-hosted OpenAI-compatible chat-completions server (Ollama,
llama.cpp, LM Studio, …). `options.endpoint` and `model` are both required.
`credential_env`, if set, is sent as a bearer token. `Capabilities.LocalExecution`
is `true`.

```yaml
name: local
model: llama3.1:8b-instruct
options:
  endpoint: http://localhost:11434/v1/chat/completions
  stream: "true"
  timeout_ms: "60000"
```

### `stub`

Source: [`internal/provider/stub/stub.go`](https://github.com/michael-duren/praxis/blob/main/internal/provider/stub/stub.go).
Test scaffold used by the provider conformance suite. Not for end-user
configurations.

## Adapters

A **provider** moves bytes to and from an agent; an **adapter** decides where
that agent's context files live on disk. The two are separate concerns and
separate packages.

`Adapter` (`internal/adapter/adapter.go`) maps agent-neutral
[`ContextKind`](https://github.com/michael-duren/praxis/blob/main/internal/adapter/adapter.go)
values onto each agent's filename convention:

| Kind             | Role                                                          |
| ---------------- | ------------------------------------------------------------- |
| `KindInstructions` | Durable, human-authored guidance — a `CLAUDE.md` / `AGENTS.md`. |
| `KindMemory`       | Accumulated, machine-maintained state.                          |
| `KindConfig`       | Structured tuning the agent reads.                              |

Two implementations ship today:

- **Filesystem** — [`internal/adapter/fs.go`](https://github.com/michael-duren/praxis/blob/main/internal/adapter/fs.go).
  Writes through to the agent's real file paths. `Name()` returns `"fs"` (or
  the adapter's configured agent name when one is set).
- **In-memory** — [`internal/adapter/memory.go`](https://github.com/michael-duren/praxis/blob/main/internal/adapter/memory.go).
  Used in tests and for the conformance suite. `Name()` returns `"memory"`.

### `ReloadMode`

After Praxis writes new context, the adapter declares how its agent picks the
change up:

| Mode              | What it means                                                                 |
| ----------------- | ----------------------------------------------------------------------------- |
| `ReloadNone`      | Agent reads context live; no signal needed.                                   |
| `ReloadOnPrompt`  | Agent re-reads context at the start of the next prompt.                       |
| `ReloadOnRestart` | `Adapter.Reload` returns `ErrRestartRequired` — Praxis prompts the user.      |

!!! tip
    `kinds:` on a `contexts:` entry restricts the projection to a subset of
    the adapter's supported kinds — e.g. write only `instructions` to a
    `claude-code` location while keeping `memory` in-memory.
