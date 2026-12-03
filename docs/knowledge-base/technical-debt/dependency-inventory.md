# Dependency inventory

> **Repository:** `tekdi/tracking-microservice` · **Branch:** `main` · **Commit:** `8a4d7d3` · **Documented:** 2026-12-03
>
> **Purpose:** Direct dependencies, their use in code, and npm audit results against the committed lock file.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

## Method

Versions from `package.json` (resolved versions from `package-lock.json`); use = imports found in `src/`; advisories from `npm audit --package-lock-only --omit=dev` on 2026-12-03 at commit `8a4d7d3`. Advisories are not proof of exploitability.

## Runtime dependencies

| Package | Declared (resolved) | Used for | Notes |
|---|---|---|---|
| `@nestjs/common`, `core`, `platform-express` | ^10.0.0 (core 10.4.19) | Framework | NestJS 11 is current |
| `@nestjs/config` | ^3.2.2 | Settings | |
| `@nestjs/typeorm`, `typeorm` | ^10.0.2, ^0.3.20 | Database | typeorm advisories |
| `pg` | ^8.11.3 | PostgreSQL driver | |
| `@nestjs/swagger` | ^7.3.1 | API docs | transitive advisories |
| `@nestjs/cache-manager`, `cache-manager`, `cache-manager-memory-store` | ^2.2.2, ^5.5.2, ^1.1.0 | Read cache | |
| `kafkajs` | ^2.2.4 | Events | |
| `axios` | ^1.6.8 (1.10.0) | AI service, registry, front door | advisories in resolved version |
| `puppeteer` | ^24.4.0 (24.10.2) | Certificate PDFs (headless Chrome) | flagged by audit (transitive `basic-ftp`) |
| `class-validator`, `class-transformer` | | DTO validation | |
| `winston` | ^3.13.0 | Logging | |
| `rxjs`, `reflect-metadata` | | Framework | |
| `uuid` | **not declared** | Response ids | Resolves only as a transitive dependency |
| `@nestjs/mapped-types` | **not declared** | DTO helpers | Resolves only transitively |

## Audit summary (production dependencies)

| Severity | Count |
|---|---|
| Critical | 4 (`basic-ftp`, `cross-spawn`, `form-data`, `proxy-addr` — all transitive) |
| High | 24 |
| Moderate | 10 |
| Low | 1 |
| **Total** | **39** |

Direct dependencies flagged: `@nestjs/cache-manager`, `@nestjs/common`, `@nestjs/config`, `@nestjs/core`, `@nestjs/platform-express`, `@nestjs/swagger`, `@nestjs/typeorm`, `axios`, `puppeteer`, `typeorm`. Re-run `npm audit` before acting.

## Development dependencies of note

ESLint 8.57 (end of life — `npm ci` warns), Jest and TypeScript per `package.json`.
