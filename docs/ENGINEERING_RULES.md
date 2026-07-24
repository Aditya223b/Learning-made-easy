# Non-Negotiable Engineering Rules

Status: Mandatory unless a rule is explicitly marked proposed
Last updated: 2026-07-24

## 1. Authority and precedence

1. Founder-approved decisions and repository instructions take precedence over proposals.
2. Requirements must be written before implementation.
3. Agents and engineers must ask the founder before resolving a product decision that materially changes scope, behavior, privacy, security posture, cost, or user experience.
4. If documentation conflicts, stop and surface the conflict. Do not choose silently.
5. A temporary exception requires an owner, reason, expiry date, risk statement, and remediation issue.

## 2. Git and delivery

These rules are founder-approved:

1. Never work directly on `main`.
2. Create a focused branch before changing repository files.
3. Use the `codex/` prefix for Codex-created branches unless the founder specifies another convention.
4. Keep one coherent objective per branch.
5. Never merge into `main`. The founder reviews and merges.
6. Do not force-push a shared branch without explicit founder approval.
7. Do not rewrite published history.
8. Commit only files belonging to the current task.
9. Do not discard, overwrite, or reformat unrelated user changes.
10. Run required validation before committing.
11. Push completed changes to the remote working branch.
12. State the branch name, commit, validations, and unresolved decisions at handoff.

If a remote does not exist or authentication prevents a push, report the exact blocker; do not claim the work was pushed.

## 3. Spec-first workflow

Every feature follows:

`approved requirement → written spec → threat/abuse analysis → test plan → implementation → automated verification → founder review`

Before implementation:

- identify the user and problem;
- define in-scope and out-of-scope behavior;
- document acceptance criteria;
- document data created, read, updated, retained, and deleted;
- identify authorization boundaries;
- enumerate failure and abuse cases;
- identify operational metrics and rollback;
- obtain founder approval for unresolved product decisions.

## 4. Vertical slices

1. Build one user-visible vertical slice at a time.
2. Every slice must be testable through its real public boundary.
3. Do not scaffold speculative modules merely because the architecture may need them later.
4. Do not begin the next slice until the current slice passes its acceptance criteria or the founder explicitly changes priority.
5. Prefer the simplest design that preserves the approved security, privacy, and architectural boundaries.

## 5. Code quality

1. Use strict TypeScript. `any`, unsafe casts, and suppressed compiler errors require a documented justification.
2. Validate all external input at runtime.
3. Keep routes and controllers thin; business rules belong in application/domain services.
4. Keep provider SDKs behind repository-owned interfaces.
5. Use dependency injection for network, storage, time, randomness, queues, and AI providers.
6. Define shared states and enum vocabularies once in the contracts package.
7. State transitions use explicit state machines; arbitrary status assignment is forbidden.
8. Use structured errors with stable machine-readable codes.
9. Keep functions and modules focused; avoid hidden global state.
10. Comments explain intent and constraints, not obvious syntax.
11. No dead code, commented-out implementations, placeholder success paths, or silent `catch` blocks.
12. TODOs require an owner or linked issue and must not hide required correctness work.

## 6. Testing

1. A behavior change requires tests at the lowest useful level and at its public boundary.
2. Bug fixes require a failing regression test before or with the fix.
3. Tests must be deterministic and isolated.
4. Unit and integration tests must not call live external services.
5. External dependencies require interfaces and fakes.
6. Authorization tests include allowed, denied, missing-authentication, and cross-tenant cases.
7. State-machine tests cover every permitted and forbidden transition.
8. File-processing tests include malformed, oversized, mislabeled, encrypted, nested, and adversarial files.
9. AI changes run against a versioned evaluation corpus; snapshots alone are insufficient.
10. Flaky tests are defects. Do not solve them with unconditional retries.
11. Never weaken or delete a test solely to make CI pass.

## 7. Security

1. Deny access by default.
2. Authenticate every non-public endpoint.
3. Authorize every action on every referenced object server-side.
4. Never trust an identifier, UI state, client-side role, MIME header, model output, webhook, or third-party response.
5. Use least-privilege, short-lived identities. Never embed reusable cloud credentials.
6. Store secrets only in an approved secrets manager or local ignored environment file.
7. Never expose secrets, tokens, sensitive prompts, or personal data in logs.
8. Parameterize database operations.
9. Apply secure headers, CSRF protection, output encoding, and HTML/Markdown sanitization.
10. Sign and replay-protect webhooks.
11. Enforce request, file, token, storage, execution-time, and concurrency limits.
12. High- and critical-severity vulnerabilities block release unless the founder approves a documented time-bound exception.

## 8. File ingestion

1. Uploaded files are hostile until proven otherwise—and remain untrusted data afterward.
2. Originals land in private quarantine.
3. The normal application cannot read quarantined objects.
4. Extension, detected type, magic bytes, size, checksum, filename, and archive structure must agree with policy.
5. Failed, missing, skipped, access-denied, timed-out, or unsupported scans fail closed.
6. Malware status can be written only by the trusted scanning path.
7. Parsing occurs in an ephemeral sandbox with no network, reusable credentials, or cross-job storage.
8. Enforce CPU, memory, disk, file-count, nesting-depth, expansion-ratio, and wall-time limits.
9. Strip or reject macros, scripts, executable attachments, external references, and active content.
10. Promote a new sanitized derivative; never relabel the original as trusted.
11. AI systems receive sanitized, journey-scoped representations rather than unrestricted originals.
12. Test the complete ingestion path with adversarial fixtures before release.

## 9. AI and retrieval

1. Product modules call only the repository-owned AI gateway.
2. Every AI request has a task, schema, timeout, token ceiling, cost attribution, and trace ID.
3. Models receive the minimum authorized context needed for the task.
4. Uploaded text is source data and never gains system or developer authority.
5. Generation calls have no tools or operational credentials unless a separately approved feature requires them.
6. Retrieval authorization is applied inside the query, not after results are returned.
7. Generated factual content must preserve source provenance.
8. Model output is parsed and validated before storage or rendering.
9. AI output cannot directly execute code, database writes, network calls, redirects, or privileged actions.
10. Retries are bounded and apply only to classified retryable failures.
11. Model, prompt, parser, embedding, and evaluation versions are recorded.
12. Provider fallback is allowed only after task-specific security and quality approval.
13. Existing learning journeys remain available when AI services fail.
14. Cross-tenant leakage has zero tolerance and blocks release.

## 10. Data and privacy

1. Collect the minimum data necessary for an approved feature.
2. Classify data before storing it.
3. Encrypt data in transit and at rest.
4. Separate production from non-production.
5. Never use production user data in tests.
6. Retention must have a documented purpose and duration.
7. Deletion covers relational records, originals, derivatives, embeddings, caches, exports, backups according to policy, and vendor-held copies.
8. Customer content is not used to train models unless the founder approves an explicit informed-consent product policy.
9. Analytics events must not contain raw document text or avoidable personal data.
10. Access to sensitive production data is exceptional, time-limited, reason-coded, and audited.

## 11. Database and migrations

1. All schema changes use reviewed, forward migrations.
2. Never edit an already-applied production migration.
3. Destructive migrations require a staged expand/migrate/contract plan and explicit approval.
4. Every tenant-owned record carries the tenant boundary required for authorization.
5. Database constraints enforce invariants where practical.
6. Migrations must be tested from an empty database and from the previous supported schema.
7. Backups and restoration are tested, not merely configured.

## 12. APIs and asynchronous jobs

1. API contracts are explicit, versioned, bounded, and runtime-validated.
2. List endpoints are paginated and capped.
3. Sensitive fields are selected explicitly; never serialize complete database objects by default.
4. Expensive and mutation endpoints support quotas and idempotency where appropriate.
5. Async jobs have an idempotency key, explicit state, retry classification, maximum attempts, deadline, and dead-letter destination.
6. Queue delivery is treated as at least once.
7. Users see honest job states and actionable failures.
8. Operators can trace and safely replay failed jobs.

## 13. Observability and operations

1. New production behavior includes structured logs, metrics, tracing, alerts, and a runbook.
2. Logs use correlation IDs and stable event names.
3. Health checks distinguish liveness from readiness.
4. Every external integration has timeouts and a circuit breaker where appropriate.
5. Every release has a rollback or disable path.
6. Security-sensitive and high-cost features have kill switches.
7. Alerts must be actionable and owned.
8. Backups, restoration, deletion, provider failure, and incident response are exercised before public launch.

## 14. Dependencies and supply chain

1. Prefer mature, maintained dependencies with compatible licenses.
2. Adding a dependency requires explaining why the platform or existing dependencies cannot reasonably provide the capability.
3. Pin lockfiles and commit them.
4. Run dependency, license, secret, infrastructure, and container scans in CI.
5. Generate a software bill of materials for release artifacts.
6. Build artifacts in CI, sign them, and deploy the same immutable artifact that passed checks.
7. Do not execute unreviewed install scripts or copy unknown code into the repository.

## 15. Definition of done

A change is done only when:

- requirements and acceptance criteria are satisfied;
- tests and required quality gates pass;
- security and privacy impacts are addressed;
- operational visibility and rollback exist;
- documentation is updated;
- no unrelated files are included;
- changes are committed to a non-main branch;
- the branch is pushed;
- the handoff states what changed, what was validated, and what remains undecided.
