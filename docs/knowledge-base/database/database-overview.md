# Database overview

> **Repository:** `tekdi/tracking-microservice` · **Branch:** `main` · **Commit:** `8a4d7d3` · **Documented:** 2026-12-03
>
> **Purpose:** Databases used by the tracking-microservice, what the code reveals about the schema, and what must be verified.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

## Summary [Confirmed]

| Item | Main database | Telemetry database |
|---|---|---|
| Connection | `POSTGRES_HOST/PORT/DATABASE/USERNAME/PASSWORD` | `TELEMETRY_POSTGRES_*` (connection name `telemetryDB`) |
| Tables | `content_tracking`, `content_tracking_details`, `assessment_tracking`, `assessment_tracking_score_detail`, `user_course_certificate`, `answersheet_submissions`, `assessment_generate_tracker` | `telemetry` |
| In use | Yes | **No** — ingestion disabled; the connection is still opened at startup |
| ORM | TypeORM 0.3.20, `autoLoadEntities`, `synchronize` off | same |
| Migrations in repository | **None today** (see [migrations](migrations.md)) | None |

Full columns: [data-dictionary.md](data-dictionary.md).

## How the tables fit

- **Content progress** is two levels: one `content_tracking` row per learner + content + unit + course + program, and many `content_tracking_details` rows (one per activity event: START, END, …). The resume point (`resumeData`) lives on the parent row.
- **Test results** are two levels: one `assessment_tracking` row per attempt, and one `assessment_tracking_score_detail` row per question.
- **Course journey**: one `user_course_certificate` row per learner + course + program, with status `enrolled` / `completed` / `viewCertificate`.
- **AI**: `answersheet_submissions` (one row per learner + question set; resubmission updates it) and `assessment_generate_tracker` (one row per AI question-generation request).
- `userId`, `tenantId`, `courseId`, `unitId`, `contentId`, `questionSetId` are IDs owned by other systems (user-microservice, content platform). No foreign keys are declared, and none can exist across services **[Inferred]**.

## Important observations

1. **Parent–child links are not declared [Confirmed].** `content_tracking_details.contentTrackingId` and `assessment_tracking_score_detail.assessmentTrackingId` are plain UUID columns; no `@ManyToOne`. Whether the database has foreign keys or cascade deletes is **[Needs confirmation]**. Deletes remove children in a second statement without a transaction.
2. **Uniqueness is only in code [Confirmed].** "One content row per learner + content + unit + course + program", "one stand-alone attempt" and "one answer sheet per learner + question set" are all read-then-write checks, so concurrent requests can create duplicates **[Inferred]**.
3. **Text where numbers are expected [Confirmed].** `assessment_tracking_score_detail.score` and `pass` are text columns; `maxScore` is numeric.
4. **Hard deletes** for content and assessment records (`tracking_content.service.ts:1298-1304`, `tracking_assessment.service.ts:1223-1230`).

## Needed to complete

A schema-only dump of the main database (non-production): real types, constraints, foreign keys, and **which of the seven performance indexes exist** (Q-TRK-05).
