# Automated Code Review Reporter — Tasks

Status markers: `[ ]` not started · `[~]` in progress · `[x]` done.
When a task is completed, mark it here **and** log it in `memory.md` referencing its task ID.
"Done" means the task's outputs exist **and** its unit's checkpoint passes — not just that code was written.

---

## PHASE 1: SKELETON

Build the full pipe end-to-end. Three backend services running, queue working, GitHub comment posting — all with dummy data.

### Unit 1.1 — Environment Setup

- [x] **T-1.1.1 — Install core dependencies**
  Install and verify all required tools on the developer machine.
  - Inputs: developer machine with internet access
  - Outputs: Java 17, Maven, Docker Desktop, Python 3, pip, ngrok — installed and verified
  - Classes/Functions: `java -version`, `mvn -version`, `docker --version`, `python3 --version`, `ngrok version`

- [x] **T-1.1.2 — Create GitHub test repository**
  Create a dedicated Python test repository the bot will watch, separate from the bot's own codebase, with at least one Python file.
  - Inputs: GitHub account
  - Outputs: public test repo (e.g. `code-review-test-repo`) with at least one Python file committed
  - Classes/Functions: `test-repo/sample.py` — initial file with deliberate issues for testing

- [x] **T-1.1.3 — Generate GitHub Personal Access Token**
  Generate a PAT with repo scope so the system can call the GitHub API.
  - Inputs: GitHub account → Settings → Developer Settings → Personal Access Tokens
  - Outputs: PAT stored securely in a local `.env` file, never committed
  - Classes/Functions: `GITHUB_TOKEN=ghp_xxx` env variable

**✓ Checkpoint 1.1** — Java, Maven, Docker, Python, ngrok all respond to version commands. Test repo exists with a Python file. PAT stored in `.env`.

### Unit 1.2 — Spring Boot Project Scaffolding

- [x] **T-1.2.1 — Scaffold webhook-receiver project**
  - Inputs: start.spring.io with Spring Web, Spring AMQP
  - Outputs: `webhook-receiver/` with `pom.xml`, main class, `application.properties`
  - Classes/Functions: `WebhookReceiverApplication.java`

- [x] **T-1.2.2 — Scaffold analysis-worker project**
  - Inputs: start.spring.io with Spring AMQP
  - Outputs: `analysis-worker/` with `pom.xml`, main class, `application.properties`
  - Classes/Functions: `AnalysisWorkerApplication.java`

- [x] **T-1.2.3 — Scaffold reporter-dashboard project**
  - Inputs: start.spring.io with Spring Web, Spring AMQP, Spring Data JPA, MySQL Driver
  - Outputs: `reporter-dashboard/` with `pom.xml`, main class, `application.properties`
  - Classes/Functions: `ReporterDashboardApplication.java`

- [x] **T-1.2.4 — Scaffold React frontend project**
  - Inputs: Node.js 20.19+ (or 22.12+) and npm installed; project located at `C:\dev\Webhook` (outside OneDrive)
  - Outputs: `dashboard/` with a Vite + React 18 scaffold running at `localhost:3000` (port set explicitly in `vite.config.js`; Vite's default is 5173)
  - Classes/Functions: `npm create vite@latest dashboard -- --template react`, `npm install react@18 react-dom@18` (the template installs React 19 by default), `vite.config.js` (`server: { port: 3000 }`), `src/App.jsx`, `npm run dev`

**✓ Checkpoint 1.2** — All three Spring Boot projects and the React app (`npm run dev`) open without errors; each Spring Boot main class produces a startup banner and exits cleanly.

### Unit 1.3 — Infrastructure: RabbitMQ and MySQL via Docker

- [x] **T-1.3.1 — Run RabbitMQ container**
  - Inputs: Docker Desktop running
  - Outputs: RabbitMQ at `localhost:5672` (AMQP), management UI at `localhost:15672`
  - Classes/Functions: `docker run -d --name rabbitmq -p 5672:5672 -p 15672:15672 rabbitmq:3-management` (ports must be mapped explicitly; `--name` so it can be restarted with `docker start rabbitmq` instead of creating duplicates)

- [x] **T-1.3.2 — Verify RabbitMQ management UI**
  - Inputs: RabbitMQ container running
  - Outputs: dashboard visible at `localhost:15672`, login guest/guest
  - Classes/Functions: confirm Connections and Queues tabs visible

- [x] **T-1.3.3 — Run MySQL container**
  - Inputs: Docker Desktop running; local `MySQL80` Windows service stopped, because it occupies port 3306 (admin PowerShell: `net stop MySQL80`; confirm with `netstat -ano | findstr :3306` returning nothing; restart later with `net start MySQL80` if needed)
  - Outputs: MySQL at `localhost:3306`, database `codereview` created
  - Classes/Functions: `docker run -d --name mysql -p 3306:3306 -e MYSQL_ROOT_PASSWORD=root -e MYSQL_DATABASE=codereview mysql:8` (root password is required for startup and must match `spring.datasource.password` in T-1.4.3)

**✓ Checkpoint 1.3** — RabbitMQ management UI loads. MySQL responds to a test connection.

### Unit 1.4 — Service Configuration

- [ ] **T-1.4.1 — Configure webhook-receiver**
  - Outputs: starts without connection errors on port 8080
  - Classes/Functions: `spring.rabbitmq.host=localhost`, `spring.rabbitmq.port=5672`, `server.port=8080`

- [ ] **T-1.4.2 — Configure analysis-worker**
  - Outputs: starts without connection errors on port 8081
  - Classes/Functions: `spring.rabbitmq.host=localhost`, `spring.rabbitmq.port=5672`, `server.port=8081`

- [ ] **T-1.4.3 — Configure reporter-dashboard**
  - Outputs: starts without connection errors on port 8082
  - Classes/Functions: `spring.rabbitmq.host=localhost`, `spring.datasource.url=jdbc:mysql://localhost:3306/codereview`, `spring.datasource.username=root`, `spring.datasource.password=root`, `server.port=8082`

**✓ Checkpoint 1.4** — All three services start and stay running. RabbitMQ UI shows three connections.

### Unit 1.5 — RabbitMQ Queue, Dead-Letter Policy, and Message Contract

- [ ] **T-1.5.1 — Define AnalysisJob model**
  - Outputs: `AnalysisJob.java` in both `webhook-receiver` and `analysis-worker`, identical structure
  - Classes/Functions: fields `repoName`, `commitSha`, `modifiedFiles: List<String>`, `jobId: UUID`, `webhookDeliveryId`

- [ ] **T-1.5.2 — Declare queue with dead-letter policy**
  - Outputs: `analysis-queue` (durable, max 3 retries) and `analysis-dead-letter-queue` visible in RabbitMQ UI on startup
  - Classes/Functions: `RabbitMQConfig.java` — declares both queues, `DirectExchange`, `Binding`, `x-delivery-limit=3`

- [ ] **T-1.5.3 — Write test publisher in webhook-receiver**
  - Outputs: `GET /test-publish` → publishes hardcoded `AnalysisJob`, visible in RabbitMQ UI
  - Classes/Functions: `TestController.java` — `@RestController`, GET `/test-publish` calling `rabbitTemplate.convertAndSend()`

- [ ] **T-1.5.4 — Write queue listener in analysis-worker**
  - Outputs: worker console prints job details on arrival; failed processing re-queues up to retry limit
  - Classes/Functions: `JobListener.java` — `@RabbitListener(queues="analysis-queue")`, ACK on success / NACK on exception

**✓ Checkpoint 1.5** — `GET localhost:8080/test-publish` → worker console prints job details immediately. Message delivered and acknowledged in RabbitMQ UI. Dead-letter queue visible.

### Unit 1.6 — Webhook Receiver — GitHub Integration

- [ ] **T-1.6.1 — Start ngrok and configure GitHub webhook**
  - Inputs: webhook-receiver running on 8080, ngrok installed
  - Outputs: GitHub fires POST to the ngrok URL on every push to the test repo
  - Classes/Functions: `ngrok http 8080`, webhook URL added in GitHub repo settings, `WEBHOOK_SECRET` set in both places

- [ ] **T-1.6.2 — Implement HMAC-SHA256 signature verifier**
  - Outputs: `isValidSignature(payload, signatureHeader): boolean`
  - Classes/Functions: `SignatureVerifier.java` — `@Component`, uses `HmacSHA256` + `MessageDigest.isEqual()` for timing-safe comparison

- [ ] **T-1.6.3 — Implement webhook endpoint**
  - Outputs: `POST /webhook` → 403 on invalid signature, 200 + job queued on valid request
  - Classes/Functions: `WebhookController.java` — `@PostMapping("/webhook")`; `PayloadParser.java` — extracts repo/SHA/files

**✓ Checkpoint 1.6** — Push a commit to the test repo. ngrok shows POST 200. Receiver logs the webhook. Worker logs the picked-up job.

### Unit 1.7 — Analysis Worker — Dummy Result and Reporter Call

- [ ] **T-1.7.1 — Define AnalysisResult and Issue models**
  - Outputs: `AnalysisResult.java` and `Issue.java`, identical in worker and reporter
  - Classes/Functions: `AnalysisResult` — `repoName`, `commitSha`, `qualityIssues`, `securityIssues`, `complexityIssues`; `Issue` — `lineNumber`, `message`, `severity`, `tool`, `ruleId`

- [ ] **T-1.7.2 — Build dummy result sender in worker**
  - Outputs: worker sends a dummy result to the reporter after every job pickup
  - Classes/Functions: `DummyAnalysisService.java`, `ReporterClient.java` (POSTs to `localhost:8082/results`), `JobListener.java` updated

### Unit 1.8 — Reporter — GitHub Comment Posting

- [ ] **T-1.8.1 — Implement results ingestion endpoint**
  - Outputs: `POST /results` accepts `AnalysisResult` JSON, logs receipt, returns 200
  - Classes/Functions: `ResultsController.java`

- [ ] **T-1.8.2 — Implement Markdown comment formatter**
  - Outputs: `formatComment(AnalysisResult): String` — Markdown with section headers, issue details, summary line
  - Classes/Functions: `CommentFormatter.java` — returns "✅ No issues found" when clean

- [ ] **T-1.8.3 — Implement GitHub comment API caller**
  - Outputs: comment appears on the GitHub commit page within seconds
  - Classes/Functions: `GitHubCommentService.java` — POSTs to `https://api.github.com/repos/{owner}/{repo}/commits/{sha}/comments`

**✓ Checkpoint (Phase 1 complete)** — Push a commit to the test repo. Within 30 seconds a comment appears reading "DUMMY: real analysis coming soon." Full pipe works end-to-end.

---

## PHASE 2: REAL ANALYSIS

Replace dummy data with real pylint/bandit/radon output. Add diff filtering and retry/dead-letter handling.

### Unit 2.1 — Python Tools — Verification

- [ ] **T-2.1.1 — Install Python analysis tools**
  - Outputs: pylint, bandit, radon all respond to `--version`
  - Classes/Functions: `pip install pylint bandit radon`

- [ ] **T-2.1.2 — Create deliberately bad Python test file**
  - Outputs: `test_bad_code.py` with issues catchable by each tool
  - Classes/Functions: hardcoded password, string-concatenated SQL query, undefined variable, cyclomatic complexity > 10

- [ ] **T-2.1.3 — Run and study each tool's JSON output**
  - Outputs: developer understands each tool's field names for line/message/severity
  - Classes/Functions: `pylint --output-format=json`, `bandit -f json`, `radon cc -s -j`

**✓ Checkpoint 2.1** — All three tools produce JSON on the test file; exact field names identified.

### Unit 2.2 — GitHub File Fetcher

- [ ] **T-2.2.1 — Implement GitHub API client for file content**
  - Outputs: `fetchFileContent(repoName, filePath, commitSha): String`
  - Classes/Functions: `GitHubFileService.java` — GET contents API, Base64-decodes

- [ ] **T-2.2.2 — Implement temp file writer**
  - Outputs: `writeToTempFile(content, jobId, filePath): String`
  - Classes/Functions: `TempFileManager.java` — writes to `/tmp/analysis/{jobId}/`; `cleanupJob(jobId)` deletes it after success OR failure

- [ ] **T-2.2.3 — Implement file type filter**
  - Outputs: `filterPythonFiles(List<String>): List<String>`
  - Classes/Functions: `FileTypeFilter.java` — `isPythonFile()`, `filterPythonFiles()`

**✓ Checkpoint 2.2** — `fetchFileContent()` returns real content for a real repo/path/SHA. Temp file written and readable. Non-Python files skipped without error.

### Unit 2.3 — Analysis Services — pylint

- [ ] **T-2.3.1 — Implement pylint subprocess runner**
  - Outputs: `runPylint(filePath): String`
  - Classes/Functions: `PylintRunner.java` — ProcessBuilder, `--output-format=json --disable=C0114,C0115,C0116`; non-zero exit on findings is normal

- [ ] **T-2.3.2 — Implement pylint output parser**
  - Outputs: `parsePylintOutput(json): List<Issue>`
  - Classes/Functions: `PylintParser.java` — maps type→severity (error→high, warning→medium, convention→low)

- [ ] **T-2.3.3 — Compose pylint analysis service**
  - Outputs: `analyse(filePath): List<Issue>`
  - Classes/Functions: `PylintService.java` — on exception, logs and returns empty list

**✓ Checkpoint 2.3** — `PylintService.analyse()` on `test_bad_code.py` returns correct issues matching CLI output.

### Unit 2.4 — Analysis Services — bandit

- [ ] **T-2.4.1 — Implement bandit subprocess runner**
  - Classes/Functions: `BanditRunner.java` — `["python3","-m","bandit","-r","-f","json","-l",filePath]`

- [ ] **T-2.4.2 — Implement bandit output parser**
  - Classes/Functions: `BanditParser.java` — reads `results` array: `line_number`, `issue_text`, `issue_severity`, `test_id`

- [ ] **T-2.4.3 — Compose bandit analysis service**
  - Classes/Functions: `BanditService.java` — on exception, logs and returns empty list

**✓ Checkpoint 2.4** — `BanditService.analyse()` returns security issues (hardcoded password, SQL injection) with correct line numbers.

### Unit 2.5 — Analysis Services — radon

- [ ] **T-2.5.1 — Implement radon subprocess runner**
  - Classes/Functions: `RadonRunner.java` — `["python3","-m","radon","cc","-s","-j",filePath]`

- [ ] **T-2.5.2 — Implement radon output parser**
  - Classes/Functions: `RadonParser.java` — only flags functions with complexity > 10

- [ ] **T-2.5.3 — Compose radon analysis service**
  - Classes/Functions: `RadonService.java` — on exception, logs and returns empty list

**✓ Checkpoint 2.5** — `RadonService.analyse()` on a deeply nested function returns a complexity issue with name and score.

### Unit 2.6 — Worker Orchestration — Real Analysis Pipeline

- [ ] **T-2.6.1 — Build the real analysis orchestrator**
  - Outputs: `analyseJob(job): AnalysisResult`
  - Classes/Functions: `AnalysisOrchestrator.java` — try: iterate files, skip non-Python, fetch, write temp, run all three services, aggregate; finally: `cleanupJob()` unconditionally; throws on failure to trigger retry

- [ ] **T-2.6.2 — Replace DummyAnalysisService in JobListener**
  - Outputs: `JobListener` calls the real orchestrator; `DummyAnalysisService` deleted
  - Classes/Functions: exception not caught → Spring AMQP NACKs and RabbitMQ re-queues

**✓ Checkpoint 2.6** — Push a commit with bad Python — comment shows real findings, no dummy text. Kill worker mid-analysis and restart — job is re-queued and processed without loss.

### Unit 2.7 — Diff Filtering — Changed Lines Only

- [ ] **T-2.7.1 — Implement GitHub diff fetcher**
  - Outputs: `fetchCommitDiff(repoName, commitSha): String`
  - Classes/Functions: `GitHubDiffService.java` — GET commit with `Accept: application/vnd.github.diff`

- [ ] **T-2.7.2 — Implement unified diff parser**
  - Outputs: `getChangedLines(diff): Map<String, Set<Integer>>`
  - Classes/Functions: `DiffParser.java` — handles `+++ b/`, `@@` hunk headers, `+`/`-`/context lines

- [ ] **T-2.7.3 — Write unit tests for DiffParser**
  - Outputs: tests covering new file, deletion-only, multi-hunk, empty diff
  - Classes/Functions: `DiffParserTest.java` — JUnit 5

- [ ] **T-2.7.4 — Implement issue filter**
  - Outputs: `filterToChangedLines(List<Issue>, Set<Integer>): List<Issue>`
  - Classes/Functions: `IssueFilter.java`

- [ ] **T-2.7.5 — Integrate diff filtering into AnalysisOrchestrator**
  - Outputs: `AnalysisResult` contains only issues on changed lines
  - Classes/Functions: `AnalysisOrchestrator.java` updated — calls diff fetch → parse → filter per file per tool before merging

- [ ] **T-2.7.6 — Implement duplicate commit guard in worker**
  - Outputs: `ProcessedCommitCache.isAlreadyProcessed(repoName, commitSha): boolean`
  - Classes/Functions: `ProcessedCommitCache.java` — in-memory `ConcurrentHashMap` keyed by `repoName::commitSha`; fast early-exit only, DB unique constraint (Phase 3) is the durable guard

**✓ Checkpoint (Phase 2 complete)** — 2-line commit against a file with 20 pre-existing issues shows only issues on the 2 changed lines. Clean change shows "no issues found." Re-delivered commit is skipped.

---

## PHASE 3: STORAGE AND DASHBOARD

Add MySQL persistence and a React dashboard showing trends, worst offenders, and breakdowns over time.

### Unit 3.1 — Database Schema

- [ ] **T-3.1.1 — Create analysis_runs table**
  - Outputs: `analysis_runs` with `UNIQUE(repo_name, commit_sha)`
  - Classes/Functions: `V1__create_analysis_runs.sql` (Flyway) — id, repo_name, commit_sha, branch, author, commit_message, total_issues, security_count, quality_count, complexity_count, analysed_at, github_comment_id

- [ ] **T-3.1.2 — Create issues table**
  - Classes/Functions: `V2__create_issues.sql` — FK to analysis_runs; tool/issue_type/severity ENUMs; indexes on run_id, file_path, issue_type

- [ ] **T-3.1.3 — Create file_stats table**
  - Classes/Functions: `V3__create_file_stats.sql` — FK to analysis_runs; per-file security/quality/complexity/total counts

**✓ Checkpoint 3.1** — All three tables visible; `DESCRIBE` shows correct columns; FK constraints enforced.

### Unit 3.2 — JPA Entities and Repositories

- [ ] **T-3.2.1 — Create AnalysisRun JPA entity**
  - Classes/Functions: `AnalysisRun.java` — `@Entity`, unique constraint annotation, `@OneToMany` to Issue/FileStat entities

- [ ] **T-3.2.2 — Create IssueEntity JPA entity**
  - Classes/Functions: `IssueEntity.java` — `@ManyToOne` to AnalysisRun

- [ ] **T-3.2.3 — Create FileStatEntity JPA entity**
  - Classes/Functions: `FileStatEntity.java` — `@ManyToOne` to AnalysisRun

- [ ] **T-3.2.4 — Create JPA repositories**
  - Classes/Functions: `AnalysisRunRepository` — `existsByRepoNameAndCommitSha` (not SHA alone — a SHA could theoretically collide across repos), `findByRepoNameOrderByAnalysedAtDesc`, `findByRepoNameAndAnalysedAtAfter`; `IssueRepository` — top rules by occurrence; `FileStatRepository` — worst files, `GROUP BY file_path ORDER BY SUM(total_issues) DESC LIMIT 10`

**✓ Checkpoint 3.2** — `save()` creates a row. `existsByRepoNameAndCommitSha()` returns true for saved, false for unknown.

### Unit 3.3 — Reporter — Persistence Layer

- [ ] **T-3.3.1 — Build result persistence service**
  - Outputs: `persistResult(AnalysisResult)` — idempotent, returns existing record on duplicate
  - Classes/Functions: `ResultPersistenceService.java` — `@Transactional`, checks `existsByRepoNameAndCommitSha` first

- [ ] **T-3.3.2 — Update ResultsController to call persistence**
  - Outputs: `POST /results` → persist first → post GitHub comment → return 200
  - Classes/Functions: `ResultsController.java` updated — order is deliberate

**✓ Checkpoint 3.3** — MySQL shows new rows in all three tables. Comment still posts. Re-delivered commit creates no duplicate row.

### Unit 3.4 — Dashboard REST API

- [ ] **T-3.4.1 — Implement issues-over-time endpoint**
  - Outputs: `GET /api/dashboard/trends?repo={repoName}` → `{date, securityCount, qualityCount, complexityCount}[]`
  - Classes/Functions: `DashboardController.java`, `TrendPoint.java` (record)

- [ ] **T-3.4.2 — Implement worst-offender files endpoint**
  - Outputs: `GET /api/dashboard/worst-files?repo={repoName}` → top 10 files by total issues
  - Classes/Functions: `getWorstFiles()`, `FileStatSummary.java` (DTO)

- [ ] **T-3.4.3 — Implement recent runs endpoint**
  - Outputs: `GET /api/dashboard/recent-runs?repo={repoName}` → last 10 runs
  - Classes/Functions: `getRecentRuns()`, `RunSummary.java` (DTO)

- [ ] **T-3.4.4 — Implement top rules endpoint**
  - Outputs: `GET /api/dashboard/top-rules?repo={repoName}` → `{ruleId, issueType, occurrences}[]`
  - Classes/Functions: `getTopRules()`, `RuleSummary.java` (DTO)

- [ ] **T-3.4.5 — Configure CORS**
  - Outputs: all `/api/**` endpoints reachable from `localhost:3000`
  - Classes/Functions: `CorsConfig.java` — `allowedOrigins("http://localhost:3000")`, GET+POST

**✓ Checkpoint 3.4** — All four endpoints return real JSON for a valid repo name.

### Unit 3.5 — React Dashboard

- [ ] **T-3.5.1 — Install React dependencies**
  - Classes/Functions: `npm install recharts axios`

- [ ] **T-3.5.2 — Build API service layer**
  - Classes/Functions: `apiService.js` — `fetchTrends`, `fetchWorstFiles`, `fetchRecentRuns`, `fetchTopRules`

- [ ] **T-3.5.3 — Build IssuesTrendChart component**
  - Classes/Functions: `IssuesTrendChart.jsx` — recharts `LineChart`, three lines (security=red, quality=amber, complexity=purple), loading state

- [ ] **T-3.5.4 — Build WorstFilesTable component**
  - Classes/Functions: `WorstFilesTable.jsx` — rows with security > 0 highlighted

- [ ] **T-3.5.5 — Build RecentRunsFeed component**
  - Classes/Functions: `RecentRunsFeed.jsx` — SHA chip, author, truncated message, badges; zero counts shown grey

- [ ] **T-3.5.6 — Compose Dashboard page**
  - Classes/Functions: `Dashboard.jsx` (repo selector + all components in grid), `RepoSelector.jsx`

**✓ Checkpoint (Phase 3 complete)** — Dashboard loads at `localhost:3000`; entering a repo populates all four sections; pushing a new commit and refreshing updates the feed and trend chart.

---

## PHASE 4: CLOUD-NATIVE

Containerise everything. Deploy to Kubernetes with probes. Build CI/CD with deployment verification. Add SBOM signing and auto-rollback.

### Unit 4.1 — Dockerfiles

All images tagged with the immutable commit SHA. `:latest` is a convenience alias only — never used for deployments.

- [ ] **T-4.1.1 — Dockerfile for webhook-receiver**
  - Classes/Functions: multi-stage — `maven:3.9-eclipse-temurin-17` build, `eclipse-temurin:17-jre` runtime, EXPOSE 8080

- [ ] **T-4.1.2 — Dockerfile for analysis-worker**
  - Classes/Functions: multi-stage — maven build, then `eclipse-temurin:17-jre` + `apt-get install python3 python3-pip` + `pip3 install pylint bandit radon`, EXPOSE 8081 (deliberately polyglot)

- [ ] **T-4.1.3 — Dockerfile for reporter-dashboard backend**
  - Classes/Functions: same multi-stage pattern, EXPOSE 8082

- [ ] **T-4.1.4 — Dockerfile for React frontend**
  - Classes/Functions: multi-stage — `node:22` build (`npm run build`), `nginx:alpine` serves Vite's `dist/` output, EXPOSE 80

- [ ] **T-4.1.5 — Create docker-compose.yml for local orchestration**
  - Classes/Functions: services mysql, rabbitmq, webhook-receiver, analysis-worker, reporter-dashboard, dashboard on one network; env vars for DB/RabbitMQ passed through

**✓ Checkpoint 4.1** — `docker-compose up` starts all 6 containers. Push a commit — comment appears. Dashboard loads. No local Spring Boot processes.

### Unit 4.2 — Spring Boot Actuator — Health Endpoints

- [ ] **T-4.2.1 — Add Actuator dependency to all three services**
  - Classes/Functions: `spring-boot-starter-actuator`, `micrometer-registry-prometheus`; expose `health,prometheus`

- [ ] **T-4.2.2 — Verify health endpoints on all services**
  - Outputs: `/actuator/health` on 8080/8081/8082 all return `{"status":"UP"}`

**✓ Checkpoint 4.2** — All three health endpoints UP. `/actuator/prometheus` returns metrics.

### Unit 4.3 — Kubernetes Manifests

- [ ] **T-4.3.1 — Install and start Minikube**
  - Classes/Functions: `minikube start --driver=docker`, `kubectl get nodes`

- [ ] **T-4.3.2 — Create Kubernetes ConfigMap and Secrets**
  - Classes/Functions: `k8s/configmap.yml` (non-sensitive config), `k8s/secrets.yml` (base64-encoded MYSQL_PASSWORD, RABBITMQ_PASSWORD, GITHUB_TOKEN, WEBHOOK_SECRET)

- [ ] **T-4.3.3 — Create Deployment manifests with readiness and liveness probes**
  - Classes/Functions: four Deployment manifests, image tag = `{COMMIT_SHA}` placeholder, `readinessProbe`/`livenessProbe` on `/actuator/health` (frontend: `/`), resource requests/limits

- [ ] **T-4.3.4 — Create Service manifests**
  - Classes/Functions: `webhook-receiver-service.yml` (NodePort 30080), `analysis-worker-service.yml` (ClusterIP), `reporter-dashboard-service.yml` (ClusterIP), `dashboard-service.yml` (NodePort 30090)

**✓ Checkpoint 4.3** — `kubectl apply -f k8s/` deploys everything; all pods Running; readiness probe passing; killing a pod triggers automatic restart; dashboard reachable via `minikube service`.

### Unit 4.4 — GitHub Actions CI/CD Pipeline

- [ ] **T-4.4.1 — Create CI workflow — test all services in parallel**
  - Classes/Functions: `.github/workflows/ci.yml` — jobs `test-receiver`, `test-worker`, `test-reporter` in parallel

- [ ] **T-4.4.2 — Create CD workflow — build and push Docker images with SHA tags**
  - Classes/Functions: `.github/workflows/cd.yml` — needs all CI jobs passing; builds and pushes all four images tagged `{github.sha}` and `latest`

- [ ] **T-4.4.3 — Define deploy and verify step — two-track demonstration**
  - Outputs: deploy job — `kubectl set image` per service, `kubectl rollout status --timeout=120s` (fails pipeline on timeout), smoke-test `curl -f {cluster-url}/actuator/health`
  - Classes/Functions: `KUBECONFIG` GitHub Secret; on local Minikube this deploy step is skipped and demonstrated separately via `kubectl` on the laptop

**✓ Checkpoint 4.4** — CI jobs green in parallel. CD builds/pushes four SHA-tagged images. Separately on Minikube: `kubectl apply -f k8s/`, rollout confirmed, smoke check passes. Both demonstrations clearly distinguished.

### Unit 4.5 — SBOM Signing — Supply Chain Security

- [ ] **T-4.5.1 — Install Syft and cosign in CD workflow**
  - Classes/Functions: `anchore/sbom-action@v0`, `sigstore/cosign-installer@v3`, `permissions: id-token: write`

- [ ] **T-4.5.2 — Generate SBOM for each image**
  - Classes/Functions: `syft {image}:{sha} -o spdx-json > {service}-sbom.json`, uploaded as pipeline artifact

- [ ] **T-4.5.3 — Sign each image with cosign**
  - Classes/Functions: `cosign sign --yes {image}:{sha}` — OIDC ambient credentials, no key management

**✓ Checkpoint 4.5** — Four SBOM JSON files as pipeline artifacts. `cosign verify` returns a valid signature.

### Unit 4.6 — Threshold-Triggered Auto-Rollback

This is a demonstration of the metrics → alerting → automated recovery pattern, not a production deployment controller.

- [ ] **T-4.6.1 — Deploy Prometheus to Minikube**
  - Classes/Functions: `k8s/prometheus-config.yml` (scrape configs for all three services), `prometheus-deployment.yml`, `prometheus-service.yml`

- [ ] **T-4.6.2 — Define error rate alert rule**
  - Classes/Functions: `k8s/alert-rules.yml` — `HighErrorRate`: 5xx rate > 5% for 2m, `severity=critical`

- [ ] **T-4.6.3 — Implement rollback watcher**
  - Classes/Functions: `scripts/rollback-watcher.sh` — polls Prometheus alerts API every 30s, runs `kubectl rollout undo` on firing, logs to `rollback.log`; `rollback-watcher-deployment.yml`

**✓ Checkpoint 4.6** — Deploy a deliberately broken service, inject traffic, alert fires after 2 minutes, watcher logs the rollback, `kubectl rollout history` shows a new undo revision, service returns 200 again.

### Unit 4.7 — Final Polish

- [ ] **T-4.7.1 — Write the project README**
  - Classes/Functions: `README.md` — purpose/scope, architecture, tech stack, prerequisites, per-phase run instructions, demo guide, design decisions

- [ ] **T-4.7.2 — Tag each phase milestone in Git**
  - Classes/Functions: `v1.0-skeleton`, `v2.0-real-analysis`, `v3.0-dashboard`, `v4.0-cloud-native`

- [ ] **T-4.7.3 — Record a demo video**
  - Classes/Functions: `demo.gif`/`demo.mp4` linked from README — full end-to-end flow under 3 minutes

**✓ Checkpoint (Phase 4 complete, Project complete)** — Repo public, README renders correctly, all four tags exist, demo video plays. Any reader can clone, follow the README, and run the system at any phase.