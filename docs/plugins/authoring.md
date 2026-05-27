---
icon: lucide/code
---

# Authoring a plugin

This page walks through both supported plugin kinds end-to-end: directory
layout, `plugin.yaml`, the implementation skeleton, and how to install the
plugin during development. Each example is ground-truth: the same code lives
under [`examples/`](https://github.com/michael-duren/praxis/tree/main/examples)
and is exercised by `examples_test.go`.

## Common shape

Every plugin is a directory with a `plugin.yaml` at its root
(`internal/plugin/registry.go:14-15`). The host scans directories listed
under `plugins.paths` in `praxis.yaml`:

```yaml title="praxis.yaml"
plugins:
  paths:
    - ./plugins                 # directory of plugin subdirectories
    - /home/me/.praxis/plugins  # extra discovery root
  enabled:
    - praxis-example/bun-detector
    - praxis-example/socratic-prompt
```

Each entry in `plugins.paths` is a tree of plugin subdirectories — one
subdirectory per plugin. The `enabled` list is the activation allow-list; an
empty list activates every discovered plugin
(`internal/config/config.go:198-208`).

!!! note "Workspace-local plugins"
    `plugins.paths` is resolved relative to the config file, so a project-
    local `./plugins` directory in a workspace's `praxis.yaml` works the
    same way as an absolute path in the user `praxis.yaml`.

## Example 1: workspace-detector plugin

A workspace detector recognises a project shape from the files at the
workspace root and contributes a typed signal the runtime adapter can act
on. The detector below fires when it finds `bun.lockb` and reports an
application-shaped project. Source:
[`examples/plugin-workspace-detector/`](https://github.com/michael-duren/praxis/tree/main/examples/plugin-workspace-detector).

### Directory layout

```text
plugin-workspace-detector/
├── plugin.yaml
└── bun.go
```

### Manifest

```yaml title="plugin.yaml"
apiVersion: 1
kind: Plugin

plugin:
  id: praxis-example/bun-detector
  kind: workspace-detector
  version: 0.1.0
  description: Recognises a Bun project by the presence of bun.lockb at the workspace root.

capabilities:
  - workspace.read

entrypoint: bun.go
```

`workspace.read` is mandatory for a detector — the manager refuses to
register a detector whose policy does not include it
(`internal/plugin/wsdetector/detector.go:62-67`).

### Implementation

```go title="bun.go"
package bundetector

import (
    "errors"

    "github.com/michael-duren/praxis/internal/plugin"
    "github.com/michael-duren/praxis/internal/plugin/wsdetector"
    "github.com/michael-duren/praxis/internal/workspace"
)

const (
    DetectorID = "praxis-example/bun-detector"
    markerFile = "bun.lockb"
)

func New() wsdetector.Detector {
    return wsdetector.DetectorFunc(detect)
}

func detect(h wsdetector.Host) (wsdetector.Result, error) {
    if _, err := h.ReadFile(markerFile); err != nil {
        // Surface real sandbox violations; treat a plain "missing" as no
        // signal so the detector stays composable.
        if errors.Is(err, plugin.ErrCapabilityDenied) ||
            errors.Is(err, wsdetector.ErrWorkspaceEscape) {
            return wsdetector.Result{}, err
        }
        return wsdetector.Result{}, nil
    }
    return wsdetector.Result{
        ProjectType: workspace.ProjectTypeApplication,
        Reasons:     []string{"bun.lockb present at workspace root"},
        Topics:      []string{"bun"},
        Confidence:  0.85,
    }, nil
}
```

### How the host invokes it

The host pairs the detector with its manifest and resolved capability
policy, then calls `Manager.Detect(workspaceRoot)`
(`internal/plugin/wsdetector/detector.go:172-191`):

```go
m, _ := plugin.LoadManifest("plugin.yaml")
policy, _ := plugin.NewPolicy(m, nil)

manager := wsdetector.NewManager()
_ = manager.Register(wsdetector.Registration{
    Manifest: m,
    Policy:   policy,
    Detector: bundetector.New(),
})

outcomes := manager.Detect("/path/to/workspace")
for _, o := range outcomes {
    if o.Err != nil {
        log.Printf("%s: %v", o.PluginID, o.Err)
        continue
    }
    if !o.Result.IsEmpty() {
        // merge o.Result into the workspace signal pile
    }
}
```

Each detector runs inside `plugin.Recover`, so a panic surfaces as
`plugin.ErrPluginPanicked` rather than crashing the pass.

!!! warning "Stay read-only"
    `wsdetector.Detector.Detect` is contracted to be read-only and
    side-effect free. The only side effect the host tolerates is the
    `Result` returned. Detectors that write to the workspace, mutate
    process state, or perform network I/O violate the contract.

## Example 2: pedagogy-module plugin

A pedagogy module contributes to the explanation produced by the Pedagogy
Engine: it can override the depth, append reasoning or detail text, or
attach annotations a renderer surfaces. The example below appends a Socratic
follow-up question. Source:
[`examples/plugin-pedagogy/`](https://github.com/michael-duren/praxis/tree/main/examples/plugin-pedagogy).

### Directory layout

```text
plugin-pedagogy/
├── plugin.yaml
└── socratic.go
```

### Manifest

```yaml title="plugin.yaml"
apiVersion: 1
kind: Plugin

plugin:
  id: praxis-example/socratic-prompt
  kind: pedagogy-module
  version: 0.1.0
  description: Appends a Socratic prompt to explanations, as an annotation.

capabilities:
  - pedagogy.emit

entrypoint: socratic.go
```

`pedagogy.emit` is required to call `Host.EmitAnnotation`; without it the
call returns `plugin.ErrCapabilityDenied` and the engine drops the
contribution.

### Implementation

```go title="socratic.go"
package socratic

import (
    "context"

    "github.com/michael-duren/praxis/internal/pedagogy"
    "github.com/michael-duren/praxis/internal/pedagogy/modules"
)

const ModuleID = "praxis-example/socratic-prompt"

func New() modules.Module {
    return modules.ModuleFunc{
        PluginID: ModuleID,
        Fn:       contribute,
    }
}

func contribute(_ context.Context, host modules.Host, req pedagogy.Request) (modules.Contribution, error) {
    if err := host.EmitAnnotation(prompt(req.Concept.Label)); err != nil {
        return modules.Contribution{}, err
    }
    // The engine drains buffered annotations from the host on its own —
    // returning the zero Contribution is correct here.
    return modules.Contribution{}, nil
}

func prompt(label string) string {
    if label == "" {
        return "What is the smallest experiment that would prove this idea wrong?"
    }
    return "What is the smallest experiment that would prove your understanding of " + label + " wrong?"
}
```

### How the host invokes it

The Pedagogy Engine wraps the inner engine with `modules.Engine`. Each
request, the engine calls `Registry.Active(selector)` to filter modules by
the active Cognitive Profile and Runtime Mode, then runs each module behind
`plugin.Recover`. A module's annotations are drained from its host and
merged into the explanation
(`internal/pedagogy/modules/engine.go:54-107`):

```go
reg := modules.NewRegistry()
_ = reg.Register(modules.Registration{
    Module:   socratic.New(),
    Manifest: manifest, // for capability gating
})

engine := modules.NewEngine(innerEngine, reg, func(ctx context.Context, _ pedagogy.Request) modules.Selector {
    return modules.Selector{
        ProfileID: session.ActiveID(),
        Mode:      session.ActiveMode(),
    }
})

exp, err := engine.Explain(ctx, request)
```

The `Contribution` struct lists every channel a module can influence
(`internal/pedagogy/modules/module.go:37-53`):

- `DepthOverride` — replace the engine's chosen depth.
- `AppendReasoning` — concatenate text onto `Explanation.Reasoning`.
- `AppendDetail` — concatenate text onto `Explanation.Detail`.
- `Annotations` — free-form attributions a renderer surfaces; the engine
  labels each with the module's ID.

## TypeScript plugins

A plugin can also ship as a Node subprocess. The Go core spawns Node and
talks newline-delimited JSON; the TS side registers handlers in a table the
host dispatches against. See
[`interop/typescript/src/host.ts`](https://github.com/michael-duren/praxis/blob/main/interop/typescript/src/host.ts)
for the runnable host loop, and
[`examples/profile-typescript/`](https://github.com/michael-duren/praxis/tree/main/examples/profile-typescript)
for a working TS interop project (with a `tsconfig.json` and a `dist/`
output ready to be invoked as a child process).

The handler shape (`interop/typescript/src/sample.ts`):

```ts
export type Handler = (params: unknown) => unknown;

export const handlers: Record<string, Handler> = {
  echo: (params) => params,
  ping: () => ({ pong: true, runtime: "node" }),
};
```

The same capability model applies to a TS plugin: it can only reach host
facilities its manifest declared, surfaced through the kind-specific Host
interface on the Go side. The TS subprocess never gets ambient filesystem
or network access.

## Installing during development

1. Place the plugin directory under a path you can name in `plugins.paths`.
2. Add the path to your user or workspace `praxis.yaml`.
3. (Optional) Add the plugin id to `plugins.enabled` to make activation
   explicit; an empty list activates everything discovered.
4. Run `praxis workspace` or invoke the relevant subsystem — the plugin is
   discovered, loaded, and either active or `failed` with an error you can
   see in the registry.

!!! note "Iterating"
    Discovery is idempotent: a plugin id already in the registry is left
    alone on re-scan, so a running plugin is not replaced mid-flight. To
    pick up a manifest edit, unload the plugin (or restart the host) and
    re-discover.
