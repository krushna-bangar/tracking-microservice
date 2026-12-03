# Local development guide

> **Repository:** `tekdi/tracking-microservice` · **Branch:** `main` · **Commit:** `8a4d7d3` · **Documented:** 2026-12-03
>
> **Purpose:** Running the tracking-microservice locally.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

| Dependency | Needed for | Local option |
|---|---|---|
| PostgreSQL ×2 | Everything (both connections must succeed at startup) | One local Postgres; point both connections at it |
| Kafka | Events | Leave `KAFKA_ENABLED` unset |
| AI service | Answer sheets, AI question generation | Leave unset; those endpoints then return an error |
| Certificate registry | Certificates | Leave unset unless testing against a non-production registry |
| Chrome | PDF rendering only | Let `npm ci` download it, or skip with `PUPPETEER_SKIP_DOWNLOAD=1` |
| Front door | Not needed when calling the service directly | Call `http://localhost:3000/v1/tracking/...` with a `tenantid` header |

Port clash: user-microservice and attendance-microservice also use **3000**; run one of them in Docker with another host port **[Inferred]**.

Debugging: `npm run start:debug`; logs go to the console and to `error.log` / `combined.log`.

Safety: never point a local instance at a shared database or the production certificate registry — issuing a certificate is a real, signed action.
