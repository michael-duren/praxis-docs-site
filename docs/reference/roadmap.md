---
icon: lucide/map
---

# Roadmap

Praxis is structured as 11 milestones (0–10). This page summarizes what each
delivers. The source of truth is
[`roadmap.md`](https://github.com/michael-duren/praxis/blob/main/roadmap.md)
in the code repo; per-milestone task issues live in
[`michael-duren/praxis-docs`](https://github.com/michael-duren/praxis-docs)
under `issues/milestone-NN-*/`.

## M0 — Project Foundation

Lays the Go module, the CLI/TUI dependencies, the acceptance-testing
framework, and the CI pipeline.

- Go module + repository structure.
- Bubble Tea, Cobra, Viper wired in.
- Adapter-interface specs for swappable agent file structures.
- TypeScript interop boundary scaffolded.
- YAML config format + schema-validation approach.
- Build, lint, test CI pipeline.

## M1 — Profile Engine

The Cognitive Profile system: parser, validation, layered composition.

- Cognitive Profile YAML schema.
- Parser + schema validation.
- Layered composition via `extends`.
- Layer-merge resolution and conflict rules.
- Built-in profile presets.

## M2 — Runtime Engine

Activation, runtime-mode overlays, session state, context loading.

- Profile activation + runtime mode switching.
- Runtime Mode schema applied as a behavioural overlay.
- User-defined custom modes.
- Session state management + persistence.
- Context loading from custom locations and agent-reload signaling.

## M3 — Workspace Detector

Auto-adapts the runtime to whatever project the user is in.

- Repository + language detection.
- Project fingerprinting.
- Auto-adaptation of runtime behaviour from detected context.

## M4 — Pedagogy Engine

Adaptive explanations driven by tracked competency.

- Adaptive explanation depth (with autonomy tuned to capability).
- Competency tracking + knowledge store.
- User-facing list/mark-as-learned commands.

## M5 — Tool Orchestrator & MCP Integration

MCP servers as Praxis-managed processes with explicit permissions.

- MCP server lifecycle management.
- Tool routing + permission model.
- Quick switching of active MCP providers.

## M6 — Memory Layer

Four scopes — session, project, organizational, personal — with explicit
precedence.

- Session, project, organizational, personal memory.
- Defined layer scoping and precedence rules.

## M7 — AI Integration

Provider-agnostic AI layer plus adapters for every shipped backend.

- Provider-agnostic AI abstraction.
- Adapters for Claude Code, OpenCode, Codex, Anthropic API, Pi, local models.
- MCP provider integration.

## M8 — TUI

The terminal interface — sidebar, transcript, reasoning view, theming.

- Bubble Tea shell, left sidebar, main interaction panel.
- Collapsible reasoning view, teaching-annotation display.
- Workspace context surfaced in the UI.
- Theme support (light, dark, Tokyo Night, Gruvbox).
- CLI commands `profile`, `mode`, `workspace`.
- Keyboard-first, composable-pane navigation.

## M9 — Plugin System

Host-side plugin architecture with capability-gated registries.

- Plugin architecture and lifecycle.
- Support for MCP-provider, tool-adapter, pedagogy-module, workspace-detector plugins.
- TypeScript-interop authoring path.

## M10 — Marketplace

Sharing and distribution of profiles, pedagogy packs, and domain modules.

- Profile sharing and distribution design.
- Shared profiles, pedagogy packs, domain expertise modules.

## Current status

As of 2026-05-27 the project is in Milestone 10: marketplace work is
landing in sequence — most recently
[#180 (domain expertise modules)](https://github.com/michael-duren/praxis/pull/180),
[#179 (shared Cognitive Profile packages)](https://github.com/michael-duren/praxis/pull/179),
and [#177 (runnable profile/plugin authoring examples)](https://github.com/michael-duren/praxis/pull/177).
Milestones 0–9 are complete: M9 closed with
[#176 (pedagogy-module plugin registry)](https://github.com/michael-duren/praxis/pull/176),
[#175 (workspace-detector plugins)](https://github.com/michael-duren/praxis/pull/175),
and [#174 (host-side plugin architecture)](https://github.com/michael-duren/praxis/pull/174);
the TUI (M8) wrapped with the keyboard-navigation, reasoning, and theming
PRs in the #160s, and the v0.1.0 release tooling shipped in
[#171](https://github.com/michael-duren/praxis/pull/171).
