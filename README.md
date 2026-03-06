# Codex Track Skills

This repository captures reusable track-oriented skills in Anthropic `SKILL.md` format.

Included skills:

- `track-planner`
- `track-executor`
- `track-review`
- `track-runner`

Repository layout:

```text
skills/<skill-name>/SKILL.md
```

## OpenSkills Compatibility

This repository is structured so OpenSkills can discover and install all four skills from the repo.

Install the full set from a local checkout:

```bash
npx openskills install /path/to/codex-track-skills -y
```

Install one skill from a GitHub repo path:

```bash
npx openskills install <owner>/codex-track-skills/skills/track-planner
```

Codex-specific use is still straightforward: copy or symlink the desired skill folders into `~/.codex/skills`.
