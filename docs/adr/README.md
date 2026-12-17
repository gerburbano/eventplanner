# Architecture Decision Records

We record significant decisions (hard to reverse, cross-cutting, or contested) as ADRs, using
[0000-template.md](0000-template.md). Process: [ADR-0001](0001-record-architecture-decisions.md).

| ADR | Title | Status |
|---|---|---|
| [0001](0001-record-architecture-decisions.md) | Record architecture decisions | Accepted |
| [0002](0002-spec-driven-development.md) | Spec-driven development workflow | Accepted |
| [0003](0003-typescript-monorepo.md) | TypeScript monorepo (pnpm + Turborepo) | Proposed |
| [0004](0004-modular-monolith.md) | Modular monolith with an outbox for the backend | Proposed |
| [0005](0005-claude-managed-agents-for-agent-runtime.md) | Claude Managed Agents as the agent runtime | Proposed |
| [0006](0006-postgres-pgvector-search.md) | PostgreSQL + pgvector as system of record and hybrid search | Proposed |
| [0007](0007-human-confirmation-for-commitments.md) | Human control over commitments, on every channel | Proposed |
| [0008](0008-generative-ui-cards.md) | Generative UI via typed cards rendered from authoritative data | Proposed |
| [0009](0009-payments-stripe-connect.md) | Marketplace payments via Stripe Connect | Proposed |
| [0010](0010-authentication.md) | Authentication via a hosted identity provider | Proposed |
| [0011](0011-cloud-platform-aws.md) | Cloud platform: AWS (compared with Azure) | Proposed |
| [0012](0012-multi-channel-action-layer.md) | One action layer, four channels (human UI, built-in agent, MCP, REST) | Proposed |
| [0013](0013-delegated-access-for-external-agents.md) | Delegated access for external agents (OAuth 2.1, scopes, mandates) | Proposed |

"Proposed" ADRs are recommendations awaiting sign-off. Flip them to "Accepted" in a PR (with
any changes) before the milestone that depends on them starts.
