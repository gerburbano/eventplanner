# ADR-0010: Authentication via a hosted identity provider

- **Status:** Proposed
- **Date:** 2026-12-16

## Context
Planners need low-friction sign-up (often mid-conversation). Vendors need multi-user orgs with
roles. Payments need step-up re-auth. MVP scope includes **corporate events**: company
workspaces with several colleagues, and soon after the MVP, SSO (SAML/OIDC with Entra ID, Okta,
Google Workspace) for larger customers. **Weddings** need two or more co-planners on one event
(F-008).

## Decision
Use a hosted identity provider supporting email magic links, Google/Apple/Microsoft OAuth,
organizations, re-authentication and a path to enterprise SSO. Candidates: **Amazon Cognito**
(AWS-native per ADR-0011, cheapest, but organizations and SSO onboarding need more of our own
code) versus **WorkOS / Auth0 / Clerk** (built-in organizations and self-serve SSO, but an extra
vendor). Recommendation: Cognito for MVP, behind an `IdentityProvider` port, unless the M0 spike
shows organization and SSO support costs more than two weeks. Decide in M0. **Anonymous-first chat**: a visitor can start planning before signing up. The
conversation and event are bound to a guest identity and claimed at sign-up. Sign-up is required
before `request_quotes`.

**Added with ADR-0013:** the identity layer must also act as an **OAuth 2.1 authorization
server for third-party agent clients** (PKCE, consent, scopes, dynamic client registration /
client ID metadata documents, discovery metadata). This is now a key evaluation criterion in
the M0 spike: Cognito may need a supplementary authorization-server library for MCP-style
client registration.

## Consequences
- The agent session is created under a guest user. Claiming must re-key the conversation and the
  event ownership atomically (covered in F-001).
