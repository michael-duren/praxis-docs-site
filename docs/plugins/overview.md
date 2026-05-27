---
icon: lucide/puzzle
---

# Plugins overview

Plugins are the extension surface for the Praxis host runtime: small,
manifest-described units of code that opt into a narrow allow-list of host
facilities and extend one specific subsystem. The host owns the lifecycle,
the capability gate, and the failure boundary; the plugin owns one well-typed
contract.

The kind-agnostic contract — the manifest schema, the registry, the
lifecycle state machine, and the sandbox primitives — lives in
[`internal/plugin/`](https://github.com/michael-duren/praxis/tree/main/internal/plugin).
Each kind-specific runtime ([`wsdetector`](https://github.com/michael-duren/praxis/tree/main/internal/plugin/wsdetector),
[`pedagogy/modules`](https://github.com/michael-duren/praxis/tree/main/internal/pedagogy/modules))
layers its own `Host` interface and dispatch on top.

## Supported kinds

Two kinds are accepted today (see `internal/plugin/manifest.go:27-44`):

| Kind | Extends | Host runtime |
| --- | --- | --- |
| `workspace-detector` | The Workspace Detector — recognises project types, languages, frameworks. | `internal/plugin/wsdetector` |
| `pedagogy-module` | The Pedagogy Engine — contributes depth hints, annotations, teaching strategies. | `internal/pedagogy/modules` |

A manifest with any other `plugin.kind` is rejected at parse time.

## Capabilities

Capabilities are a strict allow-list. A plugin can only reach a host facility
it declared under `capabilities:` in its manifest; everything else
(filesystem, network, environment, other plugins' state) is unreachable.
Unknown capability names are rejected at validation time, so a typo cannot
silently grant access (`internal/plugin/manifest.go:54-89`).

| Capability | What it grants |
| --- | --- |
| `workspace.read` | Read files under the active workspace root via the kind-specific host. |
| `workspace.write` | Write files under the active workspace root. Does **not** imply `workspace.read`. |
| `profile.read` | Read the active Cognitive Profile and its effective behavior. |
| `pedagogy.emit` | Emit pedagogy events (depth hints, teaching annotations) to the Pedagogy Engine. |
| `workspace.signal` | Emit workspace-classification signals to the Workspace Detector. |

Every privileged host call is wrapped in `plugin.Guard` (`internal/plugin/sandbox.go:90`).
A call without the matching capability returns
`plugin.ErrCapabilityDenied` rather than executing.

## Plugin manifest

Every plugin ships a `plugin.yaml` at the root of its directory
(`internal/plugin/registry.go:14-15`). The schema is decoded in strict mode
— an unknown field is a parse error.

```yaml
apiVersion: 1
kind: Plugin

plugin:
  id: praxis-example/bun-detector       # required, lowercase, optionally namespaced
  kind: workspace-detector              # required, one of the supported kinds
  version: 0.1.0                        # required, semver-shaped
  description: Recognises a Bun project by the presence of bun.lockb.

capabilities:                           # optional; empty means "fully isolated"
  - workspace.read

entrypoint: bun.go                      # required, plugin-relative file or registered name
```

The fields above mirror the Go struct in `internal/plugin/manifest.go:95-122`
exactly. `plugin.id` follows a `[a-z0-9-]+(/[a-z0-9-]+)*` pattern;
`plugin.version` must be `MAJOR.MINOR.PATCH` optionally with a pre-release
suffix.

!!! note "Discovery"
    The host scans every directory listed under `plugins.paths` in
    `praxis.yaml` (`internal/config/config.go:198-208`). Each path is treated
    as a tree of plugin subdirectories; the subdirectory that contains a
    `plugin.yaml` is one plugin. Per-manifest parse failures do not abort
    discovery — the failing entry is registered with its `LoadError` set so
    the user can see what went wrong.

## Lifecycle

Every plugin moves through the same six-state machine
(`internal/plugin/lifecycle.go`). Transitions are forward-only; a failure in
any non-terminal state moves the plugin to `failed`, from which the only
legal next step is `unloaded`.

```mermaid
stateDiagram-v2
    [*] --> discovered
    discovered --> loaded
    loaded --> configured
    configured --> active
    active --> unloaded
    discovered --> failed
    loaded --> failed
    configured --> failed
    active --> failed
    failed --> unloaded
    unloaded --> [*]
```

| State | Meaning |
| --- | --- |
| `discovered` | Manifest found and parsed; no plugin code has run. |
| `loaded` | Runtime resolved the binary/script against the manifest; capabilities not yet bound. |
| `configured` | Capability policy applied and configuration values bound; ready to start. |
| `active` | Plugin is running and answering host calls. |
| `unloaded` | Plugin has been torn down; the registry entry remains so the user can see why it left. |
| `failed` | A transition or runtime call failed. Terminal — only `unloaded` is reachable next. |

A panic, error, or timeout inside a plugin call crosses the host boundary as
a typed error via `plugin.Recover` (`internal/plugin/sandbox.go:106-113`).
The core runtime never aborts on a plugin panic; the registry marks the
plugin `failed` and keeps serving the others.

## Host boundary

Each kind has its own `Host` interface. The host is built once, with the
capability policy already bound — plugin code cannot widen the set at
runtime.

The kind-agnostic base (`internal/plugin/sandbox.go:30-40`):

```go
type Host interface {
    ID() string
    Capabilities() []Capability
    Has(c Capability) bool
}
```

### Workspace detector

`wsdetector.Host` extends the base with a read-only view of the workspace
root, gated behind `workspace.read` (`internal/plugin/wsdetector/host.go:28-43`):

```go
type Host interface {
    plugin.Host
    WorkspaceRoot() string
    ReadFile(relPath string) ([]byte, error)
    ReadDir(relPath string) ([]string, error)
}
```

`ReadFile` and `ReadDir` reject any path that resolves outside the workspace
root with `wsdetector.ErrWorkspaceEscape`, and they refuse calls when
`workspace.read` was not declared.

A detector implements `Detector.Detect(Host) (Result, error)`
(`internal/plugin/wsdetector/detector.go:20-25`). The manager refuses to
register a detector whose policy does not include `workspace.read` — a
detector without read access cannot produce a signal.

### Pedagogy module

`modules.Host` extends the base with a capability-gated annotation channel
(`internal/pedagogy/modules/module.go:89-96`):

```go
type Host interface {
    plugin.Host
    EmitAnnotation(text string) error
}
```

`EmitAnnotation` is gated behind `pedagogy.emit`; the engine drains buffered
annotations into the contribution it merges back into the explanation.

A module implements `Module.Contribute(ctx, host, req) (Contribution, error)`
(`internal/pedagogy/modules/module.go:21-32`). A module may override the
explanation depth, append text to the reasoning or detail blocks, or attach
annotations. The engine isolates failures — a module that panics or returns
an error is dropped from this request and the remaining modules continue
unaffected.

## TypeScript interop

The Praxis core is Go; plugin code typically lives in TypeScript compiled to
JavaScript and runs as a child process. The Go core spawns a Node subprocess
that reads newline-delimited JSON requests on stdin, dispatches each to a
registered handler, and writes one JSON response line to stdout. Diagnostics
go to stderr so they never corrupt the protocol stream
(`interop/typescript/src/host.ts`).

The wire shape (`interop/typescript/src/protocol.ts`):

```ts
export const PROTOCOL_VERSION = "1.0";

export interface Request {
  protocol: string;  // "major.minor"
  id: string;        // echoed on the matching response
  method: string;    // handler name
  params?: unknown;
}

export interface Response {
  protocol: string;
  id: string;
  result?: unknown;        // mutually exclusive with `error`
  error?: { code: string; message: string };
}
```

Two peers are protocol-compatible when their major versions match; a major
bump is breaking, a minor bump is additive.

!!! warning "Protocol stream rules"
    Plugin code must never write to stdout outside the response envelope —
    a stray `console.log` corrupts the stream. Send diagnostics to
    `process.stderr` instead.
