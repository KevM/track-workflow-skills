---
name: track-runner
description: Orchestrate a Track.md workstream end-to-end by setting up a dedicated git worktree, bootstrapping dependencies (including npm install for Next.js apps in worktrees), repeatedly invoking track-executor one step at a time with per-step commits, and handing off to track-review when complete.
---

# Track Runner

Run a Track through execution and review by coordinating `track-planner`, `track-executor`, and `track-review`.

This skill is an orchestrator wrapper. It does not replace the one-step semantics of `track-executor`; it automates repeated invocations while enforcing stop conditions.

## Use When

Use this skill when the user wants to:
- automate a Track from execution through review
- enforce dedicated worktree + per-step commit discipline consistently
- reduce manual repetition between Track steps

## Canonical Track Rule

Use exactly one authoritative Track file.

- Canonical path pattern: `<repo>/cmd/next-app/tracks/<track-folder>/Track.md`
- Do not create or use repository-root `Track.md` unless explicitly requested.

## Required Invariants

Maintain these invariants for the whole run:
- dedicated git worktree for the Track
- one branch per Track (`codex/<track-slug>` unless user already chose one)
- one `track-executor` step per loop iteration
- exactly one git commit per executed step/run (including track-only blocked/skipped/planning steps)
- stop on real blockers; do not silently skip decisions
- if a worktree dev server is started, it runs on a unique port and uses the worktree's local env file setup

## Worktree Bootstrap (Required)

Before starting the executor loop, ensure the dedicated worktree is ready.

### Git Setup
- create or switch to the dedicated worktree for the Track branch
- confirm the canonical Track file exists in that worktree (or run `track-planner` first if planning is missing)

### Dependency Bootstrap (Next.js / Node apps in worktrees)
For Next.js app worktrees, run dependency install in the app directory before step execution/verification.

Reason: fresh worktrees often do not have `node_modules`, and Track step verification (`lint`, `test`, `build`) will fail even when code is correct.

Minimum rule for this repo pattern:
- if `cmd/next-app/package.json` exists, run `cd cmd/next-app && npm install` in the dedicated worktree before the first `track-executor` run
- re-run `npm install` if `package-lock.json` changes during the Track or if install state is missing/corrupt
- do not use a `node_modules` symlink to another checkout/worktree as a dependency shortcut; use a real local install in the worktree

Reason: Next.js/Turbopack builds may fail when a worktree `node_modules` symlink points outside the worktree root.

Document install results (success/failure) in the run notes you report back to the user.

### Worktree Dev Server (Optional But Supported)
Use this when the Track needs manual UI verification during execution or review.

Requirements:
- run the dev server from the dedicated worktree, not the primary repo checkout
- choose a unique port that is not already in use
- ensure the worktree has access to the required non-committed env file(s) before starting the server

Recommended approach for this repo (`cmd/next-app`):
- env setup: create a local symlink (preferred) or local copy of the uncommitted env file into the worktree app dir (for example `.env` or `.env.local`)
- port selection: start from `5174` and increment until an unused port is found (`5175`, `5176`, ...)
- server command: if `npm run dev` hardcodes a port, use a command that supports an explicit port override (for example `npx next dev -p <port>` in `cmd/next-app`) or a repo-provided alternate script such as `npm run dev:agent` when it matches the chosen port

Safety and hygiene:
- do not commit env symlinks/copies if they are not already ignored
- record the chosen port, command, and env-file strategy in the run report
- stop and report if env bootstrap is required but the source env file path is unknown

## Orchestration Workflow

1. Identify the canonical Track path.
2. Ensure planning exists and is execution-ready.
   - If missing or too coarse, invoke `track-planner` first.
3. Create/switch to the dedicated worktree + branch.
4. Run dependency bootstrap for the relevant app(s) in that worktree (for this repo: `cmd/next-app`, run `npm install`).
5. If manual UI verification is expected, bootstrap a worktree-local dev server on a unique port with local env access.
6. Enter execution loop:
   - invoke `track-executor`
   - confirm exactly one new commit was created for the step
   - inspect updated `Track.md` step status / execution log
   - stop on `blocked` or failed verification
   - continue only if another actionable step remains
7. When execution steps are complete, invoke `track-review`.
8. If all Track steps completed successfully and final validation/review is satisfactory, create a GitHub PR automatically.
   - If PR creation is blocked (gh auth, push state, network/approval), stop and report the blocker with prepared PR title/body.

## Execution Loop Checks (Per Iteration)

After each `track-executor` run, verify:
- only one Track step was executed
- canonical `Track.md` was updated
- exactly one commit checkpoint was created for that step
- step verification outcome is recorded (pass/fail/partial)
- no untracked drift remains that should have been committed

If any of the above fails, stop and report the inconsistency before continuing.

## Stop Conditions

Stop automation and report when:
- a Track step is marked `blocked`
- required verification fails
- `track-executor` does not create exactly one commit for the step
- worktree/branch state is ambiguous or dirty in a way that risks mixing workstreams
- dependency bootstrap (`npm install`) fails in the worktree
- requested worktree dev server bootstrap fails (port allocation, env setup, or startup failure)
- the next Track step is too large and needs replanning (`track-planner`)
- required credentials/auth/network approvals are unavailable
- automatic PR creation is required by policy but blocked by `gh` auth, push state, or approval constraints

## Reporting Back To User

For each automation run, report a concise summary with:
- canonical Track path
- worktree path + branch
- whether dependency bootstrap ran (`npm install`) and result
- worktree dev server status (started/not started), port, command, and env-file strategy
- steps executed this run (count + step numbers/titles)
- commits created (hash + message summary)
- current Track status (`in_progress`, `blocked`, review-ready, etc.)
- PR creation status (`created`, `blocked`, `not attempted`) and URL if created
- blockers or manual decisions needed

## Prompt Templates

### Automated Track Run (Execution Through Review)
```txt
Use <CANONICAL_TRACK_PATH> as the only track/planning file.
Do not create or modify <REPO_ROOT>/Track.md.

Automate this Track using the track-runner workflow:
- ensure a dedicated worktree + branch for the Track
- if needed, refine the Track with track-planner
- bootstrap dependencies in the worktree before verification steps (for Next.js apps, run npm install in the app dir)
- when UI verification is needed, start a worktree-local dev server on a unique port and ensure local env file access
- repeatedly invoke track-executor one step at a time
- require exactly one commit per executed step
- stop on blockers/verification failures/invariant violations
- when execution is complete, run track-review
- if all steps succeed and review/validation passes, create a GitHub PR automatically
- if PR creation is blocked, report the blocker and include prepared PR title/body
```

### Resume Automated Track Run
```txt
Use <CANONICAL_TRACK_PATH> as the only track/planning file.
Do not create or modify <REPO_ROOT>/Track.md.

Resume the automated track-runner workflow from the current Track/worktree state:
- verify dedicated worktree + branch state
- verify dependency bootstrap is still valid (run npm install if needed)
- verify worktree dev server state if UI verification is still needed (restart with a unique port/env setup if needed)
- continue the track-executor loop from the next actionable step
- enforce one commit per step
- stop on blockers/failures
- run track-review if the Track reaches review-ready completion
- if review is satisfactory and validation passed, create the PR automatically
```

## Practical Guidance

- Prefer explicit invariant checks over optimistic assumptions.
- Treat `Track.md` as the source of truth for progress, but verify commit creation and working tree state independently.
- When a step checkpoint commit is created, serialize git write commands in the worktree (`git add` -> `git commit`) and avoid parallel git writers that can contend on `.git/index.lock`.
- If the user wants fully unattended operation, remind them that approval-gated commands or real product decisions can still pause automation, including PR creation when `gh` auth/push/approval is missing.
- Prefer symlinking the existing uncommitted env file into the worktree over creating a new ad-hoc env file to reduce configuration drift.
