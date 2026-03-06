# Track Workflow Skills

This repository captures reusable track-oriented skills in Anthropic `SKILL.md` format.

Included skills:

- `track-planner`
- `track-executor`
- `track-review`
- `track-runner`

## Skill Roles

These skills are meant to work as a small workflow system for tracked software delivery.

- `track-planner`
  Create or refine the canonical `Track.md` plan for a workstream. Use this first to define the objective, scope, constraints, acceptance criteria, and small executable steps.
- `track-runner`
  Run the whole track-oriented workflow end-to-end. Use this after planning when you want the agent to set up a dedicated worktree, execute the track step-by-step, and hand off to final review.
- `track-executor`
  Execute one track step at a time. Use this when you want tighter control over progress, need to resume from a specific step, or want one commit per step with deliberate checkpoints.
- `track-review`
  Review a completed or near-complete track, run final validation, summarize the work, and prepare or create a GitHub PR.

## Recommended Flow

The intended usage order is:

1. Start with `track-planner` to create the `Track.md`.
2. Use `track-runner` to carry out the full track automatically.
3. Use `track-executor` instead of `track-runner` when you want to run one step at a time.
4. Finish with `track-review` to validate the result and prepare or create the PR.

Repository layout:

```text
skills/<skill-name>/SKILL.md
```

## OpenSkills Compatibility

This repository is structured so OpenSkills can discover and install all four skills from the repo.

Install the full set from a local checkout:

```bash
npx openskills install /path/to/track-workflow-skills -y
```

Install one skill from a GitHub repo path:

```bash
npx openskills install <owner>/track-workflow-skills/skills/track-planner
```

Codex-specific use is still straightforward: copy or symlink the desired skill folders into `~/.codex/skills`.
