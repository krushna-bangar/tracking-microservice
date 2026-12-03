# Open questions for the project team

> **Repository:** `tekdi/tracking-microservice` · **Branch:** `main` · **Commit:** `8a4d7d3` · **Documented:** 2026-12-03
>
> **Purpose:** Everything this review could not answer from the tracking-microservice code, with the documents each answer affects.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

| # | Question | Why it matters | Affects |
|---|---|---|---|
| Q-TRK-01 | Who calls the 24 endpoints that shiksha-middleware `main` does not expose — course enrolment and completion, certificates, answer sheets, AI assessment? (The Pratham service? Another program's front-door branch? A job?) | These include issuing signed certificates and have no checks | [authentication-authorization](architecture/authentication-authorization.md), TD-TRK-04 |
| Q-TRK-02 | Should the learner be taken from the login token instead of the body? Which roles may record progress or scores for others? | Anyone logged in can write for anyone | TD-TRK-01 |
| Q-TRK-03 | Can the service be reached inside the cluster by anything other than the front door? | Decides the real exposure of the unprotected endpoints | TD-TRK-04 |
| Q-TRK-04 | What is `KAFKA_TOPIC` in each environment? Is it `tracking-topic`? | Otherwise test results never reach reports | [integration-overview](architecture/integration-overview.md), TD-TRK-05 |
| Q-TRK-05 | Do the seven performance indexes exist in each environment? Where are schema changes managed now that the migration was deleted? | Course-status speed; new environments | [indexes-and-constraints](database/indexes-and-constraints.md), TD-TRK-09 |
| Q-TRK-06 | Should a Manual mark replace only an AI result (as the code comment says), or any earlier result? | Online attempts can be replaced | [assessment-tracking](business-logic/assessment-tracking.md), TD-TRK-07 |
| Q-TRK-07 | Who maintains the 16 repeat-attempt tests? Should the list be configuration? | Changes need a release | TD-TRK-21 |
| Q-TRK-08 | Which certificate registry and AI service are used, who operates them, and who owns the issuer identity and the shared `TOKEN`? | Ownership, rotation, incident contacts | [integration-overview](architecture/integration-overview.md), TD-TRK-22 |
| Q-TRK-09 | Why does dev deploy from `AI-assessment` rather than `main`? What does `deploy.sh` do? | Dev may not run what is merged | [build-and-deployment](devops/build-and-deployment.md), TD-TRK-16 |
| Q-TRK-10 | Is telemetry intentionally retired? Can the telemetry database be removed? | Start-up dependency on an unused database | TD-TRK-15 |
| Q-TRK-11 | Who moves a learner to `completed`, and on what rule (all contents done? a percentage?) | No automatic completion in this service | [course-enrolment-and-certificate](business-logic/course-enrolment-and-certificate.md) |
| Q-TRK-12 | What do `eid` values other than START, END and PROGRESS mean for the apps (for example INTERACT, ASSESS)? | Course status uses only START and END | [content-progress-tracking](business-logic/content-progress-tracking.md) |
| Q-TRK-13 | On-call contacts, dashboards, log locations, backup and restore | Runbook completeness | [incident-runbook](production-support/incident-runbook.md) |
