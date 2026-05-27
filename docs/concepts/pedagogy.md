---
icon: lucide/graduation-cap
---

# Pedagogy

The Pedagogy Engine (`internal/pedagogy`) drives adaptive explanations,
competency tracking, and abstraction tuning. It selects an explanation
depth for a given concept against the active profile and an optional
competency signal, then produces a structured `Explanation` that the
TUI, the runtime, and AI provider adapters can render.

## Depth selection

The engine exposes a `Depth` scale
(`internal/pedagogy/depth.go:10-22`) — `none`, `brief`, `standard`,
`detailed`, `exhaustive` — that matches the tokens accepted by a
profile's `behavior.explanation` block. `DepthUnspecified` is the zero
value and means "the caller has no opinion".

`DefaultEngine.resolveDepth`
(`internal/pedagogy/engine.go:138-158`) walks the following precedence
chain:

1. **Request override.** A caller-supplied `req.Override` always wins.
2. **Known-concept depth.** If a competency signal reports the concept
   as already known, the engine uses `Behavior.KnownConceptDepth` from
   the active profile (the `behavior.explanation.known_concept_depth`
   field), falling back to the engine's own `FallbackKnown`
   (`DepthBrief`).
3. **Default depth.** Otherwise the engine uses
   `Behavior.DefaultDepth` (the `default_depth` field), falling back to
   `FallbackDefault` (`DepthStandard`).

The runtime feeds the engine via `BehaviorFromProfile`
(`internal/pedagogy/engine.go:21-29`), which distills the
`Explanation` block of a merged profile into the engine's narrower
`Behavior` type. The merged profile is the authoritative source — all
layered merging happens before the engine sees anything.

The third field — `behavior.explanation.min_depth` — is the floor the
familiarity-to-depth projection is allowed to project, even when tracked
familiarity would otherwise drive the depth lower. Empty leaves the
policy unclamped (`internal/profile/profile.go:52-56`).

## Familiarity tracking

`pedagogy.FamiliarityTracker`
(`internal/pedagogy/familiarity.go:22-41`) is an in-memory store of
per-topic familiarity:

```go
type Familiarity struct {
    TopicID   string
    Label     string
    Level     Depth      // reuses the engine depth scale
    UpdatedAt time.Time
}
```

Higher familiarity yields a *lower* explanation depth — Praxis says less
when the user already knows the topic. The tracker is safe for
concurrent use and supports change subscriptions
(`OnChange`) so the runtime can re-render projected context when
familiarity shifts.

Persistence lives in personal memory: the same tracker state surfaces
across every workspace because the file backing it is the personal
memory document (see [Memory](memory.md)). The persistence wiring is in
`internal/pedagogy/familiarity_persistence.go`.

### CLI

`praxis familiarity` exposes three subcommands
(`internal/cli/familiarity.go`):

```text
praxis familiarity list                # show every tracked topic
praxis familiarity set <topic> <level> # record familiarity for a topic
praxis familiarity remove <topic>      # forget a topic
```

`<level>` is one of the depth tokens (`brief`, `standard`, etc.).

## Familiarity → autonomy projection

`pedagogy.FamiliarityAutonomyPolicy`
(`internal/pedagogy/autonomy_policy.go:23-34`) maps a tracked
familiarity and the relevant slice of a merged profile's behavior block
to an `AutonomyProjection` (autonomy + code-generation tokens). Higher
familiarity yields more autonomous behavior; the profile-declared
values act as ceilings the projection never exceeds.

The runtime wires this through `FamiliarityAutonomyResolver`
(`internal/runtime/autonomy.go:25-45`), which:

- Reads tracked familiarity from the `FamiliarityTracker`.
- Picks the most conservative entry across the workspace's topics.
- Applies the policy with the static profile behavior as the ceiling.

When no topic is tracked, the resolver returns empty tokens and the
static profile behavior governs unchanged.

## Pedagogy-module plugins

Pedagogy modules are the plugin extension point on the engine. A module
is a plugin manifest with `kind: PedagogyModule` and the
`pedagogy.emit` capability (`internal/plugin/manifest.go:64-66`):

```yaml
capabilities:
  - pedagogy.emit
```

The host registry binds modules through `internal/pedagogy/modules/`.
The `Module` interface
(`internal/pedagogy/modules/module.go:21-32`) is:

```go
type Module interface {
    ID() string
    Contribute(ctx context.Context, host Host, req pedagogy.Request) (Contribution, error)
}
```

A module returns a `Contribution`
(`internal/pedagogy/modules/module.go:34-53`) with optional fields:

| Field | Effect |
| --- | --- |
| `DepthOverride` | When set to a known depth, replaces the depth the inner engine selected. The strongest contribution. |
| `AppendReasoning` | Appended to `Explanation.Reasoning` with a blank-line separator. |
| `AppendDetail` | Appended to `Explanation.Detail` with a blank-line separator. |
| `Annotations` | Free-form attributions a renderer can surface. Each entry is labelled with the contributing module's ID by the engine. |

Returning the zero value means "no opinion" and the engine proceeds
unchanged.

!!! warning "Failure isolation"
    Any error a `Module.Contribute` returns is treated like a panic for
    isolation purposes — the engine drops the contribution and
    continues. A misbehaving module cannot break the explanation
    pipeline.

The capability gate enforces the boundary. A pedagogy module that does
not declare `pedagogy.emit` is rejected at manifest validation; the
plugin sandbox refuses to surface engine state to a module that did not
ask for it (`internal/plugin/manifest.go:49-89`).
