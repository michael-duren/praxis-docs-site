---
icon: lucide/keyboard
---

# Keybindings

Every keybinding the TUI advertises is registered with the shell's
`KeyRegistry` in [`internal/tui/keys.go`](https://github.com/michael-duren/praxis/blob/main/internal/tui/keys.go),
and the help overlay (`?`) renders the same list at runtime. The groups
below mirror the registry's `Register("Global", …)` /
`Register("Interaction", …)` calls.

## Global

Registered in `internal/tui/tui.go:189-197`. Always available, except where
noted (the input area swallows printable keys when focused — see
[Interaction panel](#interaction-panel)).

| Key | Action |
| --- | --- |
| `q` | Quit (suppressed while the input area is focused). |
| `ctrl+c` | Quit. Always fires, including while the input is focused. |
| `esc` | Quit, or close the help overlay, or leave the input area when it's focused. |
| `?` | Toggle the help overlay. |
| `t` | Cycle to the next registered theme (session-only). |
| `tab` | Focus the next pane (Sidebar → Main → …). |
| `shift+tab` | Focus the previous pane. |

!!! note
    `t` and `?` remain active even when the input has focus — every other
    key is forwarded to the textarea so typing `q` in the middle of a
    message can't quit Praxis.

## Help overlay

Handled by `Model.handleHelpKey` in `internal/tui/tui.go:326-341`. The
overlay swallows the keyboard while open — keys that aren't listed are
silently consumed.

| Key | Action |
| --- | --- |
| `j` / `down` | Scroll down one line. |
| `k` / `up` | Scroll up one line. |
| `g` | Scroll to the top. |
| `?` | Close the overlay. |
| `esc` | Close the overlay. |

## Interaction panel

Registered in `internal/tui/interaction/panel.go:227-240` and handled by
`Panel.handleKey` / `Panel.handleInputKey`. The reasoning toggles are
advertised only when the active provider's capabilities claim reasoning.

### Transcript focus (input not focused)

| Key | Action |
| --- | --- |
| `i` | Focus the input area (textarea). |
| `j` | Scroll the transcript down one line. |
| `k` | Scroll the transcript up one line. |
| `g` | Scroll to the top of the transcript. |
| `G` | Scroll to the bottom of the transcript. |
| `r` | Toggle the current message's reasoning view *(reasoning-capable providers only)*. |
| `R` | Toggle every message's reasoning view *(reasoning-capable providers only)*. |
| `ctrl+r` | Toggle the current message's reasoning view. Always available — fires even when the input is focused. |
| `ctrl+shift+r` | Toggle every message's reasoning view. Always available. |

### Input focused

| Key | Action |
| --- | --- |
| `enter` | Send the buffered message. |
| `alt+enter` | Insert a newline in the textarea instead of sending. |
| `esc` | Blur the input area (return to transcript focus). |
| *any other printable key* | Inserted into the textarea. |

!!! tip "Sending while a response is in flight"
    `enter` is rejected with an inline error (`a response is still
    streaming; wait for it to finish`) while the panel is streaming. Wait
    for the `(streaming…)` marker to disappear before pressing `enter`
    again.
