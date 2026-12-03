# API reference — content-tracking

> **Repository:** `tekdi/tracking-microservice` · **Branch:** `main` · **Commit:** `8a4d7d3` · **Documented:** 2026-12-03
>
> **Purpose:** Endpoint reference for the `content-tracking` module, generated from controller and DTO source with the TypeScript compiler API. Response payloads are not documented beyond what the code shows; see [error-handling.md](../../error-handling.md).
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

## `GET /v1/tracking/content/read/:contentTrackingId`

- **Handler:** `TrackingContentController.getContentTrackingDetails()` — [`src/modules/tracking_content/tracking_content.controller.ts:43`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/tracking_content/tracking_content.controller.ts#L43)
- **Authentication in this service:** none — no token is read or verified **[Confirmed]**.
- **Program header:** `tenantid` (or `tenantId` / `x-tenant-id`) required by `TenantGuard`; 400 if missing. Not validated as a UUID or against the caller **[Confirmed]**
- **Reachable through shiksha-middleware (`main`):** yes — the front door checks the login token before forwarding **[Confirmed]**
- **Path parameters:** `contentTrackingId`
- **Delegates to:** `trackingContentService.getContentTrackingDetails()`
- **Response body:** payload shape needs verification against a running environment.

## `POST /v1/tracking/content/create`

- **Handler:** `TrackingContentController.createContentTracking()` — [`src/modules/tracking_content/tracking_content.controller.ts:63`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/tracking_content/tracking_content.controller.ts#L63)
- **Authentication in this service:** none — no token is read or verified **[Confirmed]**.
- **Program header:** `tenantid` (or `tenantId` / `x-tenant-id`) required by `TenantGuard`; 400 if missing. Not validated as a UUID or against the caller **[Confirmed]**
- **Reachable through shiksha-middleware (`main`):** yes — the front door checks the login token before forwarding **[Confirmed]**
- **Delegates to:** `trackingContentService.createContentTracking()`
- **Response body:** payload shape needs verification against a running environment.

**Request body**

**`CreateContentTrackingDto`** — [`src/modules/tracking_content/dto/tracking-content-create-dto.ts:12`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/tracking_content/dto/tracking-content-create-dto.ts#L12)

| Field | Type | Required* | Validation decorators |
|---|---|---|---|
| `contentTrackingId` | `string` | Not validated | _none_ |
| `createdOn` | `Date` | Not validated | _none_ |
| `userId` | `string` | Yes | `IsUUID(undefined, { message: 'User Id must be a valid UUID' })`, `IsNotEmpty` |
| `courseId` | `string` | Yes | `IsString`, `IsNotEmpty` |
| `contentId` | `string` | Yes | `IsString`, `IsNotEmpty` |
| `contentType` | `string` | Yes | `IsString`, `IsNotEmpty` |
| `contentMime` | `string` | Yes | `IsString`, `IsNotEmpty` |
| `detailsObject` | `string[]` | Yes | `IsArray`, `IsNotEmpty` |
| `unitId` | `string` | Yes | `IsString`, `IsNotEmpty` |
| `tenantId` | `string` | No | `IsString` |
| `resumeData` | `string` | No | `IsString` |

\* **Yes** = a validator rejects a missing value · **No** = optional · **Not validated** = no decorators, accepted as sent. A global `ValidationPipe` runs on every request (`src/main.ts:12-23`) **without** `whitelist` or `transform`, so undeclared properties pass through.

## `POST /v1/tracking/content/search`

- **Handler:** `TrackingContentController.searchContentTracking()` — [`src/modules/tracking_content/tracking_content.controller.ts:85`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/tracking_content/tracking_content.controller.ts#L85)
- **Authentication in this service:** none — no token is read or verified **[Confirmed]**.
- **Program header:** `tenantid` (or `tenantId` / `x-tenant-id`) required by `TenantGuard`; 400 if missing. Not validated as a UUID or against the caller **[Confirmed]**
- **Reachable through shiksha-middleware (`main`):** yes — the front door checks the login token before forwarding **[Confirmed]**
- **Delegates to:** `trackingContentService.searchContentTracking()`
- **Response body:** payload shape needs verification against a running environment.

**Request body**

Typed `any` — no DTO class, so **no validation rules apply** to this body **[Confirmed]**.

## `POST /v1/tracking/content/search/status`

- **Handler:** `TrackingContentController.searchStatusContentTracking()` — [`src/modules/tracking_content/tracking_content.controller.ts:100`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/tracking_content/tracking_content.controller.ts#L100)
- **Authentication in this service:** none — no token is read or verified **[Confirmed]**.
- **Program header:** `tenantid` (or `tenantId` / `x-tenant-id`) required by `TenantGuard`; 400 if missing. Not validated as a UUID or against the caller **[Confirmed]**
- **Reachable through shiksha-middleware (`main`):** yes — the front door checks the login token before forwarding **[Confirmed]**
- **Delegates to:** `trackingContentService.searchStatusContentTracking()`
- **Response body:** payload shape needs verification against a running environment.

**Request body**

Typed `any` — no DTO class, so **no validation rules apply** to this body **[Confirmed]**.

## `POST /v1/tracking/content/course/status`

- **Handler:** `TrackingContentController.searchStatusCourseTracking()` — [`src/modules/tracking_content/tracking_content.controller.ts:115`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/tracking_content/tracking_content.controller.ts#L115)
- **Authentication in this service:** none — no token is read or verified **[Confirmed]**.
- **Program header:** `tenantid` (or `tenantId` / `x-tenant-id`) required by `TenantGuard`; 400 if missing. Not validated as a UUID or against the caller **[Confirmed]**
- **Reachable through shiksha-middleware (`main`):** yes — the front door checks the login token before forwarding **[Confirmed]**
- **Delegates to:** `trackingContentService.searchStatusCourseTracking()`
- **Response body:** payload shape needs verification against a running environment.

**Request body**

Typed `any` — no DTO class, so **no validation rules apply** to this body **[Confirmed]**.

## `POST /v1/tracking/content/unit/status`

- **Handler:** `TrackingContentController.searchStatusUnitTracking()` — [`src/modules/tracking_content/tracking_content.controller.ts:130`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/tracking_content/tracking_content.controller.ts#L130)
- **Authentication in this service:** none — no token is read or verified **[Confirmed]**.
- **Program header:** `tenantid` (or `tenantId` / `x-tenant-id`) required by `TenantGuard`; 400 if missing. Not validated as a UUID or against the caller **[Confirmed]**
- **Reachable through shiksha-middleware (`main`):** yes — the front door checks the login token before forwarding **[Confirmed]**
- **Delegates to:** `trackingContentService.searchStatusUnitTracking()`
- **Response body:** payload shape needs verification against a running environment.

**Request body**

Typed `any` — no DTO class, so **no validation rules apply** to this body **[Confirmed]**.

## `POST /v1/tracking/content/list`

- **Handler:** `TrackingContentController.searchContentRecords()` — [`src/modules/tracking_content/tracking_content.controller.ts:145`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/tracking_content/tracking_content.controller.ts#L145)
- **Authentication in this service:** none — no token is read or verified **[Confirmed]**.
- **Program header:** `tenantid` (or `tenantId` / `x-tenant-id`) required by `TenantGuard`; 400 if missing. Not validated as a UUID or against the caller **[Confirmed]**
- **Reachable through shiksha-middleware (`main`):** yes — the front door checks the login token before forwarding **[Confirmed]**
- **Delegates to:** `trackingContentService.searchContentRecords()`
- **Response body:** payload shape needs verification against a running environment.

**Request body**

**`SearchContentTrackingDto`** — [`src/modules/tracking_content/dto/tracking-content-search-dto.ts:104`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/tracking_content/dto/tracking-content-search-dto.ts#L104)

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

## `DELETE /v1/tracking/content/delete/:contentTrackingId`

- **Handler:** `TrackingContentController.deleteContentTracking()` — [`src/modules/tracking_content/tracking_content.controller.ts:164`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/tracking_content/tracking_content.controller.ts#L164)
- **Authentication in this service:** none — no token is read or verified **[Confirmed]**.
- **Program header:** `tenantid` (or `tenantId` / `x-tenant-id`) required by `TenantGuard`; 400 if missing. Not validated as a UUID or against the caller **[Confirmed]**
- **Reachable through shiksha-middleware (`main`):** yes — the front door checks the login token before forwarding **[Confirmed]**
- **Path parameters:** `contentTrackingId`
- **Delegates to:** `trackingContentService.deleteContentTracking()`
- **Response body:** payload shape needs verification against a running environment.

## `POST /v1/tracking/content/course/inprogress`

- **Handler:** `TrackingContentController.courseInProgress()` — [`src/modules/tracking_content/tracking_content.controller.ts:183`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/tracking_content/tracking_content.controller.ts#L183)
- **Authentication in this service:** none — no token is read or verified **[Confirmed]**.
- **Program header:** `tenantid` (or `tenantId` / `x-tenant-id`) required by `TenantGuard`; 400 if missing. Not validated as a UUID or against the caller **[Confirmed]**
- **Reachable through shiksha-middleware (`main`):** yes — the front door checks the login token before forwarding **[Confirmed]**
- **Delegates to:** `trackingContentService.courseInProgress()`
- **Response body:** payload shape needs verification against a running environment.

**Request body**

Typed `any` — no DTO class, so **no validation rules apply** to this body **[Confirmed]**.

