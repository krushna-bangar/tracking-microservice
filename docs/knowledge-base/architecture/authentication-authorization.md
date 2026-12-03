# Authentication and authorization

> **Repository:** `tekdi/tracking-microservice` · **Branch:** `main` · **Commit:** `8a4d7d3` · **Documented:** 2026-12-03
>
> **Purpose:** What protects each tracking-microservice endpoint, inside the service and at the shiksha-middleware front door.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

## Inside this service [Confirmed]

| Mechanism | Applies to | Effect |
|---|---|---|
| Login token | — | **Never read or verified.** There is no guard, strategy or token decoding in `src/` |
| `TenantGuard` | 22 endpoints (content, assessment, course journey) | Requires a `tenantid` / `tenantId` / `x-tenant-id` header; any value is accepted |
| Learner identity | All writes | Comes from `userId` in the **request body** |
| No checks at all | 17 endpoints: certificates (6), answer sheets (4), AI assessment (5), telemetry, root | No header required |

## At the front door (shiksha-middleware `main`) [Confirmed in that repository]

- **15 endpoints** (content and assessment tracking) are exposed. The front door requires the `tenantid` header and a **genuine, unexpired Keycloak token** before forwarding.
- The front door **does not** check roles, program membership or that the `userId` in the body belongs to the caller (role checks were switched off on `main` in March 2025).
- **24 endpoints are not exposed** by the front door: course enrolment and status, certificates, answer sheets, AI assessment, telemetry. Apps cannot call them through the front door; something inside the network must **[Needs confirmation — Q-TRK-01]**.

## What a caller can do [Inferred from code]

| Caller | Can |
|---|---|
| Any logged-in user, through the front door | Save content progress or test scores **for any learner** by putting their `userId` in the body; read or delete any content/assessment record by ID, in any program (deletes ignore the program header — TD-TRK-03) |
| Anything inside the network | Additionally: enrol learners, mark courses completed, **issue certificates**, render certificate PDFs, overwrite assessment records with any values (`/assessment/update/:id`), create answer-sheet submissions that trigger AI marking |

## Flow as implemented

```mermaid
sequenceDiagram
    autonumber
    participant App
    participant FD as shiksha-middleware
    participant T as tracking-microservice
    App->>FD: POST /v1/tracking/assessment/create (Bearer token, tenantid, body with userId)
    FD->>FD: verify token signature and expiry, require tenantid
    FD->>T: forward (same body, + ?userId=caller)
    T->>T: TenantGuard: tenantid present?
    T->>T: use body.userId as the learner (query userId ignored)
    T-->>App: 201
```

## Secrets and keys involved (names only)

`TOKEN` (static bearer token for outbound calls to the AI service and front door), `CERTIFICATE_ISSUER_DID` (identity the certificates are issued under), `POSTGRES_PASSWORD`, `TELEMETRY_POSTGRES_PASSWORD`, `AWS_BUCKET_NAME` (bucket name, not a credential). See [configuration](../services/tracking-microservice/configuration.md).
