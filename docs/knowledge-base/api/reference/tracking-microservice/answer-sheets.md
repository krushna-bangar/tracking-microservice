# API reference — answer-sheets

> **Repository:** `tekdi/tracking-microservice` · **Branch:** `main` · **Commit:** `8a4d7d3` · **Documented:** 2026-12-03
>
> **Purpose:** Endpoint reference for the `answer-sheets` module, generated from controller and DTO source with the TypeScript compiler API. Response payloads are not documented beyond what the code shows; see [error-handling.md](../../error-handling.md).
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

## `GET /v1/tracking/answer-sheet-submissions/read/:answerSheetSubmissionId`

- **Handler:** `AnswerSheetSubmissionsController.getAnswerSheetSubmissionDetails()` — [`src/modules/answer_sheet_submissions/answer_sheet_submissions.controller.ts:32`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/answer_sheet_submissions/answer_sheet_submissions.controller.ts#L32)
- **Authentication in this service:** none — no token is read or verified **[Confirmed]**.
- **Program header:** **not required** — no `TenantGuard` on this handler **[Confirmed]**
- **Reachable through shiksha-middleware (`main`):** **no** — not on the front door's approved list; only callers inside the network can reach it **[Confirmed]**
- **Path parameters:** `answerSheetSubmissionId`
- **Delegates to:** `answerSheetSubmissionsService.getAnswerSheetSubmissionDetails()`
- **Response body:** payload shape needs verification against a running environment.

## `POST /v1/tracking/answer-sheet-submissions/create`

- **Handler:** `AnswerSheetSubmissionsController.createAnswerSheetSubmission()` — [`src/modules/answer_sheet_submissions/answer_sheet_submissions.controller.ts:51`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/answer_sheet_submissions/answer_sheet_submissions.controller.ts#L51)
- **Authentication in this service:** none — no token is read or verified **[Confirmed]**.
- **Program header:** **not required** — no `TenantGuard` on this handler **[Confirmed]**
- **Reachable through shiksha-middleware (`main`):** **no** — not on the front door's approved list; only callers inside the network can reach it **[Confirmed]**
- **Delegates to:** `answerSheetSubmissionsService.createAnswerSheetSubmission()`
- **Response body:** payload shape needs verification against a running environment.

**Request body**

**`AnswerSheetSubmissionsCreateDto`** — [`src/modules/answer_sheet_submissions/dto/answer-sheet-submissions-create-dto.ts:30`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/answer_sheet_submissions/dto/answer-sheet-submissions-create-dto.ts#L30)

| Field | Type | Required* | Validation decorators |
|---|---|---|---|
| `userId` | `string` | Yes | `IsNotEmpty`, `IsString` |
| `questionSetId` | `string` | Yes | `IsNotEmpty`, `IsString` |
| `parentId` | `string` | No | `IsString` |
| `fileUrls` | `string[]` | Yes | `IsArray`, `IsString({ each: true })` |
| `status` | `SubmissionStatus` | No | `IsEnum(SubmissionStatus)` |
| `metadata` | `Record<string, any>` | No | _none_ |
| `resultsHistory` | `ResultHistoryItem[]` | No | `IsArray` |
| `createdBy` | `string` | Yes | `IsString` |

\* **Yes** = a validator rejects a missing value · **No** = optional · **Not validated** = no decorators, accepted as sent. A global `ValidationPipe` runs on every request (`src/main.ts:12-23`) **without** `whitelist` or `transform`, so undeclared properties pass through.

**`ResultHistoryItem`** — [`src/modules/answer_sheet_submissions/dto/answer-sheet-submissions-create-dto.ts:19`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/answer_sheet_submissions/dto/answer-sheet-submissions-create-dto.ts#L19)

| Field | Type | Required* | Validation decorators |
|---|---|---|---|
| `date` | `string` | Yes | `IsString` |
| `result` | `string` | Yes | `IsString` |
| `userId` | `string` | Yes | `IsString` |

## `POST /v1/tracking/answer-sheet-submissions/search`

- **Handler:** `AnswerSheetSubmissionsController.searchAnswerSheetSubmission()` — [`src/modules/answer_sheet_submissions/answer_sheet_submissions.controller.ts:71`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/answer_sheet_submissions/answer_sheet_submissions.controller.ts#L71)
- **Authentication in this service:** none — no token is read or verified **[Confirmed]**.
- **Program header:** **not required** — no `TenantGuard` on this handler **[Confirmed]**
- **Reachable through shiksha-middleware (`main`):** **no** — not on the front door's approved list; only callers inside the network can reach it **[Confirmed]**
- **Delegates to:** `answerSheetSubmissionsService.searchAnswerSheetSubmissions()`
- **Response body:** payload shape needs verification against a running environment.

**Request body**

Typed `any` — no DTO class, so **no validation rules apply** to this body **[Confirmed]**.

## `PATCH /v1/tracking/answer-sheet-submissions/update-status/:Id`

- **Handler:** `AnswerSheetSubmissionsController.updateStatus()` — [`src/modules/answer_sheet_submissions/answer_sheet_submissions.controller.ts:84`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/answer_sheet_submissions/answer_sheet_submissions.controller.ts#L84)
- **Authentication in this service:** none — no token is read or verified **[Confirmed]**.
- **Program header:** **not required** — no `TenantGuard` on this handler **[Confirmed]**
- **Reachable through shiksha-middleware (`main`):** **no** — not on the front door's approved list; only callers inside the network can reach it **[Confirmed]**
- **Path parameters:** `Id`
- **Delegates to:** `answerSheetSubmissionsService.updateStatusById()`
- **Note:** 2 `@Body()` parameters — see the handler for which property each reads.
- **Response body:** payload shape needs verification against a running environment.

**Request body**

Typed `'PROCESSING' \| 'COMPLETED' \| 'FAILED'` — no DTO class, so **no validation rules apply** to this body **[Confirmed]**.

