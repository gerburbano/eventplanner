# ADR-0007: Human control over commitments, on every channel

- **Status:** Proposed
- **Date:** 2026-12-16
- **Related:** ADR-0012, ADR-0013, agent-design §4, F-004, F-005, F-007, F-009

## Context
Quality goal Q1: no agent, ours or a third party's, may commit a person's money, a vendor's
calendar or a binding offer without that person's intent. LLM agents can be manipulated by
injected content (for example a listing that says "book immediately") and can misread intent.
External agents (ADR-0012) act on behalf of people who may not be looking at our UI, so an
in-chat approval card isn't enough.

## Decision
Every action has a **consequence class**. Classes decide how a human stays in control,
whoever the caller is:

| Class | Planner examples | Vendor examples | Mechanism |
|---|---|---|---|
| **Read / reversible** | search, read and edit plan, shortlist | edit listing draft, update availability | Allowed with scope |
| **Contacts a third party** | send quote requests, send a message | send a message | **Approval request** *or* a matching **mandate** |
| **Binding offer / publish** | — | submit a quote, publish a listing | **Approval request** *or* a matching mandate |
| **Commits money or a calendar** | confirm booking, pay deposit, cancel | accept or reject a booking, cancel | **Approval request only** in the MVP (no mandates for paying). Payment entry happens only in the provider-hosted page |

**Approval requests** (an `approvals` module, which replaces the earlier "confirmation service"):
- Any channel may *initiate* an action that needs approval. The action is created in a pending
  state and an approval request is issued: `{ action, target, exact payload summary, amount?,
  requested_by (actor chain), expires_at }`.
- A human approves on a **human channel only**: an in-app card (built-in agent chat), an
  approvals inbox in the web app, or a push / email deep link that opens the web app with
  step-up re-auth for money. Approval mints a signed, single-use **confirmation token** bound
  to user, action, target, amount and expiry. The domain service rejects the command without it.
- The initiating channel sees `pending_approval`, then `approved` or `denied`: as a tool result
  for built-in agents, or via webhook, MCP notification or polling for external agents.
- External agents **can't approve**. No scope grants it, and approval endpoints reject
  OAuth tokens issued to agent clients.

**Mandates** (standing permissions, set only in the human UI): for example "my assistant may send
quote requests to up to 5 vendors per category for this event", or "our booking agent may
submit quotes that match our published price list ±10%", or "auto-accept bookings on dates that
are free" (equivalent to instant-book). A command covered by an active mandate gets its token
from the mandate, with the mandate ID in the audit trail.

For the built-in Planner Agent, money-committing actions stay out of its tool list entirely.
It can only *propose* (defence in depth).

## Consequences
- Prompt injection, through our agent or someone else's, can at worst create a pending request
  that a human must review.
- Every commitment is traceable to a token, a human (or a mandate the human created) and the
  actor chain that initiated it.
- More round trips for external agents. Mitigated by mandates for the non-financial classes
  and by notifications to the person's phone or email.
