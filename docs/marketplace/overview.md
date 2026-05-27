---
icon: lucide/store
---

# Marketplace overview

The Praxis marketplace is the distribution channel for shareable Praxis
packages — Cognitive Profiles, plugin bundles, and domain expertise modules
that mix the two. A package is a directory rooted at a `praxis-pkg.yaml`
manifest; the same manifest schema and install pipeline cover every kind.

The on-disk shapes, manifest schema, install pipeline, and trust store live
under [`internal/marketplace/`](https://github.com/michael-duren/praxis/tree/main/internal/marketplace).
The CLI surface is in
[`internal/cli/profile_share.go`](https://github.com/michael-duren/praxis/blob/main/internal/cli/profile_share.go)
and [`internal/cli/module.go`](https://github.com/michael-duren/praxis/blob/main/internal/cli/module.go).

## Package kinds

Four kinds are accepted today (`internal/marketplace/manifest.go:31-50`):

| Kind | Ships |
| --- | --- |
| `profile` | A Cognitive Profile (and its `extends` chain), nothing else. |
| `pedagogy-pack` | A bundle of `pedagogy-module` plugins. |
| `workspace-detector-pack` | A bundle of `workspace-detector` plugins. |
| `domain-expertise-module` | The superset — any mix of profiles, plugins, and modes for one domain. |

A `profile` package must declare at least one entry under
`contents.profiles`; the validator rejects an empty profile package
(`internal/marketplace/manifest.go:331-333`).

## Package manifest

Every package ships a `praxis-pkg.yaml` at the root of its directory
(`internal/marketplace/manifest.go:24-25`). The schema is decoded in strict
mode.

```yaml title="praxis-pkg.yaml"
apiVersion: 1
kind: Package

package:
  id: acme-corp/internal-go-style       # required, "<owner>/<name>"
  kind: domain-expertise-module         # required, one of the four kinds
  version: 0.3.1                        # required, semver
  description: Acme's house Go style and detection signals.
  homepage: https://github.com/acme-corp/praxis-go-style
  license: Apache-2.0
  authors:
    - name: Acme Toolkit Team
      email: tools@acme.example

requires:
  praxis: ^0.4.0                        # semver range; empty means "no constraint"

dependencies:                           # optional
  - id: acme-corp/base-profile
    version: ^1.0.0
    kind: profile

contents:
  profiles:
    - path: profiles/go-base.yaml
      id: acme-corp/go-base
  plugins:
    - path: plugins/go-detector/plugin.yaml
      id: acme-corp/go-detector
      kind: workspace-detector
    - path: plugins/go-coach/plugin.yaml
      id: acme-corp/go-coach
      kind: pedagogy-module
  modes:
    - path: modes/review.yaml
      name: acme-review

capabilities:                           # consolidated roll-up across bundled plugins
  - workspace.read
  - pedagogy.emit

signing:
  key-id: acme-corp-2026-04             # opaque key identifier
```

The fields above mirror the Go struct in `internal/marketplace/manifest.go:67-176`
exactly. Field-by-field notes:

| Field | Notes |
| --- | --- |
| `package.id` | Must match `^[a-z0-9-]+/[a-z0-9-]+$`. The `<owner>/<name>` shape is enforced. |
| `package.version` | Must be `MAJOR.MINOR.PATCH[-pre]`. |
| `requires.praxis` | Semver range checked against the running binary; empty disables the check. |
| `dependencies[].version` | Semver range. The installer surfaces unsatisfied deps as advisory output; it does not install them transitively. |
| `contents.profiles[].path` | Must live under `profiles/` and be free of `..` segments. |
| `contents.plugins[].path` | Must live under `plugins/`. |
| `contents.modes[].path` | Must live under `modes/`. |
| `capabilities` | The consolidated capability set across bundled plugins. The domain-module installer cross-checks this against each plugin's `plugin.yaml`. |
| `signing.key-id` | The opaque key id authorised to publish under this package id. |

!!! note "Inventory match"
    For domain expertise modules, the installer walks the source tree and
    enforces that every YAML file under `profiles/`, `plugins/`, and
    `modes/` is declared in the manifest — and that every plugin's
    declared capabilities are rolled up into `capabilities:` exactly
    (`internal/marketplace/module/installer.go:148-211`). A mismatch is a
    hard install error.

## Trust and signing

Praxis uses **trust-on-first-use** for package signing keys
(`internal/marketplace/trust.go`). On the first install of a package, the
CLI prompts the user to accept the signing key recorded in
`signing.key-id`; subsequent installs of the same package id silently verify
against the accepted key. A different key for the same package id fails the
install unless the user explicitly accepts it.

Accepted keys are stored in `trusted-keys.yaml` next to the install ledger:

```yaml
apiVersion: 1
kind: TrustedKeys
entries:
  - package-id: acme-corp/internal-go-style
    key-id: acme-corp-2026-04
    accepted-at: 2026-04-15T13:02:04Z
```

The store is keyed by `(package-id, key-id)`; rotation requires the user to
accept the new key the next time they install.

!!! warning "Signature scope"
    The marketplace today verifies the *key id* through trust-on-first-use;
    cryptographic signature verification is performed out-of-band by the
    publishing channel. The on-disk tree is also sha256-hashed and recorded
    in the install ledger so re-extractions and tampering can be detected
    (`internal/marketplace/trust.go:142-188`).

## Discovery and install

The user config root holds the install state:

```text
$PRAXIS_CONFIG_DIR/  (defaults to $XDG_CONFIG_HOME/praxis or platform equivalent)
├── installed.yaml          # ledger of installed packages
├── trusted-keys.yaml       # accepted signing keys
├── modules-state.yaml      # per-package enable/disable flags
└── packages/
    └── <owner>/<name>/
        └── <version>/      # extracted package tree (PackageDir)
            ├── praxis-pkg.yaml
            ├── profiles/
            ├── plugins/
            └── modes/
```

The on-disk paths are defined in `internal/marketplace/paths.go`:

- `installed.yaml` — the install ledger (`LedgerPath`).
- `packages/<owner>/<name>/<version>/` — one extracted tree per installed
  version (`PackageDir`).
- `trusted-keys.yaml` — the trust-on-first-use store (`TrustedKeysPath`).
- `modules-state.yaml` — the per-package enable bit
  (`internal/marketplace/module/state.go:17-32`).

A package directory not in the ledger is ignored — the ledger is the source
of truth (`internal/marketplace/discovery.go:25-71`).

### Resolution and shadowing

Profiles shipped by installed packages are exposed through
`marketplace.InstalledResolver`. The default profile resolver consults the
user/project profile directories first, then installed packages, then the
built-in presets (`internal/cli/profile.go:26-34`). Two installed packages
claiming the same profile id are a hard collision; the resolver reports
both owners (`internal/marketplace/discovery.go:79-147`).

## Installing

Two CLI surfaces install packages, sharing the same underlying pipeline.
Pick the one that matches the package kind:

| Package kind | Command |
| --- | --- |
| `profile` | `praxis profile install` |
| `pedagogy-pack`, `workspace-detector-pack`, `domain-expertise-module` | `praxis module install` |

The `module` subtree adds the inventory-match and capability roll-up checks
described above; the `profile` subtree is the lighter path for the
profile-only case.

### `praxis profile install`

```text
praxis profile install <source-dir>
    [--config-dir <path>]
    [--force]
    [--yes]
```

- Validates `praxis-pkg.yaml` and every bundled profile YAML.
- Verifies the source sha256 (computed if not supplied).
- Runs the trust-on-first-use prompt for the signing key (skipped with
  `--yes`).
- Surfaces missing package dependencies as advisory output; install
  proceeds.
- Runs the capability-review prompt with the consolidated capability set
  (skipped with `--yes`).
- Copies the tree under `packages/<id>/<version>/` and appends an entry to
  `installed.yaml`.

### `praxis module install`

```text
praxis module install <package-dir>
```

Adds two domain-module-specific checks before delegating to the canonical
install pipeline (`internal/marketplace/module/installer.go:42-94`):

1. **Inventory match.** Every YAML file under `profiles/`, `plugins/`,
   `modes/` must be declared in the manifest.
2. **Capability roll-up.** The manifest's `capabilities:` set must equal
   the union of capabilities declared by every bundled plugin's manifest.

Re-installing the same `id@version` is rejected — uninstall first.

### Listing and removing

| Command | Effect |
| --- | --- |
| `praxis profile installed` | List every package in the ledger (id, version, kind, signing key, sha256, source). |
| `praxis profile uninstall <id>@<version>` | Remove one version's tree and ledger entry. |
| `praxis module list [--json]` | List every installed package with its enabled flag and profile/plugin counts. |
| `praxis module enable <id> [--version <v>]` | Enable a package; omitted version applies to every installed version. |
| `praxis module disable <id> [--version <v>]` | Disable a package without removing it. A disabled package's profiles and plugins are skipped by enumeration. |
| `praxis module uninstall <id> [--version <v>]` | Remove the on-disk tree, ledger entry, and state-file entries. |
| `praxis module suggest [<workspace>]` | Run installed detectors against a workspace and list packages whose detectors fire. |

!!! note "Enable bit"
    The enable bit is persisted in `modules-state.yaml`
    (`internal/marketplace/module/state.go`). A package without an entry is
    enabled by default, so a fresh install needs no state mutation.
    Disabling is non-destructive — re-enabling restores the same content.
