# Automated Code Review Reporter — AI Rulebook

This file governs how an AI agent (or any contributor) should operate in this repository. It does not describe *what* to build (see `PDR.md`), *how the system works* (see `Architecture.md`), or *what to do next* (see `Tasks.md`). It describes the standing rules for how work gets done here.

## 1. Always Consult First

Before starting any task:
1. Read `PDR.md` if there's any doubt about *why* something exists or what's in/out of scope.
2. Read `Architecture.md` if there's any doubt about *how* a component should behave or communicate.
3. Read `memory.md` to see what's already done, and `Tasks.md` to find the exact next task and its checkpoint.

Never re-derive the design from scratch or guess at intent when these documents already answer the question.

## 2. Never Do These Things

- **Never commit real secrets.** No API keys, tokens, passwords, or `.env` / `.env.local` files go into the repository under any circumstance. Only `.env.example`, with keys present and values blank, is checked in.
- **Never widen scope beyond `PDR.md`.** Do not add support for non-Python languages, do not swap RabbitMQ/MySQL for "a better" alternative, and do not introduce a cloud provider (AWS/Azure/GCP) to solve the CI/CD-reachability problem — all of these are explicitly out of scope.
- **Never use `:latest` as a Kubernetes deployment image tag.** Every deployment manifest references an immutable commit-SHA tag. `:latest` exists only as a convenience alias.
- **Never mark a task complete in `memory.md` without it passing its checkpoint** as defined in `Tasks.md`. A task that runs but fails its checkpoint is not done.
- **Never delete or silently rewrite completed entries in `memory.md`.** If something needs to be redone or was wrong, add a new entry explaining what changed — the log is a history, not a snapshot.
- **Never introduce a new architectural decision silently.** A new service, datastore, external dependency, or protocol change must be reflected in `Architecture.md`, not just appear in code with no record of the decision.
- **Never touch the duplicate-guard logic casually.** The in-memory cache and the database unique constraint are two intentionally separate layers (see `Architecture.md` §5) — do not remove either on the assumption the other makes it redundant.

## 3. Always Do These Things

- **Always update `memory.md` immediately** after completing a task, referencing the task ID from `Tasks.md` and stating what was actually verified.
- **Always judge "done" by the checkpoint criteria in `Tasks.md`**, not by personal judgment of "looks right."
- **Always keep shared data contracts identical on both sides.** `AnalysisJob`, `AnalysisResult`, and `Issue` cross service boundaries with no shared library — before changing one side, check and update the other.
- **Always clean up temporary resources on both the success and failure paths** (e.g. worker temp files) — this is a repeated requirement across the PDR, not a one-off.
- **Always persist data before attempting an external side effect that could fail** — e.g. save results to the database before posting the GitHub comment, matching the order defined in `Architecture.md`.

## 4. When Uncertain, Ask — Don't Guess

Stop and ask the user rather than proceeding on assumption when:
- A task description in `Tasks.md` is ambiguous or seems to conflict with `Architecture.md`.
- The work touches secrets, credentials, or anything that would be committed to the repository.
- The decision was explicitly deferred in `PDR.md` (e.g. which Kubernetes cluster to use as the CI/CD deploy target).
- Completing a task would require changing a documented architectural decision.

## 5. Code-Level Conventions

- Each backend service is self-contained — no shared code module between `webhook-receiver`, `analysis-worker`, and `reporter-dashboard`; shared data shapes are duplicated intentionally per `Architecture.md`.
- A task is not considered done if its checkpoint in `Tasks.md` involves a manual verification step (e.g. "push a commit and confirm...") and that verification has not actually been performed and recorded in `memory.md`.
- Commit messages should reference the task ID they complete (e.g. `T-1.5.2: declare queue with dead-letter policy`) so the git history stays traceable against `Tasks.md`.
