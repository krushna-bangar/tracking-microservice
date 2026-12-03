# Build and deployment

> **Repository:** `tekdi/tracking-microservice` · **Branch:** `main` · **Commit:** `8a4d7d3` · **Documented:** 2026-12-03
>
> **Purpose:** How the tracking-microservice is built and deployed, from the CI/CD and infrastructure files in the repository.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

## Pipelines [Confirmed]

| Workflow | Trigger | What it does | File |
|---|---|---|---|
| "Tracking-Management-Service Deployment on Pratham-dev in OU" | Push to **`AI-assessment`** | SSH to the dev host, `cd` to the target folder, run `./deploy.sh` | `.github/workflows/dev-deployment.yaml` |
| "Tag-based Image Build for QA and PROD" | Tag `v*`, or manual (environment, branch or tag, image tag) | Build the Docker image and push to AWS ECR | `.github/workflows/build.yaml` |
| "TRACKING-TAG-BASED-DEPLOYMENT" | Manual (`qa` / `prod`, tag) | Write secret env content to `manifest/configmap.yaml`, set the image tag, `kubectl apply` to `microservices` (prod) or `microservices-qa`, then **delete the running pods** | `.github/workflows/qa-prod-deployment.yaml` |

```mermaid
flowchart LR
    A[Push to AI-assessment] --> DEV["SSH to dev host\n./deploy.sh"]
    T[Tag v* or manual] --> B[Docker build] --> ECR[(AWS ECR)]
    M["Manual: qa/prod + tag"] --> K["kubectl apply\nthen delete pods"]
    ECR --> K
```

## Observations

- **Dev runs `AI-assessment`, not `main` [Confirmed].** Merges to `main` reach dev only if `AI-assessment` is updated too; today it is 5 commits behind `main` (already merged into `main`). Q-TRK-09.
- **Restart by deleting pods [Confirmed].** With one replica and no readiness probe, every QA/prod deploy has a short outage, and in-flight requests and unsent Kafka events are lost **[Inferred]**.
- **No quality gate:** no workflow runs build, lint or tests.
- `deploy.sh` is on the server, not in the repository **[Needs confirmation]**.
- As in the other services, the decoded environment file is written to `manifest/configmap.yaml` while the Deployment reads a **Secret** (`tracking-service-config`); which kind of object is created is **[Needs confirmation]**.

## Docker image [Confirmed]

Single stage on `node:22.23.4-slim`:
1. installs system libraries for Chrome and **Indian-language fonts** (Devanagari and other Indic scripts) for certificate PDFs;
2. copies the whole repository, then `npm i typeorm`, `npm i cache-manager`, `npm i --legacy-peer-deps`;
3. `npx puppeteer browsers install chrome`;
4. `EXPOSE 3000`, `CMD ["npm", "start"]` (= `nest start`, compiles at start-up instead of running the built `dist/`).

Gaps: no build step (`npm run build` is never run), dev dependencies included, runs as root, no `.dockerignore`, `npm i` (not `npm ci`) so versions can drift from the lock file.
