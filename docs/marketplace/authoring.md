---
icon: lucide/package
---

# Authoring a package

Praxis packages are directories rooted at a `praxis-pkg.yaml` manifest.
Every package kind shares the same manifest schema; the kind chooses which
sections of `contents:` are populated and which CLI surface installs it.
This page walks through the four kinds end-to-end.

For the field-by-field manifest reference and the install pipeline, see
[Marketplace overview](overview.md).

## Where packages live

A package being authored lives wherever you want on disk; it only becomes
a Praxis-recognised package when its root directory holds a valid
`praxis-pkg.yaml`. After install, the tree is copied under the user config
root:

```text
$PRAXIS_CONFIG_DIR/packages/<owner>/<name>/<version>/
```

`PackageDir` (`internal/marketplace/paths.go:25-27`) is the canonical
function for this path.

## Shared rules

These apply to every kind:

- `package.id` must be `<owner>/<name>` — lowercase, hyphen-separated.
- `package.version` must be semver `MAJOR.MINOR.PATCH[-pre]`.
- File paths under `contents.profiles`, `contents.plugins`, and
  `contents.modes` must live under the matching subdirectory (`profiles/`,
  `plugins/`, `modes/`) and contain no `..` segments
  (`internal/marketplace/manifest.go:341-354`).
- Symlinks and non-regular files anywhere in the tree are rejected on
  install (`internal/marketplace/install.go:399-407`).
- The manifest's `capabilities:` must be the exact union of the bundled
  plugins' declared capabilities for domain-expertise modules
  (`internal/marketplace/module/installer.go:194-209`).

## Example 1: shared Cognitive Profile package

The simplest kind — one profile (or a profile and its `extends` chain),
nothing else. Use `praxis profile export` to produce the package directory
from an already-defined profile.

### Generating from an existing profile

```sh
praxis profile export my-org/senior-backend \
    --out ./dist/senior-backend-pkg \
    --package my-org/senior-backend \
    --version 0.1.0 \
    --description "Senior-backend profile with assisted autonomy."
```

`profile export` (`internal/cli/profile_share.go:17-68`) walks the profile's
`extends` chain via `profile.ComposeFrom`, writes every layer under
`profiles/`, stamps a `requires.praxis: ^MAJOR.MINOR.0` range derived from
the running binary, and emits the manifest. The flags are:

| Flag | Default | Meaning |
| --- | --- | --- |
| `--out` | required | Destination directory for the package tree. |
| `--package` | required | Package id, `<owner>/<name>`. |
| `--version` | `0.1.0` | Package version (semver). |
| `--description` | empty | Optional human-facing summary. |
| `--force` | false | Overwrite an existing non-empty output directory. |

### Generated layout

```text
senior-backend-pkg/
├── praxis-pkg.yaml
├── README.md                   # placeholder when --description is empty
└── profiles/
    ├── my-org__senior-backend.yaml
    └── my-org__base.yaml       # ancestor; "/" → "__" in the filename
```

### Generated manifest

```yaml title="praxis-pkg.yaml"
apiVersion: 1
kind: Package

package:
  id: my-org/senior-backend
  kind: profile
  version: 0.1.0
  description: Senior-backend profile with assisted autonomy.

requires:
  praxis: ^0.4.0                # derived from the running binary

contents:
  profiles:
    - id: my-org/base
      path: profiles/my-org__base.yaml
    - id: my-org/senior-backend
      path: profiles/my-org__senior-backend.yaml

signing: {}
```

### Installing

```sh
praxis profile install ./dist/senior-backend-pkg
```

`profile install` validates the manifest, re-validates every bundled
profile through `profile.Parse` + `profile.Validate`, prompts to accept
the signing key on first use, and runs the capability-review prompt before
extraction (`internal/cli/profile_share.go:72-145`). Pass `--yes` to
auto-accept both prompts in a script.

After install, the bundled profile is resolvable through the standard
profile lookup chain:

```sh
praxis profile activate my-org/senior-backend
```

## Example 2: pedagogy pack

A bundle of `pedagogy-module` plugins. The pack ships its plugins under
`plugins/` and declares each one in `contents.plugins`. The consolidated
`capabilities:` set must be the union of every bundled plugin's
capabilities.

### Directory layout

```text
my-org-coaching-pack/
├── praxis-pkg.yaml
└── plugins/
    ├── socratic/
    │   ├── plugin.yaml
    │   └── socratic.go
    └── code-review-mentor/
        ├── plugin.yaml
        └── mentor.go
```

### Manifest

```yaml title="praxis-pkg.yaml"
apiVersion: 1
kind: Package

package:
  id: my-org/coaching-pack
  kind: pedagogy-pack
  version: 0.2.0
  description: Socratic and code-review-mentor pedagogy modules.

contents:
  plugins:
    - path: plugins/socratic/plugin.yaml
      id: my-org/socratic
      kind: pedagogy-module
    - path: plugins/code-review-mentor/plugin.yaml
      id: my-org/code-review-mentor
      kind: pedagogy-module

capabilities:
  - pedagogy.emit
```

Each bundled `plugin.yaml` follows the regular plugin manifest schema (see
[Plugins overview](../plugins/overview.md#plugin-manifest)). A typical
member:

```yaml title="plugins/socratic/plugin.yaml"
apiVersion: 1
kind: Plugin

plugin:
  id: my-org/socratic
  kind: pedagogy-module
  version: 0.2.0
  description: Adds Socratic follow-up prompts to explanations.

capabilities:
  - pedagogy.emit

entrypoint: socratic.go
```

### Installing

```sh
praxis module install ./my-org-coaching-pack
```

`module install` enforces the inventory-match and capability-roll-up rules
on top of the canonical pipeline. Once installed, the bundled plugins are
enumerable through `marketplace/module.EnumeratePlugins`
(`internal/marketplace/module/enumerate.go:67-101`); the host registers
each one with the Pedagogy Engine's module registry.

## Example 3: workspace-detector pack

A bundle of `workspace-detector` plugins. Structurally identical to a
pedagogy pack — only the plugin kinds and capabilities differ.

### Directory layout

```text
my-org-detector-pack/
├── praxis-pkg.yaml
└── plugins/
    ├── go/
    │   ├── plugin.yaml
    │   └── detector.go
    └── deno/
        ├── plugin.yaml
        └── detector.go
```

### Manifest

```yaml title="praxis-pkg.yaml"
apiVersion: 1
kind: Package

package:
  id: my-org/detector-pack
  kind: workspace-detector-pack
  version: 0.1.0
  description: Go and Deno project detectors.

contents:
  plugins:
    - path: plugins/go/plugin.yaml
      id: my-org/go-detector
      kind: workspace-detector
    - path: plugins/deno/plugin.yaml
      id: my-org/deno-detector
      kind: workspace-detector

capabilities:
  - workspace.read
```

### Installing

```sh
praxis module install ./my-org-detector-pack
praxis module suggest                  # runs the new detectors against $PWD
```

`module suggest` (`internal/cli/module.go:242-293`) executes every enabled
detector against a workspace and prints the matches with their confidence
and reason strings.

## Example 4: domain expertise module

The superset kind — any mix of profiles, plugins, and modes targeted at one
domain. Ground-truth example:
[`examples/domain-module-go/`](https://github.com/michael-duren/praxis/tree/main/examples/domain-module-go).

### Directory layout

```text
go-domain/
├── praxis-pkg.yaml
├── profiles/
│   └── go-base.yaml
└── plugins/
    ├── go-detector/
    │   ├── plugin.yaml
    │   └── detector.go
    └── go-coach/
        ├── plugin.yaml
        └── coach.go
```

### Manifest

```yaml title="praxis-pkg.yaml"
apiVersion: 1
kind: Package

package:
  id: praxis-example/go-domain
  kind: domain-expertise-module
  version: 0.1.0
  description: Example domain-expertise module for Go projects.

contents:
  profiles:
    - path: profiles/go-base.yaml
      id: praxis-example/go-base
  plugins:
    - path: plugins/go-detector/plugin.yaml
      id: praxis-example/go-detector
      kind: workspace-detector
    - path: plugins/go-coach/plugin.yaml
      id: praxis-example/go-coach
      kind: pedagogy-module

capabilities:
  - workspace.read
  - pedagogy.emit
```

### Bundled profile

```yaml title="profiles/go-base.yaml"
apiVersion: 1
kind: Profile

profile:
  id: praxis-example/go-base
  description: Domain profile for working in Go projects with idiomatic guidance.

behavior:
  autonomy: assisted
  code_generation: suggest_only
  explanation:
    default_depth: standard
    known_concept_depth: brief
```

### Bundled plugins

The two bundled plugins are full `plugin.yaml`-rooted directories — exactly
the shape from the [authoring guide](../plugins/authoring.md). Their
declared capabilities must add up to the package manifest's
`capabilities:` set; the installer rejects any mismatch
(`internal/marketplace/module/installer.go:194-209`).

```yaml title="plugins/go-detector/plugin.yaml"
apiVersion: 1
kind: Plugin

plugin:
  id: praxis-example/go-detector
  kind: workspace-detector
  version: 0.1.0
  description: Detects Go projects by the presence of a go.mod file at the workspace root.

capabilities:
  - workspace.read

entrypoint: detector.go
```

```yaml title="plugins/go-coach/plugin.yaml"
apiVersion: 1
kind: Plugin

plugin:
  id: praxis-example/go-coach
  kind: pedagogy-module
  version: 0.1.0
  description: Appends Go-idiomatic coaching annotations to explanations.

capabilities:
  - pedagogy.emit

entrypoint: coach.go
```

### Installing

```sh
praxis module install ./go-domain
praxis module list
praxis profile activate praxis-example/go-base   # bundled profile is selectable
praxis module suggest                            # bundled detector runs
```

After install the package's `profiles/` directory is exposed through
`marketplace/module.ProfileDirs`, so the standard profile resolver picks
up the bundled profile alongside user/project profiles
(`internal/marketplace/module/enumerate.go:107-133`).

!!! warning "Plugin reference resolution"
    Profiles inside a package that reference plugin IDs declared by the
    same package resolve through the install ledger. References to plugins
    *outside* the package are advisory today — full transitive plugin
    resolution lands with later marketplace work, so a profile depending
    on a plugin from a different package should declare that package under
    `dependencies:`.

## Disabling, removing, re-installing

| Command | Effect |
| --- | --- |
| `praxis module disable <id>` | Mark the package as disabled; its profiles and plugins are skipped by enumeration. State persists in `modules-state.yaml`. |
| `praxis module enable <id>` | Clear the disabled bit. |
| `praxis module uninstall <id> [--version <v>]` | Remove the on-disk tree, the ledger entry, and the state-file entry. Omitting `--version` removes every installed version. |

Re-installing the same `id@version` through `praxis module install` is
rejected — uninstall first (`internal/marketplace/module/installer.go:60-64`).
`praxis profile install` supports `--force` to overwrite an existing
extraction.
