# Setup — tracking-microservice

> **Repository:** `tekdi/tracking-microservice` · **Branch:** `main` · **Commit:** `8a4d7d3` · **Documented:** 2026-12-03
>
> **Purpose:** Local setup from the repository files, with verified steps marked.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

> **Verification status:** on 2026-12-03, in an isolated environment at commit `8a4d7d3`: `npm ci` (with the Chrome download skipped), `nest build` and `npm test` all **succeeded** **[Confirmed]**. Running the service against a database was not done; steps 4–6 are **[Inferred — unverified]**.

## Prerequisites

| Tool | Version | Evidence |
|---|---|---|
| Node.js | 22 (`node:22.23.4-slim` in `Dockerfile`) | not pinned in `package.json` |
| PostgreSQL | not specified; two connections needed (can be the same local database) | `database.module.ts` |
| Chrome / Chromium | Only for certificate PDF rendering; puppeteer downloads its own Chrome during `npm ci` unless skipped | `Dockerfile` |
| Kafka, AI service, certificate registry | Optional | — |

## Steps

1. Clone and use `main`:
   ```bash
   git clone https://github.com/tekdi/tracking-microservice.git
   cd tracking-microservice
   ```
2. Install. Skip the Chrome download if you don't need certificate PDFs:
   ```bash
   PUPPETEER_SKIP_DOWNLOAD=1 npm ci        # [Confirmed — succeeds]
   ```
   The `Dockerfile` instead runs `npm i --legacy-peer-deps` plus separate installs of `typeorm` and `cache-manager`; `npm ci` worked without those.
3. Build: `npm run build` **[Confirmed — succeeds]**
4. Create `.env` with the database variables ([configuration.md](configuration.md)), both `POSTGRES_*` and `TELEMETRY_POSTGRES_*`.
5. Create the schema. There are **no migrations**; ask the team for a schema-only dump of a non-production database, including the 7 performance indexes ([indexes-and-constraints](../../database/indexes-and-constraints.md)).
6. `npm run start:dev` → `http://localhost:3000/api-docs`.

## Commands

| Command | Notes |
|---|---|
| `npm run build` | `nest build` |
| `npm run start:dev` / `start:debug` | Watch / inspector |
| `npm run start:prod` | `node dist/main` |
| `npm test` | 1 test (logger is defined) — passes |
| `npm run test:e2e` | Nest starter e2e test; boots the whole app, so needs databases **[Inferred]** |
| `npm run lint` | ESLint **with `--fix`** (modifies files) |

## Docker

```bash
docker build -t tracking-microservice .
docker run --env-file .env -p 3000:3000 tracking-microservice
```

Single-stage image on `node:22.23.4-slim` with the system libraries Chrome needs and Indian-language fonts (Devanagari and other Indic fonts, for certificates); starts with `npm start` (= `nest start`, which compiles at start-up) **[Confirmed]**.
