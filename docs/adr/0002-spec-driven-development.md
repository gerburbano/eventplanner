# ADR-0002: Spec-driven development workflow

- **Status:** Accepted
- **Date:** 2026-12-16
- **Related:** docs/specs/README.md, CLAUDE.md

## Context
An agent-first product has two kinds of behaviour to get right: ordinary software (APIs, state
machines, payments) and agent behaviour (what the planner agent says and which tools it calls).
Both are easy to build "roughly right" and hard to verify after the fact. Much implementation will
be done by coding agents, which work best against precise, testable requirements.

## Decision
Specs are the source of truth for behaviour, and code is written against them.

1. Every user-facing capability has a feature spec `F-NNN` in `docs/specs/` with numbered
   functional requirements (`FR-n`), acceptance criteria in Given/When/Then form (`AC-n`), and,
   where an agent is involved, agent eval scenarios (`EV-n`).
2. Spec lifecycle: `Draft → Review → Approved → Implementing → Done` (or `Superseded`). Code
   PRs must reference an `Approved` or `Implementing` spec.
3. Traceability: tests are named with the AC ID and evals with the EV ID. Each spec has a
   traceability table that is updated as ACs are implemented.
4. Changing behaviour means changing the spec first (in the same PR or an earlier one).
5. Cross-cutting or hard-to-reverse choices become ADRs, not spec prose.
6. Agent configs (`agents/`) are code: PR-reviewed, eval-gated, and synced with `ant apply`.

## Options considered
| Option | Pros | Cons |
|---|---|---|
| Spec-first with ACs + evals (chosen) | Testable contract for humans and agents. Eval suite grows naturally | Upfront writing cost |
| Issue-tracker tickets only | Low ceremony | Requirements scatter and drift from code. Agents can't read them in-repo |
| Code-first + docs later | Fast start | Agent behaviour becomes unverifiable "vibes" |

## Consequences
- Slower first week, faster and safer iteration after.
- CI can later lint that PRs reference spec IDs and that every AC has a test (M0 task).
