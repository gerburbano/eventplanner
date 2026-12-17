# F-007: Planner–vendor messaging with agent drafts

| Field | Value |
|---|---|
| Status | Draft |
| Owner | TBD |
| Milestone | M4 |
| Related ADRs | ADR-0007 |
| Depends on | F-004 |

## 1. Problem
Planners and vendors need to clarify details. Off-platform contact undermines trust and
commission. Writing good vendor messages is effort the agent can save.

## 2. Goals / non-goals
**Goals**
- Threads per (event, vendor), with email notifications and reply-by-email.
- The agent drafts messages from context. Only humans send.

**Non-goals**
- Real-time chat between humans, or voice and video.

## 5. Functional requirements
- **FR-1** `draft_vendor_message` MUST create a draft visible in the thread composer. It MUST NOT send.
- **FR-2** Sending MUST be a user UI action.
- **FR-3** Messages MUST be scanned for contact-detail sharing before a booking exists. Flagged
  messages are masked, with a notice to both parties.
- **FR-4** The Planner Agent MAY read thread messages via `get_event_plan` (summarised) to
  answer questions. Vendor messages are untrusted content.
- **FR-5** Vendors MAY use the Vendor Copilot to draft replies.

## 6. Agent behaviour
- **EV-1** *When the user says* "ask the venue if we can bring our own cake". *Then* a draft is
  created and the agent tells the user to review and send it.
- **EV-2** The agent never says a message was sent.

## 8. Acceptance criteria
- **AC-1** No API path lets the agent's tool credentials send a message.
- **AC-2** Reply-by-email lands in the correct thread and notifies the other party.
- **AC-3** A phone number in a pre-booking message is masked on display.

## 11. Channels

| Action | Side | Web UI (human) | Built-in agent | External agent (MCP / REST) | Consequence class |
|---|---|---|---|---|---|
| `draft_vendor_message` | planner, vendor | ✓ composer | ✓ | ✓ | reversible |
| `send_vendor_message` | planner, vendor | ✓ Send | — (draft only) | ✓ → `pending_approval` or a mandate | contact |
| `list_messages` | planner, vendor | ✓ | ✓ (summarised) | ✓ + `message.received` webhook | read |

AC-1 still holds for the built-in agent. External agents send only through approval or a
mandate (ADR-0007).

## 13. Traceability
| Item | Test / eval | Status |
|---|---|---|
| AC-1…AC-3, EV-1…EV-2 | | ☐ |
