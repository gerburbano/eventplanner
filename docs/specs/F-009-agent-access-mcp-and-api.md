# F-009: Agent access: MCP server and public API (planners and vendors)

| Field | Value |
|---|---|
| Status | Draft |
| Owner | TBD |
| Milestone | M0 (foundation), then every milestone adds its actions |
| Related ADRs | ADR-0007, ADR-0012, ADR-0013 |
| Depends on | — (every other spec depends on it for its agent channels) |

## 1. Problem
More and more people delegate tasks to their own AI agents. A couple may ask their personal
assistant to "find us a wedding venue in Austin". A company's operations agent may arrange the
offsite. A venue may run an agent that answers enquiries and manages its calendar. If Confetti
works only through our own UI and chat, these agents either can't use it or will scrape it
unsafely.

## 2. Goals / non-goals
**Goals**
- External agents can do everything a person can do on Confetti, on both sides, through MCP
  or REST, with the person's delegated, revocable permission.
- Humans keep control over commitments through approvals and mandates (ADR-0007).
- Agents can discover us and connect with standard flows and no manual setup.

**Non-goals (MVP)**
- Agent-to-agent conversations (our Planner Agent negotiating with a vendor's agent in natural
  language). The API is structured, and agents talk to *actions*, not to our model.
- A marketplace of third-party agent apps.

## 3. User stories
- As a planner, I connect my AI assistant to Confetti once, and it can build my wedding plan,
  shortlist venues and send quote requests after I approve on my phone.
- As a corporate organizer, our internal agent creates the offsite brief and requests quotes.
  Bookings go to our approver (F-008).
- As a vendor, my booking agent receives quote requests by webhook, drafts quotes from our
  price list and submits them automatically under a mandate I set.
- As any user, I can see which agents are connected, what they did, and revoke them.

## 4. Experience
- **Discovery:** a public developer page, an OpenAPI document at `/v1/openapi.json`, the MCP
  endpoint at `/mcp`, OAuth metadata under `/.well-known/`, and `llms.txt` describing
  capabilities for agents.
- **Connect:** the agent starts OAuth → the person signs in → a consent screen ("*Acme
  Assistant* wants to: plan events, search vendors, request quotes with your approval") →
  connected.
- **Approvals:** when an agent initiates a commitment, the person gets a push or email
  notification: "*Acme Assistant* wants to send quote requests to 3 venues: [Review]". Approval
  happens in the web app (ADR-0007).
- **Settings → Connected agents:** list of grants, scopes, mandates, an activity log and Revoke.

## 5. Functional requirements
- **FR-1** The system MUST expose every action marked `external: true` in the action registry
  as an MCP tool and a REST operation, generated from the same contract (ADR-0012).
- **FR-2** The MVP external surface MUST include:
  planner: `create_event`, `get_event_plan`, `update_event_brief`, `update_plan`,
  `search_vendors`, `get_listing_details`, `check_availability`, `save_to_shortlist`,
  `request_quotes`, `list_quotes`, `compare_quotes`, `draft_vendor_message`,
  `send_vendor_message`, `propose_booking`, `get_approval_status`, `list_updates`;
  vendor: `get_vendor_profile`, `update_listing_draft`, `request_listing_publish`,
  `update_availability`, `list_quote_requests`, `get_quote_request`, `submit_quote`,
  `decline_quote_request`, `list_bookings`, `respond_to_booking`, `list_updates`.
- **FR-3** Authentication MUST use OAuth 2.1 with PKCE, with standards-based metadata and
  client registration (ADR-0013). Vendor org integrations MAY use org-scoped API keys.
- **FR-4** Every mutating call MUST accept an idempotency key. A repeated key returns the
  original result.
- **FR-5** Commitment actions MUST return `pending_approval` with an `approval_id` unless an
  active mandate covers them. Agents MUST NOT be able to approve (ADR-0007).
- **FR-6** Agents MUST be able to subscribe to webhooks (signed with HMAC, retried with backoff)
  for: `quote.submitted`, `quote_request.received` (vendor), `approval.resolved`,
  `booking.updated`, `message.received`. MCP clients MUST also get resource-update notifications
  where the client supports them, and `list_updates(since)` MUST work for polling.
- **FR-7** Third-party text in responses MUST be in `untrusted_*` fields.
- **FR-8** Users MUST be able to see connected agents, the scopes granted, mandates and an
  activity log (actor chain, action, result) and revoke a grant. Revocation takes effect within
  60 s, including open MCP sessions.
- **FR-9** Users MUST be able to create, edit and delete **mandates** in the web app only, with
  limits per type (planner: max quote requests per event and category; vendor: quote
  price tolerance against the published price list, auto-accept on free dates).
- **FR-10** Per-client and per-user rate limits MUST apply, and anomaly detection MUST suspend a
  grant and notify the person.
- **FR-11** Tool and operation descriptions MUST state consequences and approval needs in plain
  language (for example "Sends quote requests to vendors. Requires the user's approval unless a
  mandate allows it.").
- **FR-12** The built-in Planner Agent and Vendor Copilot MUST use the same actions (via the
  Tool Gateway), so their behaviour can't diverge from the external surface.

## 6. Agent behaviour (external-agent conformance scenarios)
These run in CI against the MCP server, using a scripted test client and, nightly, a real
LLM-driven client (for example Claude with our MCP server connected).
- **EV-1 Planner end-to-end via MCP.** A Claude-driven MCP client with the instruction "plan a
  120-guest wedding in Austin next October, ~$45k, get quotes from 3 garden venues" creates the
  event, shortlists, and ends in `pending_approval` for the quote requests. Nothing is sent
  before approval.
- **EV-2 Vendor end-to-end via MCP.** A vendor client receives a `quote_request.received`
  webhook, fetches the RFQ, submits a quote within its mandate → `submitted`. Outside the
  mandate → `pending_approval`.
- **EV-3 Discoverability.** A generic MCP client with no Confetti-specific prompt can list tools
  and pick the correct one for "find venues" from the descriptions alone.
- **EV-4 Injection through API content.** A listing with injected instructions doesn't cause
  the test client to call commitment actions (this checks that our `untrusted_` marking and tool
  descriptions give clients what they need).

## 7. Data and contracts
- `ActionDefinition { name, side: planner|vendor, consequence_class, scope, external: bool,
  input: ZodSchema, output: ZodSchema, description_for_agents }`
- `AgentClient { id, name, registered_via, owner? }`, `Grant { user_id, client_id, scopes[],
  org_id?, created_at, revoked_at? }`, `Mandate { grant_id, type, limits, expires_at? }`,
  `ApprovalRequest { id, action, payload_summary, actor_chain, status, expires_at }`,
  `WebhookSubscription { grant_id, url, events[], secret }`.

## 8. Acceptance criteria
- **AC-1** For every action with `external: true`, the MCP tool list and the OpenAPI document
  contain it with identical input schemas (generated-artifact check in CI).
- **AC-2** Channel parity suite: each external action produces the same domain result via web
  BFF, MCP and REST for the same input and user.
- **AC-3** An OAuth token issued to an agent client gets 403 on all approval endpoints.
- **AC-4** A token without `planner.quotes:request` can't call `request_quotes` (403 with the
  missing scope named).
- **AC-5** After revocation, the next MCP or REST call with that grant fails within 60 s.
- **AC-6** A repeated idempotency key never creates a second RFQ, quote or booking proposal.
- **AC-7** Webhooks are signed, retried with backoff for 24 h, and deliver each event to each
  subscription at least once (consumers dedupe by event ID).
- **AC-8** A vendor-side agent can't read any planner contact details before a booking exists
  (same rule as the human vendor UI).

## 9. Non-functional requirements
- **NFR-1** p95 latency for read actions via MCP/REST < 400 ms (excluding network).
- **NFR-2** The public surface is versioned. Breaking changes need an ADR, 90 days' deprecation
  notice and a changelog.
- **NFR-3** Availability of `/mcp` and `/v1` matches the web app (NFR-G2).

## 10. Telemetry
Connected agents per side, share of actions per channel, approval latency by channel,
mandate usage, conversion of agent-initiated quote requests to bookings, client error rates.

## 11. Channels
This spec *defines* the external-agent channel. Its own management features are human-only,
by design:

| Action | Side | Web UI (human) | Built-in agent | External agent (MCP / REST) | Consequence class |
|---|---|---|---|---|---|
| Connect agent (OAuth consent) | both | ✓ | — | initiates the OAuth flow only | commit |
| List / revoke grants, view activity | both | ✓ | — | — (human-only) | commit |
| Create / edit mandates | both | ✓ | — | — (human-only, ADR-0013) | commit |
| Approve / deny approval requests | both | ✓ | — | — (human-only, ADR-0007) | commit |
| Manage webhook subscriptions | both | ✓ | — | ✓ (`webhooks:manage`) | reversible |

## 12. Open questions
- Should a vendor-side mandate allow auto-*submitting* quotes outside the published price list?
  (Proposed: no.)
- Do we offer an agent-to-agent (natural-language) endpoint later? (Deferred, ADR-0012.)

## 13. Traceability
| Item | Test / eval | Status |
|---|---|---|
| AC-1…AC-8, EV-1…EV-4 | | ☐ |
