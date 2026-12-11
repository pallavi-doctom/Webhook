# Automated Code Review Reporter — Memory Log

This file is the **narrative history** of the project — what was actually done, in what order, and anything non-obvious that came up while doing it.

It is not a duplicate of `Tasks.md`. `Tasks.md` tells you *what's left* (checkbox state). This file tells you *what happened* — the order things were built in, decisions made along the way, and any deviation from the original plan. Read this when picking the project back up after a break, to understand the "why" behind what's already there without having to re-read git history.

**Rule:** an entry goes here immediately after a task is completed and its checkpoint passes — not before. See `Rules.md` §3 for the "always update memory.md" requirement.

---

## Entry Format

One entry per completed task (or meaningful sub-step). Keep it short — one or two lines. Reference the task ID exactly as it appears in `Tasks.md`.

```
### T-<phase>.<unit>.<task> — <YYYY-MM-DD>
What was actually built/verified. Anything non-obvious: a workaround, a decision made on the fly, a detail worth remembering.
```

When a unit's checkpoint passes, add a slightly more visible milestone entry:

```
## ✓ Checkpoint <unit> passed — <YYYY-MM-DD>
Brief confirmation of what the checkpoint verified.
```

---

## Log

### T-1.1.1 — 2026-10-25
Installed and verified core dependencies: Java 17, Maven, Docker Desktop, Python 3, pip, ngrok — all respond to version commands.

### T-1.1.2 — 2026-10-25
Created GitHub test repository under personal account {your-github-username}, repo name {your-test-repo-name}, with initial Python file committed.

### T-1.1.3 — 2026-10-25
Generated GitHub PAT with repo scope, stored in local .env as GITHUB_TOKEN, not committed.

## ✓ Checkpoint 1.1 passed — 2026-10-25
Java, Maven, Docker, Python, ngrok all respond to version commands. Test repo exists with a Python file. PAT stored in .env.

## ✓ Checkpoint 1.2 passed — 2026-12-09
All three Spring Boot projects and the React app (`npm run dev`) open without errors; each Spring Boot main class produces a startup banner and exits cleanly.

## ✓ Checkpoint 1.3 passed — 2026-12-10
RabbitMQ management UI loads at localhost:15672. MySQL responds to a test connection on localhost:3306.

### T-1.4.1 — 2026-12-11
Configured webhook-receiver application.properties with server.port=8080, spring.rabbitmq.host=localhost, spring.rabbitmq.port=5672. Service starts and runs on port 8080 without connection errors.

### T-1.4.2 — 2026-12-11
Configured analysis-worker application.properties with server.port=8081, spring.rabbitmq.host=localhost, spring.rabbitmq.port=5672. Service starts and runs on port 8081 without connection errors.

### T-1.4.3 — 2026-12-11
Configured reporter-dashboard application.properties with server.port=8082, spring.rabbitmq.host=localhost, spring.rabbitmq.port=5672, spring.datasource.url=jdbc:mysql://localhost:3306/codereview, spring.datasource.username=root, spring.datasource.password=root. Service starts and runs on port 8082.

## ✓ Checkpoint 1.4 passed — 2026-12-11
All three services start and stay running on ports 8080/8081/8082. RabbitMQ UI shows three connections.
Scaffolded webhook-receiver project with Spring Web, Spring AMQP, Validation, Actuator. Created pom.xml, WebhookReceiverApplication.java, application.properties (port 8080, RabbitMQ localhost:5672). Verified startup banner and clean start on port 8080.

### T-1.2.4 — 2026-12-09
Scaffolded React frontend project using Vite + React 18. Created dashboard/ with Vite config port 3000, verified npm run dev launches at http://localhost:3000.

### T-1.3.1 — 2026-12-10
Started RabbitMQ Docker container (rabbitmq:3-management) mapped on ports 5672/15672. Management UI verified accessible at localhost:15672 with guest/guest credentials.

### T-1.3.2 — 2026-12-10
Verified RabbitMQ management UI accessible. Confirmed Connections and Queues tabs visible.

### T-1.3.3 — 2026-12-10
MySQL already running on port 3306 (PID 8084) from local installation. Verified connectivity with root/root credentials. Docker container could not start due to port conflict with existing mysqld.exe; existing MySQL instance used instead.

---

## Deviations

Anything done differently from what `Tasks.md` or `Architecture.md` originally specified, with a one-line reason. Per `Rules.md`, a deviation that changes an architectural decision must be reflected in `Architecture.md` too — this section is the trail explaining *why* that change happened, not a substitute for updating it.

```
### <date> — <short title>
What changed, and why. → Architecture.md §<section> updated accordingly.
```

*(None yet.)*
