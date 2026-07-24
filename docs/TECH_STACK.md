# Technical Stack and Architecture Decisions

Status: Proposed for founder review
Last updated: 2026-07-24

## 1. Decision policy

This document proposes a production-capable stack. No proposed technology is locked until the founder approves it. Once approved, changing it requires an Architecture Decision Record under `docs/decisions/`.

## 2. Architecture shape

### Proposal

Start with a modular monolith for the application and isolated asynchronous workers for file processing and AI generation.

This produces three deployable units:

1. Web application.
2. Application API.
3. Background worker image, run with different job roles.

Do not begin with microservices. Domain boundaries must still be explicit so components can be extracted later if scaling, security isolation, or team ownership requires it.

## 3. Proposed stack

| Layer | Proposal | Purpose |
|---|---|---|
| Language | TypeScript; Python only for document-processing workers where its ecosystem is materially better | Reduce application-language fragmentation |
| Web | Next.js, React, TypeScript | Accessible learner and authoring interfaces |
| API | NestJS on Node.js, or a separately approved equivalent | Structured application services and API |
| Contracts | OpenAPI plus Zod/JSON Schema | Runtime validation and generated clients |
| Database | PostgreSQL | Relational source of truth |
| Retrieval | PostgreSQL full-text search plus `pgvector` | Hybrid source retrieval without an early search cluster |
| Cache | Managed Redis | Rate limits, short-lived cache, and ephemeral coordination |
| Object storage | Amazon S3 | Quarantine, sanitized sources, and derived artifacts |
| Queue | Amazon SQS | Durable asynchronous work |
| Workflows | AWS Step Functions | Observable long-running ingestion and generation state machines |
| Compute | ECS Fargate | Application and isolated worker execution |
| Identity | Managed OIDC provider with passkey support | Authentication, session security, and account recovery |
| Infrastructure | Terraform | Reviewed, reproducible cloud configuration |
| AI | Provider-neutral internal model gateway | Prevent provider code from leaking into product logic |
| Observability | OpenTelemetry plus a founder-approved backend | Traces, metrics, and correlated logs |
| Error tracking | Sentry or approved equivalent | Application error diagnosis |
| CI/CD | GitHub Actions using OIDC to cloud accounts | Test, scan, build, and deploy without static cloud keys |
| Payments | Stripe-hosted checkout if monetization is approved | Avoid handling card information directly |

## 4. Repository shape

Proposed monorepo:

```text
.
├── apps/
│   ├── web/                 # Next.js application
│   ├── api/                 # API and application services
│   └── worker/              # Async job entry points
├── packages/
│   ├── contracts/           # API schemas and shared vocabularies
│   ├── domain/              # Pure domain rules
│   ├── ai-gateway/          # Provider-neutral AI interfaces
│   ├── observability/       # Logging, tracing and metrics helpers
│   └── test-support/        # Shared fixtures and fakes
├── services/
│   └── document-worker/     # Sandboxed extraction runtime
├── infra/
│   └── terraform/
├── docs/
│   ├── decisions/
│   ├── plans/
│   └── specs/
├── AGENTS.md
└── CLAUDE.md
```

This structure is a proposal, not permission to scaffold it yet.

## 5. Domain boundaries

Proposed modules:

- Identity and organizations.
- Upload and ingestion.
- Source catalog and provenance.
- Learning-journey authoring.
- Learning delivery.
- Assessment and progress.
- Trust, safety, and moderation.
- Entitlements and usage.
- Notifications.
- Audit and operations.

Modules communicate through typed service interfaces. Database ownership follows domain boundaries even when tables share one PostgreSQL instance.

## 6. Secure ingestion architecture

Proposed gate sequence:

1. Authenticate and authorize the uploader.
2. Enforce account, file, byte, and concurrency quotas.
3. Issue a short-lived upload scoped to an exact randomized object key.
4. Store the original in a private quarantine location.
5. Validate size, checksum, extension, MIME detection, file signature, archive behavior, and file manifest.
6. Scan for malware.
7. Treat `THREATS_FOUND`, `UNSUPPORTED`, `ACCESS_DENIED`, `FAILED`, timeout, and missing result as blocked.
8. Parse and disarm the accepted object inside an ephemeral sandbox with no network or reusable credentials.
9. Create a sanitized derivative rather than treating the original as trusted.
10. Validate the derivative and store its provenance.
11. Allow only the sanitized representation into retrieval and AI generation.
12. Delete or retain the original according to an approved retention policy.

The original object, sanitized derivative, and generated course must have different storage identities and access policies.

## 7. AI architecture

### Model gateway

Product code must never call an AI provider directly. The internal gateway owns:

- provider and model allowlists;
- model-version pinning;
- task-specific routing;
- typed structured outputs;
- timeouts, bounded retries, and circuit breakers;
- per-user and per-organization budgets;
- data-retention and regional configuration;
- prompt versioning;
- trace IDs and usage accounting;
- provider kill switches;
- approved fallback compatibility.

### Retrieval

- Chunks retain immutable source version, page/section location, offsets, and checksums.
- Every retrieval query is constrained by authorization and journey scope in the database query.
- Retrieval combines lexical and vector search.
- Citations reference immutable source locations.
- Cross-tenant filtering after retrieval is forbidden.

### Generation pipeline

Proposed sequence:

1. Analyze source structure.
2. Build learning objectives and an 8–10-module outline.
3. Obtain user approval if the founder makes this gate mandatory.
4. Retrieve supporting passages for one learning object at a time.
5. Generate typed content.
6. Validate schema, citations, answer correctness, duplication, policy, and bounds.
7. Repair a bounded number of times.
8. Publish only validated versioned content.

### Degraded operation

- Existing journeys remain readable when all AI providers are unavailable.
- Uploads remain quarantined when scanning is unavailable.
- Keyword retrieval remains available when embeddings fail.
- Provider fallback occurs only to a pre-approved, evaluated model.
- The platform displays honest job states and never reports success before durable completion.

## 8. Data principles

- PostgreSQL is the system of record for metadata, permissions, job state, progress, and audit references.
- Object storage is the system of record for file bytes and generated binary artifacts.
- Redis is never a system of record.
- AI provider state is never the sole copy of product data.
- Every tenant-owned record carries its ownership boundary.
- Generated courses, questions, prompts, and source extractions are versioned.
- User deletion covers originals, sanitized derivatives, chunks, embeddings, caches, exports, and vendor-held objects.

## 9. Environments

Required environments:

- local development;
- automated test;
- ephemeral preview where justified;
- staging;
- production.

Production uses a separate cloud account and credentials. Production data must not be copied into development, tests, or previews.

## 10. Release pipeline

Proposed required checks:

1. Formatting and linting.
2. Type checking.
3. Unit tests.
4. Integration tests.
5. Authorization and tenant-isolation tests.
6. Secret scanning.
7. Dependency and license scanning.
8. Static application security testing.
9. Infrastructure policy checks.
10. Container image scanning.
11. AI evaluation suite for changes affecting prompts, retrieval, models, parsers, or generation.
12. Build reproducibility and artifact signing.

No deployment is allowed from a developer laptop.

## 11. Decisions requiring founder approval

1. AWS or another cloud.
2. TypeScript/Node.js as the primary application stack.
3. Next.js for the web application.
4. NestJS versus another API framework.
5. PostgreSQL and `pgvector`.
6. Managed identity provider.
7. Initial AI provider and permitted fallback providers.
8. Regional hosting and data residency.
9. Managed malware scanning versus a separately operated scanning service.
10. Observability and analytics vendors.
11. Infrastructure budget for alpha and beta.
