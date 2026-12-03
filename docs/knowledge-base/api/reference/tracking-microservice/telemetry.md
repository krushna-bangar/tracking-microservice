# API reference — telemetry

> **Repository:** `tekdi/tracking-microservice` · **Branch:** `main` · **Commit:** `8a4d7d3` · **Documented:** 2026-12-03
>
> **Purpose:** Endpoint reference for the `telemetry` module, generated from controller and DTO source with the TypeScript compiler API. Response payloads are not documented beyond what the code shows; see [error-handling.md](../../error-handling.md).
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

## `POST /v1/tracking/telemetry`

- **Handler:** `TelemetryController.addEventLog()` — [`src/modules/telemtry/telemetry.controller.ts:15`](https://github.com/tekdi/tracking-microservice/blob/8a4d7d3/src/modules/telemtry/telemetry.controller.ts#L15)
- **Authentication in this service:** none — no token is read or verified **[Confirmed]**.
- **Program header:** **not required** — no `TenantGuard` on this handler **[Confirmed]**
- **Reachable through shiksha-middleware (`main`):** **no** — not on the front door's approved list; only callers inside the network can reach it **[Confirmed]**
- **Delegates to:** _none (handler answers directly)_
- **Response body:** payload shape needs verification against a running environment.

**Request body**

Typed `Partial<Telemetry>` — no DTO class, so **no validation rules apply** to this body **[Confirmed]**.

