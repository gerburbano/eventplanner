# ADR-0009: Marketplace payments via Stripe Connect

- **Status:** Proposed
- **Date:** 2026-12-16
- **Related:** F-005, OQ-2

## Context
We collect deposits and balances from planners, pay out to vendors minus commission, handle
refunds per cancellation policy, and must avoid holding card data (PCI scope) or doing KYC
ourselves.

## Decision
Use **Stripe Connect** (Express accounts for vendors). The platform creates PaymentIntents with
application fees. Payment UI is provider-hosted (Payment Element / Checkout). Webhooks are the
source of truth for payment state, and we keep an internal double-entry `ledger_entries` table
for reconciliation. Exact charge model (destination charges vs separate charges and transfers)
is to be decided in F-005 once OQ-2 (commission model) is answered.

## Options considered
| Option | Pros | Cons |
|---|---|---|
| Stripe Connect (chosen) | Mature marketplace features, KYC, payouts, disputes | Fees, regional availability |
| Adyen for Platforms | Enterprise-grade, global | Heavier onboarding for a startup |
| Off-platform payment (invoice link) | Simplest | No commission capture, weak trust |

## Consequences
- The Payments module wraps the provider behind an interface. The agent never sees payment details.
