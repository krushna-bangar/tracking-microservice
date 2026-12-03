# API reference — assessment-tracking

> **Repository:** `tekdi/tracking-microservice` · **Branch:** `main` · **Commit:** `8a4d7d3` · **Documented:** 2026-12-03
>
> **Purpose:** Endpoint reference for the `assessment-tracking` module, generated from controller and DTO source with the TypeScript compiler API. Response payloads are not documented beyond what the code shows; see [error-handling.md](../../error-handling.md).
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

## `GET /v1/tracking/assessment/read/:assessmentTrackingId`

- **Handler:** `TrackingAssessmentController.getAssessmentTrackingDetails()` — [`src/modules/tracking_assessment/tracking_assessment.controller.ts:46`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/tracking_assessment/tracking_assessment.controller.ts#L46)
- **Authentication in this service:** none — no token is read or verified **[Confirmed]**.
- **Program header:** `tenantid` (or `tenantId` / `x-tenant-id`) required by `TenantGuard`; 400 if missing. Not validated as a UUID or against the caller **[Confirmed]**
- **Reachable through shiksha-middleware (`main`):** yes — the front door checks the login token before forwarding **[Confirmed]**
- **Path parameters:** `assessmentTrackingId`
- **Delegates to:** `trackingAssessmentService.getAssessmentTrackingDetails()`
- **Response body:** payload shape needs verification against a running environment.

## `POST /v1/tracking/assessment/create`

- **Handler:** `TrackingAssessmentController.createAssessmentTracking()` — [`src/modules/tracking_assessment/tracking_assessment.controller.ts:66`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/tracking_assessment/tracking_assessment.controller.ts#L66)
- **Authentication in this service:** none — no token is read or verified **[Confirmed]**.
- **Program header:** `tenantid` (or `tenantId` / `x-tenant-id`) required by `TenantGuard`; 400 if missing. Not validated as a UUID or against the caller **[Confirmed]**
- **Reachable through shiksha-middleware (`main`):** yes — the front door checks the login token before forwarding **[Confirmed]**
- **Delegates to:** `trackingAssessmentService.createAssessmentTracking()`
- **Response body:** payload shape needs verification against a running environment.

**Request body**

**`CreateAssessmentTrackingDto`** — [`src/modules/tracking_assessment/dto/tracking-assessment-create-dto.ts:12`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/tracking_assessment/dto/tracking-assessment-create-dto.ts#L12)

| Field | Type | Required* | Validation decorators |
|---|---|---|---|
| `assessmentTrackingId` | `string` | Not validated | _none_ |
| `createdOn` | `Date` | Not validated | _none_ |
| `userId` | `string` | Yes | `IsUUID(undefined, { message: 'User Id must be a valid UUID' })`, `IsNotEmpty` |
| `courseId` | `string` | Yes | `IsString`, `IsNotEmpty` |
| `contentId` | `string` | Yes | `IsString`, `IsNotEmpty` |
| `attemptId` | `string` | Yes | `IsString`, `IsNotEmpty` |
| `assessmentSummary` | `string[]` | Yes | `IsArray`, `IsNotEmpty` |
| `totalMaxScore` | `number` | Yes | `IsNumber`, `IsNotEmpty` |
| `totalScore` | `number` | Yes | `IsNumber`, `IsNotEmpty` |
| `lastAttemptedOn` | `Date` | Yes | `IsString`, `IsNotEmpty` |
| `timeSpent` | `number` | Yes | `IsNumber`, `IsNotEmpty` |
| `unitId` | `string` | Yes | `IsString`, `IsNotEmpty` |
| `showFlag` | `boolean` | No | _none_ |
| `submitedBy` | `string` | No | `IsString` |
| `evaluatedBy` | `EvaluationType` | No | `IsString` |

\* **Yes** = a validator rejects a missing value · **No** = optional · **Not validated** = no decorators, accepted as sent. A global `ValidationPipe` runs on every request (`src/main.ts:12-23`) **without** `whitelist` or `transform`, so undeclared properties pass through.

## `POST /v1/tracking/assessment/search`

- **Handler:** `TrackingAssessmentController.searchAssessmentTracking()` — [`src/modules/tracking_assessment/tracking_assessment.controller.ts:88`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/tracking_assessment/tracking_assessment.controller.ts#L88)
- **Authentication in this service:** none — no token is read or verified **[Confirmed]**.
- **Program header:** `tenantid` (or `tenantId` / `x-tenant-id`) required by `TenantGuard`; 400 if missing. Not validated as a UUID or against the caller **[Confirmed]**
- **Reachable through shiksha-middleware (`main`):** yes — the front door checks the login token before forwarding **[Confirmed]**
- **Delegates to:** `trackingAssessmentService.searchAssessmentTracking()`
- **Response body:** payload shape needs verification against a running environment.

**Request body**

Typed `any` — no DTO class, so **no validation rules apply** to this body **[Confirmed]**.

## `POST /v1/tracking/assessment/search/status`

- **Handler:** `TrackingAssessmentController.searchStatusAssessmentTracking()` — [`src/modules/tracking_assessment/tracking_assessment.controller.ts:103`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/tracking_assessment/tracking_assessment.controller.ts#L103)
- **Authentication in this service:** none — no token is read or verified **[Confirmed]**.
- **Program header:** `tenantid` (or `tenantId` / `x-tenant-id`) required by `TenantGuard`; 400 if missing. Not validated as a UUID or against the caller **[Confirmed]**
- **Reachable through shiksha-middleware (`main`):** yes — the front door checks the login token before forwarding **[Confirmed]**
- **Delegates to:** `trackingAssessmentService.searchStatusAssessmentTracking()`
- **Response body:** payload shape needs verification against a running environment.

**Request body**

Typed `any` — no DTO class, so **no validation rules apply** to this body **[Confirmed]**.

## `POST /v1/tracking/assessment/list`

- **Handler:** `TrackingAssessmentController.searchAssessmentRecords()` — [`src/modules/tracking_assessment/tracking_assessment.controller.ts:118`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/tracking_assessment/tracking_assessment.controller.ts#L118)
- **Authentication in this service:** none — no token is read or verified **[Confirmed]**.
- **Program header:** `tenantid` (or `tenantId` / `x-tenant-id`) required by `TenantGuard`; 400 if missing. Not validated as a UUID or against the caller **[Confirmed]**
- **Reachable through shiksha-middleware (`main`):** yes — the front door checks the login token before forwarding **[Confirmed]**
- **Delegates to:** `trackingAssessmentService.searchAssessmentRecords()`
- **Response body:** payload shape needs verification against a running environment.

**Request body**

**`SearchAssessmentTrackingDto`** — [`src/modules/tracking_assessment/dto/tracking-assessment-search-dto.ts:114`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/tracking_assessment/dto/tracking-assessment-search-dto.ts#L114)

| Field | Type | Required* | Validation decorators |
|---|---|---|---|
| `filters` | `setFilters` | No | `IsObject` |
| `pagination` | `paginationDto` | No | `IsObject` |
| `sort` | `sortDto` | No | `IsObject` |

\* **Yes** = a validator rejects a missing value · **No** = optional · **Not validated** = no decorators, accepted as sent. A global `ValidationPipe` runs on every request (`src/main.ts:12-23`) **without** `whitelist` or `transform`, so undeclared properties pass through.

**`setFilters`** — [`src/modules/tracking_content/dto/tracking-content-search-dto.ts:15`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/tracking_content/dto/tracking-content-search-dto.ts#L15)

| Field | Type | Required* | Validation decorators |
|---|---|---|---|
| `contentTrackingId` | `string` | No | `IsUUID(undefined, { message: 'Content Tracking Id must be a valid UUID' })`, `IsNotEmpty` |
| `userId` | `string` | No | `IsUUID(undefined, { message: 'User Id must be a valid UUID' })`, `IsNotEmpty` |
| `courseId` | `string` | No | `IsString`, `IsNotEmpty` |
| `contentId` | `string` | No | `IsString`, `IsNotEmpty` |

**`paginationDto`** — [`src/modules/tracking_content/dto/tracking-content-search-dto.ts:59`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/tracking_content/dto/tracking-content-search-dto.ts#L59)

| Field | Type | Required* | Validation decorators |
|---|---|---|---|
| `pageSize` | `number` | No | `IsNumber`, `IsNotEmpty` |
| `page` | `number` | No | `IsNumber`, `IsNotEmpty` |

**`sortDto`** — [`src/modules/tracking_content/dto/tracking-content-search-dto.ts:81`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/tracking_content/dto/tracking-content-search-dto.ts#L81)

| Field | Type | Required* | Validation decorators |
|---|---|---|---|
| `field` | `string` | No | `IsString`, `IsNotEmpty` |
| `order` | `string` | No | `IsString`, `IsNotEmpty` |

## `DELETE /v1/tracking/assessment/delete/:assessmentTrackingId`

- **Handler:** `TrackingAssessmentController.deleteAssessmentTracking()` — [`src/modules/tracking_assessment/tracking_assessment.controller.ts:139`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/tracking_assessment/tracking_assessment.controller.ts#L139)
- **Authentication in this service:** none — no token is read or verified **[Confirmed]**.
- **Program header:** `tenantid` (or `tenantId` / `x-tenant-id`) required by `TenantGuard`; 400 if missing. Not validated as a UUID or against the caller **[Confirmed]**
- **Reachable through shiksha-middleware (`main`):** yes — the front door checks the login token before forwarding **[Confirmed]**
- **Path parameters:** `assessmentTrackingId`
- **Delegates to:** `trackingAssessmentService.deleteAssessmentTracking()`
- **Response body:** payload shape needs verification against a running environment.

## `POST /v1/tracking/assessment/offline-assessment-status`

- **Handler:** `TrackingAssessmentController.offlineAssessmentCheck()` — [`src/modules/tracking_assessment/tracking_assessment.controller.ts:158`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/tracking_assessment/tracking_assessment.controller.ts#L158)
- **Authentication in this service:** none — no token is read or verified **[Confirmed]**.
- **Program header:** `tenantid` (or `tenantId` / `x-tenant-id`) required by `TenantGuard`; 400 if missing. Not validated as a UUID or against the caller **[Confirmed]**
- **Reachable through shiksha-middleware (`main`):** **no** — not on the front door's approved list; only callers inside the network can reach it **[Confirmed]**
- **Delegates to:** `trackingAssessmentService.offlineAssessmentCheck()`
- **Response body:** payload shape needs verification against a running environment.

**Request body**

**`CheckSubmissionStatusDto`** — [`src/modules/ai_assessment/dto/check-submission-status-dto.ts:3`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/ai_assessment/dto/check-submission-status-dto.ts#L3)

| Field | Type | Required* | Validation decorators |
|---|---|---|---|
| `userIds` | `string[]` | Yes | `IsArray`, `ArrayNotEmpty` |
| `questionSetId` | `string` | Yes | `IsString` |

\* **Yes** = a validator rejects a missing value · **No** = optional · **Not validated** = no decorators, accepted as sent. A global `ValidationPipe` runs on every request (`src/main.ts:12-23`) **without** `whitelist` or `transform`, so undeclared properties pass through.

## `POST /v1/tracking/assessment/update/:assessmentTrackingId`

- **Handler:** `TrackingAssessmentController.updateAssessmentTracking()` — [`src/modules/tracking_assessment/tracking_assessment.controller.ts:175`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/tracking_assessment/tracking_assessment.controller.ts#L175)
- **Authentication in this service:** none — no token is read or verified **[Confirmed]**.
- **Program header:** `tenantid` (or `tenantId` / `x-tenant-id`) required by `TenantGuard`; 400 if missing. Not validated as a UUID or against the caller **[Confirmed]**
- **Reachable through shiksha-middleware (`main`):** **no** — not on the front door's approved list; only callers inside the network can reach it **[Confirmed]**
- **Path parameters:** `assessmentTrackingId`
- **Delegates to:** `trackingAssessmentService.updateAssessmentTracking()`
- **Response body:** payload shape needs verification against a running environment.

**Request body**

Typed `any` — no DTO class, so **no validation rules apply** to this body **[Confirmed]**.

