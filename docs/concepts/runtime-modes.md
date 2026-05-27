---
icon: lucide/toggle-right
---

# Runtime Modes

A Runtime Mode is a short-lived behavioral overlay applied on top of the
active Cognitive Profile. A mode supplies only the behavior fields it
wants to change; everything else falls through to the profile. Modes are
the answer to "I want the agent to behave differently for the next few
minutes" without rewriting the profile.

## What a mode is

A mode is a YAML document with `kind: Mode`. The Go struct in
`internal/mode/mode.go:7-20` is the schema.

```yaml
apiVersion: 1
kind: Mode

name: review
description: Read-only review overlay — the agent never writes to disk.

behavior:
  code_generation: disabled
```

This example ships as a built-in preset
(`internal/mode/presets/data/review.yaml`).

The fields are:

| Field | Required | Notes |
| --- | --- | --- |
| `apiVersion` | yes | Must equal the current schema version. |
| `kind` | yes | Always `Mode`. |
| `name` | yes | Unique identifier — used by `praxis mode <name>`. |
| `description` | no | Human-facing summary. |
| `behavior` | yes | Overlay block; must set at least one field. |

The `behavior` block reuses `profile.Behavior`
(`internal/mode/mode.go:17-19`), so its accepted values are exactly the
same — `autonomy`, `code_generation`, and the `explanation` sub-block.
A mode that sets nothing is a no-op overlay and rejected by `Validate`
(`internal/mode/mode.go:22-29`).

## How a mode differs from a profile

| | Cognitive Profile | Runtime Mode |
| --- | --- | --- |
| YAML kind | `Profile` | `Mode` |
| Identity field | `profile.id` | `name` |
| Composition | `extends` chain merged base-first | Single overlay, no chaining |
| Lifetime | Persistent — selected on activation, kept across sessions | Ephemeral — activated for the current session, cleared on demand |
| Acts as | Behavioral contract | Behavioral override |

A profile is the long-lived contract; a mode is the temporary adjustment.
A profile composes through `extends` and `Merge`
(`internal/profile/compose.go`, `internal/profile/merge.go`); a mode is
applied at a single depth by `ApplyMode`
(`internal/runtime/overlay.go:15-32`):

```go
// ApplyMode returns the effective runtime behavior as a fresh profile with
// m's behavior overlaid on top of p. Fields the mode sets win; fields it
// leaves empty fall through to p. A nil or empty mode yields a copy of p,
// so clearing the mode returns exactly to the bare profile.
func ApplyMode(p *profile.Profile, m *mode.Mode) *profile.Profile
```

The overlay never mutates either input and is deterministic for a given
`(profile, mode)` pair.

## Activation

The runtime tracks the active mode on the live `Session`. The two
operations are:

- `runtime.ActivateMode(s, registry, name)` — records the named mode as
  active. Returns `*ModeActivationError` (wrapping `ErrUnknownMode`) when
  the registry does not know `name`, or `ErrModeWithoutProfile` when no
  profile is active yet — a Runtime Mode is an overlay on top of a
  profile, never a substitute (`internal/runtime/mode.go:131-157`).
- `runtime.ClearMode(s)` — clears the active mode and returns to the bare
  profile (`internal/runtime/mode.go:159-167`).

A `ModeChangeHook` is invoked synchronously after the active mode
changes, including when it is cleared
(`internal/runtime/mode.go:27-30`).

## CLI

The CLI surface mirrors the runtime API:

```text
praxis mode <name>     # activate the named mode
praxis mode clear      # clear the active mode (return to the bare profile)
praxis mode list       # list discovered modes (built-in + user-authored)
```

Activation persists across sessions until you clear it. A mode that
fails to resolve leaves the previously active mode untouched
(`internal/runtime/mode.go:111-117`).

## Built-in modes

The presets shipped in `internal/mode/presets/data/`:

| Name | Behavior overlay |
| --- | --- |
| `review` | `code_generation: disabled` — the agent reasons and proposes but never writes. |
| `teaching` | `autonomy: assisted` + `code_generation: suggest_only` — Praxis pauses at every step and shows code instead of writing it. |

User-authored modes override built-in presets when the names match — the
overlay resolver consults the user directories first
(`internal/mode/discovery.go`).

## Where the overlay sits in the precedence stack

A mode is the highest-precedence layer below explicit user input.
`internal/runtime/overlay.go:49-57` documents the full chain:

> Precedence, highest first: explicit Runtime Mode overlay → explicit
> Cognitive Profile (its autonomy/code_generation declared bounds) →
> familiarity-driven projection within those bounds → workspace-derived
> adaptation defaults. Adaptation never overrides explicit values.

See [Layered composition](layered-composition.md) for the full picture.
