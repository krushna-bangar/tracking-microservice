# Workflow: handwritten answer sheets and AI marking

> **Repository:** `tekdi/tracking-microservice` · **Branch:** `main` · **Commit:** `8a4d7d3` · **Documented:** 2026-12-03
>
> **Purpose:** How uploaded answer sheets are recorded and sent to the AI service for marking.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

## Entry points (none exposed by the front door on `main`)

| Endpoint | Code |
|---|---|
| `POST /v1/tracking/answer-sheet-submissions/create` | `answer_sheet_submissions.service.ts:140` |
| `PATCH /answer-sheet-submissions/update-status/:Id` | `:308` |
| `GET /answer-sheet-submissions/read/:id`, `POST /search` | `:49`, search |
| `POST /assessment/offline-assessment-status` | `tracking_assessment.service.ts:1347` |

## Flow

```mermaid
sequenceDiagram
    autonumber
    participant C as Caller
    participant S as AnswerSheetService
    participant FD as Front door / content platform
    participant DB as PostgreSQL
    participant AI as AI service
    C->>S: create (userId, questionSetId, fileUrls, parentId?)
    S->>DB: existing submission for user + question set?
    S->>FD: GET questionset hierarchy (evaluation type)
    alt existing
        S->>DB: update it (keeps created_at / created_by)
    else new
        S->>DB: insert with status RECEIVED
    end
    opt evaluation type = ai
        S->>AI: POST /answer-sheet-submission/ (Bearer TOKEN)
    end
    S-->>C: 200
    AI->>S: PATCH update-status (PROCESSING, COMPLETED, FAILED)
    AI->>S: result as a test result with submitedBy AI (assessment/create) [Inferred]
```

## Rules [Confirmed]

| Rule | Evidence |
|---|---|
| One submission per learner + question set; resubmitting replaces it | `:146-180` |
| `parentId` defaults to `questionSetId` when not given | `:250-255` |
| Sent to the AI service only when the question set's evaluation type is `ai` | `:195-205` |
| Status values: `RECEIVED` → `PROCESSING` → `COMPLETED` / `FAILED` | entity, `:308-345` |
| Offline status check: a learner is "pending" while any of their submissions is `RECEIVED`; answer-sheet links are built from `AWS_BUCKET_NAME` | `tracking_assessment.service.ts:1347-1450` |

How the AI result becomes a test result (an `assessment/create` call with `submitedBy: "AI Evaluator"`) is inferred from the evaluator handling in [assessment-tracking](assessment-tracking.md); the AI service's code is not in this repository **[Inferred]**.

---

# AI question generation

| Endpoint | Behaviour |
|---|---|
| `POST /ai-assessment/create` | Rejects a second request for the same `questionSetId` (409). Reads question types from the content platform, saves a tracker row (`INITIATED`), calls `POST {AI_API_BASE_URL}/request-questions`, and stores the AI's status (`Pending` is saved as `PROCESSING`) — `ai_assessment.service.ts:124-262` |
| `PATCH /ai-assessment/update-status/:questionSetId` | AI service reports progress — `:264` |
| `POST /ai-assessment/update_question_set` | Asks the AI service to update the question set (`/update-questionset/`) — `:432` |
| `GET /read/:id`, `POST /search` | Read the tracker |

None is exposed by the front door, and none checks the caller or the program **[Confirmed]**.
