# ER diagram

> **Repository:** `tekdi/tracking-microservice` · **Branch:** `main` · **Commit:** `8a4d7d3` · **Documented:** 2026-12-03
>
> **Purpose:** Tables of the tracking-microservice and how they relate. Relationships are application-level; database foreign keys are not confirmed.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

Relationships below come from columns and queries in code. **No `@ManyToOne` / `@OneToMany` relations are declared** in any entity, so none of these is confirmed as a database foreign key **[Confirmed]**.

```mermaid
erDiagram
    content_tracking ||--o{ content_tracking_details : "contentTrackingId (app-level)"
    assessment_tracking ||--o{ assessment_tracking_score_detail : "assessmentTrackingId (app-level)"

    content_tracking {
        uuid contentTrackingId PK
        uuid userId
        uuid tenantId
        varchar courseId
        varchar unitId
        varchar contentId
        varchar contentType
        varchar contentMime
        double resumeData
        timestamptz lastAccessOn
        timestamptz createdOn
        timestamptz updatedOn
    }
    content_tracking_details {
        uuid id PK
        uuid contentTrackingId
        uuid userId
        varchar eid "START, END, ..."
        jsonb edata
        numeric duration
        numeric progress
        jsonb summary
        timestamptz createdOn
    }
    assessment_tracking {
        uuid assessmentTrackingId PK
        uuid userId
        uuid tenantId
        varchar courseId
        varchar unitId
        varchar contentId
        varchar attemptId
        double totalScore
        double totalMaxScore
        numeric timeSpent
        varchar evaluatedBy "AI, Online, Manual"
        jsonb assessmentSummary
        timestamptz lastAttemptedOn
    }
    assessment_tracking_score_detail {
        uuid id PK
        uuid assessmentTrackingId
        uuid userId
        varchar questionId
        varchar sectionId
        varchar resValue
        varchar score
        numeric maxScore
        varchar pass
        numeric duration
    }
    user_course_certificate {
        uuid usercertificateId PK
        uuid userId
        uuid tenantId
        varchar courseId
        varchar status "enrolled, completed, viewCertificate"
        varchar certificateId
        timestamptz issuedOn
        timestamptz completedOn
        int completionPercentage
        int progress
    }
    answersheet_submissions {
        uuid id PK
        varchar user_id
        varchar question_set_id
        text parent_id
        text_array file_urls
        text status "RECEIVED to COMPLETED or FAILED"
        jsonb results_history
    }
    assessment_generate_tracker {
        uuid id PK
        text question_set_id
        text assessment_mode "ONLINE, OFFLINE"
        text status "INITIATED to COMPLETED or FAILED"
        jsonb metadata
    }
```

## Logical links across tables and services [Inferred]

| Link | Columns |
|---|---|
| A learner's content progress, test results and course row for the same course | `userId` + `courseId` (+ `tenantId`) |
| Answer sheet ↔ test result marked by AI | `userId` + question set (`questionSetId` ↔ `contentId`) — joined in `offlineAssessmentCheck` (`tracking_assessment.service.ts:1347`) |
| All tables ↔ user-microservice | `userId`, `tenantId` |
| All tables ↔ content platform | `courseId`, `unitId`, `contentId`, `questionSetId` |

The `telemetry` table (separate database) is unrelated to the others and unused.
