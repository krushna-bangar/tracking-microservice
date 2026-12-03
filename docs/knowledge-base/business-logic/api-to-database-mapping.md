# API-to-database mapping

> **Repository:** `tekdi/tracking-microservice` · **Branch:** `main` · **Commit:** `8a4d7d3` · **Documented:** 2026-12-03
>
> **Purpose:** Tables read (R) or written (W) by each endpoint, traced in the service code.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

Abbreviations: **CT** content_tracking · **CTD** content_tracking_details · **AT** assessment_tracking · **ATS** assessment_tracking_score_detail · **UCC** user_course_certificate · **ASS** answersheet_submissions · **AGT** assessment_generate_tracker.

| Endpoint | CT | CTD | AT | ATS | UCC | ASS | AGT | External | Event |
|---|---|---|---|---|---|---|---|---|---|
| `POST /content/create` | R/W | W | | | | | | | CONTENT_TRACKING_CREATED |
| `GET /content/read/:id` | R | R | | | | | | cache | |
| `POST /content/list`, `/search`, `/search/status` | R | R | | | | | | | |
| `DELETE /content/delete/:id` | W (delete) | W (delete) | | | | | | | CONTENT_TRACKING_DELETED |
| `POST /content/course/status` (default) | R | R | | | | | | | |
| `POST /content/course/status` (`dashboard`) | | | R | | R | | | | |
| `POST /content/course/status` (`topperformer`) | | | | | R | | | | |
| `POST /content/unit/status`, `/course/inprogress` | R | R | | | | | | | |
| `POST /assessment/create` | | | R/W | W (+ delete on Manual overwrite) | | | | | ASSESSMENT_CREATED (also on Manual overwrite) |
| `POST /assessment/update/:id` | | | R/W | W | | | | | **none** |
| `GET /assessment/read/:id`, `/list`, `/search`, `/search/status` | | | R | R | | | | cache (read) | |
| `DELETE /assessment/delete/:id` | | | W (delete) | W (delete) | | | | | **none** |
| `POST /assessment/offline-assessment-status` | | | R | | | R | | | |
| `POST /user_certificate/status/create`, `/import/user` | | | | | R/W | | | | COURSE_ENROLLMENT_CREATED (create) |
| `POST /user_certificate/status/update` | | | | | R/W | | | | COURSE_STATUS_UPDATED |
| `POST /user_certificate/status/get`, `/search` | | | | | R | | | | |
| `POST /certificate/issue` | | | | | W | | | registry | |
| `POST /certificate/generateDid`, `/schema`, `/template`, `/render`, `/render-PDF` | | | | | | | | registry, Chrome | |
| `POST /answer-sheet-submissions/create` | | | | | | R/W | | front door, AI | |
| `PATCH /answer-sheet-submissions/update-status/:Id` | | | | | | W | | | |
| `POST /ai-assessment/create` | | | | | | | R/W | front door, AI | |
| `PATCH /ai-assessment/update-status/:questionSetId` | | | | | | | W | | |
| `POST /ai-assessment/update_question_set` | | | | | | | | AI | |
| `POST /telemetry` | | | | | | | | — | |
