---
icon: lucide/database
---

# Memory

The Memory Layer (`internal/memory`) gives every component a uniform
read/write surface across four tiers of persistent context. Each tier has
a different lifetime and a different storage location, but they share a
single `Scope` interface so callers can treat them uniformly.

## The four scopes

`memory.Kind` (`internal/memory/scope.go:7-15`) enumerates them:

| Kind | Lifetime | Storage |
| --- | --- | --- |
| `KindSession` | One Praxis session | In-memory only — no on-disk persistence. |
| `KindProject` | Lifetime of the workspace | `<workspace-root>/.praxis/memory/project.yaml` |
| `KindOrganizational` | Shared across every workspace for one organization | `<user-config-root>/memory/organizational.yaml` by default |
| `KindPersonal` | Follows the user across every workspace and organization | `<user-config-root>/personal-memory.yaml` by default |

`<user-config-root>` resolves to `$PRAXIS_CONFIG_DIR`, then
`$XDG_CONFIG_HOME/praxis`, then `<os.UserConfigDir>/praxis` —
typically `~/.config/praxis/`
(`internal/config/discovery.go:48-62`).

### Storage details

- **Session** — `internal/memory/session.go`. Pure in-memory scope keyed
  by a session ID. Lost when the process exits.
- **Project** — `internal/memory/project.go`. The directory name is
  `.praxis/memory` and the filename is `project.yaml`
  (`internal/memory/project.go:23-28`). The on-disk document is keyed
  by the workspace identity so two different projects keep entirely
  separate memory (`internal/memory/project.go:30-39`).
- **Organizational** — `internal/memory/organizational.go`. The default
  path is `<user-config-root>/memory/organizational.yaml`
  (`internal/cli/config.go:56-65`). Override it with the
  `organizational-memory-path` config key, the
  `PRAXIS_ORGANIZATIONAL-MEMORY-PATH` environment variable, or the
  `--organizational-memory-path` flag
  (`internal/cli/config.go:21-25`).
- **Personal** — `internal/memory/personal.go`. The filename is
  `personal-memory.yaml`
  (`internal/memory/personal.go:24-26`). The default location is
  `<user-config-root>/personal-memory.yaml`
  (`internal/memory/personal.go:300-314`). Override with
  `PRAXIS_PERSONAL_MEMORY_PATH`
  (`internal/memory/personal.go:28-30`).

!!! note "Personal memory carries structured records too"
    Beyond the flat key/value `Entry` rows every scope supports, personal
    memory also stores opaque `RawRecord` payloads
    (`internal/memory/personal.go:45-54`) — namespaced YAML blobs that
    let other subsystems (familiarity tracking, the marketplace) persist
    structured data without the memory package needing to know the
    shape.

## The `Scope` contract

Every tier satisfies the same interface
(`internal/memory/scope.go:31-57`):

```go
type Scope interface {
    Kind() Kind
    Set(key, value string)
    Get(key string) (string, bool)
    Delete(key string) bool
    Keys() []string
    Entries() []Entry
    Len() int
    Reset()
    UpdatedAt() time.Time
    MarshalYAML() ([]byte, error)
    UnmarshalYAML(raw []byte) error
}
```

`Entry` is a single `(Key, Value, UpdatedAt)` record
(`internal/memory/scope.go:17-26`).

## Precedence and resolution

Writes always target an individual scope; reads go through a `Resolver`
(`internal/memory/resolver.go`). The canonical precedence order is
highest to lowest:

```go
var PrecedenceOrder = []Kind{
    KindSession,
    KindProject,
    KindOrganizational,
    KindPersonal,
}
```

(`internal/memory/resolver.go:11-16`).

`Resolver.Lookup` returns a `Resolution` (`Key`, `Value`, `Source`,
`Found`) so callers can explain a hit without re-deriving the rules.
Merged-view enumeration is also supported through `ResolvedEntry`, which
reports the winning entry, its source scope, and any lower-precedence
scopes that hold the same key but were shadowed
(`internal/memory/resolver.go:32-43`).

A nil scope is treated as empty, so callers can compose any subset of
the four tiers — useful for tests and for processes that legitimately
have no project context (e.g. `praxis` invocations outside a
repository).

## How the runtime uses memory

The runtime instantiates a session-scoped `*memory.SessionMemory` as
part of the live `Session` (`internal/runtime/session.go:27`) and
composes it with the project, organizational, and personal scopes via
the resolver when projecting context onto the agent's file layout.
Per-topic familiarity is persisted into personal memory through the
adapter in `internal/pedagogy/familiarity_persistence.go`, so a user's
familiarity follows them across every workspace.
