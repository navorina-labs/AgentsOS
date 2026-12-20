# Changelog

All notable changes to AI Context OS are documented here.

The project uses synchronized versions for the published npm packages:

- `@context-os/schemas`
- `@context-os/eval`
- `context-os`

## 0.1.0 - Unreleased

Initial framework release candidate.

### Added

- `context-os` CLI for scaffolding, validating, routing, scoring, auditing, and maintaining Context OS installations.
- Project profiles for `minimal`, `saas`, `agent-tool`, and `oss-library`.
- JSON schemas for core manifests, routing maps, and evaluation question banks.
- Routing evaluation, dry-run budget checks, graph index generation, drift checks, and bootstrap CI utilities.
- Operational readiness commands: `doctor`, `check`, `maturity`, `audit`, `cores verify`, and `contracts verify`.
- Agent adapter installers for `AGENTS.md`, `CLAUDE.md`, and GitHub Copilot instructions.
- Reference SaaS implementation that passes the Operational maturity gate.
- Release verification and tarball install smoke tests for npm packages.
- Design system maturity guide for agents (eight intent scorecard, levels, reading order, trust levels) and a `design-system-core` subcore template.
- `SKILL.md` so the Context OS protocol installs with `npx skills add navorina-labs/AgentsOS --skill context-os`; patterns from popular design system skills in the design system maturity guide.
- UI journey review practice: show built flows as a canvas of real captures with an evidence index, using `OffloopHQ/ui-journey-review`.
- UI research practice: study references before building, label how each finding is known, end with one recommendation. Based on `ui-research` from `emilkowalski/skills`.

### Notes

- This is a framework and CLI release, not a hosted service.
- npm publishing should follow `docs/releasing.md`.
