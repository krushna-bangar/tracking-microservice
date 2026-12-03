# Workflow: course enrolment, completion and certificate

> **Repository:** `tekdi/tracking-microservice` · **Branch:** `main` · **Commit:** `8a4d7d3` · **Documented:** 2026-12-03
>
> **Purpose:** How a learner's course journey moves from enrolled to completed to certificate issued, and how certificates are produced.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

## Endpoints

| Endpoint | Method | Front door | Code |
|---|---|---|---|
| Enrol | `POST /v1/tracking/user_certificate/status/create` | **No** | `UserCertificateService.enrollUserForCourse()` (`user_certificate.service..ts:24`) |
| Update status (complete) | `POST /user_certificate/status/update` | **No** | `updateUserStatusForCourse()` (`:84`) |
| Read status | `POST /user_certificate/status/get` | **No** | `fetchUserStatusForCourse()` (`:151`) |
| Search | `POST /user_certificate/status/search` | **No** | `searchUsersCourses()` (`:196`) |
| Import a learner's course record | `POST /user_certificate/import/user` | **No** | `importUserDataForCertificate()` (`:268`) |
| Create learner identity | `POST /certificate/generateDid` | **No** | `CertificateService.generateDid()` |
| Create schema / template | `POST /certificate/schema`, `/certificate/template` | **No** | same |
| Issue certificate | `POST /certificate/issue` | **No** | `issueCertificateAfterCourseCompletion()` (`certificate.service.ts:292`) |
| Render HTML / PDF | `POST /certificate/render`, `/certificate/render-PDF` | **No** | same service |

None of these is on shiksha-middleware's approved list on `main`, so the caller is a service inside the network or another program's front-door branch **[Needs confirmation — Q-TRK-01]**.

## State flow [Confirmed]

```mermaid
stateDiagram-v2
    [*] --> enrolled: status/create
    enrolled --> completed: status/update (default status)
    enrolled --> other: status/update with explicit status
    completed --> viewCertificate: certificate/issue succeeds
    other --> viewCertificate: certificate/issue succeeds
    viewCertificate --> [*]
```

| Step | Behaviour | Evidence |
|---|---|---|
| Enrol | Status forced to `enrolled`. If a row for learner + course + program exists → **200 "User already enrolled for course"** (no error). Publishes `COURSE_ENROLLMENT_CREATED` | `:24-83` |
| Update | Status = body `status`, or `completed` if none. Also stores `certificateId` / `issuedOn` when given, completion date, percentage, progress, last content read. 404-style error if not enrolled. Publishes `COURSE_STATUS_UPDATED` | `:84-150` |
| Dashboard reading | `enrolled` is presented as `not_started` | `tracking_content.service.ts` (dashboard mode) |

Nothing in this service moves a learner to `completed` automatically when all contents are done; the caller decides **[Confirmed by absence]**.

## Issuing a certificate

```mermaid
sequenceDiagram
    autonumber
    participant C as Caller
    participant S as CertificateService
    participant RC as Certificate registry
    participant DB as PostgreSQL
    C->>S: POST /certificate/issue (userId, courseId, names, course name, dates...)
    S->>RC: create learner identity (DID)
    RC-->>S: learner DID
    S->>RC: POST /credentials/issue (issuer = CERTIFICATE_ISSUER_DID, schema = SCHEMA_ID, subject = learner and course)
    RC-->>S: signed credential (certificate id)
    S->>DB: user_course_certificate: status = viewCertificate, certificateId, issuedOn
    S-->>C: certificate
```

- The certificate's data fields are defined in `CertificateCredentials.json` at the repository root (first, middle and last name, user id, course id and name, …) **[Confirmed]**.
- **Rendering:** the registry returns the certificate as HTML using a template; `render-PDF` loads it into a shared headless Chrome (puppeteer) and prints a PDF **[Confirmed]**.
- **No checks:** the endpoint does not verify that the course is completed, that the learner is enrolled, or who is asking. Anyone who can reach it can issue a signed certificate for any name and course **[Confirmed — no guard; Inferred impact]**.

## Questions for the team

- Who calls enrolment, completion and issuing in Pratham, and when? (Q-TRK-01)
- Which certificate registry is used, and who owns the issuer identity? (Q-TRK-08)
