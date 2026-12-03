# Glossary

> **Repository:** `tekdi/tracking-microservice` · **Branch:** `main` · **Commit:** `8a4d7d3` · **Documented:** 2026-12-03
>
> **Purpose:** Terms used in the tracking-microservice code and these documents.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

| Term | Meaning in this codebase | Evidence |
|---|---|---|
| **Content** | One piece of learning material (video, PDF, H5P, YouTube, quiz…) identified by `contentId` from the content platform | `content_tracking` |
| **Course / unit** | A course and a section of it, from the content platform (`courseId`, `unitId`) | entities |
| **Content tracking (parent row)** | One record per learner + content + unit + course + program | `content_tracking` |
| **Event (`eid`)** | An activity report about content: `START`, `END`, `PROGRESS`, … with data in `edata` | `content_tracking_details` |
| **Resume point (`resumeData`)** | Where to continue the content; updated from `PROGRESS` events | `tracking_content.service.ts:270-290` |
| **Completed / In progress / Not started** | A content with an `END` event / only a `START` / no events | course-status SQL |
| **Assessment / attempt** | One test sitting with total score; per-question rows below it | `assessment_tracking`, `assessment_tracking_score_detail` |
| **Evaluator (`evaluatedBy`)** | Who marked the test: `Online` (app), `AI`, or `Manual` (teacher). Request field `submitedBy` (sic) | `EvaluationType` |
| **Stand-alone test** | A test whose course id, unit id and content id are the same — not part of a course; one attempt only unless listed | `tracking_assessment.service.ts:304` |
| **Course journey (`user_course_certificate`)** | A learner's status in a course: `enrolled` → `completed` → `viewCertificate` | entity |
| **DID** | A digital identity created in the certificate registry for the learner (and the issuer) | `certificate.service.ts` |
| **Verifiable certificate** | A certificate signed by the registry under the platform's issuer identity, which can be checked for authenticity | `certificate.service.ts` |
| **Answer-sheet submission** | Photos of a handwritten answer sheet for a question set, sent to the AI service for marking | `answersheet_submissions` |
| **Question set** | A test definition in the content platform; its "evaluation type" decides AI marking | `fetchEvalutionTypes` |
| **Front door** | shiksha-middleware, the gateway apps call | — |
