---
icon: lucide/layers
---

# praxis mode

`praxis mode` activates, lists, clears, and inspects **Runtime Modes** —
temporary behavioral overlays layered on top of the active Cognitive
Profile. The command tree lives in
[`internal/cli/mode.go`](https://github.com/michael-duren/praxis/blob/main/internal/cli/mode.go).

Built-in mode presets and user-authored mode files (discovered from the
configured config roots) are merged into a single registry. A user-authored
mode with the same name as a built-in preset **shadows** the preset.

## praxis mode &lt;name&gt;

```text
praxis mode <name>
```

**Description.** Activates the named Runtime Mode and reports the previous
mode (or `none`). The parent `mode` command takes at most one positional
argument; with zero arguments it prints help.

If `<name>` is not registered, the command returns an `unknown mode` error
listing the available mode names.

**Example output:**

```text
$ praxis mode teaching
mode: teaching (was: none)
```

## praxis mode list

```text
praxis mode list [--json]
```

**Description.** Prints every registered Runtime Mode — built-in and
user-authored — sorted by name. The active mode is marked with a leading
`*`.

**Flags.**

| Flag | Purpose |
| --- | --- |
| `--json` | Emit the listing as a JSON array. Fields: `name`, `source`, `file`, `description`, `active`. |

**Example output:**

```text
$ praxis mode list
   NAME       SOURCE   FILE                                          DESCRIPTION
*  teaching   builtin  -                                             Pedagogy-forward overlay
   review     user     /home/you/.config/praxis/modes/review.yaml    Review-focused overlay
   exploring  builtin  -                                             Wide-context exploration
```

## praxis mode clear

```text
praxis mode clear
```

**Description.** Clears the active mode and returns the session to the bare
profile. Prints the cleared mode's name, or `no active mode` when nothing
was active.

**Example output:**

```text
$ praxis mode clear
cleared mode "teaching"
```

## praxis mode active

```text
praxis mode active
```

**Description.** Prints the name of the currently active mode, or
`no active mode`.

**Example output:**

```text
$ praxis mode active
active mode: teaching
```
