---
name: track-planner
description: Create and refine a Track.md plan for agentic software delivery. Use when Codex needs to turn a feature request or work-in-progress branch into a canonical Track.md with objective, scope, constraints, acceptance criteria, small verifiable steps, batching strategy, and execution-ready step definitions.
---

# Track Planner

Create or repair a Track plan that another agent can execute reliably.

## Produce A Canonical Track Plan

Create or update exactly one canonical track file for the workstream.

- Use a branch/track-specific folder path, not repository-root `Track.md`.
- Canonical path pattern: `<repo>/<track-root>/<track-folder>/Track.md`
- Prefer a project-specific non-root track directory such as `tracks/`, `.tracks/`, or another clearly dedicated planning folder.
- Do not create repository-root `Track.md` unless the user explicitly requests it.

### Track Folder Naming

Map the branch name to a filesystem-safe folder name.

- Replace `/` with `-`
- Example: `codex/tailwind-styleguide` -> `codex-tailwind-styleguide`

## Plan For Execution, Not Discussion

Write the Track so a separate agent can execute one step at a time without relying on chat history.

Assume execution is required to happen in a dedicated git worktree with one commit per completed Track step (including track-only steps). Plan step boundaries accordingly.

Include:
- clear objective
- scope (`In Scope` / `Out of Scope`)
- constraints
- acceptance criteria
- ordered plan steps
- verification per step
- execution log

## Step Design Rules

Write steps that are small, bounded, and testable, and sized for one commit per step.

- Prefer one behavior change or one layer change per step
- Prefer route/view batches of 1-3 views for UI migrations
- Separate “add shared component” from “migrate routes” when possible
- Add targeted verification commands for each implementation step
- Reserve full validation (`lint`, `test`, `build`) for the final step unless necessary earlier
- Ensure each executable step is commit-worthy on its own (avoid combining unrelated changes)
- Include an explicit early step to establish/verify the dedicated worktree + branch if the workstream is new

Avoid vague steps such as:
- “Implement feature X”
- “Migrate all views”

Prefer concrete steps such as:
- “Inventory routes and style guide coverage”
- “Add missing shared card-list component”
- “Migrate `/about` and `/help/trmnl` to style guide components”

## Required Status Vocabulary

Use only:
- `pending`
- `in_progress`
- `blocked`
- `done`
- `skipped`

Initialize new steps as `pending`.

## Track Structure (Minimum)

Ensure the Track contains these sections:

- `# Track: ...`
- `## Objective`
- `## Scope`
- `## Constraints`
- `## Acceptance Criteria`
- `## Plan`
- `## Execution Log`

Each step should include:
- `Goal`
- `Changes`
- `Verification`
- `Status`
- `Notes`

## Planning Workflow

1. Identify the canonical track file path.
2. Read existing Track contents if present.
3. Repair missing sections or placeholders.
4. Inventory affected routes/files/components (if needed).
5. Convert the work into small execution-ready steps.
6. Add step-specific verification.
7. Add a final verification + PR summary step.
8. Ensure the plan supports mandatory per-step commit checkpoints and dedicated worktree execution.
9. Update the execution log.

## Replanning Rules

Use this skill again when:
- a step is too large for one run
- new repeated UI patterns require extraction
- blockers require splitting or reordering steps
- the Track has drifted from current repo state

When replanning:
- preserve completed step history
- do not rewrite execution log entries
- add new steps instead of erasing prior evidence unless the user asks for cleanup

## Prompt Template (Planning Run)

```txt
Use <CANONICAL_TRACK_PATH> as the only track/planning file.

Do not create or modify <REPO_ROOT>/Track.md.

Create or refine the canonical Track so it is execution-ready:
- objective, scope, constraints, acceptance criteria
- small concrete steps (one commit per step)
- verification for each step
- explicit dedicated worktree/branch setup or verification step
- final verification/PR summary step

You may inspect code to build an accurate plan.
Do not execute implementation work unless explicitly requested.

Update only the canonical track file for planning/status/notes/execution log, then stop.
```

## Quality Checks Before Finishing

Confirm:
- no placeholder step text remains (`...`, `<target>`, `<step>`)
- no oversized migration step covers too many routes
- every implementation step has a verification method
- final step includes full validation and PR summary preparation
- plan includes/assumes dedicated worktree usage and commit-sized steps
