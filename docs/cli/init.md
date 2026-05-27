---
icon: lucide/file-plus
---

# praxis init

`praxis init` is the configuration generator. It is a [`huh`](https://github.com/charmbracelet/huh)-driven
form flow — not part of the persistent TUI shell — that writes a
`praxis.yaml` to either the **user config root** or a **project-local
`.praxis/`** directory.

The command lives in [`internal/cli/initcmd/`](https://github.com/michael-duren/praxis/tree/main/internal/cli/initcmd).
Two subcommands share the same persistent flags:

| Flag | Purpose |
| --- | --- |
| `--force` | Overwrite an existing destination file. The default refuses to clobber. |
| `--config-dir <path>` | Override the destination directory. Also honored via the `$PRAXIS_CONFIG_DIR` env var; the flag wins over the env var. |

!!! note
    Both subcommands run `Args: cobra.NoArgs`. Positional arguments are
    rejected — every choice is collected by the form.

## praxis init user

```text
praxis init user [--force] [--config-dir <path>]
```

**Description.** Writes the **user-scoped** `praxis.yaml` to the user config
root: `$PRAXIS_CONFIG_DIR` if set, then `--config-dir` if passed, otherwise
the platform default (`$XDG_CONFIG_HOME/praxis` → `~/.config/praxis`).
Creates the directory if it does not exist.

The form collects four answers and a confirm:

1. **Default profile** — one of the built-in preset IDs, or "skip (no
   default profile)".
2. **AI provider** — picked from the canonical list (`anthropic-api`,
   `claude-code`, `codex`, `local`, `opencode`, `pi`).
3. **Autonomy preference** — `assisted`, `supervised`, or `autonomous`.
4. **TUI theme** — one of the registered theme presets
   (`dark`, `gruvbox`, `light`, `tokyo-night`).
5. **Confirm** — yes/no write prompt.

After confirmation the file is materialized via `config.Emit`. The summary
also prints the environment variable the chosen provider expects
(`ANTHROPIC_API_KEY`, `OPENAI_API_KEY`, `PI_API_KEY`, etc.).

**Example output:**

```text
$ praxis init user
Profile:   base/engineer
Provider:  claude-code
Autonomy:  assisted
Theme:     dark

Will write: /home/you/.config/praxis/praxis.yaml

After this, export the API key for claude-code:
  export ANTHROPIC_API_KEY=<your-key>

[confirm form]
wrote /home/you/.config/praxis/praxis.yaml
```

**Side effects.**

- Creates the user config directory (`0o755`) if missing.
- Writes `praxis.yaml` containing `apiVersion`, `kind: Config`,
  `defaultProfile`, and `tui.theme`.
- Refuses to overwrite an existing `praxis.yaml` unless `--force` is set.

## praxis init workspace

```text
praxis init workspace [--force] [--config-dir <path>]
```

**Description.** Writes a **project-local** `praxis.yaml` to
`./.praxis/praxis.yaml` in the current working directory. `--config-dir`
overrides the **workspace root** (not the user config root): the file lands
at `<config-dir>/.praxis/praxis.yaml`.

Before the form runs, the Workspace Detector fingerprints the directory and
the form pre-selects a sensible profile (Go → `base/engineer`, Python →
`base/learner`, etc.). The form collects three answers and a confirm:

1. **Profile overlay** — the profile layered on top of the user-global
   default in this workspace, or "skip — use user default".
2. **Default runtime mode** — built-in preset modes plus any user-defined
   modes discovered in the standard config locations. "none" leaves the
   user default in charge.
3. **Project-pinned provider** — overrides the user-global provider for
   this project. "use user default" skips the pin.
4. **Confirm** — yes/no write prompt.

If detection is inconclusive, the summary appends a `"Workspace detection
was inconclusive; using defaults."` line.

**Example output:**

```text
$ praxis init workspace
Detected: /home/you/Code/praxis · Go · go-application
Profile overlay:   base/engineer
Default mode:      teaching
Pinned provider:   (none — use user default)

Will write: /home/you/Code/praxis/.praxis/praxis.yaml

[confirm form]
wrote /home/you/Code/praxis/.praxis/praxis.yaml
```

**Side effects.**

- Creates `<workspace>/.praxis/` (`0o755`) if missing.
- Writes `praxis.yaml` containing `apiVersion`, `kind: Config`,
  `defaultProfile`, `defaultMode`, and `provider`.
- Refuses to overwrite an existing `praxis.yaml` unless `--force` is set.
- Does **not** walk upward looking for a parent's `.praxis/` directory —
  the workspace root is always the current directory (or the
  `--config-dir` override).
