# ADR-0004: Modular monolith with an outbox for the backend

- **Status:** Proposed
- **Date:** 2026-12-16
- **Related:** overview §5

## Context
There are ten or so domain modules (catalog, quotes, bookings, payments…) but one small team and
no proven scaling hotspots. Bookings and payments need strong consistency. Notifications and
agent wake-ups need reliable asynchronous delivery.

## Decision
One deployable API service (plus a worker process from the same codebase), organised as
**modules with enforced boundaries**:
- Each module exposes a public interface (`modules/<name>/index.ts`) and owns its tables. Other
  modules never import its internals or query its tables. This is enforced by lint rules
  (dependency-cruiser or eslint boundaries).
- Cross-module side effects go through **domain events in a transactional outbox** table,
  processed by the worker (pg-boss for jobs). Consumers are idempotent.
- Synchronous calls between modules are allowed through public interfaces for queries and for
  commands that must happen in the same transaction (for example booking + ledger).

## Options considered
| Option | Pros | Cons |
|---|---|---|
| Modular monolith (chosen) | Simple ops, ACID where needed, easy refactors | Needs discipline to keep boundaries |
| Microservices | Independent scaling and deploys | Distributed transactions for booking/payment, heavy ops for a small team |
| Unstructured monolith | Fastest start | Becomes a big ball of mud, and modules can't be extracted later |

## Consequences
- Extracting a module later (for example Search) is a matter of replacing an in-process
  interface with an HTTP or queue adapter.
- The outbox adds a little latency to async side effects (seconds), which is acceptable.
