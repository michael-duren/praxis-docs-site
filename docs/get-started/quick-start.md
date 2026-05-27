---
icon: lucide/rocket
---

# Quick start

From `praxis version` to a running TUI in three steps.

## 1. Run the init flow

```sh
praxis init user
```

`praxis init user` walks you through a Bubble Tea form: pick a default
Cognitive Profile, the AI provider Praxis should route prompts to, an
autonomy level, and a theme. The result is written as `praxis.yaml` under
your user config directory (`$PRAXIS_CONFIG_DIR`, else
`$XDG_CONFIG_HOME/praxis`, else `~/.config/praxis` —
`internal/config/discovery.go:51`).

!!! tip "Project-local overrides"
    Run `praxis init workspace` inside a repository to layer a
    project-local `praxis.yaml` on top of the user-global one.
    Per-project overrides (a stricter autonomy contract, a different
    default profile) then live with the code.

## 2. Export the provider credential

Each provider reads its credential from a specific environment variable.
`praxis init user` writes the right `credential_env` into your config; you
just need to export the matching key.

| Provider id     | Environment variable | Notes                                                  |
|-----------------|----------------------|--------------------------------------------------------|
| `anthropic-api` | `ANTHROPIC_API_KEY`  | Direct calls to Anthropic's Messages API.              |
| `claude-code`   | `ANTHROPIC_API_KEY`  | Drives the `claude` CLI as a subprocess.               |
| `codex`         | `OPENAI_API_KEY`     | Drives the `codex` CLI as a subprocess.                |
| `opencode`      | `OPENAI_API_KEY`     | Drives the `opencode` CLI as a subprocess.             |
| `pi`            | `PI_API_KEY`         | Drives the `pi` CLI as a subprocess.                   |
| `local`         | _(none required)_    | Targets a local OpenAI-compatible HTTP endpoint.       |

For example, after picking `anthropic-api`:

```sh
export ANTHROPIC_API_KEY=sk-...
```

The mapping above is the single source of truth used by the init form
(`internal/cli/initcmd/user.go:144-156`).

!!! note "When does Praxis check the credential?"
    Provider factories deliberately do **not** verify the credential when
    Praxis starts (`internal/provider/registry.go:14-18`). Rotating an env
    var should not require restarting the runtime — the credential is
    resolved on the first `Send` to the provider.

## 3. Launch the TUI

```sh
praxis
```

The bare `praxis` command starts the Bubble Tea TUI. The header shows the
detected workspace (repo, branch, primary languages); the sidebar shows the
active Cognitive Profile, any Runtime Mode overlay, and the resolved
autonomy contract; the main panel is a scrollable transcript over an
editable input area.

Press `?` for the help overlay, `t` to cycle themes, `q` (or `ctrl+c`) to
quit.

## Next steps

- Read [Architecture](../concepts/architecture.md) for the six-component
  picture of how Profiles, Modes, Memory, Workspace, Pedagogy, and
  Providers fit together.
- Read [Cognitive Profiles](../concepts/cognitive-profiles.md) to learn
  the central abstraction — what a profile is, how `extends:` layers
  compose, and how to author your own.
- Browse the [CLI overview](../cli/overview.md) for the full subcommand
  surface (`praxis profile …`, `praxis mode …`, `praxis workspace
  inspect`, `praxis familiarity …`).
- Read the [Configuration guide](configuration.md) for the full
  `praxis.yaml` schema and the file-discovery / precedence rules.
