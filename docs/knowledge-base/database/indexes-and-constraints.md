# Indexes and constraints

> **Repository:** `tekdi/tracking-microservice` · **Branch:** `main` · **Commit:** `8a4d7d3` · **Documented:** 2026-12-03
>
> **Purpose:** Indexes and constraints the repository establishes for the tracking-microservice, and what must be checked in the database.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

## Declared in entities [Confirmed]

| Table | Declared |
|---|---|
| All 8 tables | Primary key, generated (`uuid`, or serial for `telemetry`) |
| — | **No** `@Index`, `@Unique` or `@Check` decorators in any entity |

## Performance indexes from the October 2025 optimisation [Confirmed from Git history]

A migration `migrations/add_performance_indexes.sql` was **added** in commit `c38f23e` (2025-10-10, "Course status api optimization") and **deleted** in commit `a7f0b0d` (2025-10-27). Both commits are on `main`. It defined:

| Index | Table | Columns |
|---|---|---|
| `idx_content_tracking_user_course_tenant` | `content_tracking` | `userId`, `courseId`, `tenantId` |
| `idx_content_tracking_user_tenant` | `content_tracking` | `userId`, `tenantId` |
| `idx_content_tracking_course_tenant` | `content_tracking` | `courseId`, `tenantId` |
| `idx_content_tracking_created_on` | `content_tracking` | `createdOn` |
| `idx_content_tracking_details_tracking_id` | `content_tracking_details` | `contentTrackingId` |
| `idx_content_tracking_details_user_id` | `content_tracking_details` | `userId` |
| `idx_content_tracking_details_eid` | `content_tracking_details` | `eid` |

The optimisation notes in `Cursor performance optimization/` describe running this as `CREATE INDEX CONCURRENTLY`. **Whether these indexes exist in each environment is [Needs confirmation]** (Q-TRK-05). The course-status query was rewritten to depend on them; without them it will be slow on large tables **[Inferred]**.

## Uniqueness enforced only in code [Confirmed]

| Rule | Where | Risk |
|---|---|---|
| One `content_tracking` row per user + content + unit + course + tenant | `tracking_content.service.ts:227-238` | Concurrent first events → duplicates |
| One attempt for stand-alone tests (except 16 listed content ids) | `tracking_assessment.service.ts:300-325` | Concurrent submissions → two attempts |
| One `user_course_certificate` per user + course + tenant | `user_certificate.service..ts:42-56` | Duplicate enrolment |
| One answer sheet per user + question set | `answer_sheet_submissions.service.ts:146-151` | Duplicate submissions |

## Query patterns needing index checks [Inferred]

`assessment_tracking (userId, courseId, unitId, contentId, tenantId)`, `assessment_tracking_score_detail (assessmentTrackingId)`, `user_course_certificate (userId, courseId, tenantId)` and `(userId, tenantId, issuedOn)` for top-performer queries, `answersheet_submissions (user_id, question_set_id)`. None is declared.
