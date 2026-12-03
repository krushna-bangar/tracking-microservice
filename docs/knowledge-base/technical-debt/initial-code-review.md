# Initial code review

> **Repository:** `tekdi/tracking-microservice` · **Branch:** `main` · **Commit:** `8a4d7d3` · **Documented:** 2026-12-03
>
> **Purpose:** Summary of the first-pass review: strengths, main risks and next steps. Evidence is in the technical debt register.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

## Scope and method

Static review of `src/`, configuration, CI/CD, infrastructure and Git history at commit `8a4d7d3`; endpoints, DTOs and entities extracted with the TypeScript compiler API; flows traced manually. `npm ci`, `nest build` and `npm test` run in an isolated environment. Nothing was run against a database or any shared environment, and no certificate or AI call was made.

## Strengths [Confirmed]

- **Clear module split** by concern: content, assessment, course journey, certificates, AI.
- **Course status optimisation** (October 2025): one set-based query instead of 100+, with documented indexes and before/after notes.
- **Global validation pipe** with readable error messages; DTOs on the main write endpoints.
- **Thoughtful evaluator model** (Online / AI / Manual) and answer-sheet lifecycle.
- **Verifiable certificates** through a registry rather than plain PDFs.

## Main risks

| Category | Findings | IDs |
|---|---|---|
| Identity and access | Learner taken from body; 24 endpoints unexposed and unprotected; program not enforced on deletes/updates | TD-TRK-01, 03, 04, 22 |
| Injection | Status searches build SQL by concatenation | TD-TRK-02 |
| Data integrity | Unrestricted update; Manual overwrite scope; no uniqueness or transactions | TD-TRK-06, 07, 10 |
| Reports | Topic name; updates/deletes never announced | TD-TRK-05, 08 |
| Performance | Indexes outside Git; unbounded page size; per-learner loops | TD-TRK-09, 11 |
| Correctness | Stale cache; course status limits; body limit | TD-TRK-12, 13, 17 |
| Quality and operations | One placeholder test; no CI; dev branch; pod deletion; no health checks or limits | TD-TRK-14, 15, 16, 18, 19 |
| Hygiene | Dependencies; hard-coded list; naming | TD-TRK-20, 21, 23 |

## Recommended next steps

1. **Q-TRK-04:** check `KAFKA_TOPIC` per environment — quickest way to see whether test results reach reports.
2. **Q-TRK-01:** identify who calls enrolment, certificates and AI endpoints.
3. **Q-TRK-05:** confirm the seven indexes exist in each environment.
4. Fix TD-TRK-02 (parameterise two queries) and add tests for the assessment rules.
5. Decide whether learner identity should come from the token (TD-TRK-01) — this needs a front-door change too.

## Relation to the other services

Same patterns as user-microservice, attendance-microservice and shiksha-middleware: security only at the front door (login, not roles), one-replica deployments without probes, events that can be lost, and topic names that must match shiksha-reports' expectations.
