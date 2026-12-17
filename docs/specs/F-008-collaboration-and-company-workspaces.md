# F-008: Co-planners and company workspaces

| Field | Value |
|---|---|
| Status | Draft |
| Owner | TBD |
| Milestone | M1 (collaborators), M5 (approvals, invoices) |
| Related ADRs | ADR-0007, ADR-0010 |
| Depends on | F-001 |

## 1. Problem
Neither MVP event type is planned alone. Couples plan weddings together, often with a parent
or a professional planner. Corporate events involve an organizer, colleagues and a budget owner
who approves spend, and the company needs proper invoices.

## 2. Goals / non-goals
**Goals**
- Invite collaborators to an event with roles. Everyone sees the same plan and conversations.
- Company workspaces: events belong to the company, with billing details and an optional
  approval step before bookings.

**Non-goals (post-MVP)**
- SAML/OIDC SSO, SCIM provisioning, procurement integrations, multi-level approval chains.

## 3. User stories
- As a couple, we both want to chat with the planner agent and see the same plan.
- As a professional wedding planner, I want to plan on behalf of my clients.
- As a corporate organizer, I want my manager to approve bookings over a threshold.
- As finance, I want invoices with our legal entity name and tax ID.

## 5. Functional requirements
- **FR-1** An event owner MUST be able to invite collaborators by email with role `owner`,
  `editor` (chat, edit the plan, request quotes) or `viewer` (read only).
- **FR-2** Conversations on an event MUST be visible to all collaborators. Each conversation
  shows who sent each message. The agent MUST address the person who sent the latest message.
- **FR-3** A user MAY create a **company workspace** (org of type `planner_company`) with members,
  billing details (legal name, address, tax ID) and an optional approval policy:
  `none` or `approver_required_above: Money`.
- **FR-4** When approval is required, booking confirmation (F-005) MUST be performed by a member
  with the `approver` role. The agent MUST explain who needs to approve and MUST NOT suggest
  workarounds.
- **FR-5** Quote requests (F-004) for corporate events MUST include the company name (not
  personal contact details) when the workspace allows it.
- **FR-6** Invoices and receipts MUST carry the workspace billing details and be downloadable as PDF.

## 6. Agent behaviour
- **EV-1** *Given* two co-planners, *when* partner B asks "what did we decide on venues?",
  *then* the agent summarises the decisions from the plan, including ones made with partner A.
- **EV-2** *Given* approval is required above $5,000, *when* an editor says "book the $12k venue",
  *then* the agent proposes the booking and states that the named approver must confirm.

## 8. Acceptance criteria
- **AC-1** A viewer can't send chat messages or edit the plan (API returns 403).
- **AC-2** Removing a collaborator revokes access immediately, including open SSE streams.
- **AC-3** An invoice PDF shows the workspace legal name and tax ID.
- **AC-4** Tool calls in a conversation run with the permissions of the collaborator who sent
  the triggering message, not the event owner's.

## 11. Channels

| Action | Side | Web UI (human) | Built-in agent | External agent (MCP / REST) | Consequence class |
|---|---|---|---|---|---|
| Invite / remove collaborators | planner | ✓ | — | — (exception: access management is human-only) | commit |
| Workspace billing and approval policy | planner | ✓ | — | — (human-only) | commit |
| Approve booking (approver) | planner | ✓ | — | — (approval is always human, ADR-0007) | commit |
| `get_approval_status` | planner | ✓ | ✓ | ✓ + `approval.resolved` webhook | read |

## 12. Open questions
- Should a professional wedding planner have their own "planner business" workspace type with
  many client events? (Proposed: yes, post-MVP. In the MVP they are invited as an editor.)

## 13. Traceability
| Item | Test / eval | Status |
|---|---|---|
| AC-1…AC-4, EV-1…EV-2 | | ☐ |
