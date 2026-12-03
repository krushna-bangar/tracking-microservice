# API reference — course-enrolment

> **Repository:** `tekdi/tracking-microservice` · **Branch:** `main` · **Commit:** `8a4d7d3` · **Documented:** 2026-12-03
>
> **Purpose:** Endpoint reference for the `course-enrolment` module, generated from controller and DTO source with the TypeScript compiler API. Response payloads are not documented beyond what the code shows; see [error-handling.md](../../error-handling.md).
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

## `POST /v1/tracking/user_certificate/status/create`

- **Handler:** `UserCertificateController.enrollUserForCourse()` — [`src/modules/user_certificate/user_certificate.contoller.ts:20`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/user_certificate/user_certificate.contoller.ts#L20)
- **Authentication in this service:** none — no token is read or verified **[Confirmed]**.
- **Program header:** `tenantid` (or `tenantId` / `x-tenant-id`) required by `TenantGuard`; 400 if missing. Not validated as a UUID or against the caller **[Confirmed]**
- **Reachable through shiksha-middleware (`main`):** **no** — not on the front door's approved list; only callers inside the network can reach it **[Confirmed]**
- **Delegates to:** `userCertificateService.enrollUserForCourse()`
- **Response body:** payload shape needs verification against a running environment.

**Request body**

**`CreateCertificateDto`** — [`src/modules/user_certificate/dto/create-user-certificate-dto.ts:9`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/user_certificate/dto/create-user-certificate-dto.ts#L9)

| Field | Type | Required* | Validation decorators |
|---|---|---|---|
| `tenantId` | `string` | No | `IsUUID` |
| `userId` | `string` | Yes | `IsUUID` |
| `courseId` | `string` | Yes | `IsString`, `IsNotEmpty` |
| `certificateId` | `string \| null` | No | `IsString` |
| `issuedOn` | `Date` | No | `IsDate` |

\* **Yes** = a validator rejects a missing value · **No** = optional · **Not validated** = no decorators, accepted as sent. A global `ValidationPipe` runs on every request (`src/main.ts:12-23`) **without** `whitelist` or `transform`, so undeclared properties pass through.

## `POST /v1/tracking/user_certificate/status/update`

- **Handler:** `UserCertificateController.updateUserStatusForCourse()` — [`src/modules/user_certificate/user_certificate.contoller.ts:35`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/user_certificate/user_certificate.contoller.ts#L35)
- **Authentication in this service:** none — no token is read or verified **[Confirmed]**.
- **Program header:** `tenantid` (or `tenantId` / `x-tenant-id`) required by `TenantGuard`; 400 if missing. Not validated as a UUID or against the caller **[Confirmed]**
- **Reachable through shiksha-middleware (`main`):** **no** — not on the front door's approved list; only callers inside the network can reach it **[Confirmed]**
- **Delegates to:** `userCertificateService.updateUserStatusForCourse()`
- **Response body:** payload shape needs verification against a running environment.

**Request body**

**`CreateCertificateDto`** — [`src/modules/user_certificate/dto/create-user-certificate-dto.ts:9`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/user_certificate/dto/create-user-certificate-dto.ts#L9)

| Field | Type | Required* | Validation decorators |
|---|---|---|---|
| `tenantId` | `string` | No | `IsUUID` |
| `userId` | `string` | Yes | `IsUUID` |
| `courseId` | `string` | Yes | `IsString`, `IsNotEmpty` |
| `certificateId` | `string \| null` | No | `IsString` |
| `issuedOn` | `Date` | No | `IsDate` |

\* **Yes** = a validator rejects a missing value · **No** = optional · **Not validated** = no decorators, accepted as sent. A global `ValidationPipe` runs on every request (`src/main.ts:12-23`) **without** `whitelist` or `transform`, so undeclared properties pass through.

## `POST /v1/tracking/user_certificate/status/get`

- **Handler:** `UserCertificateController.fetchUserStatusForCourse()` — [`src/modules/user_certificate/user_certificate.contoller.ts:52`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/user_certificate/user_certificate.contoller.ts#L52)
- **Authentication in this service:** none — no token is read or verified **[Confirmed]**.
- **Program header:** `tenantid` (or `tenantId` / `x-tenant-id`) required by `TenantGuard`; 400 if missing. Not validated as a UUID or against the caller **[Confirmed]**
- **Reachable through shiksha-middleware (`main`):** **no** — not on the front door's approved list; only callers inside the network can reach it **[Confirmed]**
- **Delegates to:** `userCertificateService.fetchUserStatusForCourse()`
- **Response body:** payload shape needs verification against a running environment.

**Request body**

**`CreateCertificateDto`** — [`src/modules/user_certificate/dto/create-user-certificate-dto.ts:9`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/user_certificate/dto/create-user-certificate-dto.ts#L9)

| Field | Type | Required* | Validation decorators |
|---|---|---|---|
| `tenantId` | `string` | No | `IsUUID` |
| `userId` | `string` | Yes | `IsUUID` |
| `courseId` | `string` | Yes | `IsString`, `IsNotEmpty` |
| `certificateId` | `string \| null` | No | `IsString` |
| `issuedOn` | `Date` | No | `IsDate` |

\* **Yes** = a validator rejects a missing value · **No** = optional · **Not validated** = no decorators, accepted as sent. A global `ValidationPipe` runs on every request (`src/main.ts:12-23`) **without** `whitelist` or `transform`, so undeclared properties pass through.

## `POST /v1/tracking/user_certificate/status/search`

- **Handler:** `UserCertificateController.searchUsersCourses()` — [`src/modules/user_certificate/user_certificate.contoller.ts:70`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/user_certificate/user_certificate.contoller.ts#L70)
- **Authentication in this service:** none — no token is read or verified **[Confirmed]**.
- **Program header:** `tenantid` (or `tenantId` / `x-tenant-id`) required by `TenantGuard`; 400 if missing. Not validated as a UUID or against the caller **[Confirmed]**
- **Reachable through shiksha-middleware (`main`):** **no** — not on the front door's approved list; only callers inside the network can reach it **[Confirmed]**
- **Delegates to:** `userCertificateService.searchUsersCourses()`
- **Response body:** payload shape needs verification against a running environment.

**Request body**

Typed `Record<string, any>` — no DTO class, so **no validation rules apply** to this body **[Confirmed]**.

## `POST /v1/tracking/user_certificate/import/user`

- **Handler:** `UserCertificateController.importUserDataForCertificate()` — [`src/modules/user_certificate/user_certificate.contoller.ts:90`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/user_certificate/user_certificate.contoller.ts#L90)
- **Authentication in this service:** none — no token is read or verified **[Confirmed]**.
- **Program header:** `tenantid` (or `tenantId` / `x-tenant-id`) required by `TenantGuard`; 400 if missing. Not validated as a UUID or against the caller **[Confirmed]**
- **Reachable through shiksha-middleware (`main`):** **no** — not on the front door's approved list; only callers inside the network can reach it **[Confirmed]**
- **Delegates to:** `userCertificateService.importUserDataForCertificate()`
- **Response body:** payload shape needs verification against a running environment.

**Request body**

**`CreateUserCourseCertificateDto`** — [`src/modules/user_certificate/dto/create-user-course-certificate.dto.ts:3`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/user_certificate/dto/create-user-course-certificate.dto.ts#L3)

| Field | Type | Required* | Validation decorators |
|---|---|---|---|
| `userId` | `string` | Yes | `IsUUID` |
| `courseId` | `string` | Yes | `IsString` |
| `tenantId` | `string` | Yes | `IsUUID` |
| `certificateId` | `string` | Yes | `IsString` |
| `status` | `string` | Yes | `IsString` |
| `completedOn` | `string` | No | `IsString` |
| `completionPercentage` | `number` | No | `IsInt` |
| `lastReadContentId` | `string` | No | `IsString` |
| `lastReadContentStatus` | `number` | No | `IsInt` |
| `progress` | `number` | No | `IsInt` |
| `createdBy` | `string` | No | `IsString` |

\* **Yes** = a validator rejects a missing value · **No** = optional · **Not validated** = no decorators, accepted as sent. A global `ValidationPipe` runs on every request (`src/main.ts:12-23`) **without** `whitelist` or `transform`, so undeclared properties pass through.

