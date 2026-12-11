# Automated Code Review Reporter — Test Plan

This file defines what "working" means for the project **as a whole**. It does not repeat the per-unit checkpoints already in `Tasks.md` — those verify one unit in isolation. Everything here spans multiple units or the entire system, and is checked only once the relevant phases are complete.

Every item is pass/fail. The project is not "done" until every box here is checked.

---

## 1. End-to-End Functional Flow

- [ ] Push a commit with known issues → GitHub comment appears within a defined time window, with correct issue count and correct line numbers.
- [ ] Push a clean commit → comment reads "no issues found" (or equivalent), not empty/missing.
- [ ] Push a commit that only touches unchanged-line context in a file with pre-existing issues → no issues reported for lines outside the diff.
- [ ] After the above pushes, the dashboard reflects them (trend chart, worst files, recent runs, top rules) without needing anything beyond a page refresh.

## 2. Resilience

- [ ] Kill `analysis-worker` mid-job, restart it → the in-flight job is retried and completes; no job is silently lost.
- [ ] Force a tool crash (e.g. malformed file) → job is retried up to the configured limit, then lands in the dead-letter queue — it does not disappear without a trace.
- [ ] Re-deliver the same webhook payload (simulating GitHub's own retry behavior) → no duplicate database row, no duplicate GitHub comment.
- [ ] Kill a Kubernetes pod for any of the three backend services → it restarts automatically and rejoins traffic only once its readiness probe passes.

## 3. Security & Supply Chain

- [ ] A request to the webhook endpoint with an invalid/missing signature is rejected (403) and no job is queued.
- [ ] Every image referenced by a Kubernetes Deployment manifest is tagged with a commit SHA — `:latest` is never used as a deployment target.
- [ ] `cosign verify` succeeds against all four pushed images.
- [ ] An SBOM exists and is non-empty for all four images.
- [ ] No real secret value (DB password, RabbitMQ password, GitHub token, webhook secret) appears anywhere in git history — checked with a history search, not just the current working tree.

## 4. Observability & Recovery

- [ ] Inducing a sustained high error rate on a service triggers the `HighErrorRate` alert within its defined window.
- [ ] The rollback watcher detects the firing alert, executes `kubectl rollout undo`, and logs the action.
- [ ] `kubectl rollout history` shows the resulting undo revision.
- [ ] The service returns to healthy (200s, passing readiness) with no manual intervention.

## 5. CI/CD Pipeline

- [ ] A push to `main` runs all test jobs in parallel, and the build/push step only runs if every test job passes.
- [ ] A deliberately failing test blocks the pipeline before the deploy step ever runs.
- [ ] On a passing pipeline, all four images are built, pushed, and correctly SHA-tagged.
- [ ] The deploy step verifies rollout status and runs a smoke test against the deployed service before reporting success.

## 6. Documentation & Completeness

- [ ] A person with no prior context can clone the repository and run the project at any phase using only the README's instructions.
- [ ] All four phase milestone tags exist in git (`v1.0-skeleton`, `v2.0-real-analysis`, `v3.0-dashboard`, `v4.0-cloud-native`).
- [ ] The demo video plays and its content matches the system's current actual behavior.

---

*This file is expected to grow. Add new checks here as you discover scenarios worth guarding — this initial set covers the flows already defined in `PDR.md` and `Architecture.md`, not every possible edge case.*
