# System overview

> **Repository:** `tekdi/tracking-microservice` · **Branch:** `main` · **Commit:** `8a4d7d3` · **Documented:** 2026-12-03
>
> **Purpose:** Where the tracking-microservice sits in the Pratham platform, based on this repository and the front-door configuration.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

## What it is

The platform's **learner progress book** **[Confirmed]**. Courses, units, lessons and question sets live in a separate content platform; this service records what each learner **did** with them:

- opened, progressed through and finished each piece of content;
- took a test, with score per question and who marked it;
- enrolled in, completed and got a certificate for a course;
- uploaded handwritten answer sheets for AI marking.

It also issues **digital, verifiable course certificates** through an external certificate registry, and keeps track of AI-generated question sets.

## Context

```mermaid
flowchart TB
    L(["Learner app"])
    T(["Teacher / admin app"])
    subgraph Platform["Pratham platform"]
        FD["shiksha-middleware\n(front door)"]
        TRK["tracking-microservice"]
        REP["shiksha-reports"]
        CP["Content platform"]
    end
    AI["AI service"]
    RC["Certificate registry"]
    L --> FD
    T --> FD
    FD --> TRK
    TRK -. "events" .-> REP
    TRK --> AI
    TRK --> RC
    TRK --> FD
    FD --> CP
```

## Key facts

| Topic | Fact | Evidence |
|---|---|---|
| Identity of the learner | Taken from the request body (`userId`), never from a token | DTOs, services **[Confirmed]** |
| Program scoping | `tenantid` header on 22 endpoints; stored on content, assessment and course rows | `TenantGuard` **[Confirmed]** |
| Course status | Calculated on request from content events, or read from the course-journey table (dashboard mode) | `tracking_content.service.ts:579-874` **[Confirmed]** |
| Certificates | Signed by the external registry with the platform's issuer identity, rendered to PDF in-process | `certificate.service.ts` **[Confirmed]** |
| Deployment | 1 replica on AWS EKS for QA/prod; dev server via SSH from branch `AI-assessment` | workflows, manifest **[Confirmed]** |

## Not established from this repository

- Who calls the 24 endpoints that the front door does not expose (enrolment, certificates, answer sheets, AI) **[Needs confirmation]**
- Which AI service and certificate registry are used, and who operates them **[Needs confirmation]**
- The value of `KAFKA_TOPIC` per environment (decides whether test results reach reports) **[Needs confirmation]**
