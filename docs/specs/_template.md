# F-NNN: <Feature title>

| Field | Value |
|---|---|
| Status | Draft |
| Owner | <name> |
| Milestone | M? |
| Related ADRs | ADR-XXXX |
| Depends on | F-XXX |

## 1. Problem
Who has what problem, and why it matters now.

## 2. Goals / non-goals
**Goals**
- …

**Non-goals**
- …

## 3. User stories
- As a <role>, I want <capability> so that <benefit>.

## 4. Experience
Conversation sketch (chat-first), the cards shown, and the equivalent non-chat UI.

## 5. Functional requirements
- **FR-1** The system MUST …

## 6. Agent behaviour
Tools involved (with permission policy), prompting rules, and eval scenarios:
- **EV-1** *Given* … *When the user says* "…" *Then* the agent calls … and does not …

## 7. Data and contracts
Entities touched, new fields, API endpoints, tool schemas (as Zod sketches), domain events.

## 8. Acceptance criteria
- **AC-1** *Given* … *When* … *Then* …

## 9. Non-functional requirements
- **NFR-1** …

## 10. Telemetry
Product events and metrics that tell us whether this works.

## 11. Channels
Every capability must work for humans and agents on the side(s) it serves (ADR-0012). List the
actions and how each channel covers them. Mark gaps as explicit exceptions with a reason.

| Action | Side | Web UI (human) | Built-in agent | External agent (MCP / REST) | Consequence class |
|---|---|---|---|---|---|
| `action_name` | planner / vendor | ✓ | tool / — | ✓ | read / contact / offer / commit |

## 12. Open questions
- …

## 13. Traceability
| Item | Test / eval | Status |
|---|---|---|
| AC-1 | | ☐ |
