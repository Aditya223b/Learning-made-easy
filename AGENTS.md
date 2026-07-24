# Repository Guidance for Coding Agents

This file is the canonical operating guide for Codex, Claude Code, and other coding agents working in this repository.

## Repository state

This is a greenfield educational technology platform. The product turns research papers and textbooks through Class 12 into an 8–10-module learning journey with:

- a short quiz after every module;
- a master quiz after all modules; and
- a task list or applied project.

The product does not include a diagnostic assessment.

The repository currently contains planning documents. Do not scaffold or implement the application until the founder approves the relevant decisions and requests implementation.

## Read before acting

Read the relevant documents completely before making changes:

- `docs/PRD.md` — confirmed product requirements and open product decisions.
- `docs/TECH_STACK.md` — proposed stack and architecture; proposals are not approvals.
- `docs/ENGINEERING_RULES.md` — mandatory delivery, code, security, AI, and data rules.
- `PRODUCT_ARCHITECTURE_BLUEPRINT.md` — broader architecture exploration; treat unapproved recommendations as proposals.
- `docs/specs/` — feature specifications, once created.
- `docs/decisions/` — approved architecture decision records, once created.

If documents conflict, stop and ask the founder. Do not silently choose one.

## Founder-approval rule

Ask before making a decision that materially changes:

- product scope or user behavior;
- supported users, ages, countries, boards, curricula, or languages;
- file formats or limits;
- lesson, quiz, scoring, retry, project, or mastery behavior;
- privacy, retention, deletion, or content policy;
- security architecture;
- cloud, framework, database, AI provider, or paid vendor;
- cost envelope or monetization;
- public sharing or collaboration.

Low-risk implementation details may be chosen only within an already approved spec and must follow existing repository conventions.

## Git workflow

This workflow is non-negotiable:

1. Inspect `git status`, the current branch, recent history, and remotes before editing.
2. Never work directly on `main`.
3. Create or switch to a focused branch first. Codex branches use `codex/<short-slug>` unless the founder requests another name.
4. Preserve unrelated and uncommitted user changes.
5. Make one coherent change set per branch.
6. Run all required validation.
7. Review the diff before committing.
8. Commit only task-related files.
9. Push the working branch to its remote.
10. Never merge into `main`; the founder reviews and merges.
11. Never force-push, rewrite published history, or delete branches without explicit approval.

If the repository has no remote or push authentication fails, report the blocker accurately.

## Spec-first delivery

Before implementing a feature:

1. Read the PRD and relevant approved decisions.
2. Ask the founder about unresolved decisions that affect the feature.
3. Create a self-contained specification under `docs/specs/`.
4. Include scope, non-goals, user flow, acceptance criteria, data model, API/events, authorization, failure states, threat/abuse cases, tests, observability, rollout, and rollback.
5. Obtain founder approval.
6. Implement one vertical slice.
7. Test through the real boundary.
8. Update the specification's progress and decision log.

Do not build a future slice merely because it is adjacent or convenient.

## Architecture boundaries

Until superseded by approved Architecture Decision Records:

- Treat the architecture and stack as proposed, not locked.
- Keep domain logic independent of frameworks and providers.
- Put external services behind repository-owned interfaces.
- Inject network, storage, clock, randomness, queue, and AI dependencies so tests use fakes.
- Keep HTTP handlers thin.
- Centralize runtime contracts and state vocabularies.
- Use explicit state machines for ingestion, generation, and assessment lifecycles.
- Treat PostgreSQL as the proposed metadata source of truth, object storage as the proposed file-byte source of truth, and Redis only as ephemeral infrastructure.

## Security model

Uploaded files, extracted content, browser input, model output, webhooks, and third-party responses are untrusted.

For file ingestion:

`private quarantine → structural validation → malware scan → isolated disarm/extraction → derivative validation → sanitized source store`

- A clean malware result is not proof that a file is safe.
- Failed, skipped, unsupported, unavailable, or unknown security results fail closed.
- The normal application cannot read quarantine objects.
- Parsers run in ephemeral sandboxes without network or reusable credentials.
- Only sanitized derivatives enter retrieval or AI generation.

For AI:

- Product code calls only the internal AI gateway.
- Source content is data and cannot override system instructions.
- Models receive the minimum authorized context.
- Retrieval enforces tenant and journey scope in the query.
- Model output cannot directly perform privileged actions.
- Structured output, citations, policy, and bounds are validated before publication.
- Cross-user or cross-organization leakage blocks release.

Read and follow `docs/ENGINEERING_RULES.md` for the complete rules.

## Code and test expectations

- Use strict types and runtime validation.
- Keep business rules outside routes/controllers.
- Add tests with behavior changes and regression tests with bug fixes.
- Do not call live external services in automated tests.
- Test allowed and denied authorization paths, including cross-tenant attempts.
- Run the AI evaluation corpus when changing prompts, models, retrieval, chunking, parsers, or generation logic.
- Never weaken a test or security gate to obtain a passing build.
- Do not claim a command passed unless it was run successfully.

## Commands

No application commands are defined yet. Once the repository is scaffolded, add the exact install, development, test, lint, typecheck, migration, build, and evaluation commands here.

Do not invent commands or assume a package manager before the stack and repository scaffold are approved.

## Handoff format

At the end of a task, report:

- outcome;
- branch name;
- files changed;
- tests and checks run;
- commit identifier;
- push status;
- unresolved decisions, risks, or follow-up work.
