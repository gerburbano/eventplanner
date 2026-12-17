# Architecture overview

Status: **Draft v0.3** (scope confirmed 2026-12-16; agent access added as a core requirement). Format: loosely arc42 + C4. Decisions referenced as ADR-NNNN.

## 1. Purpose and scope

Confetti is an agent-first, two-sided marketplace for planning events.

- **Planners** describe an event in natural language. A *Planner Agent* turns that into a
  structured **Event Plan** (brief, budget, timeline, checklist), finds matching **vendors**,
  requests **quotes**, compares them and prepares **bookings** for the planner to confirm and pay.
- **Vendors** onboard their business and listings, manage availability and answer quote
  requests. A *Vendor Copilot* agent drafts listings from their existing material (price sheets,
  websites, PDFs) and drafts quote responses for them to approve.
- **Confetti** takes a commission on bookings that are paid through the platform.

### 1.1 Core requirement: agents and humans, on both sides

Confetti must be fully usable by **AI agents acting on behalf of a person** *and* by **humans**,
for **planners and vendors** alike ([ADR-0012](../adr/0012-multi-channel-action-layer.md)):

| | Human interface | Agent interface |
|---|---|---|
| **Planner side** | Web app: chat with the built-in Planner Agent + plan workspace | The planner's own AI agent (personal assistant, company ops agent) via **MCP** or **REST** |
| **Vendor side** | Web app: vendor dashboard + Vendor Copilot chat | The vendor's own AI agent or booking system via **MCP** or **REST** + webhooks |

All four quadrants call the same **action layer**. External agents connect with delegated OAuth
([ADR-0013](../adr/0013-delegated-access-for-external-agents.md)). A human stays in control
of every commitment through approvals and mandates
([ADR-0007](../adr/0007-human-confirmation-for-commitments.md)). "Agent-first" therefore means
two things: the built-in chat is the primary human UI, *and* the platform is a first-class
service for other people's agents.

### 1.2 MVP scope (confirmed)

- **Both sides of the marketplace from day one.** The MVP launches with the planner experience
  *and* the vendor experience (onboarding, listings, availability, quote responses, bookings,
  payouts). Neither is a "later" milestone. Vendor onboarding opens first as a private beta, so
  there is supply when planners arrive (see [roadmap](../roadmap.md)).
- **Event types: weddings, corporate events and birthday parties.**

| Event type | Subtypes in MVP | What makes it different |
|---|---|---|
| **Wedding** | Ceremony, reception, rehearsal dinner (as *segments* of one event) | Long lead time (6–18 months). 50–250 guests. Many vendor categories. Couples plan together, often with family or a professional planner. Emotional and high-stakes: tone and trust matter |
| **Corporate** | Offsite / retreat, conference or summit (≤ 500 attendees), company party, client event, meeting | Shorter lead time (weeks to months). Company buyer: budget owners, approvals, invoices with company billing details, cost centres. Several colleagues collaborate. AV and production matter |
| **Birthday party** | Kids' party, milestone birthday (30th, 40th, 50th…), surprise party | Short lead time (1–8 weeks). Smaller budgets (often $300–$10k) and 10–100 guests. Often **at home or at a party venue** (vendors come to you). Kids' parties centre on entertainment and activities, with **child-safety** expectations for vendors. Surprise parties are planned by friends and family, and the guest of honour must not see the plan. Price-sensitive and fast-moving: instant-book and quick quotes matter |

Other event types (baby showers, graduations, anniversaries, public ticketed events…) are
**out of scope for the MVP**. The agent says so politely and offers a waitlist (F-001 FR-11).

MVP vendor categories (shared catalogue, tagged by the event types they serve):
venues (including party venues and private dining rooms), catering, bar service, photography,
videography, florals and décor (including balloons), music (DJ / band), hair and makeup,
officiants, cakes and desserts, rentals (furniture, tableware, tents, inflatables), AV and
production, team-building and activities, **entertainment** (magicians, characters, face
painting, kids' activities), photo booths, transport.

Also out of scope for the MVP: ticketing and RSVPs, guest-facing websites, native mobile apps
(the responsive web app comes first), and multi-currency payouts outside the launch market.

## 2. Quality goals (in priority order)

| # | Quality | Scenario / target |
|---|---|---|
| Q1 | **Trust and safety** | The agent never books, pays or messages a vendor without an explicit user action. 0 unauthorized commitments. |
| Q2 | **Conversational responsiveness** | First streamed token in under 2 s p50 and under 5 s p95. Marketplace tool calls under 500 ms p95. |
| Q3 | **Plan quality** | An agent-built shortlist satisfies the hard constraints of the brief (date, capacity, budget ceiling, location) in at least 95% of eval scenarios. |
| Q4 | **Evolvability** | Agent prompts, tools and models can change independently of app deploys (versioned agents), and every behaviour change is gated by evals. |
| Q5 | **Cost control** | LLM and agent runtime cost per planned event is tracked, with a budget per conversation (see §8.5). |
| Q7 | **Agent interoperability** | Every planner and vendor capability is available to external agents (MCP + REST) with parity to the UI. A generic MCP client can complete the planner and vendor end-to-end flows (F-009 EV-1, EV-2). |
| Q6 | **Privacy** | Guest lists and contact details are minimised in agent context. Users can delete their data, including agent session history. |

## 3. System context (C4 level 1)

```mermaid
flowchart LR
  planner([Planner]) -- web app: chat, approve, pay --> C[Confetti]
  vendor([Vendor]) -- web app: listings, quotes, approve --> C
  pagent[["Planner's AI agent<br/>(acts on behalf of planner)"]] -- MCP / REST, OAuth --> C
  vagent[["Vendor's AI agent<br/>or booking system"]] -- MCP / REST + webhooks, OAuth --> C
  C -- webhooks, notifications --> pagent
  C -- webhooks, notifications --> vagent
  admin([Ops / Trust & Safety]) -- moderation, disputes --> C
  C -- agent sessions, custom tool calls --> MA["Claude Managed Agents<br/>(via Claude Platform on AWS)"]
  C -- payments, payouts, KYC --> PSP["Payment provider<br/>(Stripe Connect)"]
  C -- email / SMS --> NOTIF["Email + SMS<br/>(Amazon SES / End User Messaging)"]
  C -- geocoding, places --> MAPS[Maps / geocoding API]
  C -- optional calendar sync --> CAL[Google / Microsoft calendars]
```

## 4. Containers (C4 level 2)

```mermaid
flowchart TB
  subgraph Browser
    WEB[Web app<br/>Next.js + React<br/>planner + vendor UIs, chat, cards]
  end
  EXT[["External agents<br/>(planner- or vendor-side)"]]
  subgraph Confetti backend
    API[API service<br/>Fastify / TypeScript<br/>modular monolith]
    WRK[Worker<br/>jobs: outbox, notifications,<br/>embeddings, reminders]
    PG[(PostgreSQL<br/>+ pgvector)]
    REDIS[(Redis<br/>pub/sub, rate limits, cache)]
    S3[(Object storage<br/>photos, documents)]
  end
  MA[Claude Managed Agents]
  PSP[Stripe Connect]

  WEB -- HTTPS JSON + SSE --> API
  EXT -- "MCP (/mcp) and REST (/v1), OAuth 2.1" --> API
  API -- signed webhooks --> EXT
  API --- PG
  API --- REDIS
  API --- S3
  WRK --- PG
  WRK --- REDIS
  API -- sessions / events / tool results --> MA
  MA -- event stream (SSE) --> API
  API -- payment intents --> PSP
  PSP -- webhooks --> API
```

- The **browser never talks to Anthropic directly.** All agent traffic goes through the
  API's Agent Gateway, which owns credentials, authorization and the transcript mirror.
- One deployable API (a modular monolith, [ADR-0004](../adr/0004-modular-monolith.md)) plus
  one worker process from the same codebase. We split services out only once a module's scaling
  or ownership needs prove it.

## 5. API components (C4 level 3)

```mermaid
flowchart LR
  subgraph API service
    BFF[Web BFF routes]
    MCP[MCP server adapter<br/>generated tools]
    REST[REST /v1 adapter<br/>generated OpenAPI]
    GW[Agent Gateway<br/>built-in agent sessions, SSE relay,<br/>reconnect + dedupe]
    TG[Tool Gateway<br/>built-in agent tool dispatch]
    ACT[Action layer<br/>registry, authz, scopes,<br/>consequence class, idempotency]
    AP[Approvals<br/>approval requests, mandates,<br/>confirmation tokens]
    OA[OAuth / Grants<br/>clients, consent, scopes]
    WH[Webhooks<br/>subscriptions, signed delivery]
    subgraph Domain modules
      ID[Identity & Accounts]
      EV[Events & Plans]
      MK[Marketplace Catalog]
      SR[Search & Matching]
      QT[Quotes]
      BK[Bookings]
      PY[Payments]
      MS[Messaging]
      RV[Reviews]
      NT[Notifications]
    end
  end
  GW --> TG
  BFF & MCP & REST & TG --> ACT
  MCP & REST --> OA
  ACT --> AP
  ACT --> EV & MK & SR & QT & BK & MS
  BK --> PY
  QT & BK & MS --> WH
  QT --> NT
  MS --> NT
```

| Module | Responsibility | Owns tables (indicative) |
|---|---|---|
| Identity & Accounts | Users, vendor organizations, memberships, roles, auth sessions | `users`, `orgs`, `memberships` |
| Events & Plans | Event brief, budget lines, timeline, checklist, guests (counts only in v1) | `events`, `plan_items`, `budget_lines` |
| Marketplace Catalog | Vendors, listings, packages, price rules, media, availability | `vendors`, `listings`, `price_rules`, `availability` |
| Search & Matching | Hybrid (filters + full text + vectors) retrieval and constraint ranking | `listing_embeddings`, search views |
| Quotes | Quote requests, vendor responses, expiry, comparison | `quote_requests`, `quotes`, `quote_lines` |
| Bookings | Booking state machine, holds, cancellations | `bookings`, `booking_events` |
| Payments | Deposits, balances, refunds, payouts via the payment provider | `payments`, `payouts`, `ledger_entries` |
| Messaging | Planner–vendor threads (human to human; the agent may draft) | `threads`, `messages` |
| Reviews | Post-event reviews and ratings | `reviews` |
| Notifications | Email, SMS and in-app delivery, preferences | `notifications` |
| Agent Gateway | Maps a *Conversation* to a Managed Agents *session*. Relays events to the browser. Handles reconnects. | `conversations`, `agent_events` |
| Tool Gateway | Maps built-in agent custom tool calls to actions with the triggering user's authz context. Records each call exactly once. | `tool_calls` |
| Action layer | The single registry of planner and vendor actions: schema, scope, consequence class, authz policy, idempotency, actor chain ([ADR-0012](../adr/0012-multi-channel-action-layer.md)) | `idempotency_keys`, `action_log` |
| MCP / REST adapters | Expose external actions as MCP tools and `/v1` operations, generated from the registry | — |
| OAuth / Grants | Agent clients, consent, scoped grants, revocation ([ADR-0013](../adr/0013-delegated-access-for-external-agents.md)) | `agent_clients`, `grants` |
| Approvals | Approval requests, mandates, signed single-use confirmation tokens ([ADR-0007](../adr/0007-human-confirmation-for-commitments.md)) | `approval_requests`, `mandates`, `confirmations` |
| Webhooks | Subscriptions and signed, retried delivery of domain events to external agents | `webhook_subscriptions`, `webhook_deliveries` |

Modules talk to each other only through their public TypeScript interfaces, plus domain events
written to an **outbox** table and processed by the worker. No module reads another module's
tables.

## 6. Key runtime flows

### 6.1 A chat turn with tool calls

```mermaid
sequenceDiagram
  autonumber
  participant B as Browser
  participant GW as Agent Gateway
  participant MA as Managed Agents
  participant TG as Tool Gateway
  participant SR as Search
  B->>GW: POST /conversations/:id/messages {text}
  GW->>MA: events.send(user.message)
  MA-->>GW: stream: agent.message deltas, agent.custom_tool_use(search_vendors)
  GW-->>B: SSE: text deltas, "searching vendors…" status
  GW->>TG: dispatch(tool_use, authz=user)
  TG->>SR: searchVendors(constraints)
  SR-->>TG: results
  TG-->>GW: result + ui card payload
  GW->>MA: events.send(user.custom_tool_result)
  GW-->>B: SSE: card {kind: vendor_shortlist}
  MA-->>GW: agent.message (summary), session idle
  GW-->>B: SSE: done
```

### 6.2 Async quote request (hours to days)

The agent asks for permission. The planner approves in the UI. The request goes to the vendors.
Each vendor answers on its own schedule. Async tools
([ADR-0005](../adr/0005-claude-managed-agents-for-agent-runtime.md)) let the conversation carry on
while quotes are outstanding. When a vendor replies, the result is delivered into the session and
the planner is notified.

```mermaid
sequenceDiagram
  participant MA as Managed Agents
  participant GW as Agent Gateway
  participant B as Browser
  participant QT as Quotes
  participant V as Vendor
  MA-->>GW: agent.custom_tool_use(request_quotes) [ask]
  GW-->>B: approval card "Send quote request to 3 vendors?"
  B->>GW: Approve
  GW->>MA: user.tool_confirmation(allow)
  GW->>QT: createQuoteRequests(...)
  QT-->>V: email + vendor inbox
  Note over MA,B: Conversation continues while quotes are pending
  V->>QT: submits quote (via Vendor Copilot draft)
  QT->>GW: quote.received (outbox)
  GW->>MA: user.custom_tool_result(quotes so far)
  GW-->>B: notification + quote comparison card
```

### 6.3 Booking (the agent proposes, the human commits; the same flow applies when an external agent proposes)

```mermaid
sequenceDiagram
  participant MA as Managed Agents
  participant TG as Tool Gateway
  participant BK as Bookings
  participant B as Browser
  participant CF as Approvals
  participant PY as Payments
  MA->>TG: propose_booking(quote_id)
  TG->>BK: createProposal (state=proposed)
  TG-->>B: booking card with terms and a [Confirm & pay deposit] button
  Note over MA: The model has no tool that confirms or pays
  B->>CF: user clicks Confirm (re-auth if needed)
  CF->>BK: confirm(proposal, signed token)
  BK->>PY: create payment intent (deposit)
  PY-->>B: payment UI (provider-hosted)
  PY->>BK: webhook payment_succeeded → state=confirmed
  BK-->>MA: (next turn) booking status visible via get_event_plan
```

### 6.4 An external planner agent requests quotes (approval out of band)

```mermaid
sequenceDiagram
  participant XA as Planner's AI agent
  participant MCP as MCP server
  participant ACT as Action layer
  participant AP as Approvals
  participant P as Planner (phone / web)
  participant QT as Quotes
  XA->>MCP: tools/call request_quotes {event, listings[3]} (OAuth token)
  MCP->>ACT: execute(actor = planner via mcp_client:acme)
  ACT->>AP: needs approval? (no matching mandate)
  AP-->>P: push / email: "Acme Assistant wants to send 3 quote requests" [Review]
  ACT-->>XA: {status: pending_approval, approval_id}
  P->>AP: Approve in web app
  AP->>QT: execute with confirmation token
  QT-->>XA: webhook approval.resolved + quote_request.sent
  Note over XA,QT: Later: quote.submitted webhooks, or list_updates polling
```

### 6.5 A vendor's agent answers a quote request under a mandate

```mermaid
sequenceDiagram
  participant QT as Quotes
  participant WH as Webhooks
  participant VA as Vendor's agent
  participant REST as REST /v1
  participant AP as Approvals
  QT->>WH: quote_request.received
  WH-->>VA: signed webhook
  VA->>REST: GET /v1/quote-requests/:id
  VA->>REST: POST /v1/quote-requests/:id/quotes (Idempotency-Key)
  REST->>AP: mandate "match published prices ±10%" covers it?
  alt covered
    AP-->>REST: token from mandate → quote submitted
  else not covered
    AP-->>REST: pending_approval (vendor member notified)
  end
```

## 7. Data architecture

- **PostgreSQL** is the system of record ([ADR-0006](../adr/0006-postgres-pgvector-search.md)).
  Money is stored as integer minor units plus an ISO 4217 currency. Times are stored as
  `timestamptz` plus the event's IANA timezone.
- **pgvector** holds listing embeddings for semantic search ("rustic barn feel"), combined with
  structured filters (capacity, date availability, geo radius, price band) in one hybrid query.
- **Outbox pattern** for domain events (`quote.received`, `booking.confirmed`…), processed by
  the worker. This gives at-least-once delivery, with idempotent consumers.
- **Agent transcript mirror**: the Gateway stores every agent event it relays (`agent_events`)
  for UI history, audit, support and evals, independently of Managed Agents retention.
- **Object storage** for vendor media and uploaded documents. Images get resized by the worker.

See [domain-model.md](domain-model.md) for entities and state machines.

## 8. Cross-cutting concerns

### 8.1 Security and authorization
- Auth: email magic link + OAuth (Google, Apple) via a hosted identity provider
  ([ADR-0010](../adr/0010-authentication.md)). Short-lived session cookies. Step-up re-auth
  before payment.
- Authorization lives in domain services (policy functions per module). The Tool Gateway calls
  services **as the end user**: the agent can see and do no more than the collaborator whose
  message triggered the turn (F-008).
- Commitments (sending a quote request, messaging a vendor, booking, paying, cancelling) follow
  [ADR-0007](../adr/0007-human-confirmation-for-commitments.md).

### 8.2 Prompt-injection posture
Vendor-written content (listing descriptions, quote notes, messages) is untrusted input to the
Planner Agent. Mitigations: tool results wrap vendor text in clearly delimited fields. No tool
lets vendor content trigger an action without the planner's confirmation. Contact details are
not exposed to the agent. The agent's sandbox has no outbound network access. Evals include
injection scenarios (see agent-design §7).

### 8.3 Privacy
- Minimise personal data in agent context: guest *counts* rather than guest lists in v1. No
  payment details ever.
- Data deletion cascades to Managed Agents sessions and memory stores (delete via API) and to
  the transcript mirror.
- Retention: agent session history is deleted N days after the event ends (open question OQ-3).

### 8.4 Observability
OpenTelemetry traces span browser → API → tool calls → domain services, with the Managed Agents
session ID and event IDs as span attributes. We use the Console session viewer for agent-level
debugging. Product analytics events are defined per spec (a "Telemetry" section in each spec).

### 8.5 Cost management
- A **session budget** per conversation (a hard dollar cap on Managed Agents), with a graceful
  "let's continue tomorrow" UX when it is reached.
- Prompt-cache-friendly agent design: a stable system prompt and a deterministic tool list.
- Per-route effort tuning and a cheaper worker model for bulk listing analysis (agent-design §3).
- Session budget and effort **per event type**: birthday conversations get a smaller budget than
  weddings, because booking values are smaller (R-11).
- Dashboard: cost per conversation, per planned event, per booking.

### 8.6 Internationalisation
v1 has one launch market (one currency and language), but all models carry currency, locale and
timezone from day one.

## 9. Deployment view (initial)

Recommended cloud: **AWS**, compared against Azure in
[ADR-0011](../adr/0011-cloud-platform-aws.md). The deciding factor is that Claude Managed Agents
is available through Claude Platform on AWS (Anthropic-operated, IAM auth, AWS Marketplace
billing, same feature set as the Claude API). Microsoft Foundry on Azure does not offer it.

| Component | AWS service |
|---|---|
| Web (Next.js) | ECS Fargate container behind CloudFront (or AWS Amplify Hosting) |
| API + Worker | ECS Fargate services behind an Application Load Balancer (idle timeout raised for SSE) |
| Postgres | Amazon RDS for PostgreSQL (Multi-AZ) with `pgvector` |
| Redis | Amazon ElastiCache (Valkey/Redis OSS) |
| Object storage + CDN | Amazon S3 + CloudFront |
| Email / SMS | Amazon SES, AWS End User Messaging (SMS) |
| Secrets / keys | AWS Secrets Manager, KMS |
| Identity | Amazon Cognito *or* a hosted IdP ([ADR-0010](../adr/0010-authentication.md)) |
| Observability | CloudWatch + AWS X-Ray / ADOT (OpenTelemetry) |
| Infrastructure as code | AWS CDK (TypeScript) |
| Agents | Claude Managed Agents via **Claude Platform on AWS**, configs in `agents/`, synced by CI with `ant apply` |
| Payments | Stripe Connect (cloud-agnostic) |

Environments: `dev` (per-PR previews), `staging` (has its own agent versions), `prod`.
Agent versions are promoted between environments along with app releases.

## 10. Risks and open questions

| ID | Item | Mitigation / next step |
|---|---|---|
| R-1 | Managed Agents is a beta product. API shape or pricing may change. | Isolate it behind the Agent Gateway port (`AgentRuntime` interface). Keep a Messages API + Tool Runner adapter feasible ([ADR-0005](../adr/0005-claude-managed-agents-for-agent-runtime.md)). |
| R-2 | Cold-start marketplace: too few vendors at launch. Both sides launch on day one, so this is the top business risk. | Private vendor beta opens weeks before planners launch. F-002 AI-assisted onboarding. Curated seed listings in the launch city for both wedding and corporate categories. Launch gate: minimum listings per category (roadmap). |
| R-6 | Corporate buyers expect invoices, approvals and sometimes SSO and security reviews. | F-008 covers company workspaces, invoices and approvers in the MVP. SAML SSO and security questionnaires come after the MVP. |
| R-8 | External agents abusing the API (spam RFQs to vendors, scraping the catalogue). | Scoped OAuth grants, rate limits, anomaly suspension, approvals or mandates for anything that contacts vendors (F-009 FR-10). |
| R-9 | Third-party agents mis-describing what they're doing to the person. | Approval requests show our own server-generated summary of the exact payload, never the agent's description. |
| R-10 | Child safety at kids' birthday parties. | Kids' entertainment vendors must declare background checks and liability insurance (F-002 FR-1d), shown as badges. Ops verification process before launch (OQ-5). |
| R-11 | Unit economics on small birthday bookings ($300–$1,000): agent cost per conversation could eat the commission. | Cost per conversation is tracked per event type (§8.5). Lower session budget and effort for birthday conversations, tuned with evals. Instant-book shortens conversations. |
| R-7 | Wedding lead times (6–18 months) mean bookings and payouts span long periods. | Cancellation policy snapshots, scheduled balance payments (post-MVP), and long-lived quote validity are modelled from day one. |
| R-3 | Vendors don't answer quote requests fast. | SLAs, reminders and expiry in F-004. The agent sets expectations. |
| R-4 | Agent hallucinating prices or availability. | The agent may state prices only from tool results. Evals enforce it. Cards render data from the DB, not from model text. |
| R-5 | Chargebacks and disputes. | Deposits held by the payment provider. Ops dispute tooling (later milestone). |
| OQ-1 | Launch market (city / country)? | Event types **resolved**: weddings, corporate events and birthday parties. Launch geography still open. Assumed: one US metro. |
| OQ-5 | How do we verify child-safety claims (background checks, insurance) for kids' entertainment vendors? | Ops and legal. MVP proposal: self-attestation + document upload + manual review before the badge shows. |
| OQ-2 | Commission model (planner fee, vendor fee, or both)? | Product decision. Affects F-005. |
| OQ-3 | Retention period for agent transcripts? | Legal review. |
| OQ-4 | Do vendors get their own conversational agent in v1 or just drafting assistance? | Assumed drafting-only (F-002, F-004). |

## 11. Decision index

See [docs/adr/README.md](../adr/README.md).
