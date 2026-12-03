# Service inventory

> **Repository:** `tekdi/tracking-microservice` · **Branch:** `main` · **Commit:** `8a4d7d3` · **Documented:** 2026-12-03
>
> **Purpose:** What the tracking-microservice owns, exposes and depends on.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

## Responsibilities [Confirmed]

| Area | Module (`src/modules/`) | Owns |
|---|---|---|
| Content progress | `tracking_content` | Per-learner records of each piece of content (video, PDF, H5P…) in a course and unit, with activity events (START, END…), time spent and resume point; course/unit status and "courses in progress" |
| Test results | `tracking_assessment` | Test attempts with totals and per-question scores; who marked them (Online, AI, Manual); one-attempt rule for stand-alone tests; "is AI marking pending?" check |
| Course journey | `user_certificate` | Per-learner course status: `enrolled` → `completed` → `viewCertificate`, with completion date, percentage and last content read |
| Certificates | `certificate` | Learner identities, certificate schemas and templates, issuing, HTML rendering, PDF rendering |
| Handwritten answer sheets | `answer_sheet_submissions` | Uploaded answer-sheet links per learner and question set; sends them to the AI service for marking; status RECEIVED → PROCESSING → COMPLETED/FAILED |
| AI question generation | `ai_assessment` | Tracks requests to the AI service to generate question sets; status INITIATED → PROCESSING → COMPLETED/FAILED |
| Telemetry | `telemtry` (sic) | **Disabled** — the endpoint returns success without saving |
| Events | `src/kafka` | Publishes content, assessment and course events |

## Interfaces [Confirmed]

- HTTP on port 3000, prefix `/v1/tracking` — 39 endpoints; 15 exposed through shiksha-middleware ([api-inventory](../api/api-inventory.md))
- Swagger UI at `/api-docs`
- Kafka producer (one topic from `KAFKA_TOPIC`; see [integration-overview](integration-overview.md))

## Not done by this service [Confirmed by absence]

- No login check: no token is read or verified anywhere.
- No check that the `userId` in a request is the caller.
- No knowledge of course structure: it does not ask the content platform how many contents a course has, so it cannot compute "% complete" by itself.
- No Kafka consumption, no scheduled jobs.
