# Data dictionary — tracking-microservice

> **Repository:** `tekdi/tracking-microservice` · **Branch:** `main` · **Commit:** `8a4d7d3` · **Documented:** 2026-12-03
>
> **Purpose:** Tables and columns as declared by the TypeORM entities. The live schema is not in Git; types, NOT NULL, defaults and indexes must be verified against a schema dump.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

"Nullable" reflects the entity: **Yes** = `nullable: true`, **No** = not nullable (TypeORM default), **—** = primary key. Columns without an explicit type map from the TypeScript type (`string` → `varchar`).

Two databases are configured: the **main** database (all tables except `telemetry`) and a separate **telemetry** database (`telemetryDB` connection).

## `assessment_generate_tracker` (entity `AiAssessment`)

Source: [`src/modules/ai_assessment/entities/ai-assessment-entity.ts:9`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/ai_assessment/entities/ai-assessment-entity.ts#L9)

| Column | Declared type | Nullable | Notes |
|---|---|---|---|
| `id` | `uuid` | — | Primary key, generated |
| `question_set_id` | `text` | No |  |
| `assessment_mode` | `text` | No | values in code: ONLINE, OFFLINE |
| `status` | `text` | No | default 'INITIATED'; values in code: INITIATED, PROCESSING, COMPLETED, FAILED |
| `response_message` | `text` | Yes |  |
| `metadata` | `jsonb` | Yes |  |
| `created_at` | `timestamp` | No | set on insert |
| `updated_at` | `timestamp` | No | set on update |
| `created_by` | `text` | Yes |  |
| `updated_by` | `text` | Yes |  |

## `answersheet_submissions` (entity `AnswerSheetSubmissions`)

Source: [`src/modules/answer_sheet_submissions/entities/answer-sheet-submissions-entity.ts:9`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/answer_sheet_submissions/entities/answer-sheet-submissions-entity.ts#L9)

| Column | Declared type | Nullable | Notes |
|---|---|---|---|
| `id` | `uuid` | — | Primary key, generated |
| `userId` | _not declared_ (TS `string`) | No | DB column `user_id` |
| `questionSetId` | _not declared_ (TS `string`) | No | DB column `question_set_id` |
| `parentId` | `text` | Yes | DB column `parent_id` |
| `fileUrls` | `text array` | No | DB column `file_urls` |
| `status` | `text` | No | default 'RECEIVED'; values in code: RECEIVED, PROCESSING, COMPLETED, FAILED |
| `metadata` | `jsonb` | Yes |  |
| `resultsHistory` | `jsonb` | Yes | DB column `results_history` |
| `response_message` | _not declared_ (TS `string`) | Yes |  |
| `created_at` | `timestamp` | Yes | set on insert |
| `updated_at` | `timestamp` | Yes | set on update |
| `created_by` | `text` | Yes |  |
| `updated_by` | `text` | Yes |  |

## `user_course_certificate` (entity `UserCourseCertificate`)

Source: [`src/modules/certificate/entities/user_course_certificate.ts:10`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/certificate/entities/user_course_certificate.ts#L10)

| Column | Declared type | Nullable | Notes |
|---|---|---|---|
| `usercertificateId` | `uuid` | — | Primary key, generated |
| `userId` | `uuid` | No |  |
| `courseId` | _not declared_ (TS `string`) | No |  |
| `tenantId` | `uuid` | Yes |  |
| `certificateId` | _not declared_ (TS `string`) | No |  |
| `status` | _not declared_ (TS `string`) | No |  |
| `issuedOn` | `timestamptz` | Yes |  |
| `createdOn` | `timestamptz` | No | default 'now()'; set on insert |
| `updatedOn` | `timestamptz` | No | default 'now()'; set on update |
| `createdBy` | `text` | Yes |  |
| `completedOn` | `timestamptz` | Yes |  |
| `completionPercentage` | `integer` | Yes |  |
| `lastReadContentId` | `text` | Yes |  |
| `lastReadContentStatus` | `integer` | Yes |  |
| `progress` | `integer` | Yes |  |

## `telemetry` (entity `Telemetry`)

Source: [`src/modules/telemtry/entities/telemetry.ts:8`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/telemtry/entities/telemetry.ts#L8) — **telemetry database**; ingestion is disabled (see TD-TRK-15)

| Column | Declared type | Nullable | Notes |
|---|---|---|---|
| `id` | `integer (serial)` | — | Primary key, generated |
| `syncts` | `bigint` | No |  |
| `params` | `jsonb` | No |  |
| `ets` | `bigint` | No |  |
| `events` | `jsonb` | No |  |
| `mid` | `varchar` | No |  |
| `api_id` | `varchar` | No |  |
| `ver` | `varchar` | No |  |
| `channel` | `varchar` | No |  |
| `pid` | `varchar` | No |  |

## `assessment_tracking` (entity `AssessmentTracking`)

Source: [`src/modules/tracking_assessment/entities/tracking-assessment-entity.ts:10`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/tracking_assessment/entities/tracking-assessment-entity.ts#L10)

| Column | Declared type | Nullable | Notes |
|---|---|---|---|
| `assessmentTrackingId` | `uuid` | — | Primary key, generated |
| `userId` | `uuid` | No |  |
| `courseId` | _not declared_ (TS `string`) | No |  |
| `contentId` | _not declared_ (TS `string`) | No |  |
| `attemptId` | _not declared_ (TS `string`) | No |  |
| `createdOn` | `timestamp with time zone` | No | default 'CURRENT_TIMESTAMP' |
| `lastAttemptedOn` | `timestamp with time zone` | Yes |  |
| `assessmentSummary` | `jsonb` | No |  |
| `totalMaxScore` | `double precision` | No |  |
| `totalScore` | `double precision` | No |  |
| `updatedOn` | `timestamp with time zone` | No |  |
| `timeSpent` | `numeric` | No |  |
| `unitId` | _not declared_ (TS `string`) | No |  |
| `tenantId` | `uuid` | Yes |  |
| `showFlag` | _not declared_ (TS `boolean`) | No |  |
| `evaluatedBy` | _not declared_ (TS `EvaluationType`) | No | values: AI, Online, Manual (enum `EvaluationType`) |

## `assessment_tracking_score_detail` (entity `AssessmentTrackingScoreDetail`)

Source: [`src/modules/tracking_assessment/entities/tracking-assessment-score-details-entity.ts:3`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/tracking_assessment/entities/tracking-assessment-score-details-entity.ts#L3)

| Column | Declared type | Nullable | Notes |
|---|---|---|---|
| `id` | `uuid` | — | Primary key, generated |
| `userId` | `uuid` | No |  |
| `assessmentTrackingId` | `uuid` | No |  |
| `questionId` | _not declared_ (TS `string`) | No |  |
| `pass` | _not declared_ (TS `string`) | No |  |
| `sectionId` | _not declared_ (TS `string`) | No |  |
| `resValue` | _not declared_ (TS `string`) | No |  |
| `duration` | `numeric` | No |  |
| `score` | _not declared_ (TS `string`) | No |  |
| `maxScore` | `numeric` | No |  |
| `queTitle` | _not declared_ (TS `string`) | No |  |
| `feedback` | _not declared_ (TS `string`) | No |  |

## `content_tracking_details` (entity `ContentTrackingDetail`)

Source: [`src/modules/tracking_content/entities/tracking-content-details-entity.ts:3`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/tracking_content/entities/tracking-content-details-entity.ts#L3)

| Column | Declared type | Nullable | Notes |
|---|---|---|---|
| `id` | `uuid` | — | Primary key, generated |
| `contentTrackingId` | `uuid` | No |  |
| `userId` | `uuid` | No |  |
| `eid` | _not declared_ (TS `string`) | No |  |
| `edata` | `jsonb` | No |  |
| `duration` | `numeric` | No |  |
| `mode` | _not declared_ (TS `string`) | No |  |
| `pageid` | _not declared_ (TS `string`) | No |  |
| `type` | _not declared_ (TS `string`) | No |  |
| `subtype` | _not declared_ (TS `string`) | No |  |
| `summary` | `jsonb` | No |  |
| `progress` | `numeric` | No |  |
| `createdOn` | `timestamp with time zone` | No | default 'CURRENT_TIMESTAMP' |
| `updatedOn` | `timestamp with time zone` | No |  |

## `content_tracking` (entity `ContentTracking`)

Source: [`src/modules/tracking_content/entities/tracking-content-entity.ts:4`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/tracking_content/entities/tracking-content-entity.ts#L4)

| Column | Declared type | Nullable | Notes |
|---|---|---|---|
| `contentTrackingId` | `uuid` | — | Primary key, generated |
| `userId` | `uuid` | No |  |
| `courseId` | _not declared_ (TS `string`) | No |  |
| `contentId` | _not declared_ (TS `string`) | No |  |
| `contentType` | _not declared_ (TS `string`) | No |  |
| `contentMime` | _not declared_ (TS `string`) | No |  |
| `createdOn` | `timestamp with time zone` | No | default 'CURRENT_TIMESTAMP' |
| `lastAccessOn` | `timestamp with time zone` | Yes |  |
| `updatedOn` | `timestamp with time zone` | No |  |
| `unitId` | _not declared_ (TS `string`) | No |  |
| `tenantId` | `uuid` | Yes |  |
| `resumeData` | `double precision` | Yes |  |

