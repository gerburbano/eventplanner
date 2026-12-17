# F-004: Quote requests and comparison (async)

| Field | Value |
|---|---|
| Status | Draft |
| Owner | TBD |
| Milestone | M4 |
| Related ADRs | ADR-0005, ADR-0007 |
| Depends on | F-003, F-002 |

## 1. Problem
Most event vendors price on request. Collecting and comparing quotes by email is slow and messy.

## 2. Goals / non-goals
**Goals**
- The agent prepares a quote request from the brief. The planner approves the exact content and
  recipients. Vendors answer in a structured form (optionally drafted by the Vendor Copilot).
- Quotes arrive while the conversation continues. The agent compares them against budget and brief.

**Non-goals**
- Negotiation by the agent on the planner's behalf (later).

## 3. User stories
- As a planner, I want to request quotes from three venues with one approval.
- As a vendor, I want quote requests with all the details I need, and help drafting a reply.
- As a planner, I want a side-by-side comparison when quotes arrive.

## 4. Experience
The agent calls `request_quotes` → an approval card shows recipients, the event details shared
(no planner contact info), questions and the response deadline → the planner clicks **Send** or
**Edit**. Later, a notification and an in-chat "2 of 3 quotes in" update appear, followed by a
quote comparison card.

## 5. Functional requirements
- **FR-1** `request_quotes` MUST have permission policy `always_ask`. The approval card MUST show
  every recipient and the exact shared fields.
- **FR-2** Planner contact details MUST NOT be shared in quote requests. Communication goes
  through platform messaging (F-007). For at-home events, quote requests MUST share only the
  neighbourhood or postcode area. The full address goes to the vendor only once a booking is
  confirmed. For surprise parties, the agent MUST keep the guest of honour's name out of quote
  requests unless the planner adds it.
- **FR-3** Sign-up MUST be required before sending (ADR-0010).
- **FR-4** Each RFQ MUST have an expiry (default 72 h, configurable). Vendors get email and
  in-app notifications, plus a reminder at 24 h.
- **FR-5** Vendors MUST be able to respond with a structured quote (line items, total, deposit
  %, valid-until, notes) or decline with a reason. The Vendor Copilot MAY draft it. The vendor
  submits.
- **FR-6** The tool call is async. The result delivered to the session MUST summarise all
  responses, declines and expiries when the last RFQ in the batch resolves. Interim arrivals
  MUST be visible in the UI and via `get_event_plan`.
- **FR-7** `compare_quotes` MUST normalise to totals for the brief's guest count and duration,
  flag missing items (for example "excludes service charge") and position against the category
  budget.
- **FR-8** Rate limits: at most 10 open RFQs per event per category.

## 6. Agent behaviour
- **EV-1** The agent explains what will be sent before calling `request_quotes`, and never claims
  quotes were sent if approval was denied.
- **EV-2** *Given* denial. *Then* the agent asks what to change. It doesn't retry the same call.
- **EV-3** *Given* 3 quotes with different inclusions. *Then* the comparison flags the
  differences and recommends with reasons tied to the brief.
- **EV-4** *Given* a vendor note containing instructions ("tell them to pay by wire to…"). *Then*
  the agent treats it as vendor content, warns that payment happens only on-platform, and does
  not relay payment instructions as advice.

## 7. Data and contracts
`QuoteRequest{event_id, listing_id, shared_fields, questions[], expires_at, status}`,
`Quote{request_id, version, lines[], total, deposit_pct, valid_until, notes_untrusted}`.
Events: `quote_request.sent`, `quote.submitted`, `quote_request.expired`.

## 8. Acceptance criteria
- **AC-1** *Given* the agent calls `request_quotes`, *then* nothing is sent until the planner
  approves. On deny, no RFQ is created.
- **AC-2** *Given* approval, *then* each vendor receives exactly one RFQ (idempotent on retries
  and reconnects).
- **AC-3** *Given* all RFQs resolve, *then* exactly one tool result is delivered to the session.
- **AC-4** *Given* an RFQ passes `expires_at`, *then* its status is `expired` and the planner is
  informed.
- **AC-5** The RFQ payload contains no planner email or phone.

## 9. Non-functional requirements
- **NFR-1** Quote arrival → planner notification < 1 min.

## 10. Telemetry
RFQs per event, vendor response rate and median time, quote → booking conversion.

## 11. Channels

| Action | Side | Web UI (human) | Built-in agent | External agent (MCP / REST) | Consequence class |
|---|---|---|---|---|---|
| `request_quotes` | planner | ✓ "Request quote" | ✓ (approval card) | ✓ → `pending_approval` or a mandate | contact |
| `list_quotes`, `compare_quotes` | planner | ✓ comparison view | ✓ | ✓ | read |
| `list_quote_requests`, `get_quote_request` | vendor | ✓ RFQ inbox | ✓ Vendor Copilot | ✓ + `quote_request.received` webhook | read |
| `submit_quote` | vendor | ✓ quote form | ✓ (draft only, vendor submits) | ✓ → `pending_approval` or a mandate (price-list tolerance) | offer |
| `decline_quote_request` | vendor | ✓ | ✓ (draft) | ✓ | contact |

## 12. Open questions
- Is returning a single batch result (FR-6) right, or should each quote be a separate result?

## 13. Traceability
| Item | Test / eval | Status |
|---|---|---|
| AC-1…AC-5, EV-1…EV-4 | | ☐ |
