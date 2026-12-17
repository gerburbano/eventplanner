# ADR-0013: Delegated access for external agents (OAuth 2.1, scopes, mandates)

- **Status:** Proposed
- **Date:** 2026-12-16
- **Related:** ADR-0007, ADR-0010, ADR-0012, F-009

## Context
External agents act **on behalf of a person** (a planner, or a member of a vendor org). We must
know which person and which agent client is acting, limit what the agent may do, let the
person revoke access, and keep commitments under human control (ADR-0007), without forcing
the person into our UI for every step.

## Decision
- **OAuth 2.1 authorization code + PKCE** on our identity layer (ADR-0010), as the MCP
  authorization spec expects. We publish protected-resource and authorization-server metadata
  (`/.well-known/oauth-protected-resource`, `/.well-known/oauth-authorization-server`) and
  support dynamic client registration / client ID metadata documents, so MCP clients connect
  without manual setup. API keys only for server-to-server vendor integrations (org-scoped,
  rotated, never for planners).
- **Consent screen** names the agent client, the account or org, and the requested scopes in
  plain language. A vendor member can grant only scopes their org role allows.
- **Scopes** by side and consequence class:

| Scope | Allows |
|---|---|
| `planner.events:read` / `planner.events:write` | Read and edit briefs and plans, shortlists |
| `marketplace:read` | Search and read listings and availability |
| `planner.quotes:request` | Create quote requests (subject to approval or a mandate, ADR-0007) |
| `planner.bookings:propose` | Create booking proposals (confirmation always via approval) |
| `planner.messages:draft` / `planner.messages:send` | Draft or send vendor messages (send needs approval or a mandate) |
| `vendor.listings:read` / `vendor.listings:write` | Manage listing drafts and availability (publish needs approval) |
| `vendor.quotes:respond` | Read RFQs, submit quotes or declines (subject to approval or a mandate) |
| `vendor.bookings:respond` | Accept or reject bookings (subject to approval or a mandate) |
| `webhooks:manage` | Manage webhook subscriptions for the granted resources |

- Short-lived access tokens (≤ 1 h) and rotating refresh tokens. Grants are listed under
  **Settings → Connected agents** (both sides), where they can be revoked instantly.
- **Mandates:** a person can give a connected agent standing permission for specific
  commitment types within limits (ADR-0007). Mandates are created only in the human UI, never
  through an agent channel.
- Per-client and per-user rate limits. An anomaly check (for example a burst of RFQs) suspends
  the grant and notifies the person.

## Options considered
| Option | Pros | Cons |
|---|---|---|
| OAuth 2.1 + scopes + mandates (chosen) | Standard for MCP. Revocable. Least privilege. Auditable | Needs an OAuth authorization server (via the IdP or a library) |
| Personal API keys | Simple | Easily leaked, no consent UX, no per-agent identity |
| Shared credentials / browser automation by agents | No work for us | Unsafe, breaks on UI changes, no attribution |

## Consequences
- The IdP choice (ADR-0010) must support acting as an OAuth 2.1 authorization server for
  third-party clients. This weighs on Cognito vs alternatives in the M0 spike.
- Each external agent client is a distinct, auditable actor (ADR-0012 actor chain).
