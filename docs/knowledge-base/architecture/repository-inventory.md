# Repository inventory

> **Repository:** `tekdi/tracking-microservice` · **Branch:** `main` · **Commit:** `8a4d7d3` · **Documented:** 2026-12-03
>
> **Purpose:** Purpose, stack, entry points and related systems of the tracking-microservice repository.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

## tracking-microservice

| Item | Value |
|---|---|
| Repository | `tekdi/tracking-microservice` (GitHub) |
| Branch documented | `main` (default; QA/prod images are built from tags). Commit `8a4d7d3` (2026-11-25, merge of PR #147 "AI_INTEGRATION"), 389 commits |
| Dev deployment branch | **`AI-assessment`**, not `main` (`.github/workflows/dev-deployment.yaml`); 5 commits behind `main` at the time of writing **[Confirmed]** |
| Other long-lived branches | `axl-game-tracking`, `shiksha-saas` and older branches — not documented here |
| Package | `tracking-microservice` 0.0.1 (`package.json`) |
| Purpose | Record each learner's progress on learning content, test attempts and scores, course enrolment and completion; issue verifiable course certificates; manage AI marking of handwritten answer sheets and AI question generation **[Confirmed]** |
| Language / framework | TypeScript, NestJS 10 (resolved `@nestjs/core` 10.4.19) |
| Runtime | Node.js 22 (`Dockerfile`: `node:22.23.4-slim`); no `engines` field |
| Database | PostgreSQL via TypeORM 0.3.20 — **two connections**: main and telemetry |
| Messaging | Kafka producer (kafkajs 2.2.4), optional |
| Other notable libraries | puppeteer 24 (headless Chrome, for certificate PDFs), axios, cache-manager (in-memory) |
| Entry point | `src/main.ts` → `src/app.module.ts` |
| Size | ~8,400 lines of TypeScript in `src/`; 8 controllers, 39 endpoints, 8 entities |
| Commands | `npm run start:dev`, `npm run build`, `npm run start:prod`, `npm test`, `npm run lint` |
| Config files | `package.json`, `tsconfig*.json`, `nest-cli.json`, `.eslintrc.js`, `.prettierrc`, `Dockerfile`, `manifest/tracking-service.yaml`, `.github/workflows/*.yaml` |
| In-repo documentation | `README.md` (Nest starter text); `Cursor performance optimization/` — 7 Markdown files (~2,000 lines) about the October 2025 course-status optimisation; `CertificateCredentials.json` — the certificate's data definition (JSON-LD context: name, user, course fields) |

## Related systems referenced from this code

| Name | How it is used | Evidence | Status |
|---|---|---|---|
| shiksha-middleware (front door) | Exposes 15 of the 39 endpoints to apps; also **called by** this service to read question-set structure from the content platform | `MIDDLEWARE_SERVICE_BASE_URL` in `answer_sheet_submissions.service.ts:118`, `ai_assessment.service.ts:545` | **[Confirmed]** |
| Content platform (courses, question sets) | Owns `courseId`, `unitId`, `contentId`, `questionSetId` values; read through the front door | `/action/questionset/v2/hierarchy/...` | **[Confirmed]** |
| AI service | Generates question sets; marks uploaded answer sheets | `AI_API_BASE_URL` | **[Confirmed]**; repository unknown **[Needs confirmation]** |
| Certificate registry ("RC") | Creates learner identities (DIDs), certificate schemas and templates; issues signed certificates | `RC_IDENTITY_API_BASE_URL`, `RC_CREDENTIAL_SCHEMA_API_BASE_URL`, `RC_CREDENTIALS_API_BASE_URL` | **[Confirmed]**; product and owner **[Needs confirmation]** |
| user-microservice | Owns `userId` and `tenantId` values; no runtime call | column names | **[Inferred]** |
| shiksha-reports | Consumes `CONTENT_TRACKING_*`, `COURSE_*` and `ASSESSMENT_*` events | shiksha-reports `src/kafka/kafka-consumer.ts` | **[Confirmed in that repository]** |
