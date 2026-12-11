# Automated Code Review Reporter — Product Requirements Document (PDR)

## 1. Overview

The Automated Code Review Reporter is a cloud-native system that automatically analyses Python code on every push to a GitHub repository, posts the findings as a commit comment, and visualises trends on a dashboard.

It consists of three Spring Boot backend services and a React frontend, connected by RabbitMQ and backed by MySQL.

## 2. Purpose

This project exists to demonstrate cloud-native engineering practices — containerization, CI/CD pipelines, Kubernetes orchestration, observability, and security practices — in a complete, working system.

The code-review application is the **workload vehicle**: it gives the platform something real to do. The engineering platform around it — the pipeline, the deployment model, the recovery mechanisms — is the actual point of the project. Work on this codebase should prioritize the depth and correctness of that platform over expanding or refining the code-review application's own feature set.

## 3. Scope & Non-Goals

**In scope**
- Analysis of Python repositories only.
- Three backend services (webhook receiver, analysis worker, reporter/dashboard) and one React frontend.
- Local Kubernetes demonstration via Minikube.
- A CI/CD pipeline that tests, builds, signs, and deploys to a separately accessible Kubernetes cluster.
- A lightweight, demonstration-grade automated rollback mechanism.

**Out of scope**
- Support for languages other than Python. This is a deliberate constraint to keep the analysis workload manageable while the project's depth goes into the platform, not into a multi-language analysis engine.
- A production-grade deployment controller (tools like Argo Rollouts or Flagger exist for this purpose; this project builds a minimal version of the same idea to demonstrate the underlying concept, not to replace them).
- Provisioning a full cloud environment (AWS/Azure/GCP) purely to solve the "GitHub Actions can't reach my laptop" problem — a lightweight, freely accessible cluster is sufficient for the CI/CD deployment target.
- Kubernetes Secrets are used for credential storage in this project; this is treated as adequate for the project's scope, not as a full secrets-management solution.

## 4. What the System Does

1. A developer pushes code to a Python-based GitHub repository.
2. GitHub fires a webhook to the Webhook Receiver service.
3. The Receiver verifies the request signature, extracts diff metadata, and queues a job. Duplicate deliveries of the same commit are detected and ignored.
4. The Analysis Worker picks up the job, fetches the changed files, runs static analysis tools against them, filters the results down to lines actually changed in the commit, and sends the results to the Reporter. Failed jobs are retried automatically up to a limit, then routed to a dead-letter queue; temporary files are always cleaned up.
5. The Reporter persists the results and posts a formatted comment back to the GitHub commit.
6. A dashboard displays trends, problem files, and issue breakdowns over time.

## 5. High-Level Architecture

Three Spring Boot services communicate over RabbitMQ; results are persisted to MySQL and served to a React dashboard over a REST API. The whole system is containerized and deployed to Kubernetes, with a GitHub Actions pipeline handling test, build, image signing, and deployment.

Full technical detail — service responsibilities, data contracts, deployment topology — lives in `Architecture.md`, not here.

## 6. Success Definition

"Working" is defined precisely, as a checklist, in `Test_plan.md`. This document only establishes what the project is and why; it does not define completion criteria.

## 7. Key Design Decisions

- **Immutable image tags.** Every Docker image is tagged with the commit SHA that produced it; `:latest` exists only as a convenience alias and is never used for an actual Kubernetes deployment.
- **Dev-only tunnel.** A local tunnel (ngrok) is used only to receive webhooks during local development. The deployed system exposes the receiver via a Kubernetes Service instead.
- **Two independent duplicate guards.** An in-memory cache gives a fast early-exit within a single worker process; a database uniqueness constraint on (repo, commit) is the durable guard that holds regardless of process restarts or multiple workers.
- **Two-track Kubernetes/CI demonstration.** GitHub-hosted CI runners cannot reach a local Minikube cluster. Rather than fake that connection, the project demonstrates Kubernetes behavior (deployment, probes, signing, rollback) locally on Minikube, and demonstrates the CI/CD pipeline separately (test → build → sign → deploy) against a small, genuinely reachable cluster.
- **Demonstration-grade rollback.** The auto-rollback mechanism is built to show the underlying pipeline — metrics, alerting, automated recovery — end to end. It is not intended to replace a production deployment controller.
- **Polyglot worker image.** The analysis worker deliberately runs both a JVM and a Python runtime in the same container, since it orchestrates Python static-analysis tools from Java code.