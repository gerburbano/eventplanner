# Feature specs

Specs are the contract that code and agent behaviour are built and tested against
([ADR-0002](../adr/0002-spec-driven-development.md)).

## Lifecycle

| Status | Meaning | Who moves it |
|---|---|---|
| `Draft` | Being written. Open questions allowed | Author |
| `Review` | Ready for product, engineering and design review in a PR | Author |
| `Approved` | Agreed. Implementation may start. Changes need a PR that edits the spec | Reviewers |
| `Implementing` | Code in progress. The traceability table is being filled in | Implementer |
| `Done` | All ACs and EVs pass in CI. Shipped | Implementer |
| `Superseded` | Replaced by another spec (linked) | Author |

## IDs
- Spec: `F-NNN`. Functional requirement: `F-NNN FR-n`. Acceptance criterion: `F-NNN AC-n`.
  Agent eval scenario: `F-NNN EV-n`. Non-functional: `F-NNN NFR-n`.
- IDs are never reused or renumbered. Retired items are struck through.

## Writing guidance
- Describe **observable behaviour**, not implementation. Put the "how" in ADRs or a short
  "Implementation notes" section.
- Every FR must be covered by at least one AC or EV.
- Agent-facing behaviour gets EV scenarios: a starting state, a user message sequence, the
  expected tool usage and constraints on the response, and a pass/fail rule.
- Keep each spec reviewable in under 15 minutes. Split if it grows.
- **Every spec has a Channels table** (ADR-0012): each action, the side it serves, and its
  coverage on web UI, built-in agent and external agents (MCP / REST). Missing coverage is an
  explicit, justified exception. The channel-parity suite tests the table.

## Index

| Spec | Title | Status | Milestone |
|---|---|---|---|
| [F-001](F-001-conversational-event-brief.md) | Conversational event brief | Draft | M1 |
| [F-002](F-002-vendor-onboarding-and-listings.md) | Vendor onboarding and AI-assisted listings | Draft | M2 |
| [F-003](F-003-agent-vendor-discovery.md) | Agent-driven vendor discovery and shortlisting | Draft | M3 |
| [F-004](F-004-quote-requests.md) | Quote requests and comparison (async) | Draft | M4 |
| [F-005](F-005-booking-and-payments.md) | Booking proposals, confirmation and deposits | Draft | M5 |
| [F-006](F-006-event-plan-workspace.md) | Event plan workspace (budget, timeline, checklist) | Draft | M1 |
| [F-007](F-007-planner-vendor-messaging.md) | Planner–vendor messaging with agent drafts | Draft | M4 |
| [F-008](F-008-collaboration-and-company-workspaces.md) | Co-planners and company workspaces | Draft | M1 / M5 |
| [F-009](F-009-agent-access-mcp-and-api.md) | Agent access: MCP server and public API (both sides) | Draft | M0 + every milestone |
| [NFR](non-functional-requirements.md) | Cross-cutting non-functional requirements | Draft | All |
