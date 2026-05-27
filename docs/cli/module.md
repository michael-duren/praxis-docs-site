---
icon: lucide/package
---

# praxis module

`praxis module` is the **pedagogy-module / domain expertise module**
management surface — the way you install, list, enable, disable, remove,
and discover distributable Praxis packages from the marketplace. The
command tree lives in
[`internal/cli/module.go`](https://github.com/michael-duren/praxis/blob/main/internal/cli/module.go).

!!! note "Module vs. profile install"
    `praxis profile install` is the legacy surface that handles
    profile-only packages with TOFU key prompts and capability review.
    `praxis module` is the broader surface — it installs every package kind
    the marketplace ships (profile packs, pedagogy modules, plugin
    bundles), tracks an enabled/disabled state per package, and can suggest
    matching modules for the current workspace. New workflows should use
    `praxis module`.

## praxis module install

```text
praxis module install <package-dir>
```

**Description.** Installs a Praxis package from a local directory into the
user config root (`$PRAXIS_CONFIG_DIR` → `$XDG_CONFIG_HOME/praxis` →
platform default). The source path is resolved to an absolute path before
extraction. Profiles and plugins shipped by the package are reported.

**Example output:**

```text
$ praxis module install ./acme/data-platform
installed acme/data-platform@0.2.0 (domain-module) into /home/you/.config/praxis/packages/acme/data-platform/0.2.0
  profiles: [acme/data-engineer acme/analyst]
  plugins:  [acme/dbt-detector]
```

## praxis module uninstall

```text
praxis module uninstall <id> [--version <semver>]
```

**Description.** Removes an installed package. With `--version` set, only
that version is removed; without it, every installed version of the package
is removed.

**Example output:**

```text
$ praxis module uninstall acme/data-platform
uninstalled acme/data-platform
```

## praxis module list

```text
praxis module list [--json]
```

**Description.** Prints every installed package in the marketplace ledger,
with its version, kind, enabled state, and the number of profiles and
plugins it ships.

**Flags.**

| Flag | Purpose |
| --- | --- |
| `--json` | Emit the listing as a JSON object (`{ "packages": [...] }`). |

**Example output:**

```text
$ praxis module list
ID                    VERSION  KIND            ENABLED  PROFILES  PLUGINS
acme/data-platform    0.2.0    domain-module   true     2         1
me/engineer-overlay   0.1.0    profile-pack    true     1         0
```

If nothing is installed it prints `no packages installed`.

## praxis module enable

```text
praxis module enable <id> [--version <semver>]
```

**Description.** Enables an installed package. With `--version` set, only
that version is enabled; without it, every installed version of the package
is enabled.

**Example output:**

```text
$ praxis module enable acme/data-platform
enabled acme/data-platform
```

## praxis module disable

```text
praxis module disable <id> [--version <semver>]
```

**Description.** Disables an installed package without uninstalling it.
Same versioning semantics as `enable`. A disabled package's profiles and
plugins are not visible to the runtime.

**Example output:**

```text
$ praxis module disable acme/data-platform
disabled acme/data-platform
```

## praxis module suggest

```text
praxis module suggest [workspace-dir] [--json]
```

**Description.** Walks the installed packages, runs each one's workspace
detector against the target directory, and prints the modules whose
detectors match — ordered by confidence. The optional positional argument
selects the workspace directory; with no argument the current working
directory is used.

**Flags.**

| Flag | Purpose |
| --- | --- |
| `--json` | Emit the suggestions as a JSON object (`{ "suggestions": [...] }`). |

**Example output:**

```text
$ praxis module suggest
PACKAGE              PROFILE             CONFIDENCE  REASON
acme/data-platform   acme/data-engineer  0.92        detected dbt_project.yml
acme/data-platform   acme/analyst        0.71        sql/ directory present
```

If no module matches it prints `no domain modules matched this workspace`.
