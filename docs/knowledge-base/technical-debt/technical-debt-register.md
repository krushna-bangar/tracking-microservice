# Technical debt and risk register

> **Repository:** `tekdi/tracking-microservice` · **Branch:** `main` · **Commit:** `8a4d7d3` · **Documented:** 2026-12-03
>
> **Purpose:** First-pass, evidence-based register of risks in the tracking-microservice. Nothing was exploited; Medium/Low-confidence items need verification in a non-production environment.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

**Severity:** Critical · High · Medium · Low. **Confidence:** High (code path unambiguous) · Medium (depends on configuration or upstream controls) · Low (needs investigation). IDs use the prefix `TD-TRK-`.

The shiksha-middleware front door verifies login tokens for the 15 exposed endpoints but does not check roles or that the body's `userId` belongs to the caller (see that service's documentation). Severities below take that into account.

## Summary

| ID | Title | Area | Severity | Confidence |
|---|---|---|---|---|
| TD-TRK-01 | Learner identity taken from the request body | Security / data integrity | High | High |
| TD-TRK-02 | Status searches build SQL by string concatenation | Security | High | Medium |
| TD-TRK-03 | Deletes, updates and "in progress" ignore the program | Data integrity | Medium | High |
| TD-TRK-04 | Certificate, AI and course-journey endpoints have no checks | Security | High | Medium |
| TD-TRK-05 | Test results may never reach reports (topic name) | Integration | High | Medium |
| TD-TRK-06 | Assessment update overwrites any column, unvalidated, unannounced | Data integrity | Medium | High |
| TD-TRK-07 | Manual mark overwrites any earlier result | Business logic | Medium | Medium |
| TD-TRK-08 | Score updates and deletes are never announced | Integration | Medium | High |
| TD-TRK-09 | Performance indexes only in deleted migration | Performance | Medium | Medium |
| TD-TRK-10 | Uniqueness only in code; no transactions | Data integrity | Medium | Medium |
| TD-TRK-11 | Unbounded page size; per-learner query loops | Performance | Medium | High |
| TD-TRK-12 | Read cache not cleared on delete or update | Correctness | Low | High |
| TD-TRK-13 | Course status has no total; "in progress" capped at 10 rows | Correctness | Low | High |
| TD-TRK-14 | Only one placeholder test; no CI gate | Quality | High | High |
| TD-TRK-15 | Telemetry disabled but its database is still required | Operations | Low | High |
| TD-TRK-16 | Dev deploys from `AI-assessment`; deploy deletes the only pod | DevOps | Medium | High |
| TD-TRK-17 | 30 MB body limit registered after start-up | Correctness | Low | Medium |
| TD-TRK-18 | Docker image: no build, root, dev deps, `npm i` | DevOps | Low | High |
| TD-TRK-19 | No health endpoint, probes or limits (with headless Chrome) | Operations | Medium | High |
| TD-TRK-20 | Vulnerable and undeclared dependencies | Dependencies | Medium | High |
| TD-TRK-21 | Hard-coded repeat-attempt list | Maintainability | Low | High |
| TD-TRK-22 | Static shared `TOKEN` for outbound calls | Security | Medium | Medium |
| TD-TRK-23 | Maintainability (two response styles, dead code, naming) | Maintainability | Low | High |

## Details

### TD-TRK-01 — Learner identity from the body
- **Evidence:** every write takes `userId` from the body (`CreateContentTrackingDto`, `CreateAssessmentTrackingDto`, `CreateCertificateDto`); no token is read in `src/`.
- **Impact:** a logged-in learner can record progress, completions or test scores for another learner through the front door.
- **Next:** take the learner from the verified token at the front door or here; allow other `userId`s only for teacher/admin roles.

### TD-TRK-02 — SQL built from request values
- **Evidence:** `searchStatusContentTracking` and `searchStatusAssessmentTracking` build `IN ('a','b')` lists by concatenating `courseId`, `unitId`, `contentId` from an untyped body (`tracking_content.service.ts:446-475, 500-502`; `tracking_assessment.service.ts:756-758`). Both endpoints are exposed through the front door.
- **Impact:** a crafted value containing a quote could change the query (read other data). **Confidence Medium** — needs a safe local test.
- **Next:** pass arrays as parameters (`= ANY($n)`), as the course-status query already does.

### TD-TRK-03 — Program not enforced everywhere
- **Evidence:** delete content (`tracking_content.service.ts:1276-1280`), delete assessment (`tracking_assessment.service.ts:1200-1206`) and update assessment (`:442-444`) look up by id only; `courseInProgress` filters by `userId` only (`tracking_content.service.ts:1353-1367`).
- **Impact:** with an id, a caller in program A can delete or change program B's records; "courses in progress" mixes programs.

### TD-TRK-04 — Unprotected certificate, AI and journey endpoints
- **Evidence:** 17 endpoints have no guard at all (certificates, answer sheets, AI assessment, telemetry, root); course-journey endpoints need only a program header. None of the 24 is exposed by the front door.
- **Impact:** anything that can reach the service inside the network can issue signed certificates for any name, mark courses completed, or trigger AI calls (cost). **Confidence Medium** — depends on network exposure.
- **Next:** confirm callers (Q-TRK-01); add service-to-service authentication.

### TD-TRK-05 — Topic name
- **Evidence:** all events use one `KAFKA_TOPIC`; assessment fallback `assessment-topic` (`kafka.service.ts:202-205`); shiksha-reports handles assessment events only on `tracking-topic`.
- **Impact:** test results missing from reports unless `KAFKA_TOPIC=tracking-topic`. **Next:** check each environment (Q-TRK-04).

### TD-TRK-06 — Unrestricted assessment update
- **Evidence:** `POST /assessment/update/:id` spreads an untyped body over the record and saves (`tracking_assessment.service.ts:460-472`); no validation, no program check, no event; logs the full record.
- **Impact:** any column, including `userId`, `tenantId` and scores, can be changed silently.

### TD-TRK-07 — Manual overwrite scope
- **Evidence:** comment says "replace existing record submitted by AI", but the lookup is user + course + content + unit only (`tracking_assessment.service.ts:266-277`).
- **Impact:** a Manual submission can replace an Online attempt. Intent **[Needs confirmation]** (Q-TRK-06).

### TD-TRK-08 — Missing events
- **Evidence:** only `create` publishes for assessments (`tracking_assessment.service.ts:389`); update and delete publish nothing although `ASSESSMENT_UPDATED/DELETED` exist in `KafkaService`.
- **Impact:** reports keep stale or deleted scores.

### TD-TRK-09 — Indexes outside Git
- **Evidence:** seven indexes added in `c38f23e`, file deleted in `a7f0b0d` (see [indexes-and-constraints](../database/indexes-and-constraints.md)).
- **Impact:** new environments may lack them; course status becomes slow. **Next:** verify per environment (Q-TRK-05) and restore a migration.

### TD-TRK-10 — Uniqueness and atomicity
- **Evidence:** read-then-write for content parent rows, stand-alone attempts, enrolment, answer sheets; no transactions anywhere.
- **Impact:** duplicates under concurrency; partial writes (attempt without question rows) on failure.

### TD-TRK-11 — Unbounded and looped queries
- **Evidence:** `pageSize` has no maximum (default 200 only when absent) (`tracking_content.service.ts:1093-1097`, `tracking_assessment.service.ts:1010-1014`); `/content/search/status`, `/assessment/search/status` and `/content/course/inprogress` run one query per learner in a loop.
- **Next:** cap `pageSize`; use single set-based queries (as done for course status).

### TD-TRK-12 — Stale cache
- **Evidence:** `read/:id` cached by `id_tenant` (`tracking_content.service.ts:80-114`, same in assessment); no `del` call anywhere.
- **Impact:** deleted or updated records returned until `TTL` expires; per-pod cache.

### TD-TRK-13 — Course status limits
- **Evidence:** counts only, no course structure lookup; `courseInProgress` considers 10 rows (`:1365`).

### TD-TRK-14 — Tests and CI
- **Evidence (run 2026-12-03):** `npm test` → 1 suite, 1 test ("logger is defined"), passes. No tests for any business rule. No workflow runs tests.

### TD-TRK-15 — Telemetry
- **Evidence:** endpoint returns success without saving (`telemetry.controller.ts:18-30`); `telemetryDB` connection still configured and opened.
- **Impact:** an unused database is a start-up dependency; clients believe telemetry is stored.

### TD-TRK-16 — Deployment
- **Evidence:** dev workflow on `AI-assessment`; EKS workflow runs `kubectl delete pod` after apply; 1 replica.
- **Impact:** dev may not run `main`; every QA/prod deploy causes an outage.

### TD-TRK-17 — Body limit
- **Evidence:** `app.use(json({ limit: '30mb' }))` inside the `listen` callback (`src/main.ts:38-42`), after Nest has set up its own body parser.
- **Impact:** large bodies (big `assessmentSummary`) likely still limited to Express's default 100 KB. Needs a local test.

### TD-TRK-18 — Docker image
- **Evidence:** single stage, `nest start` at runtime, `npm i` not `npm ci`, root user, no `.dockerignore`.

### TD-TRK-19 — Operational readiness
- **Evidence:** no health route; no probes; `resources: {}` while running headless Chrome.

### TD-TRK-20 — Dependencies
- See [dependency-inventory](dependency-inventory.md): 39 production advisories (4 critical, transitive); `uuid` and `@nestjs/mapped-types` imported but not declared.

### TD-TRK-21 — Hard-coded list
- **Evidence:** `multi-attempt-assessments.json` (16 ids) compiled into the image. Changing it needs a release.

### TD-TRK-22 — Shared static token
- **Evidence:** `TOKEN` setting used as the bearer for all calls to the AI service and the front door.
- **Impact:** a long-lived credential; if the front door accepts it as a user token, it carries that user's rights. Rotation and scope **[Needs confirmation]**.

### TD-TRK-23 — Maintainability
- **Evidence:** two response styles; `searchAssessmentTrackingold`; folder `telemtry`; files `user_certificate.service..ts`, `certificate.contoller.ts`; request field `submitedBy`; 7 optimisation notes in a folder with spaces in its name at the repository root.
