# Glossary

| Term | Meaning |
|---|---|
| **Planner** | The customer planning an event (individual or company). |
| **Vendor** | A business offering event services, represented by an org with one or more members. |
| **Listing** | A bookable offering by a vendor (a venue space, a catering service, a photography package). |
| **Package** | A predefined bundle within a listing with a price (for example "4-hour coverage"). |
| **Event** | The thing being planned. Owns the brief, plan, shortlist, quotes and bookings. |
| **Brief** | Structured requirements of an event: type, date, location, guests, budget, style, must-haves. |
| **Event Plan** | Brief + budget lines + timeline + checklist + shortlists + bookings. Shared state for agent and UI. |
| **Shortlist** | Listings the planner (or agent) saved for consideration, per category. |
| **Quote request (RFQ)** | A planner's request to a vendor for a price for specific event details. |
| **Quote** | A vendor's priced response to an RFQ, valid until a date. |
| **Booking proposal** | A pending booking created from a quote. It needs explicit human confirmation. |
| **Confirmation token** | A signed, single-use token proving a human confirmed a specific action in the UI. |
| **Conversation** | A chat thread between an event's collaborators and the Planner Agent, mapped to one agent session. |
| **Card** | A structured UI element the agent asks the app to render (shortlist, comparison, proposal…). |
| **Agent Gateway** | The API component that runs agent sessions and relays their events to browsers. |
| **Tool Gateway** | The API component that runs custom tool calls as the collaborator whose message triggered them. |
| **Segment** | A part of an event with its own time, guest count and venue needs (wedding ceremony, reception, rehearsal dinner; conference sessions). |
| **Guest of honour** | The person a birthday party is for. For kids' parties only their age (and optionally a first name) is stored. |
| **At-home event** | An event at the planner's own address: no venue search, vendors travel to the planner, and the full address is shared only after booking. |
| **Collaborator** | A user with a role (owner, editor, viewer) on an event: a partner, a family member, a professional planner, a colleague. |
| **Company workspace** | An organization of type `planner_company` that owns corporate events and holds billing details and an approval policy. |
| **Approver** | A company workspace member allowed to confirm bookings above the workspace's approval threshold. |
| **Claude Platform on AWS** | Anthropic-operated access to the Claude API (including Managed Agents) through AWS IAM and billing. |
| **Action** | A single capability in the action registry (schema, scope, consequence class), exposed on every channel (ADR-0012). |
| **Channel** | A way to reach actions: web UI, built-in agent, MCP server, REST API. |
| **External agent** | A third-party AI agent or system acting on behalf of a planner or vendor through MCP or REST. |
| **Grant** | A person's OAuth delegation to an external agent client, with scopes (ADR-0013). |
| **Mandate** | A standing permission a person sets in the web UI, letting a connected agent perform a specific commitment type within limits (ADR-0007). |
| **Approval request** | A pending commitment that a human must approve in the web UI before it executes. |
| **Actor chain** | Who performed an action and through what: user, org, and channel or agent client. |
| **Spec** | A feature specification `F-NNN` with requirements (FR), acceptance criteria (AC) and agent eval scenarios (EV). |
| **ADR** | An Architecture Decision Record `ADR-NNNN`. |
