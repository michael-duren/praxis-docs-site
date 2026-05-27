---
icon: lucide/file-code-2
---

# Configuration schema

This page is the canonical YAML reference for every file Praxis reads or
writes. The Go struct tags in
[`internal/config/config.go`](https://github.com/michael-duren/praxis/blob/main/internal/config/config.go),
[`internal/plugin/manifest.go`](https://github.com/michael-duren/praxis/blob/main/internal/plugin/manifest.go),
and
[`internal/marketplace/manifest.go`](https://github.com/michael-duren/praxis/blob/main/internal/marketplace/manifest.go)
are the source of truth — `yaml.v3` decodes in strict mode, so an unknown key
is rejected at parse time.

!!! note "Schema version"
    Every document carries `apiVersion: 1`. The format is internal, not
    semver — a bump just means the loader learned a new shape.

## `praxis.yaml` — `kind: Config`

Top-level fields of [`GlobalConfig`](https://github.com/michael-duren/praxis/blob/main/internal/config/config.go).

| Field                | YAML key                       | Type                 | Default                                              | Meaning                                                                 |
| -------------------- | ------------------------------ | -------------------- | ---------------------------------------------------- | ----------------------------------------------------------------------- |
| `APIVersion`         | `apiVersion`                   | `int`                | required (must be `1`)                               | Schema version pin.                                                     |
| `Kind`               | `kind`                         | `string`             | required (must be `Config`)                          | Document type.                                                          |
| `LogLevel`           | `log-level`                    | `string`             | `info`                                               | One of `debug`, `info`, `warn`, `error`.                                |
| `DefaultProfile`     | `default-profile`              | `string`             | unset                                                | Profile ID activated when none is named on the CLI.                     |
| `DefaultMode`        | `default-mode`                 | `string`             | unset                                                | Runtime Mode name activated by default.                                 |
| `Provider`           | `provider`                     | `string`             | unset                                                | Registered provider name (see [Providers](../providers.md)).            |
| `Contexts`           | `contexts`                     | `[]ContextLocation`  | empty                                                | Agent-context projection targets — see below.                           |
| `OrganizationalMemoryPath` | `organizational-memory-path` | `string`         | `<user-config-root>/memory/organizational.yaml`      | Absolute path of the organizational-memory YAML.                        |
| `TUI`                | `tui`                          | `TUI`                | engine defaults                                      | Terminal-UI settings — see below.                                       |
| `Plugins`            | `plugins`                      | `Plugins`            | empty                                                | Plugin discovery + enable-list — see below.                             |

### `contexts[]` — `ContextLocation`

| Field      | YAML key   | Type       | Required | Meaning                                                                  |
| ---------- | ---------- | ---------- | -------- | ------------------------------------------------------------------------ |
| `Name`     | `name`     | `string`   | yes      | Unique identifier within the config (e.g. `claude-project`).             |
| `Adapter`  | `adapter`  | `string`   | yes      | Registered adapter name (e.g. `claude-code`, `memory`).                  |
| `Root`     | `root`     | `string`   | yes      | Workspace root the adapter writes under. Must exist and be writable.     |
| `Kinds`    | `kinds`    | `[]string` | no       | Restricts projection to a subset of supported kinds. Empty = all.        |

### `tui` — `TUI`

| Field   | YAML key | Type     | Default              | Meaning                                  |
| ------- | -------- | -------- | -------------------- | ---------------------------------------- |
| `Theme` | `theme`  | `string` | `theme.Default`      | Active TUI theme preset name.            |

### `plugins` — `Plugins`

| Field     | YAML key  | Type       | Default | Meaning                                                                       |
| --------- | --------- | ---------- | ------- | ----------------------------------------------------------------------------- |
| `Paths`   | `paths`   | `[]string` | empty   | Directories the plugin registry scans. Empty disables discovery.              |
| `Enabled` | `enabled` | `[]string` | empty   | Allow-list of plugin IDs. Empty = activate every discovered plugin.           |

### Example

```yaml
apiVersion: 1
kind: Config
log-level: info
default-profile: sre-learner
default-mode: teaching
provider: claude-code
organizational-memory-path: ~/work/acme/memory.yaml
tui:
  theme: tokyo-night
plugins:
  paths:
    - ~/.config/praxis/plugins
  enabled:
    - praxis/go-detector
contexts:
  - name: claude-project
    adapter: claude-code
    root: .
    kinds: [instructions]
```

## Profile YAML — `kind: Profile`

Top-level fields of [`profile.Profile`](https://github.com/michael-duren/praxis/blob/main/internal/profile/profile.go).
The validating loader in `internal/config` checks every field against the
shared `Behavior` schema.

| Field        | YAML key     | Type        | Required | Meaning                                                                  |
| ------------ | ------------ | ----------- | -------- | ------------------------------------------------------------------------ |
| `APIVersion` | `apiVersion` | `int`       | yes      | Must equal `1`.                                                          |
| `Kind`       | `kind`       | `string`    | yes      | Must equal `Profile`.                                                    |
| `Profile`    | `profile`    | `Meta`      | yes      | Identity block — see below.                                              |
| `Extends`    | `extends`    | `[]string`  | no       | Profile IDs this profile layers on top of, lowest precedence first.      |
| `Behavior`   | `behavior`   | `Behavior`  | no       | Behavioural contract contributed by this profile.                        |

### `profile` — `Meta`

| Field         | YAML key      | Type     | Required | Meaning                                          |
| ------------- | ------------- | -------- | -------- | ------------------------------------------------ |
| `ID`          | `id`          | `string` | yes      | Lowercase, hyphen-separated identifier.          |
| `Description` | `description` | `string` | no       | Human-facing summary.                            |

### `behavior` — `Behavior`

Shared between profiles and modes.

| Field            | YAML key          | Type          | Allowed values                                                        |
| ---------------- | ----------------- | ------------- | --------------------------------------------------------------------- |
| `Autonomy`       | `autonomy`        | `string`      | `assisted`, `supervised`, `autonomous`                                |
| `CodeGeneration` | `code_generation` | `string`      | `suggest_only`, `apply`, `disabled`                                   |
| `Explanation`    | `explanation`     | `Explanation` | Pedagogy block — see below.                                           |

### `behavior.explanation` — `Explanation`

| Field               | YAML key              | Type     | Allowed values                                                        |
| ------------------- | --------------------- | -------- | --------------------------------------------------------------------- |
| `DefaultDepth`      | `default_depth`       | `string` | `none`, `brief`, `standard`, `detailed`, `exhaustive`                 |
| `KnownConceptDepth` | `known_concept_depth` | `string` | (same set)                                                            |
| `MinDepth`          | `min_depth`           | `string` | (same set; clamps the familiarity-to-depth policy)                    |

### Example

```yaml
apiVersion: 1
kind: Profile
profile:
  id: sre-learner
  description: SRE practice with adaptive explanations.
extends:
  - base
behavior:
  autonomy: supervised
  code_generation: suggest_only
  explanation:
    default_depth: standard
    known_concept_depth: brief
    min_depth: brief
```

## Mode YAML — `kind: Mode`

Top-level fields of [`mode.Mode`](https://github.com/michael-duren/praxis/blob/main/internal/mode/mode.go).

| Field         | YAML key      | Type       | Required | Meaning                                                                |
| ------------- | ------------- | ---------- | -------- | ---------------------------------------------------------------------- |
| `APIVersion`  | `apiVersion`  | `int`      | yes      | Must equal `1`.                                                        |
| `Kind`        | `kind`        | `string`   | yes      | Must equal `Mode`.                                                     |
| `Name`        | `name`        | `string`   | yes      | Unique mode identifier (e.g. `teaching`).                              |
| `Description` | `description` | `string`   | no       | Human-facing summary.                                                  |
| `Behavior`    | `behavior`    | `Behavior` | yes      | Overlay fields applied on top of the active profile (see above).       |

A mode that overrides nothing is rejected — see `Mode.IsEmpty`.

### Example

```yaml
apiVersion: 1
kind: Mode
name: teaching
description: Pause for the human; explain everything.
behavior:
  autonomy: assisted
  code_generation: suggest_only
  explanation:
    default_depth: detailed
```

## `plugin.yaml` — `kind: Plugin`

Top-level fields of [`plugin.Manifest`](https://github.com/michael-duren/praxis/blob/main/internal/plugin/manifest.go).

| Field          | YAML key       | Type           | Required | Meaning                                                                  |
| -------------- | -------------- | -------------- | -------- | ------------------------------------------------------------------------ |
| `APIVersion`   | `apiVersion`   | `int`          | yes      | Must equal `1`.                                                          |
| `Kind`         | `kind`         | `string`       | yes      | Must equal `Plugin`.                                                     |
| `Plugin`       | `plugin`       | `Meta`         | yes      | Identity block.                                                          |
| `Capabilities` | `capabilities` | `[]Capability` | no       | Host facilities the plugin requests.                                     |
| `Entrypoint`   | `entrypoint`   | `string`       | yes      | Plugin-relative path or registered name handed to the kind's runtime.    |

### `plugin` — `Meta`

| Field         | YAML key      | Type     | Required | Meaning                                                                |
| ------------- | ------------- | -------- | -------- | ---------------------------------------------------------------------- |
| `ID`          | `id`          | `string` | yes      | Lowercase, hyphen-separated, optionally slash-namespaced.              |
| `Kind`        | `kind`        | `string` | yes      | One of `pedagogy-module`, `workspace-detector`.                        |
| `Version`     | `version`     | `string` | yes      | Semver-like `MAJOR.MINOR.PATCH[-pre]`.                                 |
| `Description` | `description` | `string` | no       | Human-facing summary.                                                  |

### Capability tokens

| Token                | Grants                                                              |
| -------------------- | ------------------------------------------------------------------- |
| `workspace.read`     | Read files under the active workspace root.                         |
| `workspace.write`    | Write files under the active workspace root.                        |
| `profile.read`       | Read the active Cognitive Profile and its effective behavior.       |
| `pedagogy.emit`      | Emit pedagogy events to the Pedagogy Engine.                        |
| `workspace.signal`   | Emit classification signals to the Workspace Detector.              |

## `praxis-pkg.yaml` — `kind: Package`

Top-level fields of [`marketplace.Manifest`](https://github.com/michael-duren/praxis/blob/main/internal/marketplace/manifest.go).

| Field          | YAML key       | Type            | Required | Meaning                                                                  |
| -------------- | -------------- | --------------- | -------- | ------------------------------------------------------------------------ |
| `APIVersion`   | `apiVersion`   | `int`           | yes      | Must equal `1`.                                                          |
| `Kind`         | `kind`         | `string`        | yes      | Must equal `Package`.                                                    |
| `Package`      | `package`      | `PackageMeta`   | yes      | Identity block.                                                          |
| `Requires`     | `requires`     | `Requires`      | yes      | Runtime constraints.                                                     |
| `Dependencies` | `dependencies` | `[]Dependency`  | no       | Other packages this depends on.                                          |
| `Contents`     | `contents`     | `Contents`      | yes      | Inventory of artifacts shipped.                                          |
| `Capabilities` | `capabilities` | `[]string`      | no       | Consolidated roll-up across bundled plugins.                             |
| `Signing`      | `signing`      | `Signing`       | yes      | Key id under which the package is signed.                                |

### `package` — `PackageMeta`

| Field         | YAML key      | Type            | Required | Meaning                                                                |
| ------------- | ------------- | --------------- | -------- | ---------------------------------------------------------------------- |
| `ID`          | `id`          | `string`        | yes      | `<owner>/<name>`, lowercase hyphen-separated each side.                |
| `Kind`        | `kind`        | `PackageKind`   | yes      | `profile`, `pedagogy-pack`, `workspace-detector-pack`, `domain-expertise-module`. |
| `Version`     | `version`     | `string`        | yes      | Semver `MAJOR.MINOR.PATCH[-pre]`.                                      |
| `Description` | `description` | `string`        | no       | Human-facing summary.                                                  |
| `Homepage`    | `homepage`    | `string`        | no       | Project URL.                                                           |
| `License`     | `license`     | `string`        | no       | SPDX identifier.                                                       |
| `Authors`     | `authors`     | `[]Author`      | no       | Name + optional email per entry.                                       |

### `requires` — `Requires`

| Field    | YAML key | Type     | Meaning                                                |
| -------- | -------- | -------- | ------------------------------------------------------ |
| `Praxis` | `praxis` | `string` | Semver range the running binary must satisfy.          |

### `dependencies[]` — `Dependency`

| Field     | YAML key  | Type          | Required | Meaning                                                |
| --------- | --------- | ------------- | -------- | ------------------------------------------------------ |
| `ID`      | `id`      | `string`      | yes      | `<owner>/<name>`.                                      |
| `Version` | `version` | `string`      | yes      | Semver range.                                          |
| `Kind`    | `kind`    | `PackageKind` | no       | Expected kind at the other end (sanity check).         |

### `contents` — `Contents`

| Field      | YAML key    | Type               | Notes                                                       |
| ---------- | ----------- | ------------------ | ----------------------------------------------------------- |
| `Profiles` | `profiles`  | `[]ContentProfile` | `path` (under `profiles/`), `id`.                           |
| `Plugins`  | `plugins`   | `[]ContentPlugin`  | `path` (under `plugins/`), `id`, `kind`.                    |
| `Modes`    | `modes`     | `[]ContentMode`    | `path` (under `modes/`), `name`.                            |

### `signing` — `Signing`

| Field   | YAML key  | Type     | Meaning                                            |
| ------- | --------- | -------- | -------------------------------------------------- |
| `KeyID` | `key-id`  | `string` | Key authorized to publish under this package id.   |

## Environment variables

| Variable                            | Overrides                                                         | Default                                                       |
| ----------------------------------- | ----------------------------------------------------------------- | ------------------------------------------------------------- |
| `PRAXIS_CONFIG_DIR`                 | The per-user config root.                                          | `$XDG_CONFIG_HOME/praxis`, else `<os.UserConfigDir>/praxis`.  |
| `XDG_CONFIG_HOME`                   | Base for the per-user config root when `PRAXIS_CONFIG_DIR` unset. | OS default.                                                   |
| `PRAXIS_PERSONAL_MEMORY_PATH`       | Path of the personal-memory YAML.                                  | `<user-config-root>/personal-memory.yaml`.                    |
| `PRAXIS_ORGANIZATIONAL-MEMORY-PATH` | `organizational-memory-path` config key.                           | `<user-config-root>/memory/organizational.yaml`.              |
| `PRAXIS_LOG_LEVEL`                  | `log-level` config key.                                            | `info`.                                                       |
| `PRAXIS_TUI.THEME`                  | `tui.theme` config key.                                            | `theme.Default`.                                              |
| `ANTHROPIC_API_KEY`                 | Credential for `anthropic-api` and `claude-code` providers.        | —                                                             |
| `PI_AGENT_FILE`                     | Path the Pi CLI reads its agent-context file from (set by Praxis). | —                                                             |
| Any var named by `credential_env`   | The provider's credential.                                         | —                                                             |

!!! warning "Env var naming for Viper keys"
    Viper's `SetEnvPrefix("PRAXIS")` and `AutomaticEnv` keep the key
    punctuation literally — so the organizational-memory path env var is
    `PRAXIS_ORGANIZATIONAL-MEMORY-PATH` (with a hyphen), not an underscored
    variant. Some shells refuse hyphens in variable names; in that case use
    the YAML key or the `--organizational-memory-path` flag.

## Search paths

`config.SearchPaths()` walks these locations in descending precedence to find
`praxis.yaml`:

1. The current working directory (a project-local `praxis.yaml`).
2. `./.praxis/` under it (the project-local config root).
3. The per-user config root from `config.UserConfigDir()`:
   - `$PRAXIS_CONFIG_DIR`, else
   - `$XDG_CONFIG_HOME/praxis`, else
   - `<os.UserConfigDir>/praxis`.

Under any config root, Praxis reads profiles and modes from fixed
subdirectories:

| Directory                  | Constant                          | Holds                          |
| -------------------------- | --------------------------------- | ------------------------------ |
| `<root>/profiles/`         | `config.ProfilesDir(root)`        | Cognitive Profile documents.   |
| `<root>/modes/`            | `config.ModesDir(root)`           | Runtime Mode documents.        |
| `<root>/memory/organizational.yaml` | — (CLI default)          | Organizational memory.         |
| `<root>/personal-memory.yaml`       | `memory.PersonalMemoryFileName`  | Personal memory.               |
