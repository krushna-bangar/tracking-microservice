# Service dependency map

> **Repository:** `tekdi/tracking-microservice` · **Branch:** `main` · **Commit:** `8a4d7d3` · **Documented:** 2026-12-03
>
> **Purpose:** Which systems the tracking-microservice calls or is called by, with evidence for each edge.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

Solid lines are confirmed in code; dotted lines are inferred or confirmed only in another repository.

```mermaid
flowchart LR
    APP["Learner and teacher apps"]
    FD["shiksha-middleware\n(front door)"]
    INT["Internal callers\n(unknown)"]
    TRK["tracking-microservice\nport 3000"]
    DB[("PostgreSQL\nmain")]
    TDB[("PostgreSQL\ntelemetry")]
    K[["Kafka\nKAFKA_TOPIC"]]
    REP["shiksha-reports"]
    AI["AI service"]
    RC["Certificate registry"]
    CP["Content platform\n(via front door)"]

    APP --> FD -->|"15 routes"| TRK
    INT -.->|"24 internal-only routes"| TRK
    TRK --> DB
    TRK --> TDB
    TRK -->|"progress, scores, course status"| K -.-> REP
    TRK -->|"generate questions,\nmark answer sheets"| AI
    TRK -->|"identities, certificates"| RC
    TRK -->|"question-set structure"| FD --> CP
```

| From → To | Purpose | Evidence | Status |
|---|---|---|---|
| Apps → front door → tracking | Content and assessment tracking, course/unit status | shiksha-middleware `apiConfig.ts` (15 routes) | **[Confirmed]** |
| Unknown → tracking | Enrolment and course status updates, certificates, answer sheets, AI assessment (not on the front door list) | — | **[Needs confirmation]** (Q-TRK-01) |
| Tracking → PostgreSQL (main) | All tracking tables | `src/common/database/database.module.ts` | **[Confirmed]** |
| Tracking → PostgreSQL (telemetry) | Connection opened at startup; nothing written | `src/app.module.ts`, `telemetry.controller.ts` | **[Confirmed]** |
| Tracking → Kafka | Events after writes | `src/kafka/kafka.service.ts` | **[Confirmed]** |
| Tracking → AI service | `POST {AI_API_BASE_URL}/answer-sheet-submission/` and question generation, with a static bearer `TOKEN` | `answer_sheet_submissions.service.ts:267-300`, `ai_assessment.service.ts:388-470` | **[Confirmed]** |
| Tracking → certificate registry | DID creation, schemas, templates, issuing | `certificate.service.ts:128-360` | **[Confirmed]** |
| Tracking → front door → content platform | `GET /action/questionset/v2/hierarchy/{id}?mode=edit` to read evaluation type and question types | `answer_sheet_submissions.service.ts:116-135`, `ai_assessment.service.ts:543-560` | **[Confirmed]** |
| Kafka → shiksha-reports | Builds ContentTracker, AssessmentTracker, CourseTracker | shiksha-reports consumer | **[Confirmed in that repo]** |
