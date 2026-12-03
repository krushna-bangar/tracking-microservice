# Production troubleshooting guide

> **Repository:** `tekdi/tracking-microservice` · **Branch:** `main` · **Commit:** `8a4d7d3` · **Documented:** 2026-12-03
>
> **Purpose:** Safe, read-only diagnosis steps for common tracking-microservice symptoms.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

> Diagnosis only. Do not call write, delete or certificate endpoints in production without the owner's approval. Steps are **[Inferred — not validated in production]**.

| Symptom | Possible causes | Safe checks |
|---|---|---|
| Course progress empty for everyone | Database down, or app not started (telemetry DB unreachable at startup) | Pod logs; no health endpoint |
| Course status very slow | Performance indexes missing (Q-TRK-05); large `userId` lists | Read-only: list indexes on `content_tracking`, `content_tracking_details` |
| Learner shows the same content twice | Duplicate parent rows from concurrent first reports | Read-only `GROUP BY "userId","contentId","courseId","unitId","tenantId" HAVING count(*) > 1` |
| A teacher's mark replaced an online attempt | Manual overwrite matches any existing record (Q-TRK-06) | Compare `evaluatedBy` history in logs |
| "Assessment already exist" for a test that should allow retries | Content id not in `multi-attempt-assessments.json` | Check the file in the deployed version |
| Test scores missing in reports | `KAFKA_TOPIC` ≠ `tracking-topic`, Kafka disabled, or the score was updated/deleted (never announced) | Startup logs; topic setting |
| Deleted record still shown | Read cache not cleared on delete | Wait for `TTL` or restart the pod |
| Answer sheets stuck in `RECEIVED` | AI service not called (evaluation type not `ai`), AI call failed, or AI never reported back | Logs around `callExternalAiApiForEvaluation`; AI service logs |
| Certificate PDF fails or pod restarts during PDF | Chrome launch failure or memory pressure (no resource limits) | Pod events, logs from `CertificateService` |
| Short outage after every QA/prod deploy | Deploy deletes the single pod | Expected with the current workflow |
