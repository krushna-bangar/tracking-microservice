# Troubleshooting — tracking-microservice (development)

> **Repository:** `tekdi/tracking-microservice` · **Branch:** `main` · **Commit:** `8a4d7d3` · **Documented:** 2026-12-03
>
> **Purpose:** Common errors with causes from the code.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

| Symptom | Likely cause | Evidence |
|---|---|---|
| 400 `tenantId is required in the header` | Missing `tenantid` header on a content, assessment or course endpoint | `src/common/guards/tenant.guard.ts:22-24` |
| 400 with messages like `userId - User Id must be a valid UUID` | DTO validation (global pipe) | `src/main.ts:12-23` |
| 400 `Assessment already exist` | Second attempt at a stand-alone test (course = unit = content id) not in `multi-attempt-assessments.json` | `tracking_assessment.service.ts:300-325` |
| A Manual mark replaced an earlier result | By design: Manual submissions overwrite the existing record for the same learner + course + unit + content | `tracking_assessment.service.ts:266-300` |
| Course status shows counts but no percentage | The service does not know how many contents a course has | `tracking_content.service.ts:579-874` |
| A deleted record still returned by `read/:id` | In-memory cache is not cleared on delete; wait for `TTL` or restart | `tracking_content.service.ts:80-114` |
| App fails to start with a database error although the main DB is fine | Telemetry connection (`TELEMETRY_POSTGRES_*`) cannot connect | `database.module.ts` |
| `AI_API_BASE_URL environment variable is not configured` | AI features called without configuration | `answer_sheet_submissions.service.ts:272`, `ai_assessment.service.ts:394` |
| Certificate PDF fails with a browser launch error | Chrome not installed (`PUPPETEER_SKIP_DOWNLOAD`) or missing system libraries | `certificate.service.ts:59-110`, `Dockerfile` |
| Test results missing in reports | `KAFKA_TOPIC` not set to `tracking-topic` | [integration-overview](../../architecture/integration-overview.md) |
| `error.log` / `combined.log` appear in the project folder | Winston file transports | `logger.service.ts:27-28` |
