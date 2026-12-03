# Docker and local infrastructure

> **Repository:** `tekdi/tracking-microservice` · **Branch:** `main` · **Commit:** `8a4d7d3` · **Documented:** 2026-12-03
>
> **Purpose:** Runtime configuration from the Dockerfile and Kubernetes manifest, and the infrastructure needed locally.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

## Kubernetes (`manifest/tracking-service.yaml`) [Confirmed]

| Item | Value |
|---|---|
| Deployment / label | `trackingmanagement` / `app: trackingmanagement` |
| Replicas | 1 |
| Container | `tracking-service`, image `${ECR_REPOSITORY}:${IMAGE_TAG}`, port 3000 |
| Configuration | `envFrom.secretRef: tracking-service-config` |
| Service | `ClusterIP` `trackingmanagement`, port 3000 (inside the cluster only) |
| Probes | **None** (the app has no health endpoint) |
| Resources | **None** (`resources: {}`) — notable because the service runs a headless Chrome for PDFs |

## Things running inside the process

| Work | Mechanism | Note |
|---|---|---|
| Headless Chrome | One shared browser, launched on first PDF request, closed on shutdown (`certificate.service.ts:32-125`) | Memory-heavy; no limits set |
| In-memory cache | `CacheModule` with a memory store | Per pod; cleared on restart |
| Kafka publishing | After each write, not awaited by the response | Lost on crash or pod deletion |

No scheduled jobs, no queues.

## Local infrastructure

No Docker Compose file. See [developer-guide/local-development.md](../developer-guide/local-development.md): one local PostgreSQL for both connections is enough; Kafka, AI service and certificate registry are optional.
