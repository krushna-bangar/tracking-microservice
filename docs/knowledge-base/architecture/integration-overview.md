# Integration overview

> **Repository:** `tekdi/tracking-microservice` · **Branch:** `main` · **Commit:** `8a4d7d3` · **Documented:** 2026-12-03
>
> **Purpose:** External integrations of the tracking-microservice: Kafka, AI service, certificate registry, content platform and PostgreSQL.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

## Kafka (producer only) [Confirmed]

| Setting | Value | Evidence |
|---|---|---|
| Enable | `KAFKA_ENABLED=true` | `src/kafka/kafka.config.ts` |
| Brokers | `KAFKA_BROKERS` (default `localhost:9092`); `KAFKA_HOST` is read but unused | `kafka.service.ts` |
| Client id | `KAFKA_CLIENT_ID` (default `tracking-service`) | `kafka.service.ts` |
| Topic | **One setting, `KAFKA_TOPIC`, for every event.** Only the fallback differs per event type when it is unset | `kafka.service.ts:97, 202-205, 245, 281-284` |

| Event | Published when | Fallback topic if `KAFKA_TOPIC` unset | Reaches shiksha-reports? |
|---|---|---|---|
| `CONTENT_TRACKING_CREATED` / `_DELETED` | Content progress saved / deleted | `content-topic` | Yes, on any topic (routed by event name) |
| `ASSESSMENT_CREATED` | Test result saved — **including a Manual overwrite** of an existing result | `assessment-topic` | **Only if the topic is `tracking-topic`** |
| `COURSE_ENROLLMENT_CREATED` | Learner enrolled | `user-topic` | Yes, on any topic (routed by event name) |
| `COURSE_STATUS_UPDATED` | Course status changed | `user-topic` | Yes, on any topic |

shiksha-reports routes assessment events by topic name and expects `tracking-topic` (shiksha-reports `src/kafka/kafka-consumer.ts`). Unless `KAFKA_TOPIC=tracking-topic` is set in an environment, **test results will not appear in reports** **[Inferred]** — Q-TRK-04.

**Never published:** `ASSESSMENT_UPDATED` and `ASSESSMENT_DELETED` exist in `KafkaService`, but `/assessment/update/:id` and `/assessment/delete/:id` do not call it (`tracking_assessment.service.ts` has a single publish call, at `:389`) **[Confirmed]**. Reports therefore keep scores that were later changed or deleted.

Publishing happens after the database write; failures are logged and the request still succeeds. No outbox, no retry beyond kafkajs's own **[Confirmed]**.

## AI service [Confirmed]

| Call | When | Code |
|---|---|---|
| `POST {AI_API_BASE_URL}/answer-sheet-submission/` | A learner's answer sheet is submitted for a question set whose evaluation type is `ai` | `answer_sheet_submissions.service.ts:267-300` |
| Question-set generation and update calls | `POST /ai-assessment/create`, `/ai-assessment/update_question_set` | `ai_assessment.service.ts:388-470` |

Both send `Authorization: Bearer {TOKEN}`. The AI service reports progress back by calling the `update-status` endpoints (status PROCESSING / COMPLETED / FAILED) **[Inferred from the endpoint design]**.

## Certificate registry [Confirmed]

| Step | Endpoint (base from config) | Code |
|---|---|---|
| Create a learner identity (DID) | `RC_IDENTITY_API_BASE_URL` | `certificate.service.ts:128-225` |
| Create certificate schema / template | `RC_CREDENTIAL_SCHEMA_API_BASE_URL` (+ `/schemas/template`) | `:226-290` |
| Issue a certificate | `RC_CREDENTIALS_API_BASE_URL`, issuer `CERTIFICATE_ISSUER_DID`, schema `SCHEMA_ID` | `:292-360` |
| Render | Registry HTML, then **PDF via headless Chrome (puppeteer)** in this service | `:32-125` and render methods |

After issuing, the learner's course row is set to `status = viewCertificate` with `certificateId` and `issuedOn`.

## Content platform (through the front door) [Confirmed]

`GET {MIDDLEWARE_SERVICE_BASE_URL}/action/questionset/v2/hierarchy/{questionSetId}?mode=edit` — reads a question set's evaluation type (decides AI marking) and question types. Uses the static `TOKEN`.

## PostgreSQL [Confirmed]

Main connection (`POSTGRES_*`) for all tracking tables; second connection `telemetryDB` (`TELEMETRY_POSTGRES_*`) opened at startup but unused because telemetry ingestion is disabled. See [database-overview](../database/database-overview.md).

## S3

The service never uploads to S3. `AWS_BUCKET_NAME` is only used to build `https://<bucket>` links to uploaded answer sheets in the offline-assessment status response (`tracking_assessment.service.ts:1404`) **[Confirmed]**. Answer-sheet `fileUrls` are stored as given; the upload itself happens elsewhere, likely through the user-microservice presigned upload link **[Inferred]**.
