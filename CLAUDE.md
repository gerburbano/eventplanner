# Working rules for this repository

This project uses **spec-driven development** ([ADR-0002](docs/adr/0002-spec-driven-development.md)).
These rules apply to humans and to coding agents.

## Before writing code
1. Find the feature spec in `docs/specs/` that covers the change. Its status must be `Approved`
   or `Implementing`. If there is none, write or amend a spec first and stop for review.
2. Read the ADRs it links. If the change would contradict an `Accepted` ADR, write a new ADR
   that supersedes it. Don't silently diverge.
3. Read `docs/architecture/overview.md` for module boundaries.

## While writing code
- Reference requirement and acceptance-criteria IDs in code where it helps (for example
  `// F-005 FR-3`), and **always** in test names: `it("F-005 AC-2: rejects booking without confirmation token")`.
- Domain rules go in `packages/domain` (pure, no I/O). Schemas shared across API, tools and UI go
  in `packages/contracts`. Never hand-duplicate a schema.
- Agent tools are thin adapters over domain services. **Authorization is enforced in the service,
  never in the prompt.**
- The model must never be able to commit money or a vendor's calendar by itself
  ([ADR-0007](docs/adr/0007-human-confirmation-for-commitments.md)). This holds for our agents
  *and* external agents: commitments go through approvals or human-created mandates.
- **Every capability is an action** in the action registry
  ([ADR-0012](docs/adr/0012-multi-channel-action-layer.md)). Web routes, built-in agent tools,
  MCP tools and REST operations are thin adapters. No business logic in adapters. MCP and REST
  definitions are generated, never hand-written.
- A feature is done only when its spec's **Channels** table is fully covered: planner and vendor
  sides, human UI and agent (MCP / REST) channels.
- Agent configuration lives in `agents/` and is changed via PR plus `ant apply`. Never edit
  agents in the Console by hand.

## Definition of done
- Every acceptance criterion in the spec has an automated test, or an eval scenario for agent
  behaviour, named with its AC ID.
- The spec's status and traceability table are updated in the same PR.
- New decisions are captured as ADRs.

## Doc conventions
- ADRs: `docs/adr/NNNN-kebab-title.md`, from `docs/adr/0000-template.md`. Never edit the decision
  of an accepted ADR; supersede it.
- Specs: `docs/specs/F-NNN-kebab-title.md`, from `docs/specs/_template.md`.
- Use RFC 2119 words (MUST / SHOULD / MAY) in requirements.
