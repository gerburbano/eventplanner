# Domain model

Status: **Draft v0.1**.

## Entities and aggregates

```mermaid
erDiagram
  USER ||--o{ MEMBERSHIP : has
  ORG ||--o{ MEMBERSHIP : has
  ORG ||--|| VENDOR : "is (when type=vendor)"
  VENDOR ||--o{ LISTING : offers
  LISTING ||--o{ PACKAGE : has
  LISTING ||--o{ PRICE_RULE : priced_by
  LISTING ||--o{ AVAILABILITY_BLOCK : has
  USER ||--o{ COLLABORATOR : "is"
  EVENT ||--o{ COLLABORATOR : "planned by"
  WORKSPACE ||--o{ EVENT : owns
  WORKSPACE ||--o{ MEMBERSHIP : has
  EVENT ||--|| BRIEF : has
  BRIEF ||--o{ SEGMENT : "ceremony / reception / session…"
  BOOKING ||--o{ INVOICE : "billed by"
  EVENT ||--o{ PLAN_ITEM : "budget line / timeline item / task"
  EVENT ||--o{ SHORTLIST_ENTRY : has
  EVENT ||--o{ CONVERSATION : has
  EVENT ||--o{ QUOTE_REQUEST : issues
  QUOTE_REQUEST }o--|| LISTING : "sent to"
  QUOTE_REQUEST ||--o| QUOTE : answered_by
  QUOTE ||--o{ QUOTE_LINE : contains
  QUOTE ||--o| BOOKING : becomes
  BOOKING ||--o{ PAYMENT : paid_by
  BOOKING ||--o| REVIEW : reviewed_by
  EVENT ||--o{ THREAD : has
  THREAD }o--|| VENDOR : with
  THREAD ||--o{ MESSAGE : contains
```

| Aggregate | Root | Invariants (examples) |
|---|---|---|
| Vendor | `Vendor` | Payouts enabled only after the payment provider's KYC passes. A listing is published only when required fields and at least one photo exist |
| Listing | `Listing` | `capacity_min <= capacity_max`. Price rules don't overlap for the same unit and date range |
| Event | `Event` | One brief per event. Budget lines are in the event's currency. Total committed ≤ budget unless the planner overrides |
| QuoteRequest | `QuoteRequest` | One open RFQ per (event, listing). Expires at `expires_at` |
| Quote | `Quote` | Immutable once `submitted`. A revision creates a new version |
| Booking | `Booking` | Exactly one confirmed booking per quote. Confirmation requires a valid confirmation token |
| Conversation | `Conversation` | Belongs to one event. Any collaborator with `editor` or `owner` role may post. Maps to exactly one agent session |
| Workspace | `Workspace` | A personal or `planner_company` org. Company workspaces hold billing details and the approval policy (F-008) |

`Event.type ∈ { wedding, corporate, birthday }` in the MVP. Birthday subtypes: `kids`,
`milestone`, with a `surprise` flag and an `at_home` flag (no venue). Corporate subtypes: `offsite`, `conference`,
`company_party`, `client_event`, `meeting`. Weddings use segments (`ceremony`, `reception`,
`rehearsal_dinner`).

## Key value objects
- `Money { amount_minor: int, currency: ISO4217 }`
- `DateWindow { start: date, end: date, flexible: bool }`, `EventTime { start: timestamptz, end, tz: IANA }`
- `Location { lat, lng, address?, place_id?, radius_km? }`
- `GuestCount { expected: int, min?: int, max?: int }`
- `StyleTags string[]` (controlled vocabulary + free text)

## State machines

### QuoteRequest / Quote
```mermaid
stateDiagram-v2
  [*] --> sent
  sent --> viewed: vendor opens
  viewed --> quoted: vendor submits quote
  sent --> quoted
  sent --> declined: vendor declines
  viewed --> declined
  sent --> expired: expires_at
  viewed --> expired
  quoted --> superseded: vendor revises
  quoted --> accepted: booking proposal confirmed
  quoted --> lapsed: quote valid_until passes
```

### Booking
```mermaid
stateDiagram-v2
  [*] --> proposed: agent or planner proposes from a quote
  proposed --> awaiting_vendor: planner confirms (token), if vendor must accept
  proposed --> awaiting_payment: planner confirms (token), instant-book listing
  awaiting_vendor --> awaiting_payment: vendor accepts
  awaiting_vendor --> rejected: vendor rejects or times out
  awaiting_payment --> confirmed: deposit succeeded (provider webhook)
  awaiting_payment --> lapsed: payment window passes
  confirmed --> completed: event date passed + balance settled
  confirmed --> cancelled: per cancellation policy
  proposed --> withdrawn: planner discards
```

## Domain events (outbox)
`event.created`, `brief.updated`, `listing.published`, `quote_request.sent`,
`quote.submitted`, `quote_request.expired`, `booking.proposed`, `booking.confirmed`,
`booking.cancelled`, `payment.succeeded`, `payment.refunded`, `message.sent`, `review.submitted`.
