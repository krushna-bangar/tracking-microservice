# API reference — certificate

> **Repository:** `tekdi/tracking-microservice` · **Branch:** `main` · **Commit:** `8a4d7d3` · **Documented:** 2026-12-03
>
> **Purpose:** Endpoint reference for the `certificate` module, generated from controller and DTO source with the TypeScript compiler API. Response payloads are not documented beyond what the code shows; see [error-handling.md](../../error-handling.md).
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

## `POST /v1/tracking/certificate/generateDid`

- **Handler:** `CertificateController.generateDid()` — [`src/modules/certificate/certificate.contoller.ts:25`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/certificate/certificate.contoller.ts#L25)
- **Authentication in this service:** none — no token is read or verified **[Confirmed]**.
- **Program header:** **not required** — no `TenantGuard` on this handler **[Confirmed]**
- **Reachable through shiksha-middleware (`main`):** **no** — not on the front door's approved list; only callers inside the network can reach it **[Confirmed]**
- **Delegates to:** `certificateService.generateDid()`
- **Response body:** payload shape needs verification against a running environment.

**Request body**

Typed `any` — no DTO class, so **no validation rules apply** to this body **[Confirmed]**.

## `POST /v1/tracking/certificate/schema`

- **Handler:** `CertificateController.createCredentialSchema()` — [`src/modules/certificate/certificate.contoller.ts:39`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/certificate/certificate.contoller.ts#L39)
- **Authentication in this service:** none — no token is read or verified **[Confirmed]**.
- **Program header:** **not required** — no `TenantGuard` on this handler **[Confirmed]**
- **Reachable through shiksha-middleware (`main`):** **no** — not on the front door's approved list; only callers inside the network can reach it **[Confirmed]**
- **Delegates to:** `certificateService.createCredentialSchema()`
- **Response body:** payload shape needs verification against a running environment.

**Request body**

Typed `any` — no DTO class, so **no validation rules apply** to this body **[Confirmed]**.

## `POST /v1/tracking/certificate/template`

- **Handler:** `CertificateController.createTemplate()` — [`src/modules/certificate/certificate.contoller.ts:53`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/certificate/certificate.contoller.ts#L53)
- **Authentication in this service:** none — no token is read or verified **[Confirmed]**.
- **Program header:** **not required** — no `TenantGuard` on this handler **[Confirmed]**
- **Reachable through shiksha-middleware (`main`):** **no** — not on the front door's approved list; only callers inside the network can reach it **[Confirmed]**
- **Delegates to:** `certificateService.createTemplate()`
- **Response body:** payload shape needs verification against a running environment.

**Request body**

Typed `any` — no DTO class, so **no validation rules apply** to this body **[Confirmed]**.

## `POST /v1/tracking/certificate/issue`

- **Handler:** `CertificateController.issueCertificate()` — [`src/modules/certificate/certificate.contoller.ts:70`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/certificate/certificate.contoller.ts#L70)
- **Authentication in this service:** none — no token is read or verified **[Confirmed]**.
- **Program header:** **not required** — no `TenantGuard` on this handler **[Confirmed]**
- **Reachable through shiksha-middleware (`main`):** **no** — not on the front door's approved list; only callers inside the network can reach it **[Confirmed]**
- **Delegates to:** `certificateService.issueCertificateAfterCourseCompletion()`
- **Response body:** payload shape needs verification against a running environment.

**Request body**

**`IssueCredentialDto`** — [`src/modules/certificate/dto/issue-certificate-dto.ts:3`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/certificate/dto/issue-certificate-dto.ts#L3)

| Field | Type | Required* | Validation decorators |
|---|---|---|---|
| `issuanceDate` | `string` | Yes | `IsDateString` |
| `expirationDate` | `string` | Yes | `IsDateString` |
| `firstName` | `string` | Yes | `IsString` |
| `middleName` | `string` | No | `IsString` |
| `lastName` | `string` | Yes | `IsString` |
| `userId` | `string` | Yes | `IsUUID`, `IsString` |
| `courseId` | `string` | Yes | `IsString` |
| `courseName` | `string` | Yes | `IsString` |

\* **Yes** = a validator rejects a missing value · **No** = optional · **Not validated** = no decorators, accepted as sent. A global `ValidationPipe` runs on every request (`src/main.ts:12-23`) **without** `whitelist` or `transform`, so undeclared properties pass through.

## `POST /v1/tracking/certificate/render`

- **Handler:** `CertificateController.renderCertificate()` — [`src/modules/certificate/certificate.contoller.ts:86`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/certificate/certificate.contoller.ts#L86)
- **Authentication in this service:** none — no token is read or verified **[Confirmed]**.
- **Program header:** **not required** — no `TenantGuard` on this handler **[Confirmed]**
- **Reachable through shiksha-middleware (`main`):** **no** — not on the front door's approved list; only callers inside the network can reach it **[Confirmed]**
- **Delegates to:** `certificateService.renderCredentials()`
- **Response body:** payload shape needs verification against a running environment.

**Request body**

Typed `any` — no DTO class, so **no validation rules apply** to this body **[Confirmed]**.

## `POST /v1/tracking/certificate/render-PDF`

- **Handler:** `CertificateController.renderCertificatePDFFromHTML()` — [`src/modules/certificate/certificate.contoller.ts:101`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/certificate/certificate.contoller.ts#L101)
- **Authentication in this service:** none — no token is read or verified **[Confirmed]**.
- **Program header:** **not required** — no `TenantGuard` on this handler **[Confirmed]**
- **Reachable through shiksha-middleware (`main`):** **no** — not on the front door's approved list; only callers inside the network can reach it **[Confirmed]**
- **Delegates to:** `certificateService.renderPDFFromHTML()`
- **Response body:** payload shape needs verification against a running environment.

**Request body**

**`RenderCertificateDTO`** — [`src/modules/certificate/dto/render-certificate-dto.ts:1`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/certificate/dto/render-certificate-dto.ts#L1)

| Field | Type | Required* | Validation decorators |
|---|---|---|---|
| `credentialId` | `string` | Not validated | _none_ |
| `templateId` | `string` | Not validated | _none_ |

\* **Yes** = a validator rejects a missing value · **No** = optional · **Not validated** = no decorators, accepted as sent. A global `ValidationPipe` runs on every request (`src/main.ts:12-23`) **without** `whitelist` or `transform`, so undeclared properties pass through.

