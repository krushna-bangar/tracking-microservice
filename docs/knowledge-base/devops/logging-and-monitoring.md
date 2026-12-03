# Logging and monitoring

> **Repository:** `tekdi/tracking-microservice` · **Branch:** `main` · **Commit:** `8a4d7d3` · **Documented:** 2026-12-03
>
> **Purpose:** What the tracking-microservice logs and which monitoring hooks exist.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

## Logging [Confirmed]

- `LoggerService` (`src/common/logger/logger.service.ts`): Winston to the **console**, **`error.log`** and **`combined.log`** (in the working directory, no rotation).
- `KafkaService` uses Nest's `Logger`; some services also use `console.log` (11 places), for example the AI response (`answer_sheet_submissions.service.ts`, "response.data").
- Assessment create logs course, content, unit, attempt and evaluator; assessment update logs the **whole updated record**, including scores (`tracking_assessment.service.ts`, "Updating assessment record with new values.") **[Confirmed]**. Logs therefore contain learner IDs and scores; no passwords pass through this service.
- No request or correlation id.

## Health and metrics

- **No health endpoint.** `GET /v1/tracking` returns "Hello World!" without touching the database.
- No metrics, tracing or APM.

## Useful log signals

| Message | Meaning |
|---|---|
| `Kafka is disabled. Skipping ...` | `KAFKA_ENABLED` not `true` |
| `Duplicate assessment rejected: user=...` | One-attempt rule triggered |
| `Multi-attempt allowed (hardcoded list)...` | A listed test allowed a repeat attempt |
| `Assessment updated successfully.` on create | A Manual mark overwrote an existing result |
| `AI_API_BASE_URL environment variable is not configured` | AI feature called without configuration |
| `External AI API response received` | AI call succeeded |
