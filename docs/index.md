---
icon: lucide/terminal
hide:
  - navigation
---

# Praxis

**Praxis is a terminal-native AI cognitive runtime.** It manages the skills and
context files an underlying coding agent reads — Cognitive Profiles, Runtime
Modes, workspace context, pedagogy signals, and layered memory. Praxis does
not run an agent loop or speak tool-calling protocols; the underlying coding
agent already does that. Praxis is the thin layer that decides *what the
agent should know* and *how it should behave* at any given moment.

<div class="grid cards" markdown>

-   :lucide-rocket:{ .lg .middle } **Get started**

    ---

    Install Praxis, run `praxis init user`, and launch the TUI in three
    commands.

    [:octicons-arrow-right-24: Quick start](get-started/quick-start.md)

-   :lucide-layers:{ .lg .middle } **Concepts**

    ---

    Cognitive Profiles, Runtime Modes, Workspace context, Pedagogy, and
    layered Memory — the six pieces that make up Praxis.

    [:octicons-arrow-right-24: Architecture](concepts/architecture.md)

-   :lucide-terminal:{ .lg .middle } **CLI reference**

    ---

    Every `praxis` subcommand, its flags, and what it writes to disk.

    [:octicons-arrow-right-24: CLI](cli/overview.md)

-   :lucide-puzzle:{ .lg .middle } **Plugins & Marketplace**

    ---

    Extend Praxis with workspace detectors, pedagogy modules, and shareable
    Cognitive Profile packages.

    [:octicons-arrow-right-24: Plugins](plugins/overview.md)

</div>

## What Praxis is

Praxis sits between you and a coding agent (Claude Code, Codex, OpenCode, the
Anthropic API, or any compatible provider). For every interaction it composes
an *effective behavior* from:

1. A **Cognitive Profile** — your long-lived behavioral contract with the
   agent. Autonomy level, code-generation rules, explanation depth.
2. An optional **Runtime Mode** overlay — a short-lived adjustment ("review
   mode", "exploration mode") layered on top of the active profile.
3. **Workspace context** — the repo, branch, languages, and project type
   detected from your current directory.
4. **Pedagogy signals** — what concepts you already know, so explanations
   match your familiarity instead of starting from scratch every time.
5. **Layered memory** — session, project, organizational, and personal
   scopes that persist across runs.

The result is projected onto whatever file structure the underlying agent
expects (instructions files, memory files, configuration). Praxis is the
*composition layer*; the agent stays the agent.

## What Praxis is not

- Not an agent loop. It doesn't call tools, manage turns, or speak the
  Anthropic / OpenAI tool-use protocol — those belong to the provider.
- Not a chat UI. The TUI is a control surface for *configuring* an
  interaction; it doesn't replace `claude`, `codex`, or your editor.
- Not a model wrapper. Praxis is provider-agnostic and ships adapters for
  multiple agents rather than embedding one.

See [Roadmap](reference/roadmap.md) for what's shipped and what's planned.

## Project status

Praxis is in active development. Interfaces may still shift between minor
versions. The codebase lives at
[`michael-duren/praxis`](https://github.com/michael-duren/praxis).
