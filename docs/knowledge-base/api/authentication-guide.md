# Authentication guide (API consumers)

> **Repository:** `tekdi/tracking-microservice` · **Branch:** `main` · **Commit:** `8a4d7d3` · **Documented:** 2026-12-03
>
> **Purpose:** What credentials and headers tracking-microservice endpoints need, directly and through the front door. Contains no secrets.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

## Through the front door (normal app traffic)

Apps call the 15 exposed endpoints on the **shiksha-middleware** host with the same `/v1/tracking/...` paths:

```http
POST /v1/tracking/content/create
Authorization: Bearer <access_token>     # required by the front door
tenantid: <tenant UUID>                    # required by the front door and by this service
Content-Type: application/json
```

Get the access token from user-microservice (`POST /user/v1/auth/login`) or the Keycloak realm, using test accounts only.

## Directly (inside the network)

| Header | Needed by |
|---|---|
| `tenantid` (or `tenantId` / `x-tenant-id`) | The 22 endpoints with `TenantGuard` (content, assessment, course journey) |
| `Authorization` | **Not checked by this service** |

The learner is identified **only** by `userId` in the request body — make sure it is the intended learner; nothing else checks it.

## Postman

Import `postman/tracking-microservice.postman_collection.json` and set `baseUrl`, `tenantId` and (for front-door use) `accessToken` locally. Each request's description says whether the front door exposes it.
