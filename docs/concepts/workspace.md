---
icon: lucide/folder-tree
---

# Workspace

The Workspace Detector observes the directory Praxis was launched from
and reports a typed fingerprint of it. Other components — the runtime's
adaptation layer, the pedagogy engine's per-topic familiarity lookup, the
projection renderer — read this fingerprint to tune behavior to the
project at hand.

## What a Workspace is

`workspace.Workspace` (`internal/workspace/workspace.go:5-20`) is the
typed value the detector produces:

```go
type Workspace struct {
    APIVersion int
    Kind       string             // "Workspace"
    Repository RepositorySummary  // VCS metadata at the workspace root
    Languages  []LanguageSummary  // ranked, highest weight first
    Project    Project            // inferred classification + signals
}
```

The three nested blocks carry the substance:

| Block | What it carries |
| --- | --- |
| `Repository` (`RepositorySummary`) | `Found`, `VCS`, `Root`, `Branch`, `Dirty`. The absolute `Root` path is kept in memory but omitted from the YAML form for cross-machine stability (`internal/workspace/workspace.go:22-38`). |
| `Languages` (`[]LanguageSummary`) | Ranked detected languages, each with `Name`, `Toolchain`, contributing `Manifests`, source `Files` count, and `Confidence` in `[0, 1]` rounded to two decimals (`internal/workspace/workspace.go:40-56`). |
| `Project` (`Project`) | The classifier verdict — `Type`, the `Reasons` list of rules that fired, and structured `Signals` (test frameworks, CI, containers, hints) (`internal/workspace/workspace.go:58-116`). |

The recognised project types are `unknown`, `library`, `cli`, `service`,
`application`, and `monorepo` (`internal/workspace/workspace.go:77-84`).

## Detection sequence

`workspace.Fingerprinter.Fingerprint(dir)` runs four steps, in order:

1. **VCS root.** Each registered `VCS` backend
   (`internal/workspace/vcs.go:3-15`) is tried in order; the first match
   wins. The default backend is Git. If no backend matches, language
   detection still runs against the launch directory but
   `Repository.Found` stays false (`internal/workspace/detect.go:62-85`).
2. **Languages by manifest.** A `LanguageDetector`
   (`internal/workspace/language.go`,
   `internal/workspace/language_detector.go`) walks the repository root
   looking for known manifests (e.g. `go.mod` → `go-modules`,
   `package.json` → `npm`) and source-file extensions. Each match
   contributes a weight; the final `Confidence` for each language is its
   weight expressed as a fraction of the total.
3. **Built-in signal scanners and classifiers.** The signal scanner
   (`internal/workspace/fingerprint.go`,
   `internal/workspace/topics.go`) collects test-framework, CI,
   containerisation, and structural hints from the tree. The classifier
   table (`internal/workspace/classify.go`) is an ordered rule list —
   the first matching rule names the verdict; every match contributes a
   reason.
4. **Workspace-detector plugins.** Plugins gated by the
   `workspace.read` capability
   (`internal/plugin/manifest.go:54-58`,
   `internal/plugin/wsdetector/`) can contribute their own
   classification signals through the host-managed `Manager`. The
   manager refuses to register a detector whose policy does not include
   `CapReadWorkspace`, because detection without read access cannot
   produce a signal.

The detector emits the fingerprint synchronously; nothing is run in the
background and nothing is cached across calls.

!!! note "What detection does not do"
    Detection is read-only and side-effect free. Plugins that ask only
    for `workspace.read` cannot write into the tree. The
    `workspace.write` capability exists
    (`internal/plugin/manifest.go:58-60`) but is unrelated to detection —
    no built-in detector requests it.

## CLI

`praxis workspace inspect` runs the fingerprinter against the current
working directory and prints the result; `--json` emits the structured
shape (`internal/cli/workspace.go`).

## How the fingerprint is consumed

Three downstream consumers read the workspace fingerprint:

- **Runtime adaptation** (`internal/runtime/adapt.go`) — rule-driven
  tool tags, freeform context tags, and suggested `behavior` defaults
  that fill in only when the effective profile leaves a field empty.
  Adaptation never overrides explicit configuration.
- **Pedagogy autonomy projection** (`internal/runtime/autonomy.go`) —
  the conservative familiarity across the workspace's topics drives the
  effective autonomy and code-generation tokens, clamped by the
  profile's declared bounds.
- **Memory keying** — the workspace identity is what makes a
  `ProjectMemory` belong to *this* repo and not another
  (`internal/memory/project.go:30-39`).

See [Layered composition](layered-composition.md) for how the workspace
fingerprint slots into the precedence stack.
