# Workflow: course and unit status

> **Repository:** `tekdi/tracking-microservice` · **Branch:** `main` · **Commit:** `8a4d7d3` · **Documented:** 2026-12-03
>
> **Purpose:** How the service answers 'how far is each learner in this course or unit?' — POST /content/course/status, /content/unit/status and /content/course/inprogress.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

## Course status — `POST /v1/tracking/content/course/status`

`searchStatusCourseTracking()` (`tracking_content.service.ts:579`). Exposed through the front door. Body (no DTO): `userId[]`, `courseId[]`, optional `type`, `fromDate`, `toDate`.

The body's `type` chooses one of three modes **[Confirmed]**:

| `type` | Source | Returns |
|---|---|---|
| *(none)* — default | Content events (`content_tracking` + `content_tracking_details`), one SQL query with aggregation | Per learner and course: number and list of contents **Completed** (has an `END` event) and **In progress** (has only `START`) |
| `dashboard` | `user_course_certificate` + `assessment_tracking` | Per course and learner: course status (`enrolled` is shown as `not_started`), dates, and **number of test attempts** |
| `topperformer` | `user_course_certificate` | Certificates issued to the given learners between `fromDate` and `toDate`, newest first |

```mermaid
flowchart TD
    R["course/status request"] --> T{"type?"}
    T -- none --> E["Count content events per learner and course\nEND = Completed, START only = In progress"]
    T -- dashboard --> D["Course journey status + attempt count"]
    T -- topperformer --> P["Certificates issued in date range"]
```

**Important limitation [Confirmed]:** the default mode never asks the content platform how many contents a course contains, so it returns "4 completed", not "4 of 10". Percentages must be calculated by the app against the course structure.

The default-mode query was rewritten in October 2025 (from 100+ queries per request to one) and depends on seven indexes that were defined in a migration later deleted from the repository — see [indexes-and-constraints](../database/indexes-and-constraints.md) **[Confirmed from Git history]**.

## Unit status — `POST /v1/tracking/content/unit/status`

`searchStatusUnitTracking()` (`:875`): the same Completed / In progress logic for units **[Confirmed]**.

## Courses in progress — `POST /v1/tracking/content/course/inprogress`

`courseInProgress()` (`:1341`): for each `userId` in the body, **one query per learner** returns courses that have a content record without an `END` event, from the 10 most recently updated rows, de-duplicated **[Confirmed]**.

- The query filters by `userId` only — **not by program** (`:1353-1367`) **[Confirmed]**.
- At most 10 rows per learner are considered, so learners with many active contents may see fewer courses than they have **[Inferred]**.

## Tables

Read: `content_tracking`, `content_tracking_details`, `user_course_certificate`, `assessment_tracking`.
