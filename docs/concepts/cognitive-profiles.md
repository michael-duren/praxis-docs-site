---
icon: lucide/user-cog
---

# Cognitive Profiles

A Cognitive Profile is the long-lived behavioral contract between you and
the underlying coding agent. It declares autonomy, code-generation rules,
and explanation depth in plain YAML. The Profile Engine
(`internal/profile`) parses, validates, composes the `extends` chain, and
merges the result into a single effective profile the runtime hands to the
agent.

## What a profile is

A profile is a YAML document with `kind: Profile`. The Go struct in
`internal/profile/profile.go:7-20` is the schema — strict-mode YAML
decoding rejects unknown keys.

```yaml
apiVersion: 1
kind: Profile

profile:
  id: sre-learner
  description: An SRE who is still learning the platform and wants to be taught.

extends:
  - base/learner
  - org/target
  - domain/fastly

behavior:
  autonomy: assisted
  code_generation: suggest_only
  explanation:
    default_depth: detailed
    known_concept_depth: brief
    min_depth: brief
```

This example ships as a built-in preset
(`internal/profile/presets/data/sre-learner.yaml`).

## Identity block

`profile.id` is the unique identifier; `profile.description` is an
optional human-facing summary (`internal/profile/profile.go:22-28`). IDs
may be namespaced with `/` — `base/engineer`, `org/target`, and
`domain/fastly` are all valid.

## Behavior block

The `behavior` block carries every field a profile contributes
(`internal/profile/profile.go:30-57`). Every field is optional at parse
time; semantic checks live in `Validate`
(`internal/profile/validate.go`).

| Field | Accepted values | Source |
| --- | --- | --- |
| `behavior.autonomy` | `assisted`, `supervised`, `autonomous` | `internal/profile/validate.go:18-23, 45` |
| `behavior.code_generation` | `suggest_only`, `apply`, `disabled` | `internal/profile/validate.go:25-30, 46` |
| `behavior.explanation.default_depth` | `none`, `brief`, `standard`, `detailed`, `exhaustive` | `internal/profile/validate.go:36-53` |
| `behavior.explanation.known_concept_depth` | same depth scale | same |
| `behavior.explanation.min_depth` | same depth scale | same — "the lowest depth the familiarity-to-depth policy is allowed to project" (`internal/profile/profile.go:52-56`) |

`min_depth` is a clamp the Pedagogy Engine respects when familiarity would
otherwise push the depth below it. Leaving it empty leaves the policy
unclamped.

## The `extends` chain

`extends` lists profile IDs this profile layers on top of, in
**lowest-precedence-first** order (`internal/profile/profile.go:14-17`).
Ordering is load-bearing.

The composition algorithm (`profile.Compose`,
`internal/profile/compose.go:50-67`) walks the chain depth-first,
producing an ordered `Chain` whose layers are base-first: index 0 is the
deepest base layer and the last entry is the profile the caller composed
from.

`profile.Merge` (`internal/profile/merge.go`) then collapses the chain
into a single effective profile using three rules:

- **Scalars.** Most specific layer wins. An empty string is treated as
  "not set" and leaves the inherited value in place.
- **Lists.** Appended in chain order, de-duplicated, first-occurrence
  position preserved.
- **Nested sections (Behavior).** Merged per-key — never replaced
  wholesale. An earlier layer's `code_generation` survives if no later
  layer sets it.

Cycles, missing layers, and self-references are all rejected at compose
time and surface as a `*ComposeError`
(`internal/profile/compose.go:82-129`).

!!! tip "Convention for layered ids"
    The built-in presets demonstrate a three-tier convention:
    `base/*` for personas, `org/*` for team conventions, `domain/*` for
    problem-area overlays. A top-level profile then composes them
    base-first. The runtime does not enforce this naming — it is just the
    pattern the presets ship with.

## Where profiles come from

The runtime discovers profiles through a `profile.Resolver`. The
production wiring uses an overlay resolver
(`internal/profile/presets/presets.go`) — user-supplied profiles
shadow built-in presets when the IDs match.

The lookup order, highest precedence first:

1. **Workspace.** A `praxis.yaml` and a `.praxis/profiles/` directory in
   the current working directory or its `.praxis` subdirectory
   (`internal/config/discovery.go:36-46`).
2. **User.** `$PRAXIS_CONFIG_DIR`, then `$XDG_CONFIG_HOME/praxis`, then
   `<os.UserConfigDir>/praxis` — typically
   `~/.config/praxis/profiles/` (`internal/config/discovery.go:48-62`).
3. **Built-in presets.** Embedded in the binary
   (`internal/profile/presets/presets.go`).

A user profile with the same `profile.id` as a preset transparently
shadows the preset.

!!! note "Installed marketplace profiles"
    Profiles installed via the marketplace also live under the user
    config root and are picked up by the same `DirResolver` scan. See
    [Marketplace](../marketplace/overview.md) for the install path.

## Built-in presets

The presets shipped in `internal/profile/presets/data/`:

| ID | Role |
| --- | --- |
| `base/engineer` | Foundation defaults for an engineer persona. |
| `base/learner` | Foundation defaults for a learner persona — the agent teaches, not just acts. |
| `org/target` | Example organizational overlay (replace with your own in user config). |
| `domain/fastly` | Example domain overlay for edge-compute work. |
| `sre-learner` | Worked top-level preset showing the full `base/ → org/ → domain/` layering. |

`praxis profile list` enumerates them at runtime.

## Worked example

Given the `sre-learner` profile above, with these layers on disk:

```yaml
# base/learner
behavior:
  autonomy: supervised
  code_generation: suggest_only
  explanation:
    default_depth: detailed
```

```yaml
# org/target
behavior:
  code_generation: disabled
```

```yaml
# domain/fastly
behavior:
  explanation:
    known_concept_depth: brief
```

The merge walks the chain base-first
(`base/learner` → `org/target` → `domain/fastly` → `sre-learner`) and
applies "latest non-empty wins" per scalar field, yielding:

```yaml
behavior:
  autonomy: assisted             # sre-learner overrode supervised
  code_generation: suggest_only  # sre-learner overrode disabled
  explanation:
    default_depth: detailed       # inherited from base/learner
    known_concept_depth: brief    # inherited from domain/fastly
```

Mode overlays and pedagogy projection sit on top of this effective
profile — see [Layered composition](layered-composition.md).
