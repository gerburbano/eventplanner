# ADR-0008: Generative UI via typed cards rendered from authoritative data

- **Status:** Proposed
- **Date:** 2026-12-16
- **Related:** agent-design §5

## Context
A modern chat interface for planning needs rich, interactive elements inline (vendor carousels,
quote comparison tables, approval and booking cards, multiple-choice questions). Letting the
model emit arbitrary HTML/markup is unsafe and inconsistent. Letting it emit prices in prose
risks hallucinated numbers.

## Decision
The agent calls a `present` tool with a typed card spec (`kind` + **entity IDs** + optional
short note). The Agent Gateway relays it as an SSE `card` event. `packages/ui-cards` renders it
by fetching the entities from the API. Card kinds are a closed, versioned union in
`packages/contracts`. Unknown kinds render a safe fallback. Approval prompts for `always_ask`
tools render as cards too.

## Options considered
| Option | Pros | Cons |
|---|---|---|
| Typed cards from IDs (chosen) | Safe, consistent, data is always authoritative, easy to test | New card kinds need a deploy |
| Model-generated markup/JSX | Unlimited flexibility | Injection risk, inconsistent UX, hallucinated data |
| Text only | Simple | Poor UX for comparison and approval |

## Consequences
- Card renderers are shared between chat and the plan workspace.
- Adding a card kind requires a contract change, a renderer, an agent prompt mention and evals.
