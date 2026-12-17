# ADR-0012: One action layer, four channels (human UI, built-in agent, MCP, REST)

- **Status:** Proposed
- **Date:** 2026-12-16
- **Related:** ADR-0005, ADR-0007, ADR-0013, F-009

## Context
Core requirement: the system must be usable **by AI agents acting on behalf of a person** (a
couple's personal assistant agent, a company's procurement agent, a venue's booking agent) **and
by humans** through a UI, on **both sides** of the marketplace. If each channel is built
separately, behaviour, validation and authorization drift, and the agent channels lag behind
the UI.

## Decision
Every capability is defined once as an **action** in an application layer
(`apps/api/src/actions/`), with its input and output schema in `packages/contracts` (Zod), its
**consequence class** (ADR-0007), its required **OAuth scope** (ADR-0013) and its authorization
policy. Four channels are thin adapters over the same actions:

| Channel | Who uses it | Transport |
|---|---|---|
| **Web app** | Planners and vendors (humans) | HTTPS JSON + SSE (BFF routes) |
| **Built-in agents** (Planner Agent, Vendor Copilot) | Humans chatting in our UI | Managed Agents custom tools → Tool Gateway → actions |
| **MCP server** (`/mcp`) | External AI agents and assistants of planners or vendors | MCP over Streamable HTTP, OAuth 2.1 (ADR-0013) |
| **Public REST API** (`/v1`) | Agent frameworks without MCP, vendor booking systems, integrators | REST + OpenAPI 3.1, webhooks, OAuth 2.1 |

Rules:
1. **Parity:** a planner or vendor capability is "done" only when it is available on every channel
   its spec's channel matrix lists. By default that is all four. Exceptions are explicit (for
   example payment card entry is human-only, in a provider-hosted page).
2. **No channel-specific business logic.** Adapters map transport ↔ action only.
3. MCP tools and REST operations are **generated** from the action registry (names,
   descriptions, JSON Schemas), so they can't drift. Tool descriptions are written for agents:
   what the action does, its consequences, and when approval is needed.
4. Responses mark third-party text with an `untrusted_` field prefix (vendor descriptions,
   messages, notes), so every agent client can treat it as data.
5. Every mutating action accepts an **idempotency key**. Long-running actions return a
   resource with status (for example `quote_request_batch`) instead of blocking.
6. Change notifications go to all channels: SSE for the web UI, Managed Agents tool results
   for built-in agents, **webhooks** and MCP resource-update notifications for external agents,
   plus a `list_updates(since)` action for agents that poll.
7. Every action records an **actor chain**: `{ user, on_behalf_of_org?, via: web | builtin_agent |
   mcp_client:<id> | api_client:<id> }`.

## Options considered
| Option | Pros | Cons |
|---|---|---|
| Action layer + generated MCP/REST (chosen) | One source of truth. Agent channels are first class. Parity is testable | Upfront registry design. Tool descriptions need care |
| REST API only, external agents adapt | Familiar | Poor agent ergonomics, no tool discovery, every agent re-implements wrappers |
| Separate agent-facing service | Independent evolution | Duplicated rules. Drift between UI and agent behaviour |
| Agent-to-agent protocol (A2A-style) endpoint where our Planner Agent talks to theirs | Natural "agent talks to agent" | Puts a model in the middle of every external call (cost, latency, non-determinism). Deferred: can be added later as a fifth channel on the same actions |

## Consequences
- Our built-in Planner Agent is "just another client". Its tools are a curated subset of the
  same actions (agent-design §4), so evals of our agent also exercise the public surface.
- Contract tests run every action through each channel adapter (channel-parity suite in CI).
- Public API versioning (`/v1`, MCP tool versioning via additive changes plus deprecation notices)
  becomes a commitment to third parties. Breaking changes need an ADR.
