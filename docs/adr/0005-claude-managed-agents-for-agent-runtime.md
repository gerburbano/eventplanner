# ADR-0005: Claude Managed Agents as the agent runtime

- **Status:** Proposed
- **Date:** 2026-12-16
- **Related:** agent-design.md, ADR-0007, F-001, F-004

## Context
The Planner Agent runs multi-turn conversations in which the model chooses its own tool calls.
Some calls take hours or days (waiting on vendor quotes). We need versioned agent configs that
can be promoted between environments and gated by evals, per-call approval for sensitive tools,
reconnect-safe streaming, and per-conversation cost caps.

## Decision
Use **Claude Managed Agents** (Anthropic-hosted agent loop) with:
- Model `claude-opus-5-5` for Planner and Vendor Copilot, effort tuned per agent with evals.
  A `claude-haiku-5-5` worker subagent for read-heavy sub-tasks in phase 2.
- **Custom tools only** (run by our Tool Gateway as the end user). The built-in sandbox toolset
  is disabled. The environment has limited networking with no allowed hosts.
- **Async tools enabled** on every session, so the conversation continues while quote requests
  are outstanding.
- **Permission policies**: `always_allow` for reads and reversible plan edits, `always_ask` for
  actions that contact vendors. Money-moving actions are not tools at all (ADR-0007).
- **Session budgets** for per-conversation spend caps.
- Agent and environment definitions as files in `agents/`, synced with `ant apply` from CI.
  Sessions pin agent versions.
- Accessed through **Claude Platform on AWS** (ADR-0011): IAM auth from ECS task roles, AWS
  Marketplace billing, same Managed Agents feature set as the Claude API.
- Refusal handling: the SDK's client-side fallback middleware (server-side `fallbacks` isn't
  confirmed on Claude Platform on AWS), plus a neutral UI fallback.
- All runtime access goes through an `AgentRuntime` port in the Agent Gateway, so the app
  doesn't depend on Managed Agents specifics.

## Options considered
| Option | Pros | Cons |
|---|---|---|
| Managed Agents (chosen) | No loop or session state to host. Versioned agents. Built-in async tools, approvals, budgets, memory stores, session viewer | Beta. Bills session runtime on top of tokens. Session history retained until we delete it. Not ZDR/HIPAA-eligible today |
| Messages API + SDK Tool Runner / manual loop, self-hosted | Full control. No beta dependency. ZDR possible. Token-only billing | We build session persistence, async waits, approvals, versioning and reconnect logic ourselves |
| Claude Agent SDK (self-hosted Claude Code harness) | Batteries-included filesystem/coding agent | Built for coding/filesystem tasks rather than a consumer chat with domain tools. We would still host it |

## Consequences
- Less infrastructure to build in M0. Most work goes into tools, contracts and evals.
- We must delete sessions and memory stores as part of data-deletion and retention jobs
  (privacy §8.3).
- Vendor lock-in risk is mitigated by the `AgentRuntime` port. The Messages API adapter is the
  documented fallback. Revisit if ZDR becomes a requirement, if runtime cost per conversation
  exceeds the budget target, or if beta terms change materially.
