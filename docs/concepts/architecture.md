---
icon: lucide/layers
---

# Architecture

Praxis is a composition layer between you and an underlying coding agent
(Claude Code, Codex, OpenCode, the Anthropic API, or any compatible
provider). It does not run an agent loop or speak tool-calling protocols —
those belong to the agent. Praxis decides *what the agent should know* and
*how it should behave* at any given moment, and projects that decision onto
the file layout the agent already reads.

## The six components

Praxis is organised around six architectural components. Five are
implemented today; one — the Tool Orchestrator — is reserved for later
milestones.

| Component | Package | Role |
| --- | --- | --- |
| Profile Engine | `internal/profile` | Parse, validate, compose, and merge Cognitive Profiles. |
| Runtime | `internal/runtime` | Maintain session state — active profile, active mode, detected workspace, adaptation. |
| Pedagogy Engine | `internal/pedagogy` | Select explanation depth, track per-topic familiarity, host pedagogy-module plugins. |
| Workspace Detector | `internal/workspace` | Detect the repository, languages, and project type rooted at the launch directory. |
| Memory Layer | `internal/memory` | Four-tier accumulating state — session, project, organizational, personal. |
| Tool Orchestrator | `internal/tool` | Placeholder. Will manage MCP lifecycle and tool routing in a later milestone. |

!!! note "Tool Orchestrator status"
    `internal/tool/doc.go` states the package is a placeholder created by
    Milestone 0; its types and behavior are implemented in later milestones.
    Everywhere else in the documentation that mentions "tools" today refers
    to adaptation tags or capability tokens, not a tool dispatch path.

## Supporting packages

Three packages sit alongside the six components and complete the
boundary:

- **`internal/adapter`** — agent file-structure adapters. An `Adapter`
  abstracts over where an agent's context lives (a `CLAUDE.md`, an
  `AGENTS.md` directory, a JSON document) so Praxis can swap one
  convention for another without changing code above the boundary
  (`internal/adapter/adapter.go:1-9`).
- **`internal/provider`** — provider configuration and registry for the
  AI backends Praxis can route prompts to (Anthropic, Claude Code,
  Codex, OpenCode, a local stub, and the `pi` reference provider).
- **`internal/plugin`** — host-side plugin architecture: manifest
  schema, registry, lifecycle state machine, and the capability-gated
  sandbox shared by both plugin kinds (`internal/plugin/doc.go`).

The two recognised plugin kinds are workspace detectors
(`internal/plugin/wsdetector`) and pedagogy modules
(`internal/pedagogy/modules`).

## Request flow

A single interaction flows through Praxis like this:

```mermaid
flowchart TD
    CLI[CLI / TUI] -->|activate profile| Runtime
    Runtime -->|Compose + Merge| Profile[Profile Engine]
    Profile -->|effective profile| Runtime
    Runtime -->|ApplyMode| Mode[Active Mode overlay]
    Mode -->|overlaid behavior| Runtime
    Workspace[Workspace Detector] -->|fingerprint| Runtime
    Runtime -->|adaptation rules| Runtime
    Pedagogy[Pedagogy Engine] -->|familiarity projection| Runtime
    Memory[Memory Layer] -->|four-scope resolver| Renderer
    Runtime -->|EffectiveProfile| Renderer[DefaultRenderer]
    Renderer -->|Markdown / config| Adapter
    Adapter -->|Write context file| Agent[Coding agent]
```

The orchestration lives in `internal/runtime`. The precedence rule —
documented in `internal/runtime/doc.go` and
`internal/runtime/overlay.go:49-57` — is:

> Effective-profile precedence, highest first: explicit Runtime Mode
> overlay → explicit Cognitive Profile → familiarity-driven projection
> within the profile's declared bounds → workspace-derived adaptation
> defaults. Adaptation only fills fields the profile and mode leave
> empty; explicit user/profile configuration always wins.

## What stays outside the runtime

Praxis is provider-agnostic. The agent loop, tool calls, turn management,
and the wire protocol with the model API all stay on the agent side. The
runtime renders an effective profile and any familiarity directives into
the file structure each adapter projects (`internal/runtime/render.go`,
`internal/adapter/adapter.go`); the agent reads its own files at its own
pace.

!!! tip "Where to read next"
    - [Cognitive Profiles](cognitive-profiles.md) for the long-lived
      behavioral contract.
    - [Runtime Modes](runtime-modes.md) for the ephemeral overlay layered
      on top.
    - [Layered composition](layered-composition.md) for how all five
      layers combine into a single effective behavior.
