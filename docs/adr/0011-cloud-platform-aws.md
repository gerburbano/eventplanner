# ADR-0011: Cloud platform: AWS (compared with Azure)

- **Status:** Proposed
- **Date:** 2026-12-16
- **Related:** ADR-0005 (agent runtime), ADR-0006 (Postgres), ADR-0010 (auth), overview §9

## Context
The stakeholders allow either AWS or Azure. Requirements that separate them:

1. **Agent runtime (ADR-0005).** We depend on Claude Managed Agents: hosted agent loop, async
   tools for multi-day quote waits, approvals, session budgets, versioned agents.
2. **Long-lived streaming.** Chat uses SSE through our API for minutes at a time.
3. **Managed Postgres with pgvector** (ADR-0006), Redis, object storage, email and SMS.
4. **Corporate buyers** (MVP scope) may expect Microsoft-ecosystem integrations (Outlook / Teams
   calendars, Entra ID SSO) and will send security questionnaires.
5. A small team: low ops, infrastructure as code in TypeScript, preview environments per PR.

Facts about how Claude is offered on each cloud (Anthropic's platform-availability docs,
2026-12):

| Capability | **Claude Platform on AWS** (Anthropic-operated) | Amazon Bedrock (AWS-operated) | **Microsoft Foundry** (Azure) |
|---|---|---|---|
| Messages API, streaming, tool use, prompt caching | Yes | Yes | Yes |
| **Claude Managed Agents** | **Yes (beta)**, same feature set as the Claude API | Beta, different SDK client and fewer features | **No** |
| Async tools | Yes | Yes | Yes (Messages API only, since there is no Managed Agents) |
| Data residency (`inference_geo`) | Yes | No | No |
| Billing and auth | AWS Marketplace billing, IAM / SigV4 | AWS billing, IAM | Azure billing, Entra ID or API key |
| Server-side refusal fallbacks | Unconfirmed, so use the SDK's client-side fallback middleware | No | No |

## Decision
**Build on AWS**, and reach Claude through **Claude Platform on AWS** (TypeScript client
`AnthropicAws` from `@anthropic-ai/aws-sdk`). It runs Managed Agents with the same feature set
as the first-party API, while auth (IAM roles for ECS tasks, no long-lived Anthropic key) and
billing stay inside AWS.

| Concern | AWS service |
|---|---|
| Compute | ECS Fargate (web, api, worker services). ALB with idle timeout ≥ 300 s for SSE |
| Database | RDS for PostgreSQL, Multi-AZ, `pgvector` (Aurora PostgreSQL if we outgrow it) |
| Cache / pub-sub | ElastiCache (Valkey) |
| Files + CDN | S3 + CloudFront |
| Jobs | Postgres outbox + pg-boss (ADR-0004). SQS only if a queue is needed later |
| Email / SMS | Amazon SES, AWS End User Messaging |
| Secrets / encryption | Secrets Manager, KMS |
| Observability | CloudWatch, ADOT collector → X-Ray (OpenTelemetry) |
| IaC + CI/CD | AWS CDK in TypeScript. GitHub Actions with OIDC to AWS (no static keys) |
| Environments | Separate AWS accounts for `prod` and `staging`. Ephemeral preview stacks in a `dev` account |

## Options considered
| Option | Pros | Cons |
|---|---|---|
| **AWS + Claude Platform on AWS (chosen)** | Managed Agents available and at parity. IAM auth and one bill. Strong managed Postgres/pgvector. CDK in TypeScript fits ADR-0003. Broadest ecosystem for a marketplace stack | Somewhat more assembly than Azure Container Apps (ALB, ECS, VPC). Microsoft-specific integrations are a little more work (but run fine from any cloud via Microsoft Graph) |
| AWS + Amazon Bedrock | AWS-operated, mature IAM/VPC endpoints | Managed Agents on Bedrock has fewer features and a different client. Feature releases can lag. No `inference_geo` |
| Azure + Microsoft Foundry | Natural fit for Microsoft-centric corporate customers (Entra ID, M365). Azure Container Apps is very low-ops. Azure Database for PostgreSQL supports pgvector | **No Managed Agents.** We would self-host the agent loop (Messages API + Tool Runner) and rebuild session persistence, async waits, approvals, versioning and budgets, which reverses ADR-0005 and adds months of work |
| Azure + first-party Claude API over the internet | Keeps Managed Agents while hosting on Azure | Two vendors' billing and credentials. Cross-cloud latency and egress on every tool call. Weaker story for security reviews than an in-cloud integration |

## Consequences
- Configuration: `AnthropicAws` needs the AWS region and the Claude Platform workspace ID in its
  environment. Both go in the ECS task definitions. The `ant apply` step in CI also targets
  Claude Platform on AWS.
- Refusal fallbacks are handled client-side (the SDK's fallback middleware) unless server-side
  `fallbacks` is confirmed for this platform.
- Corporate integrations (Outlook / Teams calendar sync, Entra ID SSO via the IdP in ADR-0010)
  stay possible and are cloud-independent.
- The `AgentRuntime` port (ADR-0005) keeps a later move possible: to the first-party Claude API
  from any cloud, or to a self-hosted Messages API loop on Foundry if Azure becomes mandatory.
- Revisit if a large customer mandates Azure tenancy, or if Managed Agents becomes available on
  Foundry.
