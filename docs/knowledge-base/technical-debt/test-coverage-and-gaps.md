# Test coverage and gaps

> **Repository:** `tekdi/tracking-microservice` · **Branch:** `main` · **Commit:** `8a4d7d3` · **Documented:** 2026-12-03
>
> **Purpose:** Existing automated tests and the highest-value gaps.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

## Existing tests (run on 2026-12-03) [Confirmed]

| File | Tests | Result |
|---|---|---|
| `src/common/logger/logger.service.spec.ts` | 1 ("should be defined") | Pass |
| `test/app.e2e-spec.ts` | Nest starter e2e test | Not run (boots the full app; needs both databases) |

`npm ci` and `nest build` also succeed. **No business rule has a test.**

## Gaps (recommended order)

| Priority | Area | Suggested tests |
|---|---|---|
| 1 | Status-search SQL (TD-TRK-02) | Hostile `courseId` values are treated as data, not SQL |
| 2 | Learner identity and program scoping (TD-TRK-01, 03) | Writes and deletes for another learner or program are rejected (after fixes) |
| 3 | Assessment rules | Evaluator defaults; Manual overwrite; one-attempt rule for stand-alone tests; repeat-attempt list |
| 4 | Content progress | First report creates a parent; later reports add events; PROGRESS updates resume point only |
| 5 | Course status | END = Completed, START only = In progress; dashboard `enrolled` → `not_started` |
| 6 | Course journey | enrolled → completed → viewCertificate; duplicate enrolment returns 200 |
| 7 | Kafka payloads | One snapshot per event type, including topic selection |
| 8 | Cache | Read after delete returns 404 (after fix) |
