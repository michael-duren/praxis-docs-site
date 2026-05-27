---
icon: lucide/settings
---

# Configuration

Praxis is configured through a small set of YAML documents — the global
`praxis.yaml`, per-profile files under `profiles/`, and per-mode files under
`modes/` — layered over built-in defaults and overridable by CLI flags and
environment variables.

The Go structs in `internal/config/config.go` **are** the schema:
`gopkg.in/yaml.v3` decodes in strict mode (`KnownFields`), so an unknown or
misspelled key is rejected at parse time. The JSON Schema at
`config/schema/praxis.schema.json` is advisory — it powers editor tooling
but is not consulted at runtime.

## File locations and precedence

Praxis discovers `praxis.yaml` from a small, predictable search path. The
**file** tier of resolution picks the first match it finds, in this
descending-precedence order (`internal/config/discovery.go:36-46`):

1. `./praxis.yaml` — a project-local config at the repo root.
2. `./.praxis/praxis.yaml` — the project-local config root.
3. `<user-config-root>/praxis.yaml` — the user-global config.

The **user-config-root** itself is resolved
(`internal/config/discovery.go:51-62`) from:

1. `$PRAXIS_CONFIG_DIR`
2. `$XDG_CONFIG_HOME/praxis`
3. `<os.UserConfigDir>/praxis` (Linux: `~/.config/praxis`)

For every individual setting, the highest-precedence source wins
(`internal/cli/config.go:125-134`):

| Tier | Source                                                  |
|------|---------------------------------------------------------|
| 1    | CLI flag (`--log-level`, `--organizational-memory-path`, `--theme`, `--config`) |
| 2    | Environment variable (`PRAXIS_*`)                       |
| 3    | Config-file value (project-local before user-global)    |
| 4    | Built-in default                                        |

Higher rows override lower rows. A `--config <path>` flag short-circuits
discovery and reads that file directly (`internal/cli/config.go:107-109`).

## The `praxis.yaml` file

Every Praxis YAML document carries a top-level `apiVersion` (currently `1`
— see `SchemaVersion`, `internal/config/config.go:17`) and a `kind`. The
global config uses `kind: Config`.

```yaml
# yaml-language-server: $schema=./schema/praxis.schema.json
apiVersion: 1
kind: Config
log-level: info
default-profile: sre-learner
default-mode: teaching
provider: anthropic-api
organizational-memory-path: /home/you/.config/praxis/memory/organizational.yaml
tui:
  theme: dark
plugins:
  paths:
    - /home/you/.config/praxis/plugins
  enabled: []
contexts:
  - name: claude-project
    adapter: claude-code
    root: /home/you/Code/some-project
```

Every field is optional — the runtime falls back to documented defaults
when a key is absent.

## Top-level keys

These are the keys defined on `GlobalConfig` (`internal/config/config.go:159-192`).

| Key                          | Type                | Meaning                                                                                                                                                                                          |
|------------------------------|---------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `apiVersion`                 | int                 | Pins the config format version. Must equal `1`.                                                                                                                                                   |
| `kind`                       | string              | Document type. Must be `Config` (`internal/config/config.go:246`).                                                                                                                                |
| `log-level`                  | string              | Runtime log verbosity. One of `debug`, `info`, `warn`, `error`. Default `info` (`internal/cli/config.go:50`).                                                                                     |
| `default-profile`            | string              | Cognitive Profile ID activated when none is named on the command line (e.g. `sre-learner`, `base/engineer`).                                                                                      |
| `default-mode`               | string              | Runtime Mode activated by default (`teaching`, `review`, or a user-authored mode).                                                                                                                |
| `provider`                   | string              | AI provider Praxis routes prompts to. One of `anthropic-api`, `claude-code`, `codex`, `opencode`, `pi`, `local`.                                                                                  |
| `organizational-memory-path` | string              | Absolute path to the YAML document holding organizational memory (shared across workspaces). Defaults to `<user-config-root>/memory/organizational.yaml` (`internal/cli/config.go:59-65`).        |
| `contexts`                   | list                | Agent-context projection targets — external locations the runtime writes the effective profile to. Each entry has `name`, `adapter`, `root`, and an optional `kinds` filter.                      |
| `tui.theme`                  | string              | Active TUI theme preset. Built-in options: `dark` (default), `light`, `tokyo-night`, `gruvbox`.                                                                                                   |
| `plugins.paths`              | list of strings     | Directories the plugin registry scans for manifests. Each path is the root of a tree where each subdirectory holds one plugin (with a `plugin.yaml` manifest). Empty list disables discovery.    |
| `plugins.enabled`            | list of strings     | Allow-list of plugin IDs the host actually activates. An empty list enables every discovered plugin; an entry that does not match any discovered plugin is reported as a config error.            |

!!! note "Behavior fields live on profiles, not on `praxis.yaml`"
    Settings like `autonomy`, `code_generation`, and the `explanation`
    block are defined on a [Cognitive
    Profile](../concepts/cognitive-profiles.md) (`kind: Profile`), not on
    the global config. The global config only chooses which profile is
    active.

### `contexts` entry shape

Each entry in `contexts:` is a `ContextLocation`
(`internal/config/config.go:227-242`):

| Field     | Type            | Meaning                                                                                                  |
|-----------|-----------------|----------------------------------------------------------------------------------------------------------|
| `name`    | string          | Unique identifier for this location within the config (e.g. `claude-project`).                            |
| `adapter` | string          | Registered adapter name that handles this location (e.g. `memory`, `claude-code`).                        |
| `root`    | string          | Workspace root the adapter writes under. Must exist and be writable.                                      |
| `kinds`   | list of strings | Optional. Restricts projection to a subset of context kinds. Empty means "every kind the adapter supports". |

## Per-directory layout

Both the user-global root and the `./.praxis/` project root use the same
layout (`internal/config/discovery.go:11-23`):

```text
<root>/
├── praxis.yaml          # the kind: Config document
├── profiles/            # one Cognitive Profile per file
│   └── *.yaml
├── modes/               # one Runtime Mode per file
│   └── *.yaml
└── memory/
    └── organizational.yaml   # default org-memory location
```

| File / directory               | Holds                                                                                                              |
|--------------------------------|--------------------------------------------------------------------------------------------------------------------|
| `praxis.yaml`                  | The `kind: Config` document — global runtime settings.                                                              |
| `profiles/*.yaml`              | One `kind: Profile` document per file. Each defines a Cognitive Profile (id, `extends:` chain, `behavior:` block).  |
| `modes/*.yaml`                 | One `kind: Mode` document per file. Each defines a Runtime Mode — a temporary behavioural overlay.                  |
| `praxis-pkg.yaml`              | Marketplace package manifest — a `praxis-pkg.yaml` envelope around one or more profiles, modes, or plugins ready to install elsewhere (`internal/marketplace/manifest.go:25`). |

Project-local `./.praxis/profiles/*.yaml` and `./.praxis/modes/*.yaml`
files **shadow** the user-global file of the same id/name, so per-project
overrides live with the code.

## Environment variables

All of these are read directly by the runtime; each is grep-verifiable in
the package noted in the right-hand column.

| Variable                          | What it does                                                                                          | Defined at                                            |
|-----------------------------------|-------------------------------------------------------------------------------------------------------|-------------------------------------------------------|
| `PRAXIS_CONFIG_DIR`               | Overrides the user config root. Used by both discovery and the `init` subtree.                         | `internal/config/discovery.go:26`, `internal/cli/initcmd/initcmd.go:21` |
| `PRAXIS_PERSONAL_MEMORY_PATH`     | Overrides the personal-memory file path (`<user-config-root>/personal-memory.yaml` by default).        | `internal/memory/personal.go:30`                      |
| `PRAXIS_ORGANIZATIONAL-MEMORY-PATH` | Overrides `organizational-memory-path`. Uppercased Viper key — note the literal dashes.               | Bound via `OrganizationalMemoryConfigKey` (`internal/cli/config.go:25`) |
| `PRAXIS_LOG-LEVEL`                | Overrides `log-level`. Uppercased Viper key — note the literal dash.                                  | Bound via Viper `AutomaticEnv` (`internal/cli/config.go:96`) |
| `PRAXIS_TUI.THEME`                | Overrides `tui.theme`. Uppercased Viper key — note the literal dot.                                   | `TUIThemeConfigKey` (`internal/cli/config.go:30`)     |
| `ANTHROPIC_API_KEY`               | Credential for `anthropic-api` and `claude-code` providers.                                            | `internal/cli/initcmd/user.go:147`                    |
| `OPENAI_API_KEY`                  | Credential for `codex` and `opencode` providers.                                                       | `internal/cli/initcmd/user.go:149`                    |
| `PI_API_KEY`                      | Credential for the `pi` provider.                                                                      | `internal/cli/initcmd/user.go:151`                    |
| `PI_AGENT_FILE`                   | Optional override for the Pi adapter's agent-file path.                                                | `internal/provider/pi/pi.go:22`                       |

!!! warning "Viper does not translate `_` to `-` or `.` in env vars"
    The CLI does **not** install an `EnvKeyReplacer`, so a config key
    like `log-level` is read from `PRAXIS_LOG-LEVEL` (with a literal
    dash) — not `PRAXIS_LOG_LEVEL`. Same with `tui.theme` →
    `PRAXIS_TUI.THEME` (with a literal dot). This is consistent with how
    the README documents these variables.

## See also

- [Cognitive Profiles](../concepts/cognitive-profiles.md) — authoring
  `kind: Profile` documents and the `extends:` composition rules.
- [Runtime Modes](../concepts/runtime-modes.md) — authoring `kind: Mode`
  overlays.
- [Configuration reference](../reference/configuration.md) — the full
  schema, every accepted value, and the validation error catalogue.
