---
icon: lucide/graduation-cap
---

# praxis familiarity

`praxis familiarity` inspects and updates the **per-topic familiarity**
Praxis tracks for you. Familiarity is stored in personal memory and feeds
the pedagogy engine's explanation-depth selection — a higher familiarity
yields a shallower, more terse explanation for the same topic; a lower
familiarity unlocks more detailed scaffolding. The command tree lives in
[`internal/cli/familiarity.go`](https://github.com/michael-duren/praxis/blob/main/internal/cli/familiarity.go).

Familiarity tokens use the same five-step depth scale as profile
explanations:

| Token | Meaning |
| --- | --- |
| `none` | No familiarity recorded — full scaffolding. |
| `brief` | Surface awareness. |
| `standard` | Working knowledge. |
| `detailed` | Comfortable, but appreciates depth. |
| `exhaustive` | Expert — minimal restatement, dense detail. |

See the [pedagogy concepts page](../concepts/pedagogy.md) for how the depth
scale is applied at composition time.

!!! tip "Where it's stored"
    Entries are persisted to the personal memory file at
    `$PRAXIS_PERSONAL_MEMORY_PATH` (or the platform default under `$HOME`).
    The file is loaded once per invocation and saved after every mutating
    subcommand.

## praxis familiarity list

```text
praxis familiarity list
```

**Description.** Prints every familiarity entry currently recorded, sorted
by topic id. The `LABEL` column is the human-readable name; `UPDATED` is
the UTC timestamp of the last mutation.

**Example output:**

```text
$ praxis familiarity list
TOPIC              LABEL              LEVEL      UPDATED
lang/go            Go                 detailed   2026-05-21T18:02:11Z
proj/cli           CLI application    standard   2026-05-21T18:02:11Z
test/go-test       go-test            brief      2026-05-12T09:44:00Z
```

If nothing has been recorded it prints `no familiarity entries recorded`.

## praxis familiarity set

```text
praxis familiarity set <topic> <level> [--label <text>]
```

**Description.** Sets the familiarity level for a topic, creating the entry
if it does not exist. The `<level>` token must be one of `none`, `brief`,
`standard`, `detailed`, `exhaustive` (case-insensitive). An unknown token
is rejected with the list of valid values.

**Flags.**

| Flag | Purpose |
| --- | --- |
| `--label <text>` | Human-readable label for the topic. Defaults to the existing label, or the topic id when no entry exists yet. |

**Example output:**

```text
$ praxis familiarity set lang/go detailed --label "Go"
set familiarity for "lang/go" to detailed
```

**Side effects.** The personal memory file is rewritten with the updated
entry.

## praxis familiarity remove

```text
praxis familiarity remove <topic>
```

**Description.** Removes the familiarity entry for a topic. Removing an
absent entry is a no-op — the command prints
`no familiarity entry for "<topic>"` and exits 0.

**Example output:**

```text
$ praxis familiarity remove test/go-test
removed familiarity entry for "test/go-test"
```

**Side effects.** The personal memory file is rewritten without the
removed entry.
