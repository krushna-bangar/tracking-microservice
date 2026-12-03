# API inventory — tracking-microservice

> **Repository:** `tekdi/tracking-microservice` · **Branch:** `main` · **Commit:** `8a4d7d3` · **Documented:** 2026-12-03
>
> **Purpose:** Index of every HTTP endpoint, extracted from controller decorators, with whether the shiksha-middleware front door exposes it.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

**Totals [Confirmed]:** 39 endpoints in 8 controllers. **None** verifies a login token. 22 require a program header (`TenantGuard`). **15** are on shiksha-middleware's approved list (`main`, checked 2026-12-03); the rest are reachable only from inside the network.

Base path `/v1/tracking` ([`src/main.ts:9`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/main.ts#L9)); Swagger UI at `/api-docs` ([`src/main.ts:36`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/main.ts#L36)); port 3000.

Columns: **T** = program header required · **FD** = exposed through the front door · **DTO** = body has a DTO class (✗ = body typed `any`, no validation).


### app

Reference: [reference/tracking-microservice/app.md](reference/tracking-microservice/app.md)

| Method | Path | T | FD | DTO | Source |
|---|---|---|---|---|---|
| GET | `/v1/tracking` |  |  | — | [`src/app.controller.ts:8`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/app.controller.ts#L8) |

### ai-assessment

Reference: [reference/tracking-microservice/ai-assessment.md](reference/tracking-microservice/ai-assessment.md)

| Method | Path | T | FD | DTO | Source |
|---|---|---|---|---|---|
| GET | `/v1/tracking/ai-assessment/read/:aiAssessmentId` |  |  | — | [`src/modules/ai_assessment/ai_assessment.controller.ts:30`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/ai_assessment/ai_assessment.controller.ts#L30) |
| POST | `/v1/tracking/ai-assessment/create` |  |  | ✓ | [`src/modules/ai_assessment/ai_assessment.controller.ts:47`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/ai_assessment/ai_assessment.controller.ts#L47) |
| POST | `/v1/tracking/ai-assessment/search` |  |  | **✗** | [`src/modules/ai_assessment/ai_assessment.controller.ts:67`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/ai_assessment/ai_assessment.controller.ts#L67) |
| PATCH | `/v1/tracking/ai-assessment/update-status/:questionSetId` |  |  | **✗** | [`src/modules/ai_assessment/ai_assessment.controller.ts:127`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/ai_assessment/ai_assessment.controller.ts#L127) |
| POST | `/v1/tracking/ai-assessment/update_question_set` |  |  | **✗** | [`src/modules/ai_assessment/ai_assessment.controller.ts:145`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/ai_assessment/ai_assessment.controller.ts#L145) |

### answer-sheets

Reference: [reference/tracking-microservice/answer-sheets.md](reference/tracking-microservice/answer-sheets.md)

| Method | Path | T | FD | DTO | Source |
|---|---|---|---|---|---|
| GET | `/v1/tracking/answer-sheet-submissions/read/:answerSheetSubmissionId` |  |  | — | [`src/modules/answer_sheet_submissions/answer_sheet_submissions.controller.ts:32`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/answer_sheet_submissions/answer_sheet_submissions.controller.ts#L32) |
| POST | `/v1/tracking/answer-sheet-submissions/create` |  |  | ✓ | [`src/modules/answer_sheet_submissions/answer_sheet_submissions.controller.ts:51`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/answer_sheet_submissions/answer_sheet_submissions.controller.ts#L51) |
| POST | `/v1/tracking/answer-sheet-submissions/search` |  |  | **✗** | [`src/modules/answer_sheet_submissions/answer_sheet_submissions.controller.ts:71`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/answer_sheet_submissions/answer_sheet_submissions.controller.ts#L71) |
| PATCH | `/v1/tracking/answer-sheet-submissions/update-status/:Id` |  |  | **✗** | [`src/modules/answer_sheet_submissions/answer_sheet_submissions.controller.ts:84`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/answer_sheet_submissions/answer_sheet_submissions.controller.ts#L84) |

### certificate

Reference: [reference/tracking-microservice/certificate.md](reference/tracking-microservice/certificate.md)

| Method | Path | T | FD | DTO | Source |
|---|---|---|---|---|---|
| POST | `/v1/tracking/certificate/generateDid` |  |  | **✗** | [`src/modules/certificate/certificate.contoller.ts:25`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/certificate/certificate.contoller.ts#L25) |
| POST | `/v1/tracking/certificate/schema` |  |  | **✗** | [`src/modules/certificate/certificate.contoller.ts:39`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/certificate/certificate.contoller.ts#L39) |
| POST | `/v1/tracking/certificate/template` |  |  | **✗** | [`src/modules/certificate/certificate.contoller.ts:53`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/certificate/certificate.contoller.ts#L53) |
| POST | `/v1/tracking/certificate/issue` |  |  | ✓ | [`src/modules/certificate/certificate.contoller.ts:70`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/certificate/certificate.contoller.ts#L70) |
| POST | `/v1/tracking/certificate/render` |  |  | **✗** | [`src/modules/certificate/certificate.contoller.ts:86`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/certificate/certificate.contoller.ts#L86) |
| POST | `/v1/tracking/certificate/render-PDF` |  |  | ✓ | [`src/modules/certificate/certificate.contoller.ts:101`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/certificate/certificate.contoller.ts#L101) |

### telemetry

Reference: [reference/tracking-microservice/telemetry.md](reference/tracking-microservice/telemetry.md)

| Method | Path | T | FD | DTO | Source |
|---|---|---|---|---|---|
| POST | `/v1/tracking/telemetry` |  |  | **✗** | [`src/modules/telemtry/telemetry.controller.ts:15`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/telemtry/telemetry.controller.ts#L15) |

### assessment-tracking

Reference: [reference/tracking-microservice/assessment-tracking.md](reference/tracking-microservice/assessment-tracking.md)

| Method | Path | T | FD | DTO | Source |
|---|---|---|---|---|---|
| GET | `/v1/tracking/assessment/read/:assessmentTrackingId` | ✓ | ✓ | — | [`src/modules/tracking_assessment/tracking_assessment.controller.ts:46`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/tracking_assessment/tracking_assessment.controller.ts#L46) |
| POST | `/v1/tracking/assessment/create` | ✓ | ✓ | ✓ | [`src/modules/tracking_assessment/tracking_assessment.controller.ts:66`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/tracking_assessment/tracking_assessment.controller.ts#L66) |
| POST | `/v1/tracking/assessment/search` | ✓ | ✓ | **✗** | [`src/modules/tracking_assessment/tracking_assessment.controller.ts:88`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/tracking_assessment/tracking_assessment.controller.ts#L88) |
| POST | `/v1/tracking/assessment/search/status` | ✓ | ✓ | **✗** | [`src/modules/tracking_assessment/tracking_assessment.controller.ts:103`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/tracking_assessment/tracking_assessment.controller.ts#L103) |
| POST | `/v1/tracking/assessment/list` | ✓ | ✓ | ✓ | [`src/modules/tracking_assessment/tracking_assessment.controller.ts:118`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/tracking_assessment/tracking_assessment.controller.ts#L118) |
| DELETE | `/v1/tracking/assessment/delete/:assessmentTrackingId` | ✓ | ✓ | — | [`src/modules/tracking_assessment/tracking_assessment.controller.ts:139`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/tracking_assessment/tracking_assessment.controller.ts#L139) |
| POST | `/v1/tracking/assessment/offline-assessment-status` | ✓ |  | ✓ | [`src/modules/tracking_assessment/tracking_assessment.controller.ts:158`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/tracking_assessment/tracking_assessment.controller.ts#L158) |
| POST | `/v1/tracking/assessment/update/:assessmentTrackingId` | ✓ |  | **✗** | [`src/modules/tracking_assessment/tracking_assessment.controller.ts:175`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/tracking_assessment/tracking_assessment.controller.ts#L175) |

### content-tracking

Reference: [reference/tracking-microservice/content-tracking.md](reference/tracking-microservice/content-tracking.md)

| Method | Path | T | FD | DTO | Source |
|---|---|---|---|---|---|
| GET | `/v1/tracking/content/read/:contentTrackingId` | ✓ | ✓ | — | [`src/modules/tracking_content/tracking_content.controller.ts:43`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/tracking_content/tracking_content.controller.ts#L43) |
| POST | `/v1/tracking/content/create` | ✓ | ✓ | ✓ | [`src/modules/tracking_content/tracking_content.controller.ts:63`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/tracking_content/tracking_content.controller.ts#L63) |
| POST | `/v1/tracking/content/search` | ✓ | ✓ | **✗** | [`src/modules/tracking_content/tracking_content.controller.ts:85`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/tracking_content/tracking_content.controller.ts#L85) |
| POST | `/v1/tracking/content/search/status` | ✓ | ✓ | **✗** | [`src/modules/tracking_content/tracking_content.controller.ts:100`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/tracking_content/tracking_content.controller.ts#L100) |
| POST | `/v1/tracking/content/course/status` | ✓ | ✓ | **✗** | [`src/modules/tracking_content/tracking_content.controller.ts:115`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/tracking_content/tracking_content.controller.ts#L115) |
| POST | `/v1/tracking/content/unit/status` | ✓ | ✓ | **✗** | [`src/modules/tracking_content/tracking_content.controller.ts:130`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/tracking_content/tracking_content.controller.ts#L130) |
| POST | `/v1/tracking/content/list` | ✓ | ✓ | ✓ | [`src/modules/tracking_content/tracking_content.controller.ts:145`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/tracking_content/tracking_content.controller.ts#L145) |
| DELETE | `/v1/tracking/content/delete/:contentTrackingId` | ✓ | ✓ | — | [`src/modules/tracking_content/tracking_content.controller.ts:164`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/tracking_content/tracking_content.controller.ts#L164) |
| POST | `/v1/tracking/content/course/inprogress` | ✓ | ✓ | **✗** | [`src/modules/tracking_content/tracking_content.controller.ts:183`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/tracking_content/tracking_content.controller.ts#L183) |

### course-enrolment

Reference: [reference/tracking-microservice/course-enrolment.md](reference/tracking-microservice/course-enrolment.md)

| Method | Path | T | FD | DTO | Source |
|---|---|---|---|---|---|
| POST | `/v1/tracking/user_certificate/status/create` | ✓ |  | ✓ | [`src/modules/user_certificate/user_certificate.contoller.ts:20`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/user_certificate/user_certificate.contoller.ts#L20) |
| POST | `/v1/tracking/user_certificate/status/update` | ✓ |  | ✓ | [`src/modules/user_certificate/user_certificate.contoller.ts:35`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/user_certificate/user_certificate.contoller.ts#L35) |
| POST | `/v1/tracking/user_certificate/status/get` | ✓ |  | ✓ | [`src/modules/user_certificate/user_certificate.contoller.ts:52`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/user_certificate/user_certificate.contoller.ts#L52) |
| POST | `/v1/tracking/user_certificate/status/search` | ✓ |  | **✗** | [`src/modules/user_certificate/user_certificate.contoller.ts:70`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/user_certificate/user_certificate.contoller.ts#L70) |
| POST | `/v1/tracking/user_certificate/import/user` | ✓ |  | ✓ | [`src/modules/user_certificate/user_certificate.contoller.ts:90`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/user_certificate/user_certificate.contoller.ts#L90) |
