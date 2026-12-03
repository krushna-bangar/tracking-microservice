# Application architecture

> **Repository:** `tekdi/tracking-microservice` · **Branch:** `main` · **Commit:** `8a4d7d3` · **Documented:** 2026-12-03
>
> **Purpose:** How the tracking-microservice code is organised and how a request flows through it.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

## Layout [Confirmed]

| Path | Role |
|---|---|
| `src/main.ts` | Prefix `v1/tracking`, **global `ValidationPipe`** (custom error messages, no `whitelist`), Swagger `/api-docs`, CORS open, port 3000. Body-size limit of 30 MB is registered **inside the `listen` callback**, after the app has started (see TD-TRK-17) |
| `src/app.module.ts` | Config, in-memory cache (`CacheModule`, global), database module, the 7 feature modules |
| `src/common/database/database.module.ts` | Two TypeORM connections: default (`POSTGRES_*`) and `telemetryDB` (`TELEMETRY_POSTGRES_*`) |
| `src/common/guards/tenant.guard.ts` | `TenantGuard`: requires `tenantid` / `tenantId` / `x-tenant-id` header, puts it on the request |
| `src/common/logger/` | Winston logger: console + `error.log` + `combined.log` |
| `src/common/utils/` | `APIResponse` envelope, API ids |
| `src/kafka/` | `KafkaService` producer |
| `src/modules/tracking_content` | Content progress (1,400 lines service) |
| `src/modules/tracking_assessment` | Test results (1,400 lines service) + `multi-attempt-assessments.json` |
| `src/modules/user_certificate` | Course journey — service file is named `user_certificate.service..ts` (double dot) |
| `src/modules/certificate` | Registry calls and PDF rendering (puppeteer) |
| `src/modules/answer_sheet_submissions`, `ai_assessment` | AI integrations |
| `src/modules/telemtry` | Disabled telemetry endpoint |

## Request lifecycle

```mermaid
flowchart LR
    R["Request"] --> V["Global ValidationPipe\n(only if body has a DTO class)"]
    V --> G["TenantGuard\n(22 of 39 endpoints)"]
    G --> C["Controller"]
    C --> S["Service"]
    S --> DB["TypeORM repository\nand raw SQL"]
    S --> X["AI service / registry /\nfront door (axios)"]
    S --> RESP["APIResponse or res.status().send()"]
    S -. "after save" .-> K["Kafka publish"]
```

- **Validation:** the global pipe validates only bodies that have a DTO class; 19 handlers take `any` and are not validated at all ([api-inventory](../api/api-inventory.md), DTO column).
- **Responses:** two styles coexist — the `APIResponse` envelope and plain `{ success, message, data }` objects (course/unit status, in-progress) **[Confirmed]**.
- **Raw SQL:** status searches and course status use hand-written SQL. Most is parameterised; two status searches build `IN (...)` lists by string concatenation (TD-TRK-02).
- **Caching:** read-by-id for content and assessment uses an in-memory cache keyed `<id>_<tenantId>` with the `TTL` setting; deletes and updates do not clear it (TD-TRK-12).
- **Transactions:** none **[Confirmed by search]**. Attempt + per-question rows, and record + detail deletes, are separate statements.

## Cross-cutting

| Concern | Implementation |
|---|---|
| Authentication | None in this service |
| Program scoping | `TenantGuard` header check; tenant used in most queries, but not in deletes, updates or "courses in progress" (TD-TRK-03) |
| Outbound auth | A single static bearer `TOKEN` from configuration for AI service and front-door calls |
| Events | `KafkaService.publish*` — fire-and-forget, failures logged |
| PDF | One shared headless Chrome instance, launched on first use, closed on shutdown (`certificate.service.ts:32-125`) |

## Dead or unusual code [Confirmed]

| Item | Note |
|---|---|
| Telemetry module | Endpoint answers success and saves nothing; its database connection is still opened |
| `searchAssessmentTrackingold` | Old search method kept alongside the new one (`tracking_assessment.service.ts:536`) |
| `GET /v1/tracking` | "Hello World!" starter route |
| `cache-manager-memory-store` | Used; `@nestjs/mapped-types` and `uuid` are imported but not declared in `package.json` |
