# Cross-cutting non-functional requirements

| ID | Requirement |
|---|---|
| NFR-G1 | Chat first token: p50 < 2 s, p95 < 5 s. Tool calls (non-async) p95 < 500 ms. |
| NFR-G2 | Availability 99.5% for web + API. With the agent runtime degraded, search and the plan workspace keep working. |
| NFR-G3 | WCAG 2.2 AA for all planner and vendor surfaces, including streaming chat (live regions) and cards. |
| NFR-G4 | All personal data is encrypted at rest. TLS everywhere. Secrets only in the platform secret store. |
| NFR-G5 | Account deletion removes or anonymises personal data within 30 days, including agent sessions, memory stores and transcript mirrors. |
| NFR-G6 | Every agent tool call is auditable: who, which conversation, input, result, latency. |
| NFR-G7 | LLM and agent cost per conversation and per booking is reported daily. Alerts fire at 2× baseline. |
| NFR-G8 | Agent config changes are blocked from prod unless the eval `full` suite passes with no regression. |
| NFR-G10 | Channel parity: every action in a spec's Channels table passes the channel-parity suite (web BFF, built-in agent tool, MCP, REST) in CI. |
| NFR-G11 | The public agent surface (`/mcp`, `/v1`) is versioned, documented (OpenAPI 3.1, MCP tool descriptions, `llms.txt`) and rate-limited per client and per user. |
| NFR-G9 | Mobile-first responsive UI. Supported: last 2 versions of evergreen browsers. |
