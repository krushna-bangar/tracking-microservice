# tracking-microservice — service README

> **Repository:** `tekdi/tracking-microservice` · **Branch:** `main` · **Commit:** `8a4d7d3` · **Documented:** 2026-12-03
>
> **Purpose:** Entry page: what the service is, how to run it, and where each kind of documentation lives.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

## In one paragraph

A NestJS 10 service (port 3000, prefix `/v1/tracking`) that records each learner's content progress, test attempts and per-question scores, and course journey (enrolled → completed → certificate issued); issues verifiable certificates through an external registry and renders them as PDFs; and manages AI marking of handwritten answer sheets and AI question generation. It publishes progress, score and course events to Kafka for shiksha-reports **[Confirmed]**.

## Quick facts

| | |
|---|---|
| Repository / branch | `tekdi/tracking-microservice` / `main` (dev deploys from `AI-assessment`) |
| Run locally | `npm ci` → `.env` → `npm run start:dev` |
| API docs | Swagger `/api-docs`; [api-inventory](../../api/api-inventory.md) |
| Postman | [postman/tracking-microservice.postman_collection.json](../../postman/tracking-microservice.postman_collection.json) |
| Exposed to apps | 15 of 39 endpoints, through shiksha-middleware |
| Health | No health endpoint; `GET /v1/tracking` returns "Hello World!" |

## Documentation map

| Need | Document |
|---|---|
| Setup | [setup.md](setup.md), [local-development](../../developer-guide/local-development.md) |
| Settings | [configuration.md](configuration.md) |
| Problems | [troubleshooting.md](troubleshooting.md), [production troubleshooting](../../production-support/troubleshooting-guide.md) |
| How it works | [system-overview](../../architecture/system-overview.md), [feature-to-code-mapping](../../business-logic/feature-to-code-mapping.md) |
| Data | [data-dictionary](../../database/data-dictionary.md), [er-diagram](../../database/er-diagram.md) |
| Risks and questions | [technical-debt-register](../../technical-debt/technical-debt-register.md), [open-questions](../../open-questions.md) |
