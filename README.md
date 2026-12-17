# Confetti — agent-first event planning marketplace

> **Confetti** is a working codename. Rename freely.
>
> **MVP scope:** both sides of the marketplace from day one, and **weddings, corporate events
> and birthday parties** only. Hosted on **AWS** ([ADR-0011](docs/adr/0011-cloud-platform-aws.md)).

Confetti is a two-sided marketplace where **planners** (couples planning a wedding, teams
organizing corporate offsites, conferences and company parties, and families and friends
throwing birthday parties) plan an event by *talking to an AI planning agent*, and
**vendors** (venues, caterers, photographers, DJs, florists, rentals…) list their services and
answer quote requests, also with help from an agent.

**Agent-first, both ways:** people can plan by chatting with *our* agent in the web app, and
*their own* AI agents (a personal assistant, a company's ops agent, a venue's booking agent) can
use Confetti directly through an **MCP server and a public REST API**. Both work on the planner
side and the vendor side ([ADR-0012](docs/adr/0012-multi-channel-action-layer.md)).

In the web app, the chat is the primary interface, not a widget on the side. The agent turns a loose brief
("120-guest wedding in Austin next October, around $45k, garden ceremony") into a structured plan.
It searches the marketplace, requests and compares quotes, and prepares bookings. Every
commitment of money or of a vendor's time needs an explicit human confirmation.

## Status

**Phase 0: architecture and specs.** The repo has no application code yet, on purpose.
Code starts only once the specs for a milestone are `Approved` (see
[ADR-0002](docs/adr/0002-spec-driven-development.md)).

## Where to start reading

| Document | What it is |
|---|---|
| [docs/architecture/overview.md](docs/architecture/overview.md) | System context, containers, key flows, cross-cutting concerns |
| [docs/architecture/agent-design.md](docs/architecture/agent-design.md) | Agents, tool catalog, permission model, prompts, evals |
| [docs/architecture/domain-model.md](docs/architecture/domain-model.md) | Entities, aggregates, state machines |
| [docs/adr/](docs/adr/README.md) | Architecture Decision Records (why things are the way they are) |
| [docs/specs/](docs/specs/README.md) | Feature specs with acceptance criteria, which are the contract code is written against |
| [docs/roadmap.md](docs/roadmap.md) | Milestones and which specs they contain |
| [docs/glossary.md](docs/glossary.md) | Shared vocabulary |
| [CLAUDE.md](CLAUDE.md) | Working rules for coding agents (and humans) in this repo |

## Planned repository layout (created as milestones start)

```
apps/
  web/            Next.js chat-first web app (planner + vendor surfaces)
  api/            Fastify API: action layer, domain modules, web BFF, MCP server (/mcp),
                  REST API (/v1), Agent + Tool Gateway, approvals, OAuth grants, webhooks
agents/           Managed Agents definitions as files (agent.md, environment.yaml), synced with `ant apply`
packages/
  domain/         Pure domain model + business rules (no I/O)
  contracts/      Zod schemas shared by API, tools and UI cards (single source of truth)
  ui-cards/       React renderers for agent "cards" (vendor shortlist, quote compare, booking…)
  db/             Drizzle schema + migrations (Postgres + pgvector)
evals/            Agent behaviour evals derived from spec acceptance criteria
infra/            AWS CDK stacks (ADR-0011)
docs/             Architecture, ADRs, specs (this phase)
```
