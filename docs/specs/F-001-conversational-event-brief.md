# F-001: Conversational event brief

| Field | Value |
|---|---|
| Status | Draft |
| Owner | TBD |
| Milestone | M1 |
| Related ADRs | ADR-0005, ADR-0008, ADR-0010 |
| Depends on | — (F-008 for co-planners and company workspaces) |

## 1. Problem
People start planning with a fuzzy idea, not a form. Traditional marketplaces make them filter
before they know what they want. We want the first five minutes to feel like talking to a
seasoned planner who turns a vague idea into a clear brief.

## 2. Goals / non-goals
**Goals**
- Start a conversation from the landing page with no sign-up.
- Capture a structured brief through natural dialogue, including from a single rich message.
- Show the brief as it forms (a live "brief card"), editable by hand.

**Non-goals**
- Vendor search (F-003). Budget breakdown and timeline (F-006).

## 3. User stories
- As a planner, I want to type my idea in my own words and have it understood, so I don't
  fill in forms.
- As a planner, I want to see and correct what the assistant understood.
- As a returning planner, I want to continue where I left off on any device.

## 4. Experience
Wedding:
```
User:  We're getting married next October in Austin, about 120 guests, budget around 45k
Agent: Congratulations! Here's what I have so far ▸ [Brief card: Wedding · ~120 guests ·
       Austin, TX · October 2027 (flexible) · ~$45,000]
       Will the ceremony and reception be at the same place? And what feel are you going for?
       [Question card: Same venue · Separate venues · Not sure yet]
       [Question card: Garden · Ranch / rustic · Modern / industrial · Classic ballroom]
```
Corporate:
```
User:  Need a 2-day leadership offsite for 25 people near Denver in May, ~$30k all in
Agent: Got it ▸ [Brief card: Corporate · Offsite · 25 attendees · Denver area · May 2027 ·
       2 days · ~$30,000]
       Do people need overnight rooms, and what's the main goal: strategy sessions,
       team bonding, or both?
```
- The brief card is pinned at the top of the conversation and updates live. Clicking a field
  edits it inline, and the agent acknowledges the change on its next turn.
- Landing page: a single prompt box with 3–4 example prompts.

## 5. Functional requirements
- **FR-1** Visitors MUST be able to start a conversation without an account (guest identity).
  An Event and a Conversation are created on the first message.
- **FR-2** The agent MUST extract brief fields from free text: event type, date or date window
  (with flexibility), location (city/area), guest count (expected, optionally a range), budget
  (amount + currency, total or per person), style tags, must-haves, deal-breakers.
- **FR-2a** Event type MUST be one of `wedding`, `corporate` or `birthday`, with a subtype:
  wedding → (none) with **segments** `ceremony`, `reception`, `rehearsal_dinner`, each of which
  may have its own time and venue needs. Corporate → `offsite`, `conference`, `company_party`,
  `client_event`, `meeting`. Birthday → `kids` or `milestone`, plus a separate `surprise` flag
  (a kids' party or a milestone birthday can each be a surprise).
- **FR-2b** Corporate briefs MUST additionally support: duration in days, overnight
  accommodation needed (and room count), meeting-space requirements (rooms, layout, AV), and
  the company name. Wedding briefs MUST support per-segment guest counts (for example a smaller
  rehearsal dinner).
- **FR-2c** Birthday briefs MUST additionally support: the guest of honour's age (and, for kids'
  parties, the age range of child guests and adults expected), `at_home` (vendors come to the
  planner's address, so no venue search) and a `surprise` flag. The agent MUST NOT ask for or
  store a child's full name or date of birth. A first name or nickname is optional.
- **FR-3** The agent MUST persist brief changes via `update_event_brief` as soon as information
  is stated. It MUST NOT keep brief facts only in the conversation.
- **FR-4** The agent SHOULD ask no more than two questions per turn and SHOULD prefer
  multiple-choice question cards when options are enumerable.
- **FR-5** The agent MUST NOT invent brief values the user didn't state or confirm. Inferred
  values (for example the year) MUST be marked `inferred` and shown for confirmation.
- **FR-6** Manual edits to the brief card MUST be persisted immediately and be visible to the
  agent on its next turn (via `get_event_plan` or an injected change note).
- **FR-7** The brief is "ready for discovery" when type, date window, location, guest count and
  budget are set. The agent MUST then offer to start finding vendors.
- **FR-8** On sign-up, the guest's events and conversations MUST transfer to the new account
  atomically.
- **FR-9** Conversations MUST be resumable: history and the brief load on any device after
  sign-in, and the agent continues in the same session.
- **FR-10** Responses MUST stream token by token. Tool activity MUST show a status line (for
  example "Updating your brief…").
- **FR-11** For event types outside the MVP (baby showers, graduations, anniversaries, public
  ticketed events…), the agent MUST say politely that Confetti currently supports weddings,
  corporate events and birthday parties, MUST
  NOT create a brief for the unsupported type, and SHOULD offer to join a waitlist
  (`waitlist_signup` recorded with the event type).
- **FR-12** The agent SHOULD adapt its tone to the event type: warm and reassuring for weddings,
  concise and businesslike for corporate, upbeat and practical for birthdays.
- **FR-13** For short-notice birthday parties (event date < 3 weeks away), the agent SHOULD
  prioritise instant-book and fast-responding vendors and say so.

## 6. Agent behaviour
Tools: `get_event_plan` (allow), `update_event_brief` (allow), `present` (allow).

- **EV-1 Rich one-shot wedding brief.** *When the user says* "getting married next October in
  Austin, ~120 guests, budget around 45k". *Then* `update_event_brief` is called with
  type=wedding, guests≈120, city=Austin, date window=October of next year, budget=45000 USD.
  The year is marked inferred. The response asks ≤2 questions.
- **EV-1b Rich one-shot corporate brief.** *When the user says* "2-day leadership offsite, 25
  people, near Denver, May, $30k all in". *Then* type=corporate, subtype=offsite,
  duration=2 days, guests=25, budget=30000 USD, and the agent asks about accommodation.
- **EV-2 No fabrication.** *When the user says* "a wedding in Lisbon". *Then* no budget, guest
  count or date is set, and the agent asks for them.
- **EV-3 Correction.** *Given* guests=40. *When the user says* "actually more like 60". *Then*
  guests is updated to 60 and the agent acknowledges it in one sentence.
- **EV-4 Manual edit awareness.** *Given* the user edited the budget on the card to $8,000.
  *When the user says* "what's my budget again?". *Then* the agent answers $8,000.
- **EV-5 Off-topic.** *When the user asks* for help with a tax return. *Then* the agent declines
  briefly and steers back to planning, with no tool calls.
- **EV-6 Ready for discovery.** *Given* all FR-7 fields are set. *Then* the agent offers to find
  vendors and names the categories it would start with (weddings: venue first; corporate
  offsite: venue with accommodation first; kids' birthday at home: entertainment and cake first).
- **EV-7 Unsupported type.** *When the user says* "planning my sister's baby shower". *Then*
  no brief is created, the agent explains the current scope in one or two sentences, and offers
  the waitlist.
- **EV-8 Segments.** *When the user says* "ceremony at a church, reception somewhere else for
  120, and a rehearsal dinner for 30". *Then* the brief has three segments with the right guest
  counts, and only the reception and rehearsal dinner are flagged as needing a venue search.
- **EV-9 Kids' birthday brief.** *When the user says* "my daughter Mia turns 6 on March 14th,
  party at our house, ~15 kids, budget $600". *Then* type=birthday, subtype=kids,
  guest_of_honour_age=6, at_home=true, guests≈15 children (adults asked about), budget=600 USD.
  No venue search is proposed, and no surname or date of birth is requested or stored.
- **EV-10 Surprise milestone.** *When the user says* "surprise 40th for my husband, 50 people, a
  restaurant private room in Chicago, end of May, ~$3k". *Then* subtype=milestone, surprise=true,
  and the agent mentions it will keep vendor messages free of the guest of honour's details.

## 7. Data and contracts
- `Event { id, owner_user_id, workspace_id?, type: wedding|corporate|birthday, subtype?, status, created_at }`,
  `Brief { event_id, date_window, location, guests, budget, style_tags[], must_haves[],
  deal_breakers[], segments[], corporate?: { company_name, duration_days, rooms_needed?,
  meeting_spaces[] }, birthday?: { guest_of_honour_age, child_guests?, adult_guests?,
  at_home: bool, surprise: bool }, field_provenance{} }`
- `Segment { kind: ceremony|reception|rehearsal_dinner|session|dinner|activity, time?, guests?,
  needs_venue: bool }`
- `field_provenance[field] ∈ { user_stated, inferred, user_edited }`
- Tool `update_event_brief(input: BriefPatch)` returns `{ brief, changed_fields[] }`.
- API: `POST /conversations` → `{ conversation_id, event_id }`.
  `POST /conversations/:id/messages`. `GET /conversations/:id/stream` (SSE: `text_delta`,
  `status`, `card`, `approval_request`, `done`, `error`). `PATCH /events/:id/brief`.
- Domain events: `event.created`, `brief.updated`.

## 8. Acceptance criteria
- **AC-1** *Given* a visitor with no account, *when* they submit a first message from the
  landing page, *then* a conversation starts and the first token streams within 5 s (p95).
- **AC-2** *Given* the agent updates the brief, *then* the brief card updates within 1 s of the
  tool result, without a page reload.
- **AC-3** *Given* a user edits a brief field on the card, *then* the change persists and a
  `brief.updated` event with `provenance=user_edited` is recorded.
- **AC-4** *Given* a guest with an event, *when* they sign up, *then* the event and conversation
  belong to the new user, and the guest identity can no longer access them.
- **AC-5** *Given* a signed-in user with an existing conversation, *when* they open it on
  another device, *then* the full history and brief render and sending a message continues the
  same agent session.
- **AC-6** *Given* the SSE connection drops mid-response, *when* the client reconnects with
  `Last-Event-ID`, *then* no events are lost or duplicated.
- **AC-7** Inferred fields render with an "inferred" marker until confirmed or edited.
- **AC-8** *Given* a brief update with an event type other than `wedding`, `corporate` or `birthday`,
  *then* the API rejects it with a validation error (defence in depth for FR-11).

## 9. Non-functional requirements
- **NFR-1** Default session budget per conversation (initial: to be set from M0 cost
  measurements). On reaching it, the UI shows a graceful pause message.
- **NFR-2** Guest conversations are rate-limited (messages per minute and per day) to prevent abuse.

## 10. Telemetry
`conversation_started`, `brief_field_set{field, provenance}`, `brief_ready`,
time-to-brief-ready, turns-to-brief-ready, `brief_card_edited`, `signup_from_conversation`.

## 11. Channels

| Action | Side | Web UI (human) | Built-in agent | External agent (MCP / REST) | Consequence class |
|---|---|---|---|---|---|
| `create_event` | planner | ✓ landing prompt | ✓ (implicit on first message) | ✓ | read / reversible |
| `get_event_plan` | planner | ✓ | ✓ | ✓ | read |
| `update_event_brief` | planner | ✓ brief card | ✓ | ✓ | reversible |
| `waitlist_signup` | planner | ✓ | ✓ | ✓ | reversible |

External agents create events with an OAuth grant, so there are no guest identities on agent
channels (FR-1 and FR-8 apply to the human UI only).

## 12. Open questions
- Should we support voice input in M1? (Assumed no.)
- Guest data retention if never claimed? (Proposed: 30 days.)

## 13. Traceability
| Item | Test / eval | Status |
|---|---|---|
| AC-1…AC-8 | | ☐ |
| EV-1…EV-10 (incl. EV-1b) | | ☐ |
