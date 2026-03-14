# agent-skills

Public skill repository for Codex-style local skills.

This repository currently publishes one skill:

- `claude-dev-opus46-high`: runs software-development tasks through Claude Code CLI using `claude-opus-4-6` with `--effort high`.

## What This Skill Does

The skill is intended for explicit Claude/Anthropic coding-agent execution. It documents a deterministic command pattern for running Claude Code in non-interactive `--print` mode, capturing structured output, and using `tmux` only when an interactive long-running workflow is actually needed.

## Repository Layout

```text
skills/
  claude-dev-opus46-high/
    SKILL.md
```

## Install

Copy the skill folder into your local skills directory:

```bash
mkdir -p ~/.codex/skills
cp -R skills/claude-dev-opus46-high ~/.codex/skills/
```

After copying, the skill will be available as `claude-dev-opus46-high` in environments that load skills from `~/.codex/skills`.

## Usage Notes

- Use this skill only when you explicitly want Claude Code CLI execution.
- The included `SKILL.md` assumes `claude` is installed and authenticated.
- The documented commands run Claude Code from the target project directory, not from the skill directory itself.

## Source

The published skill content in this repo is stored at `skills/claude-dev-opus46-high/SKILL.md`.
