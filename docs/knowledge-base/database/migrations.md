# Migrations

> **Repository:** `tekdi/tracking-microservice` · **Branch:** `main` · **Commit:** `8a4d7d3` · **Documented:** 2026-12-03
>
> **Purpose:** Schema migration files and how the schema is managed for the tracking-microservice.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

## Current state [Confirmed]

- **No migrations folder** in `main` at commit `8a4d7d3`.
- No TypeORM DataSource, no migration scripts in `package.json`, `synchronize` off, no CI step that changes the schema.

So the schema is created and changed outside this repository **[Needs confirmation: how]**.

## History

| Commit | Date | Change |
|---|---|---|
| `c38f23e` | 2025-10-10 | Added `migrations/add_performance_indexes.sql` and `rollback_performance_indexes.sql` (7 indexes — see [indexes-and-constraints](indexes-and-constraints.md)) |
| `a7f0b0d` | 2025-10-27 | Deleted both files (commit titled "Answer Sheet Submissions - Parent ID Feature Specification") |

Schema changes since then (for example `answersheet_submissions.parent_id`, `assessment_tracking.evaluatedBy`) are visible only as entity changes in `git log -p src/**/entities` **[Confirmed]**.

> Do not run migrations as part of documentation work (brief §2).
