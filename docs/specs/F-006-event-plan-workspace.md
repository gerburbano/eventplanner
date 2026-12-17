# F-006: Event plan workspace (budget, timeline, checklist)

| Field | Value |
|---|---|
| Status | Draft |
| Owner | TBD |
| Milestone | M1 |
| Related ADRs | ADR-0008 |
| Depends on | F-001 |

## 1. Problem
A conversation is a great way to make decisions and a poor way to see the whole plan. Planners
need a persistent, glanceable view that stays in sync with the chat.

## 2. Goals / non-goals
**Goals**
- A plan workspace beside (desktop) or behind a tab (mobile) the chat: brief, budget by
  category, timeline to event day, checklist.
- The agent can create and update all of it. The planner can edit by hand. Both stay in sync.

**Non-goals**
- Guest list management, seating, run-of-show minute by minute (later).

## 3. User stories
- As a planner, I want a suggested budget split for my event type and total budget.
- As a planner, I want a checklist with deadlines working back from the event date.

## 4. Experience
"Want me to sketch a budget?" → a plan summary card → the full workspace. Changes the agent
makes are highlighted briefly ("Updated by assistant") and can be undone.

## 5. Functional requirements
- **FR-1** The agent MUST be able to upsert budget lines (category, allocated, committed,
  notes), timeline items and checklist tasks (title, due date, status, linked vendor) via
  `update_plan`.
- **FR-2** Every plan change MUST be versioned with its author (`agent` or `user`) and be undoable.
- **FR-3** Budget totals MUST show allocated, committed (from confirmed bookings) and remaining.
  The agent MUST warn when allocations exceed the total budget.
- **FR-4** Suggested budget splits and checklists SHOULD come from event-type templates in our
  data (not invented each time), adapted by the agent. MVP templates: **wedding** (12-month
  checklist that compresses for shorter lead times; budget split across venue, catering, photo
  and video, florals and décor, music, attire and beauty, and so on) and **corporate** per subtype
  (offsite: venue + accommodation, F&B, activities, transport, AV; conference: venue, AV and
  production, catering, registration) and **birthday** (kids' party: 4-week checklist covering
  invitations, entertainment, cake, party bags; milestone and surprise: 6-week checklist with a
  "keep it secret" reminder). These are reviewed by an experienced planner before launch.
- **FR-6** Corporate events MUST support budget lines with a cost centre / PO reference and
  show amounts excluding and including tax.
- **FR-5** The workspace MUST update in real time while the agent edits (SSE/websocket).

## 6. Agent behaviour
- **EV-1** *Given* a $45k wedding for 120 guests. *Then* the budget lines sum to ≤ $45k and use
  wedding template categories. *Given* a $30k 2-day offsite for 25. *Then* lines include
  accommodation and sum to ≤ $30k.
- **EV-4** *Given* a $600 kids' party at home. *Then* the budget has no venue line and the
  checklist fits the time left.
- **EV-3** *Given* a wedding 5 months away. *Then* the checklist compresses the 12-month template
  and flags overdue items (for example "book venue") as urgent.
- **EV-2** *Given* the user deleted a task the agent created. *Then* the agent doesn't recreate it
  unprompted.

## 7. Data and contracts
`PlanItem{event_id, kind: budget_line|timeline_item|task, payload, version, author}`;
`plan_item_versions`. Templates: `plan_templates{event_type, locale}`.

## 8. Acceptance criteria
- **AC-1** An agent edit appears in an open workspace within 1 s.
- **AC-2** Undo restores the previous version and records a new version authored by the user.
- **AC-3** "Committed" equals the sum of deposits and totals of confirmed bookings in that category.

## 9. Non-functional requirements
- **NFR-1** Workspace usable at 360 px width.

## 10. Telemetry
Workspace opens, manual vs agent edits, checklist completion rate.

## 11. Channels

| Action | Side | Web UI (human) | Built-in agent | External agent (MCP / REST) | Consequence class |
|---|---|---|---|---|---|
| `update_plan` | planner | ✓ workspace editing | ✓ | ✓ | reversible |
| `undo_plan_change` | planner | ✓ | ✓ | ✓ | reversible |
| `get_event_plan` | planner | ✓ | ✓ | ✓ | read |

## 12. Open questions
- Export to calendar or PDF in M1?

## 13. Traceability
| Item | Test / eval | Status |
|---|---|---|
| AC-1…AC-3, EV-1…EV-4 | | ☐ |
