# ADR-0003: TypeScript monorepo (pnpm + Turborepo)

- **Status:** Proposed
- **Date:** 2026-12-16

## Context
We need a web app with rich streaming chat UI, an API, shared schemas between tools, API and UI
cards, and agent definitions. The team is small, so one language end to end reduces context
switching. Agent tool schemas must match API contracts exactly.

## Decision
A single TypeScript monorepo managed with **pnpm workspaces + Turborepo**:
- `apps/web`: **Next.js** (App Router, React Server Components) + Tailwind + a headless
  component library.
- `apps/api`: **Fastify** on Node.js LTS. Same codebase builds the `worker` entrypoint.
- `packages/contracts`: **Zod** schemas. JSON Schemas for agent tools are *generated* from these.
- `packages/db`: **Drizzle ORM** + SQL migrations.
- Anthropic access via the official `@anthropic-ai/sdk` (and the `ant` CLI for agent config sync).
- Testing: Vitest (unit and integration with Testcontainers Postgres), Playwright (E2E).
- Infrastructure: AWS CDK in TypeScript (`infra/`), see ADR-0011.
- Claude access: `@anthropic-ai/aws-sdk` (`AnthropicAws`) for Claude Platform on AWS.

## Options considered
| Option | Pros | Cons |
|---|---|---|
| TS everywhere (chosen) | Shared types/schemas, one toolchain, strong SDK support, great streaming-UI ecosystem | Node is weaker for heavy data/ML work (not needed in v1) |
| Python API + TS web | Strong data/ML ecosystem | Schema duplication across languages, two toolchains |
| Go API + TS web | Performance, simple deploys | Slower iteration on product logic, schema duplication |

## Consequences
- One `contracts` change updates tools, API validation and UI types together.
- If a data-heavy service appears later (for example ranking ML), it can be its own service in
  another language behind an API.
