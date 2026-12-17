# ADR-0006: PostgreSQL + pgvector as system of record and hybrid search

- **Status:** Proposed
- **Date:** 2026-12-16
- **Related:** F-003

## Context
Vendor discovery combines hard constraints (capacity, date availability, geo radius, price band,
category) with fuzzy preferences ("industrial loft", "boho florals"). The catalog in year one is
in the tens of thousands of listings at most.

## Decision
Use **PostgreSQL** as the only primary datastore, with **PostGIS**-style geo (or `earthdistance`)
for radius queries, built-in full-text search, and **pgvector** for listing embeddings. Search is
one hybrid SQL query: hard filters → candidate set → score = w1·vector similarity + w2·text rank
+ w3·quality signals, then constraint-aware re-ranking in the Search module. The embedding model
is chosen in an F-003 implementation note (any provider; stored with a model-version column so
re-embedding is safe).

## Options considered
| Option | Pros | Cons |
|---|---|---|
| Postgres + pgvector (chosen) | One datastore, transactional consistency with availability, simple ops | Less sophisticated relevance tuning than dedicated engines |
| Postgres + OpenSearch/Elasticsearch | Strong relevance features | Sync pipeline, extra cluster to run |
| Dedicated vector DB | Scales vectors | Splits data, joins with availability get awkward |

## Consequences
- Revisit when the catalog exceeds ~1M listings or p95 search latency exceeds 300 ms.
