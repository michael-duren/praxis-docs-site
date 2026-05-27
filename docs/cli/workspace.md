---
icon: lucide/folder-tree
---

# praxis workspace

`praxis workspace` inspects the workspace Praxis auto-detects in the current
directory. The command tree lives in
[`internal/cli/workspace.go`](https://github.com/michael-duren/praxis/blob/main/internal/cli/workspace.go).
Only the `inspect` subcommand is implemented today; the parent prints help.

## praxis workspace inspect

```text
praxis workspace inspect [--json]
```

**Description.** Runs the Workspace Detector against the process's current
working directory and prints the resulting fingerprint: repository metadata,
detected languages with confidence scores, the inferred project type and
its signals, and the topics derived from those signals.

**Flags.**

| Flag | Purpose |
| --- | --- |
| `--json` | Emit the workspace context as a structured JSON object instead of the human-readable summary. |

**Example output (text):**

```text
$ praxis workspace inspect
Summary: praxis · Go · go-application · clean

Repository
  vcs:    git
  root:   /home/you/Code/praxis
  branch: main
  dirty:  false

Languages
  NAME  TOOLCHAIN  FILES  CONFIDENCE
  Go    go1.26.3   312    0.98

Project
  type: go-application
  reasons: go.mod present, cmd/ entry point
  test_frameworks: go-test
  ci: github-actions

Topics
  lang/go    Go
  proj/cli   CLI application
```

**Example output (`--json`):**

```json
{
  "repository": {
    "found": true,
    "vcs": "git",
    "root": "/home/you/Code/praxis",
    "branch": "main",
    "dirty": false
  },
  "languages": [
    { "name": "Go", "toolchain": "go1.26.3", "files": 312, "confidence": 0.98 }
  ],
  "project": {
    "type": "go-application",
    "reasons": ["go.mod present", "cmd/ entry point"],
    "signals": { "test_frameworks": ["go-test"], "ci": ["github-actions"] }
  },
  "topics": [
    { "id": "lang/go", "label": "Go" },
    { "id": "proj/cli", "label": "CLI application" }
  ]
}
```

**Side effects.** None. The command is read-only — it does not write to
disk and does not mutate any session state. Detection failures surface as a
top-level error (`workspace inspect: ...`).
