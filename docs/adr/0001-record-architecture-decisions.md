# ADR-0001: Record architecture decisions

- **Status:** Accepted
- **Date:** 2026-12-16
- **Related:** ADR-0002

## Context
The project will be built largely with AI coding agents working alongside humans. Agents and new
contributors need the *why* behind the structure, or they will "fix" deliberate choices.

## Decision
Use lightweight ADRs (Michael Nygard format) in `docs/adr/`, numbered sequentially, one decision
per file. An accepted ADR's decision is never edited. A change creates a new ADR that supersedes
it, and the old one's status is updated to point at the new one.

## Consequences
- Decisions are reviewable in PRs next to the code they affect.
- A little overhead per decision. Keep ADRs short (one page).
