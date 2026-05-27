---
icon: lucide/terminal
---

# CLI overview

`praxis` is the entry point to every Praxis surface — the interactive TUI,
configuration generators, profile/mode activation, workspace inspection,
package management, and per-topic familiarity tracking. The command tree is
built in [`internal/cli/root.go`](https://github.com/michael-duren/praxis/blob/main/internal/cli/root.go);
each subcommand has its own page below.

## Subcommands

| Name | Purpose | Page |
| --- | --- | --- |
| `praxis init` | Generate user or workspace `praxis.yaml` interactively. | [init](init.md) |
| `praxis tui` | Launch the terminal UI. | [TUI overview](../tui/overview.md) |
| `praxis profile` | List, activate, export, install, or uninstall Cognitive Profiles. | [profile](profile.md) |
| `praxis mode` | Activate, list, clear, or inspect Runtime Modes. | [mode](mode.md) |
| `praxis workspace` | Inspect the auto-detected workspace context. | [workspace](workspace.md) |
| `praxis module` | Install and manage domain expertise modules. | [module](module.md) |
| `praxis familiarity` | Inspect and update per-topic familiarity. | [familiarity](familiarity.md) |
| `praxis version` | Print the binary's build metadata. | — |

Running `praxis` with no subcommand prints the help block. Running `praxis`
with no arguments does **not** launch the TUI — use `praxis tui` (or wire it
into a shell alias). The TUI shares its configuration with the rest of the
CLI; see [TUI overview](../tui/overview.md).

## Persistent flags

These flags are inherited by every subcommand. They are defined on the root
command in `internal/cli/root.go:58-65`.

| Flag | Purpose |
| --- | --- |
| `--config <path>` | Load a specific `praxis.yaml` instead of the default search chain. |
| `--log-level <level>` | Set log verbosity. Accepted: `debug`, `info`, `warn`, `error`. |
| `--organizational-memory-path <path>` | Override the organizational memory YAML path. |
| `--version` | Print the build report (version, commit, date, Go version) and exit. |
| `--help` / `-h` | Print help for the command. |

The `--config` flag is read by the root `PersistentPreRunE` hook before any
subcommand runs. The other two flags are bound to Viper, so they outrank the
config file and environment variables for the same key.

## Help

```text
$ praxis --help
Praxis is a terminal-native AI cognitive runtime for adaptive, composable, context-aware AI workflows.

Usage:
  praxis [command]

Available Commands:
  familiarity Inspect and update per-topic user familiarity
  help        Help about any command
  init        Generate Praxis configuration interactively
  mode        Activate, clear, or inspect Runtime Modes
  module      Install and manage domain expertise modules
  profile     Inspect, activate, share, and install Cognitive Profiles
  tui         Launch the Praxis terminal UI
  version     Print the praxis version and exit
  workspace   Inspect the detected workspace context

Flags:
      --config string                       path to a praxis config file
  -h, --help                                help for praxis
      --log-level string                    log verbosity (debug, info, warn, error)
      --organizational-memory-path string   path to the organizational memory YAML file
  -v, --version                             version for praxis
```

## Build info

`praxis version` (and `praxis --version`) prints a four-line block with the
version, commit, build date, and Go toolchain — the same template used by
both surfaces:

```text
$ praxis version
praxis 0.1.0
commit:  e4789a2…
built:   2026-05-12T18:24:11Z
go:      go1.26.3
```

Local builds without a tag have `unknown` for commit and date.
