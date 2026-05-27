---
icon: lucide/layers-3
---

# Layered composition

Every interaction Praxis mediates is the product of five layers that
combine into a single *effective behavior*. This page walks through how
the layers compose and where each one is implemented.

## The precedence stack

The canonical statement lives in `internal/runtime/overlay.go:49-57` and
`internal/runtime/doc.go`:

> Precedence, highest first: explicit Runtime Mode overlay → explicit
> Cognitive Profile (its autonomy/code_generation declared bounds) →
> familiarity-driven projection within those bounds → workspace-derived
> adaptation defaults. Adaptation never overrides explicit values.

```mermaid
flowchart TB
    Mode["Runtime Mode overlay<br/>(ephemeral)"] --> Profile
    Profile["Effective Cognitive Profile<br/>(extends chain merged)"] --> Pedagogy
    Pedagogy["Familiarity projection<br/>(clamped by profile bounds)"] --> Adaptation
    Adaptation["Workspace adaptation defaults<br/>(fills empty fields only)"] --> Effective["Effective behavior"]

    classDef topwins fill:#444,color:#fff,stroke:#222
    class Mode,Profile topwins
```

Higher layers override lower ones; lower layers fill in only what the
layers above left empty.

## Step-by-step

The orchestration sits in `internal/runtime/`. A single interaction
threads the layers as follows.

### 1. Compose the profile chain

The runtime resolves the active profile through a `profile.Resolver` and
walks its `extends` chain (`internal/profile/compose.go:50-67`). The
walker is depth-first and produces a `Chain` ordered base-first — index
0 is the deepest base layer, the last entry is the profile the caller
named. Cycles, missing layers, and self-references all raise a
`*ComposeError` at this step.

### 2. Merge the chain

`profile.Merge` (`internal/profile/merge.go`) collapses the chain into a
single effective profile. The rules are:

- **Scalars.** Most specific layer wins; empty strings inherit.
- **Lists.** Appended in chain order, de-duplicated by first occurrence.
- **Nested sections (`Behavior`).** Merged per-key, never wholesale.

Validation (`profile.Validate`) is run before *and* after the merge so a
malformed layer cannot poison the result.

### 3. Overlay the active mode

`runtime.ApplyMode` (`internal/runtime/overlay.go:15-32`) layers the
active mode's `behavior` block on top of the merged profile. Fields the
mode sets win; fields it leaves empty fall through. A nil or empty mode
yields a copy of the profile, so clearing the mode returns exactly to
the bare profile.

A Runtime Mode does not chain — it is a single overlay depth applied at
activation time. See [Runtime Modes](runtime-modes.md) for the YAML
shape and CLI surface.

### 4. Layer workspace context

The Workspace Detector (`internal/workspace/`) produces a typed
fingerprint of the launch directory — repository, languages, project
type, signals. The fingerprint is *facts*, not behavior. It enters
composition in two distinct ways:

- **Adaptation defaults.** The rule-driven `Adaptation`
  (`internal/runtime/adapt.go`) contributes recommended tool tags,
  context tags, and `behavior` defaults. Adaptation defaults are
  purely additive — `ApplyAdaptation` fills only fields the layered
  profile and mode left empty.
- **Pedagogy input.** The workspace's topics feed the
  familiarity-to-autonomy projection in step 5.

### 5. Project pedagogy state

`runtime.FamiliarityAutonomyResolver`
(`internal/runtime/autonomy.go:25-45`) reads tracked per-topic
familiarity from the `pedagogy.FamiliarityTracker`, picks the most
conservative entry across the workspace's topics, and runs
`pedagogy.FamiliarityAutonomyPolicy`
(`internal/pedagogy/autonomy_policy.go:23-34`).

The policy maps a tracked familiarity and the relevant slice of the
merged profile's behavior block to an `AutonomyProjection`
(`autonomy`, `code_generation`). Higher familiarity yields more
autonomous behavior; **the profile-declared values act as ceilings the
projection never exceeds**. When no topic is tracked, the projection
returns empty tokens and the static profile behavior governs unchanged.

The result is applied by `ApplyAutonomyProjection`
(`internal/runtime/autonomy.go:59` onward).

### 6. Resolve memory through the active adapter

The renderer (`internal/runtime/render.go`) and the active adapter
(`internal/adapter/`) project the effective behavior onto the file
layout the agent reads. Memory enters through the same path:
`memory.Resolver` (`internal/memory/resolver.go`) composes the
session, project, organizational, and personal scopes into a single
read view governed by `PrecedenceOrder`
(`internal/memory/resolver.go:11-16`).

The renderer emits Markdown for `KindInstructions` and a YAML-ish block
for `KindConfig`; `KindMemory` is the agent's own runtime-maintained
state and is not rewritten by Praxis. A non-nil
`Familiarity` source appends per-topic familiarity directives to the
instructions kind so the agent can calibrate explanation depth
(`internal/runtime/render.go:11-47`).

## Putting it together

`Session.EffectiveProfile` (`internal/runtime/overlay.go:49-77`) is the
single function that runs all five layers and returns the result:

```go
overlaid    := ApplyMode(active.Effective, doc)
projected   := ApplyAutonomyProjection(overlaid, autonomy, ws)
return ApplyAdaptation(projected, adaptation)
```

The call sequence makes the precedence concrete: the mode is overlaid
first, then familiarity projects within the profile's bounds, then
adaptation fills any field still empty.

```mermaid
sequenceDiagram
    participant CLI
    participant Session as runtime.Session
    participant Profile as profile.Compose+Merge
    participant Mode as runtime.ApplyMode
    participant Auto as runtime.ApplyAutonomyProjection
    participant Adapt as runtime.ApplyAdaptation
    participant Render as runtime.DefaultRenderer
    participant Agent as Adapter -> Agent file layout

    CLI->>Session: Activate(profileID)
    Session->>Profile: Compose + Merge
    Profile-->>Session: effective profile

    CLI->>Session: ActivateMode(name)
    Session->>Mode: overlay behavior
    Mode-->>Session: overlaid profile

    Session->>Auto: project familiarity (clamped)
    Auto-->>Session: projected behavior

    Session->>Adapt: fill empty fields from workspace
    Adapt-->>Session: effective behavior

    Session->>Render: render(kind, effective)
    Render->>Agent: write context file(s)
```

## Where each layer's spec lives

| Layer | Implementation | Concept page |
| --- | --- | --- |
| Cognitive Profile + extends chain | `internal/profile/compose.go`, `internal/profile/merge.go` | [Cognitive Profiles](cognitive-profiles.md) |
| Runtime Mode overlay | `internal/runtime/overlay.go:15-32` | [Runtime Modes](runtime-modes.md) |
| Workspace context | `internal/workspace/`, `internal/runtime/adapt.go` | [Workspace](workspace.md) |
| Pedagogy projection | `internal/pedagogy/`, `internal/runtime/autonomy.go` | [Pedagogy](pedagogy.md) |
| Memory resolution | `internal/memory/resolver.go` | [Memory](memory.md) |

!!! tip "The runtime never speaks to the model"
    Every step above happens inside Praxis. The result is written to
    files through an `Adapter` (`internal/adapter/adapter.go`); the
    underlying coding agent reads those files at its own pace. Praxis
    is the composition layer, not the agent.
