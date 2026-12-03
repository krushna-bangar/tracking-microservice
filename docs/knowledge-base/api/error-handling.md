# Error handling and response format

> **Repository:** `tekdi/tracking-microservice` · **Branch:** `main` · **Commit:** `8a4d7d3` · **Documented:** 2026-12-03
>
> **Purpose:** Response shapes and status-code behaviour of the tracking-microservice.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

## Two response styles [Confirmed]

**1. Envelope** — `APIResponse` (`src/common/utils/response.ts`), used by most handlers:

```json
{
  "id": "api.content.create",
  "ver": "1.0",
  "ts": "<ISO timestamp>",
  "params": { "resmsgid": "<uuid>", "status": "successful", "err": null, "errmsg": null, "successmessage": "..." },
  "responseCode": 201,
  "result": { }
}
```

On error: `params.status = "failed"`, `params.err` and `params.errmsg` set, `result: {}`. (Structure illustration only, not captured output.)

**2. Plain objects** — course status, unit status and courses-in-progress reply with `{ "success": true|false, "message": "...", "data": ... }` and their own status codes (`tracking_content.service.ts`, 14 places).

## Errors outside the services [Confirmed]

| Case | Response |
|---|---|
| Missing program header on a `TenantGuard` endpoint | Nest `BadRequestException`: `400 { statusCode, message: "tenantId is required in the header", error }` (`src/common/guards/tenant.guard.ts:22-24`) |
| Validation failure on a DTO body | `400 { statusCode, message: ["<field> - <rule message>", ...], error }` (custom `exceptionFactory`, `src/main.ts:14-21`) |
| Unhandled exception | Handlers decorated with `@UseFilters(new AllExceptionsFilter(...))` (`src/common/utils/exception.filter.ts`) return the error envelope; others return Nest's default `500 { statusCode, message }`. There is no global filter |

## Status codes worth knowing

| Situation | Status |
|---|---|
| Content or assessment saved | 201 |
| Stand-alone test attempted twice | 400 "Assessment already exist" |
| Learner already enrolled in course | **200** "User already enrolled for course" (not an error) (`user_certificate.service..ts:42-58`) |
| Record not found on read/delete | 404 |
| Unexpected error | 500, raw error message in `params.err` |
