---
name: track-executor
description: Execute a Track.md plan step-by-step using a canonical non-root Track file, one-step-per-run discipline, verification, blocker handling, mandatory dedicated git worktrees, and one git commit per executed step. Use when Codex needs to run the next Track step, update Track status/notes/log, commit the step checkpoint, and stop cleanly.
---

# Track Executor

Execute one Track step per run with explicit state updates.

## Use A Canonical Track File

Use exactly one authoritative Track file.

- Canonical path pattern: `<repo>/<track-root>/<track-folder>/Track.md`
- Prefer a project-specific non-root track directory such as `tracks/`, `.tracks/`, or another clearly dedicated planning folder.
- Do not create or use repository-root `Track.md` unless explicitly requested.

This rule applies to Track planning/state files only. It does not prohibit editing application code or tests.

## Branch And Worktree Conventions

Require one Track per branch and one branch per dedicated worktree.

### Branch
- Use `codex/<track-slug>` unless the user already has a branch in progress.

### Worktree
- Use a dedicated worktree for the Track (for example `../wt-<track-slug>` or `worktrees/<track-slug>`).
- If not already in a dedicated worktree, create/switch to one before executing the step.

Use the Track folder name derived from the branch name (replace `/` with `-`).

## Worktree Dependency Hygiene (Important)

When running Track steps in a dedicated worktree for an app that needs local dependencies or build tooling:

- prefer a real local install in the relevant app directory inside the worktree
- do not symlink dependency directories from another checkout/worktree as a shortcut
- if verification requires build/test/tooling state and dependencies are missing, corrupt, or symlinked incorrectly, fix the install state first or mark the step `blocked` with the exact reason

Reason: worktree builds often fail when dependency state points outside the worktree or does not match the checked-out lockfiles.

## Execute Only One Step

Execute only the next actionable step in the Track.

### Step Selection
- Prefer the first step with `Status: pending`
- If a step is `blocked` only due to a prior prompt constraint (artificial blocker), resume that step after removing the constraint
- Do not work on later steps

## Status Vocabulary

Use only:
- `pending`
- `in_progress`
- `blocked`
- `done`
- `skipped`

Keep at most one `in_progress` step at a time.

## Execution Workflow

1. Read the canonical Track file.
2. Select the next actionable step.
3. Execute only that step.
4. Ensure dependency/install state is valid for the step’s verification (especially in worktrees).
5. Run the step’s verification commands.
6. Update the canonical `Track.md`:
   - step status
   - step notes
   - execution log entry
7. Create one git commit for the executed step (including Track.md updates) when status is `done`, `blocked`, or `skipped`.
8. Stop.

Do not continue to the next step in the same run unless the user explicitly asks.

## Verification Rules

Run the verification listed for the step.

- Prefer targeted checks for implementation/migration steps
- Use full validation (`lint`, `test`, `build`) in the final step unless requested earlier
- If verification fails, document the failure in step Notes and do not mark `done`

## Blocker Handling

Mark `blocked` only for real blockers, such as:
- missing user decision
- missing credentials/access
- environment limitation preventing required verification
- dependency not available

### Artificial Blockers (Prompt-Induced)
If a step was blocked because of an over-restrictive prompt (for example, a prompt that was interpreted as forbidding code edits):
- treat it as artificial
- resume the step after prompt correction
- document the resolution in Notes
- do not leave it blocked once the constraint is removed

## Track Update Rules

Update only the canonical Track file for planning/status/logging.

After each run, update:
- `Status`
- `Notes` (what changed, assumptions, deviations, blockers)
- `Execution Log` (timestamped summary)

Do not create or update duplicate Track files.

## Commit Policy (Required)

Create exactly one commit per executed step/run after updating `Track.md`. This is required, including track-only planning/inspection/blocker steps.

### Git Write Serialization (Required)
- do not run concurrent git write commands in the same repo/worktree (for example `git add` and `git commit` in parallel)
- serialize staging and commit operations: wait for `git add` to finish before starting `git commit`
- if commit creation fails due to `.git/index.lock`, treat it as transient contention, verify no active git writer remains, and retry serially

### Commit Requirements
- `Track.md` update is already included
- exactly one commit is created for the executed step
- for `done` steps, step verification passed
- for `blocked`/`skipped` steps, commit the track-state update and any safe partial artifacts relevant to the blocker

### Do Not Mark Done (But Still Commit Track State)
- step is incomplete
- verification failed
- blocker is unresolved

### Planning/Inspection Steps
- commit a track-only checkpoint for the executed step (required)
- message should still follow the Track commit message convention

## Commit Message Convention

Use step-based commit messages.

Examples:
- `track(tailwind-styleguide): step 4 migrate /about and /help/trmnl`
- `track(tailwind-styleguide): step 5 add card-list ui component`
- `track(tailwind-styleguide): step 4 blocked (missing design decision)`

## Prompt Templates

### Normal Step Run
```txt
Use <CANONICAL_TRACK_PATH> as the only track/planning file.

Do not create or modify <REPO_ROOT>/Track.md.

Read the canonical track file and execute only the next step with Status: `pending`.
If the current relevant step is `blocked` only because of a prior prompt constraint, resume that step instead.

You may edit application code and tests as required for that step.
The restriction applies only to track-file location, not to code changes.

Use a dedicated worktree for the Track (create/switch if needed before execution).
Run the step's verification commands.
Update only the canonical track file for tracking/status/notes/execution log.
Create one commit for the executed step using the Track commit message convention.
Do not create a PR unless explicitly requested.
```

### Step Run (Commit Required)
```txt
Use <CANONICAL_TRACK_PATH> as the only track/planning file.

Do not create or modify <REPO_ROOT>/Track.md.

Read the canonical track file and execute only the next actionable step.
You may edit application code and tests as required for that step.

Run the step's verification commands.
Update only the canonical track file for tracking/status/notes/execution log.

Use a dedicated worktree for the Track (create/switch if needed before execution).
If the step is `done` and verification passed, create one commit for this step using the Track commit message convention.
If the step is `blocked` or `skipped`, create a track-only checkpoint commit (or include safe partial artifacts) using the same convention.

Then stop. Do not create a PR.
```

### Final Verification Run
```txt
Use <CANONICAL_TRACK_PATH> as the only track/planning file.

Do not create or modify <REPO_ROOT>/Track.md.

Read the canonical track file and execute only the final verification/PR-summary step.

Run the full verification commands defined by the Track (typically lint, test, build).
Use a dedicated worktree for the Track (create/switch if needed before execution).
Update the canonical track file with final status, notes, execution log, and PR summary draft.
Create one commit for the final verification step using the Track commit message convention.
Do not create a PR unless explicitly requested.
```

## Stop Conditions

Stop and report when:
- a real blocker needs user input
- verification cannot run in the environment
- the next step is too large and must be split (ask to use `track-planner` to replan)
- the canonical Track file is missing and cannot be inferred safely
