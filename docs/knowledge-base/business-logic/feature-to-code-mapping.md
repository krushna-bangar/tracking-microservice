# Feature-to-code mapping

> **Repository:** `tekdi/tracking-microservice` · **Branch:** `main` · **Commit:** `8a4d7d3` · **Documented:** 2026-12-03
>
> **Purpose:** Maps each feature of the tracking-microservice to its endpoints, code, tables and workflow document.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

| Feature | Endpoints | Main code | Tables | Workflow |
|---|---|---|---|---|
| Record content progress | `POST /content/create` | `TrackingContentService.createContentTracking` (`tracking_content.service.ts:162`) | content_tracking, content_tracking_details | [content-progress-tracking](content-progress-tracking.md) |
| Read / list / delete content progress | `/content/read`, `/list`, `/search`, `/search/status`, `/delete` | same service | same | [content-progress-tracking](content-progress-tracking.md) |
| Course and unit status | `/content/course/status`, `/content/unit/status` | `searchStatusCourseTracking` (`:579`), `searchStatusUnitTracking` (`:875`) | + user_course_certificate, assessment_tracking | [course-and-unit-status](course-and-unit-status.md) |
| Courses in progress | `/content/course/inprogress` | `courseInProgress` (`:1341`) | content_tracking, content_tracking_details | [course-and-unit-status](course-and-unit-status.md) |
| Record test result | `POST /assessment/create` | `TrackingAssessmentService.createAssessmentTracking` (`tracking_assessment.service.ts:178`) | assessment_tracking, assessment_tracking_score_detail | [assessment-tracking](assessment-tracking.md) |
| Read / list / update / delete results | `/assessment/read`, `/list`, `/search`, `/search/status`, `/update`, `/delete` | same service | same | [assessment-tracking](assessment-tracking.md) |
| Offline (handwritten) status | `/assessment/offline-assessment-status` | `offlineAssessmentCheck` (`:1347`) | assessment_tracking, answersheet_submissions | [answer-sheet-ai-evaluation](answer-sheet-ai-evaluation.md) |
| Course enrolment and completion | `/user_certificate/status/*`, `/import/user` | `UserCertificateService` (`user_certificate.service..ts`) | user_course_certificate | [course-enrolment-and-certificate](course-enrolment-and-certificate.md) |
| Certificates | `/certificate/*` | `CertificateService` (`certificate.service.ts`) | user_course_certificate | [course-enrolment-and-certificate](course-enrolment-and-certificate.md) |
| AI marking of answer sheets | `/answer-sheet-submissions/*` | `AnswerSheetSubmissionsService` | answersheet_submissions | [answer-sheet-ai-evaluation](answer-sheet-ai-evaluation.md) |
| AI question generation | `/ai-assessment/*` | `AiAssessmentService` | assessment_generate_tracker | [answer-sheet-ai-evaluation](answer-sheet-ai-evaluation.md) |
| Events to reports | all writes | `KafkaService` (`src/kafka/kafka.service.ts`) | — | [integration-overview](../architecture/integration-overview.md) |
| Telemetry | `POST /telemetry` | Disabled — returns success | — | — |
