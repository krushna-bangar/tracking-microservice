# API reference — app

> **Repository:** `tekdi/tracking-microservice` · **Branch:** `main` · **Commit:** `8a4d7d3` · **Documented:** 2026-12-03
>
> **Purpose:** Endpoint reference for the `app` module, generated from controller and DTO source with the TypeScript compiler API. Response payloads are not documented beyond what the code shows; see [error-handling.md](../../error-handling.md).
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

## `GET /v1/tracking`

- **Handler:** `AppController.getHello()` — [`src/app.controller.ts:8`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/app.controller.ts#L8)
- **Authentication in this service:** none — no token is read or verified **[Confirmed]**.
- **Program header:** **not required** — no `TenantGuard` on this handler **[Confirmed]**
- **Reachable through shiksha-middleware (`main`):** **no** — not on the front door's approved list; only callers inside the network can reach it **[Confirmed]**
- **Delegates to:** `appService.getHello()`
- **Response body:** payload shape needs verification against a running environment.

