---
icon: lucide/user-cog
---

# praxis profile

`praxis profile` is the inspection, activation, and packaging surface for
Cognitive Profiles. The command tree lives in
[`internal/cli/profile.go`](https://github.com/michael-duren/praxis/blob/main/internal/cli/profile.go)
and [`internal/cli/profile_share.go`](https://github.com/michael-duren/praxis/blob/main/internal/cli/profile_share.go).

Profile resolution is local-first: user/project profile directories win over
installed marketplace packages, which in turn win over the built-in presets.

## praxis profile list

```text
praxis profile list [--json]
```

**Description.** Prints every discovered Cognitive Profile — built-in
presets overlaid with user-authored profiles from the configured config
roots — sorted by ID. The active profile is marked with a leading `*`.

**Flags.**

| Flag | Purpose |
| --- | --- |
| `--json` | Emit the listing as a JSON array instead of the human table. |

**Example output:**

```text
$ praxis profile list
   ID                       SOURCE   FILE                                       DESCRIPTION
*  base/engineer            builtin  -                                          Software engineering baseline
   base/learner             builtin  -                                          Pedagogy-forward baseline
   custom/review            user     /home/you/.config/praxis/profiles/review.yaml  Review-focused overlay
```

## praxis profile activate

```text
praxis profile activate <id>
```

**Description.** Resolves the named profile through the resolver chain,
merges its `extends` ancestry into an effective profile, and records it as
the active runtime profile. On failure the previously active profile is
preserved.

**Example output:**

```text
$ praxis profile activate base/engineer
activated profile "base/engineer"
```

## praxis profile active

```text
praxis profile active
```

**Description.** Prints the currently active profile, its description (when
set), the resolved extends chain when it has more than one entry, and the
effective `behavior.autonomy` / `behavior.code_generation` values.

**Example output:**

```text
$ praxis profile active
active profile: base/engineer
description: Software engineering baseline
chain: base/core -> base/engineer
behavior.autonomy: supervised
behavior.code_generation: confirm
```

If no profile has been activated this session it prints `no active profile`.

## praxis profile export

```text
praxis profile export <profile-id> \
  --out <dir> \
  --package <owner/name> \
  [--version <semver>] \
  [--description <text>] \
  [--force]
```

**Description.** Writes the named profile **and every profile it extends**
to a shareable package tree rooted at `praxis-pkg.yaml`. The output is
ready to install elsewhere via `praxis profile install`.

**Flags.**

| Flag | Required | Purpose |
| --- | --- | --- |
| `--out <dir>` | yes | Destination directory for the package tree. |
| `--package <id>` | yes | Package identifier (`owner/name`). |
| `--version <semver>` | no | Package version. Defaults to `0.1.0`. |
| `--description <text>` | no | Optional package description. |
| `--force` | no | Overwrite a non-empty output directory. |

**Example output:**

```text
$ praxis profile export base/engineer --out ./pkg --package me/engineer-overlay
exported base/engineer -> ./pkg
  manifest: ./pkg/praxis-pkg.yaml
  package:  me/engineer-overlay@0.1.0
  profiles: 2 (chain base-first)
    - base/core (profiles/base-core.yaml)
    - base/engineer (profiles/base-engineer.yaml)
```

## praxis profile install

```text
praxis profile install <source-dir> [--config-dir <path>] [--force] [--yes]
```

**Description.** Installs a shared profile package from a local directory
into the user config root. The package's `praxis-pkg.yaml` is read, its
signature key is held to a trust-on-first-use prompt, and the consolidated
capability set is reported before extraction. Bundled profiles are
schema-validated; an invalid bundle is rejected.

**Flags.**

| Flag | Purpose |
| --- | --- |
| `--config-dir <path>` | Override the user config root. Falls back to `$PRAXIS_CONFIG_DIR`, then the platform default. |
| `--force` | Reinstall and overwrite an existing extraction. |
| `--yes` | Accept the signing key and capability review without prompting. |

**Example output:**

```text
$ praxis profile install ./pkg
first time seeing signing key "ed25519:abc123" for me/engineer-overlay — accept? [Y/n] y
me/engineer-overlay requests the following capabilities:
  - memory.read
  - workspace.read
proceed? [Y/n] y
installed me/engineer-overlay@0.1.0 -> /home/you/.config/praxis/packages/me/engineer-overlay/0.1.0
  capabilities granted:
    - memory.read
    - workspace.read
```

## praxis profile uninstall

```text
praxis profile uninstall <id>@<version> [--config-dir <path>]
```

**Description.** Removes a previously installed package. The argument must
be `<id>@<version>`; the command rejects a bare id.

**Example output:**

```text
$ praxis profile uninstall me/engineer-overlay@0.1.0
uninstalled me/engineer-overlay@0.1.0
```

## praxis profile installed

```text
praxis profile installed [--config-dir <path>]
```

**Description.** Lists every package recorded in the install ledger,
including its kind, signing key, content hash, and source path.

**Example output:**

```text
$ praxis profile installed
me/engineer-overlay@0.1.0  (profile-pack)
  signed-by: ed25519:abc123
  sha256:    9f86d081…
  source:    /home/you/Downloads/engineer-overlay
```

If nothing is installed it prints `no shared profile packages installed`.
