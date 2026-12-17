# Roadmap

Milestones are defined by specs. A milestone starts when all its specs are `Approved`.

**Core requirement:** every milestone ships its capabilities on **all channels**: human web UI
and external agents (MCP / REST), on both planner and vendor sides (ADR-0012, F-009).

**Scope (confirmed):** weddings, corporate events and birthday parties. Both sides of the marketplace launch
together, so the **MVP launch requires M1–M5**. Supply work (M2) runs in parallel with
planner work from the start, and vendors are onboarded in a private beta before the public launch.

| Milestone | Goal | Specs | Exit criteria |
|---|---|---|---|
| **M0: Foundations** | Repo, CI, AWS accounts + CDK, auth + OAuth authorization server, DB, action registry with generated MCP/REST adapters, approvals module, Agent Gateway skeleton, eval and channel-parity harness | ADR-0003…0013 accepted, F-009 foundation | A "hello" agent conversation streams end-to-end via Claude Platform on AWS. An external MCP client connects with OAuth and calls a sample action. Smoke and parity suites run in CI |
| **M1: Plan by chat** | Couples, corporate organizers and party hosts describe an event and get a structured plan, together | F-001, F-006, F-008 (collaborators) | All F-001/F-006 ACs pass. Brief-extraction evals ≥ 90% for each event type |
| **M2: Supply (parallel with M1)** | Vendors onboard and publish listings (AI-assisted). Private vendor beta opens | F-002 | F-002 NFR-2 launch gate: ≥ 15 listings per core category in the launch city |
| **M3: Discovery** | The agent finds and shortlists vendors that fit the brief | F-003 | Constraint satisfaction ≥ 95% on the discovery eval suite (wedding, corporate, birthday) |
| **M4: Quotes and messaging** | RFQ round trip with vendors, async in chat | F-004, F-007 | Quote comparison ACs pass. Vendor response time measured in the beta |
| **M5: Book and pay** | Bookings with deposits, company invoices and approvals | F-005, F-008 (approvals, invoices) | 0 commitments without a valid confirmation token (adversarial suite). Payment webhooks reconciled |
| **MVP launch** | Public launch, both sides, humans and agents | M1–M5 done | Launch gate met. NFR-G1…G11 verified. F-009 EV-1/EV-2 (planner and vendor end-to-end via MCP) pass |
| **Later** | Reviews, planner memory, Scout subagent, calendar sync (Google / Outlook), enterprise SSO, more event types (from waitlist demand), guest management, mobile | F-009+ | — |
