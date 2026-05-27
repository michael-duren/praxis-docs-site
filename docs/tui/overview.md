---
icon: lucide/layout-dashboard
---

# TUI overview

The Praxis TUI is a Bubble Tea shell that exposes the active Cognitive
Profile, Runtime Mode overlay, workspace fingerprint, and the live
interaction transcript. It lives in
[`internal/tui/`](https://github.com/michael-duren/praxis/tree/main/internal/tui)
and is wired from `internal/cli/tui.go`.

## Launching

```sh
praxis tui
```

The TUI does **not** launch when you run `praxis` with no arguments —
running `praxis` without a subcommand prints help. Use `praxis tui`
explicitly (or alias it in your shell).

The launch flow:

1. Resolves the workspace fingerprint from the current directory via the
   detector. A failing fingerprint is surfaced as a notice line — the TUI
   still launches.
2. Computes a `runtime.Adaptation` from the fingerprint and seeds the
   effective autonomy contract from it.
3. Resolves the TUI theme (see [Theme](#theme) below).
4. Constructs the model and starts the Bubble Tea program.

**Flags:**

| Flag | Purpose |
| --- | --- |
| `--theme <name>` | Theme preset to use for this run. Bound to the `tui.theme` Viper key — overrides the config file and env var for the session. |

## Layout

The shell renders four regions. Pane focus cycles between the **Sidebar**
and the **Interaction** panel; the **Header** is always-on status and the
**Help** overlay is modal.

```text
┌────────────────────────────────────────────────────────────────────┐
│ Praxis TUI — workspace: praxis · Go · go-application · clean       │  ← Header
├──────────────────────┬─────────────────────────────────────────────┤
│   Sidebar:           │   Interaction:                              │
│ Profile              │  ┌────────────── transcript ─────────────┐  │
│   base/engineer      │  │ you:                                  │  │
│ Mode                 │  │ explain the activate flow             │  │
│   teaching           │  │                                       │  │
│ Workspace            │  │ assistant:                            │  │
│   praxis · Go        │  │ The activate flow resolves…           │  │
│ Adaptation           │  └───────────────────────────────────────┘  │
│   …                  │  ─────────────────────────────────────────  │
│ Autonomy             │  > type a message. Enter to send.           │
│   assisted           │                                             │
└──────────────────────┴─────────────────────────────────────────────┘
  Press q to quit. ? for help. Tab to cycle panes.
```

### Header

A passive, single-line workspace banner above the body. Reads its content
from the shared `wsview.View` so the workspace summary stays consistent
with the sidebar's Workspace block. No keybindings.

### Sidebar

The left-hand pane. Renders, in order:

- **Profile** — the active Cognitive Profile's id.
- **Mode** — the active Runtime Mode overlay, when one is active.
- **Workspace** — repository, language, and project type from the
  fingerprint.
- **Adaptation** — the workspace-derived runtime adaptation.
- **Autonomy** — the effective autonomy contract (autonomy +
  code-generation).

Empty fields and blocks are suppressed so a no-profile / no-mode session
renders cleanly. Has no keybindings of its own — focus moves into it via
Tab so future widgets can hook in.

### Main panel

The right-hand pane. Hosts the **Interaction** subpanel:

- **Transcript** (top) — a scrollable viewport of `you:` / `assistant:` /
  `error:` turns. Streaming responses fold into the in-flight assistant
  message as events arrive; a `(streaming…)` marker is rendered below the
  divider while the stream is open.
- **Divider** — a horizontal rule separating the transcript and input.
- **Input** (bottom) — a `textarea` with the placeholder
  `Type a message. Enter to send. Alt+Enter for newline.`, height 3–10
  rows (auto-grows as you compose).

When the active provider's capabilities advertise reasoning, a collapsible
reasoning view is registered as a decorator and attached to assistant
messages that carry reasoning text.

### Help overlay

A modal overlay that lists every registered keybinding, grouped by section.
Open it with `?`. The overlay is scrollable when the body exceeds the
viewport — see [Keybindings](keybindings.md).

## Theme

Themes are registered presets defined in
[`internal/tui/theme/`](https://github.com/michael-duren/praxis/tree/main/internal/tui/theme).
Built-in names (alphabetical): `dark`, `gruvbox`, `light`, `tokyo-night`.
The default is `dark`.

**Selection precedence** (highest first):

1. The `--theme` flag on `praxis tui`.
2. The `tui.theme` key in the active `praxis.yaml`.
3. The platform default (`dark`).

**Runtime toggle.** Press `t` from any non-input focus to cycle to the
next theme in `theme.Names()` order, wrapping at the end. The cycle is
session-only — it does not write back to `praxis.yaml`. Use `praxis init
user` or hand-edit `tui.theme` to persist a new default.
