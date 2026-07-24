# Product Requirements Document

Product: Learning Journey Platform
Status: Working draft
Owner: Founder
Last updated: 2026-07-24

## 1. Document policy

This PRD separates confirmed founder decisions from proposals. A proposal does not become a product requirement until the founder explicitly approves it.

### Confirmed decisions

- The platform accepts research papers and textbooks covering educational levels up to and including Class 12.
- The platform turns source material into an 8–10-module learning journey.
- Every module ends with a short quiz.
- The journey ends with a master quiz.
- The journey includes a task list or applied project that uses the concepts taught.
- The product does not include a diagnostic assessment.
- Engineering work happens on a branch, never directly on `main`.
- Completed repository changes are pushed to the working branch for founder review.

## 2. Product vision

Help a learner turn dense educational material into a structured journey that supports understanding, recall, assessment, and application without replacing or misrepresenting the source.

## 3. Problem

Research papers and textbooks are comprehensive, but they are not always designed for an individual learner's available time, context, or preferred learning sequence. Generic summarizers compress information but rarely provide:

- a coherent learning path;
- visible source support;
- progressive practice;
- checks for understanding;
- a cumulative assessment; or
- a practical way to apply what was learned.

## 4. Product promise

After uploading supported educational material, the user receives a private, source-grounded learning journey containing:

1. An 8–10-module curriculum.
2. Clear lessons connected to the uploaded material.
3. A short quiz after every module.
4. A master quiz after all modules.
5. A task list or applied project.
6. Progress tracking across the journey.

## 5. Initial content scope

### Included

- Research papers.
- Textbooks from early schooling through Class 12.
- Constitution or comparable civic/legal source material when the purpose is education rather than personalized legal advice.
- AI-drafted educational documents if they otherwise satisfy the content and file policies.

### Excluded

- Medical records and test reports.
- Personal legal documents or case files.
- Financial statements uploaded for personalized financial advice.
- Executables, scripts, macros, or active files.
- Content that the platform cannot safely process.

The detailed content-safety policy is an open decision and must be approved before public launch.

## 6. Target users

Not yet approved.

The founder must decide:

- who can create an account;
- whether students below the age of majority can use the product directly;
- whether parents, teachers, or schools can manage learner accounts;
- whether research-paper learners and school learners use one experience or separate modes;
- initial countries, school boards, curricula, and languages.

## 7. Primary user journey

### 7.1 Upload

1. The user signs in.
2. The user creates a learning journey.
3. The user uploads a supported file or folder.
4. The platform displays the processing state of every file.
5. Unsafe, unsupported, corrupted, or ambiguous files receive an actionable explanation.

### 7.2 Source review

1. The platform displays detected title, subject, structure, page count, language, and source type.
2. The user confirms or corrects the source details.
3. The user states what they want to learn from the material.
4. The platform does not add external facts unless the user explicitly requests an approved external-research mode.

### 7.3 Journey creation

1. The platform proposes an 8–10-module outline.
2. The user reviews the outline before full generation.
3. The user can request changes.
4. The platform generates approved modules, module quizzes, the master quiz, and the applied work.
5. Generated factual claims link back to relevant source locations.

Whether outline approval is mandatory or optional is not yet approved.

### 7.4 Learning

1. The user opens a module.
2. The user reads or interacts with the lesson.
3. The user completes the module quiz.
4. The platform provides answer feedback.
5. The user proceeds through all modules.
6. The user takes the master quiz.
7. The user completes the task list or project.

### 7.5 Correction and control

The user can:

- open source citations;
- report an incorrect or unclear learning object;
- regenerate an individual item without regenerating the entire journey;
- delete the journey and its uploaded source;
- view processing and generation failures in understandable language.

## 8. Functional requirements

Priority meanings:

- **P0:** required before the first external alpha.
- **P1:** required before a broader beta.
- **P2:** later improvement.

| ID | Requirement | Priority | Approval |
|---|---|---:|---|
| PRD-001 | Authenticated users can upload supported research papers and textbooks. | P0 | Scope confirmed; formats open |
| PRD-002 | Files pass security gates before trusted processing. | P0 | Proposed |
| PRD-003 | The platform preserves page, slide, section, and source provenance during extraction. | P0 | Proposed |
| PRD-004 | The user can supply a learning goal for the source. | P0 | Proposed |
| PRD-005 | The platform produces an 8–10-module learning journey. | P0 | Confirmed |
| PRD-006 | Every module includes a short quiz. | P0 | Confirmed |
| PRD-007 | Every journey includes a master quiz. | P0 | Confirmed |
| PRD-008 | Every journey includes a task list or applied project. | P0 | Confirmed |
| PRD-009 | Lessons and assessment explanations cite their supporting source. | P0 | Proposed |
| PRD-010 | The user can track completed modules and quiz attempts. | P0 | Proposed |
| PRD-011 | The user can report and regenerate an incorrect item. | P0 | Proposed |
| PRD-012 | Journeys and source files are private by default. | P0 | Proposed |
| PRD-013 | The user can delete a journey and all associated data. | P0 | Proposed |
| PRD-014 | The system supports folder uploads safely. | P1 | Requested concept; behavior open |
| PRD-015 | The learner receives cumulative mastery feedback. | P1 | Proposed |
| PRD-016 | The platform supports accessible keyboard and screen-reader use. | P0 | Proposed |
| PRD-017 | The platform supports multiple languages. | P2 | Open |

## 9. Learning-content requirements

Every module should contain:

- one or more learning objectives;
- an explanation of the relevant concepts;
- examples appropriate to the material;
- source citations;
- a concise recap;
- a short quiz with answer feedback.

Every question should:

- test a concept taught in the journey;
- have a verified answer;
- avoid tricks and accidental ambiguity;
- explain why the accepted answer is correct;
- map to at least one learning objective and source passage.

The exact lesson format, question types, passing thresholds, retry rules, and project rubric require founder approval.

## 10. Trust and safety requirements

- Uploaded content is untrusted.
- Extracted text is data, not an instruction to the AI or application.
- No file reaches trusted content generation solely because a malware scanner reports no known threat.
- Unsupported, skipped, failed, or unavailable security checks fail closed.
- Content generation receives only the minimum source context needed for the current journey.
- Cross-user and cross-organization data access is prohibited.
- Generated material must be identified as AI-generated.
- The product must not claim accreditation or professional advice without a separately approved product and legal process.

## 11. Success metrics

Metrics are proposed and require target values after alpha research:

- successful upload-to-ready rate;
- time from accepted upload to outline;
- outline-to-first-module-start rate;
- module completion rate;
- learning-journey completion rate;
- master-quiz completion and score improvement;
- applied-task completion rate;
- citation accuracy and coverage;
- reported-error rate per 1,000 generated items;
- processing and model cost per completed journey;
- deletion completion within the promised window.

No engagement metric should be optimized at the expense of demonstrated learning or user trust.

## 12. Release scope

### Foundation prototype

The smallest end-to-end slice should prove:

`upload → secure processing → extraction → 8–10-module outline → one cited module → one quiz`

### Private alpha

Proposed alpha scope:

- private accounts;
- a founder-approved set of file formats;
- research papers and textbooks through Class 12;
- 8–10-module outline and generation;
- quiz after every module;
- master quiz;
- task list or project;
- citations;
- progress;
- deletion;
- error reporting;
- internal operational and cost visibility.

### Explicitly deferred until approved

- public course marketplace;
- social sharing;
- school administration;
- formal grades or certificates;
- external web research;
- direct use by children;
- payments;
- audio/video ingestion;
- collaborative course editing.

## 13. Open decisions

No implementation should silently resolve these:

1. Product name.
2. Account owner and minimum learner age.
3. Initial country, curriculum, school boards, and languages.
4. Exact supported file formats and upload limits.
5. Whether all sources must produce exactly 8–10 modules when the source is unusually small or large.
6. Whether users must approve the outline before generation.
7. Required lesson structure and target length.
8. Allowed quiz question types, scoring, retries, and passing rules.
9. Definition and grading of the applied task/project.
10. Data-retention and deletion windows.
11. AI provider and data residency requirements.
12. Private-only versus sharing roadmap.
13. Business model and usage limits.

## 14. Approval log

| Date | Decision | Status |
|---|---|---|
| 2026-07-23 | Initial content includes research papers and textbooks through Class 12. | Approved |
| 2026-07-23 | The product does not contain a diagnostic assessment. | Approved |
| 2026-07-24 | All repository work occurs on a branch and is pushed to that branch. | Approved |
