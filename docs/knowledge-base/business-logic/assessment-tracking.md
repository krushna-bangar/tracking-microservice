# Workflow: test results (assessment tracking)

> **Repository:** `tekdi/tracking-microservice` · **Branch:** `main` · **Commit:** `8a4d7d3` · **Documented:** 2026-12-03
>
> **Purpose:** How a test attempt and its per-question scores are recorded — POST /v1/tracking/assessment/create — including the evaluator and attempt rules.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

## Entry point

`POST /v1/tracking/assessment/create` → `TrackingAssessmentService.createAssessmentTracking()` (`tracking_assessment.service.ts:178`). Exposed through the front door **[Confirmed]**.

Request (`CreateAssessmentTrackingDto`): `userId`, `courseId`, `unitId`, `contentId`, `attemptId`, `totalScore`, `totalMaxScore`, `timeSpent`, `lastAttemptedOn`, `assessmentSummary` (sections → questions with `questionId`, response, score, max score, pass, duration, title, feedback), and optional `submitedBy` (sic).

## Sequence

```mermaid
sequenceDiagram
    autonumber
    participant C as Caller
    participant S as TrackingAssessmentService
    participant DB as PostgreSQL
    participant K as Kafka
    C->>S: POST /assessment/create (tenantid, body)
    S->>S: evaluatedBy = submitedBy (Online by default)
    alt Manual and a record exists for user + course + content + unit
        S->>DB: overwrite that record
        S->>DB: delete its old per-question rows
    else
        opt stand-alone test (courseId = unitId = contentId) not in repeat list
            S->>DB: earlier attempt exists?
            S-->>C: 400 Assessment already exist (if yes)
        end
        S->>DB: insert assessment_tracking (new attempt)
    end
    loop each question in assessmentSummary
        S->>DB: insert assessment_tracking_score_detail
    end
    S-->>C: 201
    S-)K: ASSESSMENT_CREATED
```

## Rules found in code [Confirmed]

| Rule | Evidence |
|---|---|
| `evaluatedBy` is `Online` (default), `AI` (also from `AI Evaluator`) or `Manual`; any other value becomes `Online` | `:240-265` |
| **Manual overwrites.** A Manual submission replaces the existing record for the same learner + course + content + unit, and its question rows. The code comment says "replace existing record submitted by AI", but the lookup does **not** filter on `evaluatedBy`, so it can also replace an Online attempt | `:266-300` |
| **Stand-alone tests** (course id = unit id = content id) allow **one attempt**, except the 16 content ids in `multi-attempt-assessments.json` | `:300-325` |
| Tests inside a course: no attempt limit in this service | — |
| Each question's `score` and `pass` are stored as text | entity |

## Other endpoints

| Endpoint | Behaviour | Front door |
|---|---|---|
| `GET /assessment/read/:id` | One attempt with its questions, cached in memory | Yes |
| `POST /assessment/list`, `/search`, `/search/status` | Paged list; attempts for one learner; best/last status per learner — `/search/status` builds part of its SQL by string concatenation (TD-TRK-02) | Yes |
| `DELETE /assessment/delete/:id` | Hard delete of the attempt and its question rows; lookup by id only; **no event published** | Yes |
| `POST /assessment/update/:id` | **Spreads the whole body over the record** and saves; also updates question rows. Any column can be changed, including `userId`, `tenantId` and scores (TD-TRK-06); **no event published** | **No** |
| `POST /assessment/offline-assessment-status` | Per learner: whether answer sheets were uploaded and whether AI marking is still pending (`RECEIVED`) | **No** |

## Failure paths

- Attempt and question rows are separate inserts without a transaction **[Confirmed]**.
- The one-attempt rule is read-then-write; two simultaneous submissions can both succeed **[Inferred]**.

## Questions for the team

- Should Manual marks replace **only** AI results (as the comment says), or any earlier result? (Q-TRK-06)
- Who maintains the 16 repeat-attempt tests, and should this be configuration? (Q-TRK-07)
