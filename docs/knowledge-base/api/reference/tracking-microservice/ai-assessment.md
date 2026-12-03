# API reference — ai-assessment

> **Repository:** `tekdi/tracking-microservice` · **Branch:** `main` · **Commit:** `8a4d7d3` · **Documented:** 2026-12-03
>
> **Purpose:** Endpoint reference for the `ai-assessment` module, generated from controller and DTO source with the TypeScript compiler API. Response payloads are not documented beyond what the code shows; see [error-handling.md](../../error-handling.md).
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

## `GET /v1/tracking/ai-assessment/read/:aiAssessmentId`

- **Handler:** `AiAssessmentController.getAiAssessmentDetails()` — [`src/modules/ai_assessment/ai_assessment.controller.ts:30`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/ai_assessment/ai_assessment.controller.ts#L30)
- **Authentication in this service:** none — no token is read or verified **[Confirmed]**.
- **Program header:** **not required** — no `TenantGuard` on this handler **[Confirmed]**
- **Reachable through shiksha-middleware (`main`):** **no** — not on the front door's approved list; only callers inside the network can reach it **[Confirmed]**
- **Path parameters:** `aiAssessmentId`
- **Delegates to:** `aiAssessmentService.getAiAssessmentDetails()`
- **Response body:** payload shape needs verification against a running environment.

## `POST /v1/tracking/ai-assessment/create`

- **Handler:** `AiAssessmentController.createAiAssessment()` — [`src/modules/ai_assessment/ai_assessment.controller.ts:47`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/ai_assessment/ai_assessment.controller.ts#L47)
- **Authentication in this service:** none — no token is read or verified **[Confirmed]**.
- **Program header:** **not required** — no `TenantGuard` on this handler **[Confirmed]**
- **Reachable through shiksha-middleware (`main`):** **no** — not on the front door's approved list; only callers inside the network can reach it **[Confirmed]**
- **Delegates to:** `aiAssessmentService.createAiAssessment()`
- **Response body:** payload shape needs verification against a running environment.

**Request body**

**`AiAssessmentCreateDto`** — [`src/modules/ai_assessment/dto/ai-assessment-create-dto.ts:110`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/ai_assessment/dto/ai-assessment-create-dto.ts#L110)

| Field | Type | Required* | Validation decorators |
|---|---|---|---|
| `questionSetId` | `string` | Yes | `IsString`, `IsNotEmpty` |
| `framework` | `string` | No | `IsString` |
| `channel` | `string` | No | `IsString` |
| `difficulty_level` | `string` | No | `IsString` |
| `question_types` | `string[]` | No | `IsArray`, `IsString({ each: true })` |
| `metadata` | `MetadataDto` | Nested only | `ValidateNested` |
| `questionsDetails` | `QuestionDetailDto[]` | Yes | `IsArray`, `ValidateNested({ each: true })` |
| `content` | `ContentDto[]` | Yes | `IsArray`, `ValidateNested({ each: true })` |
| `createdBy` | `string` | Yes | `IsString`, `IsNotEmpty` |
| `tenantId` | `string` | No | `IsString` |
| `token` | `string` | No | `IsString` |

\* **Yes** = a validator rejects a missing value · **No** = optional · **Not validated** = no decorators, accepted as sent. A global `ValidationPipe` runs on every request (`src/main.ts:12-23`) **without** `whitelist` or `transform`, so undeclared properties pass through.

**`MetadataDto`** — [`src/modules/ai_assessment/dto/ai-assessment-create-dto.ts:29`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/ai_assessment/dto/ai-assessment-create-dto.ts#L29)

| Field | Type | Required* | Validation decorators |
|---|---|---|---|
| `name` | `string` | Yes | `IsString` |
| `board` | `string` | No | `IsString` |
| `medium` | `string[]` | No | `IsArray`, `IsString({ each: true })` |
| `gradeLevel` | `string[]` | No | `IsArray`, `IsString({ each: true })` |
| `subject` | `string[]` | No | `IsArray`, `IsString({ each: true })` |
| `courseType` | `string[]` | No | `IsArray`, `IsString({ each: true })` |
| `program` | `string[]` | No | `IsArray`, `IsString({ each: true })` |
| `channel` | `string` | No | `IsString` |
| `framework` | `string` | No | `IsString` |
| `targetAgeGroup` | `string[]` | No | `IsArray`, `IsString({ each: true })` |
| `primaryUser` | `string[]` | No | `IsArray`, `IsString({ each: true })` |
| `author` | `string` | No | `IsString` |
| `description` | `string` | No | `IsString` |
| `instructions` | `string` | No | `IsString` |
| `domain` | `string` | No | `IsString` |
| `subDomain` | `string[]` | No | `IsArray`, `IsString({ each: true })` |
| `contentLanguage` | `string` | No | `IsString` |
| `assessmentType` | `string` | No | `IsString` |

**`QuestionDetailDto`** — [`src/modules/ai_assessment/dto/ai-assessment-create-dto.ts:13`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/ai_assessment/dto/ai-assessment-create-dto.ts#L13)

| Field | Type | Required* | Validation decorators |
|---|---|---|---|
| `type` | `string` | Yes | `IsString` |
| `no` | `number` | Yes | `IsNumber` |

**`ContentDto`** — [`src/modules/ai_assessment/dto/ai-assessment-create-dto.ts:21`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/ai_assessment/dto/ai-assessment-create-dto.ts#L21)

| Field | Type | Required* | Validation decorators |
|---|---|---|---|
| `id` | `string` | Yes | `IsString` |
| `url` | `string` | Yes | `IsString` |

## `POST /v1/tracking/ai-assessment/search`

- **Handler:** `AiAssessmentController.searchAiAssessment()` — [`src/modules/ai_assessment/ai_assessment.controller.ts:67`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/ai_assessment/ai_assessment.controller.ts#L67)
- **Authentication in this service:** none — no token is read or verified **[Confirmed]**.
- **Program header:** **not required** — no `TenantGuard` on this handler **[Confirmed]**
- **Reachable through shiksha-middleware (`main`):** **no** — not on the front door's approved list; only callers inside the network can reach it **[Confirmed]**
- **Delegates to:** `aiAssessmentService.searchAiAssessment()`
- **Response body:** payload shape needs verification against a running environment.

**Request body**

Typed `any` — no DTO class, so **no validation rules apply** to this body **[Confirmed]**.

## `PATCH /v1/tracking/ai-assessment/update-status/:questionSetId`

- **Handler:** `AiAssessmentController.updateStatus()` — [`src/modules/ai_assessment/ai_assessment.controller.ts:127`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/ai_assessment/ai_assessment.controller.ts#L127)
- **Authentication in this service:** none — no token is read or verified **[Confirmed]**.
- **Program header:** **not required** — no `TenantGuard` on this handler **[Confirmed]**
- **Reachable through shiksha-middleware (`main`):** **no** — not on the front door's approved list; only callers inside the network can reach it **[Confirmed]**
- **Path parameters:** `questionSetId`
- **Delegates to:** `aiAssessmentService.updateStatusByQuestionSetId()`
- **Note:** 2 `@Body()` parameters — see the handler for which property each reads.
- **Response body:** payload shape needs verification against a running environment.

**Request body**

Typed `'PROCESSING' \| 'COMPLETED' \| 'FAILED'` — no DTO class, so **no validation rules apply** to this body **[Confirmed]**.

## `POST /v1/tracking/ai-assessment/update_question_set`

- **Handler:** `AiAssessmentController.updateQuestionSet()` — [`src/modules/ai_assessment/ai_assessment.controller.ts:145`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/ai_assessment/ai_assessment.controller.ts#L145)
- **Authentication in this service:** none — no token is read or verified **[Confirmed]**.
- **Program header:** **not required** — no `TenantGuard` on this handler **[Confirmed]**
- **Reachable through shiksha-middleware (`main`):** **no** — not on the front door's approved list; only callers inside the network can reach it **[Confirmed]**
- **Delegates to:** `aiAssessmentService.updateQuestionSet()`
- **Response body:** payload shape needs verification against a running environment.

**Request body**

Typed `string` — no DTO class, so **no validation rules apply** to this body **[Confirmed]**.

