# tracking-microservice knowledge base

Evidence-backed technical documentation of `tekdi/tracking-microservice`, produced from source code for the Pratham codebase discovery assignment. It follows the folder structure and file names of the assignment brief and of the user-microservice (tekdi/user-microservice#899) and attendance-microservice (tekdi/attendance-microservice#43) knowledge bases.

## How to read this documentation

Every document starts with a metadata block (repository, branch, commit, date, purpose). Statements carry one of three labels:

| Label | Meaning |
|---|---|
| **[Confirmed]** | Visible in code at the documented commit, with file and line |
| **[Inferred]** | Concluded from code; evidence stated |
| **[Needs confirmation]** | Not establishable from the repository; listed in [open-questions.md](open-questions.md) |

Line references point to commit `8a4d7d3` and drift as code changes. No secrets, credentials or personal data are included. IDs are prefixed `TD-TRK-` and `Q-TRK-`.

## Repository covered

| Repository | Branch | Commit | Status |
|---|---|---|---|
| `tekdi/tracking-microservice` | `main` | `8a4d7d3` (2026-11-25) | First pass complete — pending team review |

## Start here

1. [architecture/system-overview.md](architecture/system-overview.md)
2. [services/tracking-microservice/README.md](services/tracking-microservice/README.md)
3. [business-logic/assessment-tracking.md](business-logic/assessment-tracking.md) and [course-and-unit-status.md](business-logic/course-and-unit-status.md) — the main business rules
4. [technical-debt/technical-debt-register.md](technical-debt/technical-debt-register.md) — 23 findings
5. [open-questions.md](open-questions.md) — 13 questions

## Contents

| Folder | Documents |
|---|---|
| `architecture/` | repository-inventory, service-inventory, service-dependency-map, system-overview, application-architecture, authentication-authorization, integration-overview |
| `database/` | database-overview, data-dictionary, er-diagram, indexes-and-constraints, migrations, service-table-mapping |
| `api/` | api-inventory (39 endpoints, with front-door exposure), reference/tracking-microservice/ (8 files), authentication-guide, error-handling |
| `postman/` | tracking-microservice.postman_collection.json (39 requests, variables only) |
| `services/tracking-microservice/` | README, setup, configuration (27 settings), troubleshooting |
| `developer-guide/` | local-development |
| `business-logic/` | content-progress-tracking, course-and-unit-status, assessment-tracking, course-enrolment-and-certificate, answer-sheet-ai-evaluation, feature-to-code-mapping, api-to-database-mapping |
| `devops/` | build-and-deployment, docker-and-local-infrastructure, logging-and-monitoring |
| `production-support/` | troubleshooting-guide, incident-runbook |
| `technical-debt/` | technical-debt-register, dependency-inventory, test-coverage-and-gaps, initial-code-review |
| root | [glossary.md](glossary.md), [open-questions.md](open-questions.md) |

## Coverage note

**Covered:** all 39 endpoints (reference generated from controller and DTO syntax trees), all 8 entities, every configuration setting, CI/CD and infrastructure, Git history of the deleted index migration, and every service flow traced method by method. Front-door exposure was checked against shiksha-middleware `main` on 2026-12-03.

**Verified by running:** `npm ci` (Chrome download skipped), `nest build`, `npm test` — all succeed (isolated environment, 2026-12-03).

**Not covered or partial:**
- Running the service against a database, so response payloads are documented from code, not captured responses.
- Real database constraints and indexes (Q-TRK-05).
- The AI service, certificate registry and their contracts (not in this repository).
- Branches other than `main` (`AI-assessment`, `axl-game-tracking`, `shiksha-saas`).
- Setup steps 4–6 need a second developer to confirm.

**Method:** TypeScript compiler API for endpoints, DTOs and entities; manual tracing; `npm audit --package-lock-only --omit=dev`. No application code was modified; no migrations, deployments or calls to shared environments were made.
