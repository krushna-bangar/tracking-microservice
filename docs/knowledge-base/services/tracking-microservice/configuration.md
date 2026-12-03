# Configuration — tracking-microservice

> **Repository:** `tekdi/tracking-microservice` · **Branch:** `main` · **Commit:** `8a4d7d3` · **Documented:** 2026-12-03
>
> **Purpose:** Every environment variable the code reads. Names only — never values.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

Extracted by searching `src/` for `process.env.*` and `configService.get(...)` **[Confirmed]**. There is no `.env.example` and no configuration validation. In Kubernetes all values come from secret `tracking-service-config` (`manifest/tracking-service.yaml`).

## Databases

| Variable | Purpose | Required |
|---|---|---|
| `POSTGRES_HOST`, `POSTGRES_PORT`, `POSTGRES_DATABASE`, `POSTGRES_USERNAME`, `POSTGRES_PASSWORD` | Main database (password is secret) | Yes |
| `TELEMETRY_POSTGRES_HOST`, `_PORT`, `_DATABASE`, `_USERNAME`, `_PASSWORD` | Telemetry database. Telemetry is disabled, but the connection is still opened at startup, so a wrong value can stop the app from starting **[Inferred]** | Yes (for startup) |

## Kafka

| Variable | Purpose | Default |
|---|---|---|
| `KAFKA_ENABLED` | `true` turns publishing on | off |
| `KAFKA_BROKERS` | Broker list | `localhost:9092` |
| `KAFKA_HOST` | Read, not used | `localhost:9092` |
| `KAFKA_CLIENT_ID` | Client id | `tracking-service` |
| `KAFKA_TOPIC` | **Single topic for all events.** Set to `tracking-topic` if shiksha-reports must receive test results | `content-topic` / `assessment-topic` / `user-topic` depending on event |

## Integrations

| Variable | Purpose | Used in |
|---|---|---|
| `AI_API_BASE_URL` | AI service base URL (question generation, answer-sheet marking) | `ai_assessment`, `answer_sheet_submissions` |
| `TOKEN` | **Secret.** Static bearer token sent to the AI service and to the front door | same, `ai_assessment.service.ts:400, 460`, `answer_sheet_submissions.service.ts:278` |
| `MIDDLEWARE_SERVICE_BASE_URL` | Front-door base URL, for question-set structure | `answer_sheet_submissions.service.ts:118`, `ai_assessment.service.ts:545` |
| `RC_IDENTITY_API_BASE_URL` | Certificate registry: learner identities | `certificate.service.ts` |
| `RC_CREDENTIAL_SCHEMA_API_BASE_URL` | Certificate registry: schemas and templates | same |
| `RC_CREDENTIALS_API_BASE_URL` | Certificate registry: issuing | same |
| `CERTIFICATE_ISSUER_DID` | Identity the certificates are issued under | same |
| `SCHEMA_ID` | Certificate schema used when issuing | same |
| `VERIFICATION_SCHEMA_NAME`, `VERIFICATION_SCHEMA_URL` | Verification details used in certificates | same |
| `AWS_BUCKET_NAME` | Only to build links to uploaded answer sheets | `tracking_assessment.service.ts:1404` |
| `TTL` | Cache duration for read-by-id results | `tracking_content.service.ts`, `tracking_assessment.service.ts` |

## Hard-coded values [Confirmed]

| Value | Location |
|---|---|
| Port 3000, prefix `v1/tracking`, Swagger `api-docs` | `src/main.ts` |
| 16 content ids allowed repeat attempts | `src/modules/tracking_assessment/multi-attempt-assessments.json` |
| Default page size 200 (when `pageSize` not given) | `tracking_content.service.ts:1096`, `tracking_assessment.service.ts:1013` |
| "Courses in progress" returns at most 10 recent rows per learner | `tracking_content.service.ts:1365` |
| Log files `error.log`, `combined.log` | `src/common/logger/logger.service.ts:27-28` |

## Safe local configuration

Use a local PostgreSQL for **both** connections (they can point to the same local database), leave `KAFKA_ENABLED` unset, and leave the AI and certificate settings empty unless you are testing those features against non-production services. Never copy shared-environment values — in particular `TOKEN` and `CERTIFICATE_ISSUER_DID` — into documentation, Postman or Git.
