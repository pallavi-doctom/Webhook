# Automated Code Review Reporter — Architecture

## 1. System Diagram

```
GitHub repo (Python)
      │  push
      ▼
GitHub webhook ──POST──▶ webhook-receiver :8080
                              │
                              │ verifies HMAC-SHA256 signature
                              │ parses payload → AnalysisJob
                              ▼
                        RabbitMQ: analysis-queue
                         (durable, max 3 retries)
                              │
                              │ retries exhausted
                              ▼                    ┌─────────────────────────┐
                    analysis-dead-letter-queue      │  analysis-worker :8081  │
                                                     │  (JVM + Python runtime) │
                              ┌──────────────────────┤ consumes AnalysisJob    │
                              │                      └───────────┬─────────────┘
                              │                                  │
                              │                    fetches files + diff via GitHub API
                              │                    runs pylint / bandit / radon
                              │                    filters issues to changed lines
                              │                                  │
                              │                                  ▼ HTTP POST AnalysisResult
                              │                      ┌─────────────────────────┐
                              │                      │ reporter-dashboard :8082│
                              │                      ├─────────────────────────┤
                              │                      │ persists → MySQL        │
                              │                      │ posts GitHub comment    │
                              │                      │ serves /api/dashboard/* │
                              │                      └───────────┬─────────────┘
                                                                  │ REST (JSON)
                                                                  ▼
                                                     ┌─────────────────────────┐
                                                     │   React frontend (SPA)  │
                                                     │   dashboard UI          │
                                                     └─────────────────────────┘
```

## 2. Service Responsibilities

### webhook-receiver (port 8080)
Owns: signature verification, payload parsing, job publishing.
Does not own: analysis logic, persistence, GitHub commenting.
Verifies the `X-Hub-Signature-256` header with a timing-safe HMAC-SHA256 comparison, extracts repo name / commit SHA / modified files / delivery ID from the push payload, and publishes an `AnalysisJob` to `analysis-queue`. Stateless — holds no data of its own.

### analysis-worker (port 8081)
Owns: fetching content, running analysis tools, diff filtering.
Does not own: persistence, GitHub commenting, dashboard data.
The only polyglot service — runs a JVM to orchestrate `pylint`, `bandit`, and `radon` as Python subprocesses. On job pickup: checks the in-memory duplicate cache, filters to Python files only, fetches file content and the commit diff from the GitHub API, writes temp files, runs all three tools, filters each tool's findings down to lines actually changed in the diff, merges the result, and POSTs it to the reporter. Temp files are cleaned up unconditionally (success or failure). On any failure (tool crash, GitHub API error) the exception propagates so the message is nacked and RabbitMQ retries it — the worker never swallows a failure silently.

### reporter-dashboard (port 8082)
Owns: persistence, GitHub commenting, dashboard API.
Does not own: analysis logic.
Receives `AnalysisResult` over HTTP, persists it (idempotently — a duplicate `(repo, commit)` returns the existing record instead of writing a second one), *then* posts the formatted Markdown comment to the GitHub commit — persistence happens first so data survives even if the GitHub call fails. Also serves the four dashboard REST endpoints consumed by the frontend.

### React frontend
Owns: presentation only. A read-only SPA that calls the reporter-dashboard's REST API (trends, worst files, recent runs, top rules) and renders them with `recharts`. Holds no business logic.

## 3. Data Contracts

These two shapes cross service boundaries and must stay structurally identical on both sides of the boundary, since there's no shared library between the services.

**`AnalysisJob`** (webhook-receiver → analysis-worker, via queue)
`repoName`, `commitSha`, `modifiedFiles: List<String>`, `jobId: UUID`, `webhookDeliveryId` (used for delivery-level duplicate tracking).

**`AnalysisResult`** (analysis-worker → reporter-dashboard, via HTTP)
`repoName`, `commitSha`, `qualityIssues: List<Issue>`, `securityIssues: List<Issue>`, `complexityIssues: List<Issue>`.

**`Issue`**
`lineNumber`, `message`, `severity`, `tool` (`pylint`/`bandit`/`radon`), `ruleId`.

## 4. Messaging

- **`analysis-queue`** — durable, dead-letter exchange configured, `x-delivery-limit=3`.
- **`analysis-dead-letter-queue`** — destination for jobs that exceed the retry limit; nothing is silently dropped.
- **Ack semantics** — Spring AMQP acks automatically on successful listener return, nacks on any thrown exception, which triggers RabbitMQ's built-in requeue-then-dead-letter behavior. The worker code never manually acks/nacks.

## 5. Data Model

Three MySQL tables, all created via Flyway migrations:

- **`analysis_runs`** — one row per analysed commit. `UNIQUE(repo_name, commit_sha)` — this is the durable duplicate guard.
- **`issues`** — one row per finding, FK to `analysis_runs`, indexed on `run_id`, `file_path`, `issue_type`.
- **`file_stats`** — pre-aggregated per-file counts per run, FK to `analysis_runs`, indexed on `run_id`, `file_path` — exists purely so dashboard queries (worst-files, trends) don't have to aggregate `issues` on every request.

**Duplicate protection has two independent layers by design**: the worker's in-memory cache (`ProcessedCommitCache`) gives a fast early-exit within one running worker process, while the database's unique constraint is what actually prevents a duplicate row from ever being written — it's the only guard that holds across worker restarts or multiple worker instances.

## 6. External Integrations

- **GitHub Contents API** — `GET /repos/{repo}/contents/{path}?ref={sha}` — fetches file content (Base64-encoded, decoded by the worker).
- **GitHub Commit API (diff)** — `GET /repos/{repo}/commits/{sha}` with `Accept: application/vnd.github.diff` — fetches the unified diff used for changed-line filtering.
- **GitHub Commit Comments API** — `POST /repos/{repo}/commits/{sha}/comments` — used by the reporter to post results.
- **Auth** — a GitHub Personal Access Token (repo scope), passed as `Authorization: Bearer` on every GitHub API call. Stored as an environment variable, never committed.
- **Webhook verification** — HMAC-SHA256 over the raw request body using a shared secret configured on both the GitHub webhook and the receiver.

## 7. Deployment Topology

- One container per service (three Spring Boot images + one nginx-served React build), plus RabbitMQ and MySQL as separate containers/pods.
- **Images are always tagged with the commit SHA**; `:latest` is a convenience alias only and is never referenced by a Kubernetes manifest.
- **Kubernetes Deployments** — each with `readinessProbe` and `livenessProbe` against `/actuator/health` (frontend uses `/`). Kubernetes only routes traffic to pods passing readiness, and restarts pods failing liveness.
- **Services** — `webhook-receiver` and the frontend are exposed via `NodePort` (external reachability needed for the webhook and for viewing the dashboard); `analysis-worker` and `reporter-dashboard` are `ClusterIP` (internal-only).
- **Config split** — non-sensitive values (hosts, URLs) in a `ConfigMap`; credentials (DB password, RabbitMQ password, GitHub PAT, webhook secret) in a `Secret`. Kubernetes Secrets are base64-encoded in etcd, not encrypted-at-rest by default — adequate for this project's scope, not a substitute for a real secrets manager.

## 8. Observability & Recovery

- All three Spring Boot services expose `/actuator/health` (used by K8s probes) and `/actuator/prometheus` (scraped by an in-cluster Prometheus).
- **Alert rule** — HTTP 5xx rate > 5% sustained for 2 minutes fires `HighErrorRate`.
- **Rollback watcher** — a script polling Prometheus's alerts API every 30 seconds; on `HighErrorRate` firing, it runs `kubectl rollout undo` against the affected deployment and logs the action. This closes the loop: metrics → alerting → automated recovery. It's a demonstration of the pattern, not a replacement for a tool like Argo Rollouts or Flagger.

## 9. CI/CD Pipeline Shape

1. **CI** (every push/PR) — three parallel Maven test jobs, one per Spring Boot service. Pipeline fails if any fails.
2. **CD** (push to `main`, gated on CI passing) — builds all four images, tags each with the commit SHA (and `latest` as an alias), pushes both tags to the registry.
3. **SBOM + signing** — Syft generates an SPDX-JSON SBOM per image (uploaded as a pipeline artifact); cosign signs each pushed image using GitHub Actions OIDC keyless signing (no key management required).
4. **Deploy + verify** — `kubectl set image` against a genuinely reachable cluster (not the local Minikube — GitHub-hosted runners can't reach a laptop), then `kubectl rollout status` (pipeline fails on timeout), then a smoke-test `curl` against `/actuator/health`.

The two Kubernetes "proofs" are deliberately kept separate rather than faked into one: **Track 1** (local Minikube) demonstrates deployment, probes, signing, observability, and rollback, fully offline. **Track 2** (GitHub Actions) demonstrates the automated pipeline itself — test, build, sign, push, deploy, verify — against whatever small reachable cluster is chosen at implementation time. Only the `KUBECONFIG` secret changes between candidate clusters; the deploy step's logic is written once.
