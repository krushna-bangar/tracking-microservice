# Service-to-table mapping

> **Repository:** `tekdi/tracking-microservice` · **Branch:** `main` · **Commit:** `8a4d7d3` · **Documented:** 2026-12-03
>
> **Purpose:** Which module reads or writes each table.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

| Module | content_tracking | content_tracking_details | assessment_tracking | assessment_tracking_score_detail | user_course_certificate | answersheet_submissions | assessment_generate_tracker | telemetry |
|---|---|---|---|---|---|---|---|---|
| `tracking_content` | R/W | R/W | | | R (dashboard, top performers) | | | |
| `tracking_assessment` | | | R/W | R/W | | R (offline status) | | |
| `user_certificate` | | | | | R/W | | | |
| `certificate` | | | | | W (status `viewCertificate` after issue) | | | |
| `answer_sheet_submissions` | | | | | | R/W | | |
| `ai_assessment` | | | | | | | R/W | |
| `telemtry` | | | | | | | | — (disabled) |

Tables read by other services: **none directly** that the code shows; shiksha-reports builds its own copies from Kafka events **[Confirmed in shiksha-reports]**.
