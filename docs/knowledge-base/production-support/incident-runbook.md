# Incident runbook

> **Repository:** `tekdi/tracking-microservice` · **Branch:** `main` · **Commit:** `8a4d7d3` · **Documented:** 2026-12-03
>
> **Purpose:** First response for tracking-microservice incidents. Contacts and SLAs must be added by the team.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

## 1. Triage

1. **Scope:** content progress, test results, course status, certificates, or AI marking?
2. **Pods:** `kubectl get pods -n microservices -l app=trackingmanagement` (prod) or `-n microservices-qa`; `kubectl logs <pod>`.
3. **Recent deploys:** last `TRACKING-TAG-BASED-DEPLOYMENT` run (tag) and pushes to `AI-assessment` (dev).
4. **Dependencies:** PostgreSQL (both connections), Kafka, AI service, certificate registry, front door.

## 2. Common incidents

| Incident | Action | Rollback |
|---|---|---|
| Bad release | Re-run the EKS deploy with the previous tag | Previous image |
| Main or telemetry DB unreachable | App fails at startup if either connection fails | Fix connectivity, or temporarily point telemetry at a reachable DB (owner approval) |
| Kafka outage | API keeps working; events lost; reports drift | Record the window for reconciliation |
| AI service outage | Answer sheets stay `RECEIVED`; question generation fails | Re-submission after recovery replaces the existing submission |
| Certificate registry outage | Issue fails; course rows stay `completed` | Re-issue after recovery |
| Wrong scores written for a learner | Identify via read-only queries; correction needs owner approval and a reports re-sync (updates are not announced) | — |

## 3. Do not

- Call `/certificate/issue` to "test" in production — it issues a real signed certificate.
- Call `/assessment/update/:id` to fix data — it overwrites any column and reports are not told.
- Delete content or assessment records by id without confirming the program — deletes ignore it.

## 4. To be completed by the team [Needs confirmation]

On-call contacts, escalation, SLAs, dashboards, log locations, backup/restore, AI service and registry owners.
