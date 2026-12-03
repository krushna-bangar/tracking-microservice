# Workflow: content progress tracking

> **Repository:** `tekdi/tracking-microservice` · **Branch:** `main` · **Commit:** `8a4d7d3` · **Documented:** 2026-12-03
>
> **Purpose:** How a learner's activity on a piece of content is recorded — POST /v1/tracking/content/create — and how it is read back.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

## Entry point

`POST /v1/tracking/content/create` → `TrackingContentController` → `TrackingContentService.createContentTracking()` (`src/modules/tracking_content/tracking_content.service.ts:162`). Exposed through the front door **[Confirmed]**.

## Request (from `CreateContentTrackingDto`)

`userId` (UUID), `courseId`, `unitId`, `contentId`, `contentType`, `contentMime`, optional `resumeData`, and `detailsObject`: a list of activity events, each with `eid` (event name) and `edata` (event data: duration, mode, page, summary with progress…).

## Sequence

```mermaid
sequenceDiagram
    autonumber
    participant App
    participant S as TrackingContentService
    participant DB as PostgreSQL
    participant K as Kafka
    App->>S: POST /content/create (tenantid, body)
    S->>S: validate keys and userId format
    S->>DB: find content_tracking for user + content + course + unit + tenant
    alt found
        S->>DB: correct contentType / contentMime if needed
    else not found
        S->>DB: insert content_tracking
    end
    opt detailsObject contains a PROGRESS event
        S->>DB: UPDATE resumeData (from edata.resumeData, else 0)
    end
    loop each event except PROGRESS
        S->>DB: insert content_tracking_details (eid, edata, duration, mode, page, progress)
    end
    S-->>App: 201
    S-)K: CONTENT_TRACKING_CREATED
```

## Rules found in code [Confirmed]

| Rule | Evidence |
|---|---|
| One parent row per **learner + content + unit + course + program**; later reports add events to it | `:227-238` |
| `PROGRESS` events are **not stored** as detail rows; they only update the resume point | `:270-290`, `:304` |
| Every other event (`START`, `END`, …) is stored as its own detail row, so events accumulate over time | `:295-325` |
| A content counts as **Completed** once any `END` event exists, **In progress** once a `START` exists | course-status SQL `:758-767` |
| The learner is the `userId` in the body | DTO |

## Reading back

| Endpoint | Returns |
|---|---|
| `GET /content/read/:contentTrackingId` | One record with its events — **cached in memory** per `id + tenant` for `TTL` |
| `POST /content/list` | Paged list (`pageSize` default 200, no maximum) with filters |
| `POST /content/search` | Records for one learner + content + course + unit |
| `POST /content/search/status` | Latest status per learner for lists of courses/units/contents — builds part of its SQL by string concatenation (TD-TRK-02) |
| `DELETE /content/delete/:id` | Deletes the record and its events (hard delete); publishes `CONTENT_TRACKING_DELETED` |

## Failure paths and risks

- Parent row and events are saved without a transaction; a failure part-way leaves a parent with partial events **[Inferred]**.
- Two first reports for the same content at the same moment can create two parent rows **[Inferred]**.
- Delete looks up by ID only (no program check) and does not clear the read cache **[Confirmed]**.

## Tables

`content_tracking`, `content_tracking_details`.
