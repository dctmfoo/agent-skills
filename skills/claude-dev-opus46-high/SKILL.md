---
name: claude-dev-opus46-high
description: "Runs software-development tasks through Claude Code CLI in tmux using Claude Opus 4.6 with high effort. Use only when the user explicitly asks for Claude/Anthropic coding-agent execution."
---

# Claude Dev Opus 4.6 High

Activated for development tasks using **Claude Code CLI** with **Claude Opus 4.6** and **high effort**.

## Core Rule

For deterministic automation, prefer non-interactive `--print` mode with structured stdout
captured to a known file. Use `tmux` only for long-running interactive workflows.

Always run Claude Code from the target project directory, never from the instance directory.

## Standard Pattern

```bash
claude --dangerously-skip-permissions \
  --model claude-opus-4-6 \
  --effort high \
  --print \
  --output-format json \
  --json-schema '{"type":"object","properties":{"result":{"type":"string"}},"required":["result"],"additionalProperties":false}' \
  --tools Read,Grep \
  --add-dir /absolute/project/path \
  "task description" | jq '.structured_output' > /absolute/output/path/result.json
```

`--output-format json` returns a Claude result envelope. Extract `.structured_output` if you want the
schema-constrained payload file itself.

Read the deterministic result from the output file instead of watching a terminal session.

## Structured Review Pattern

```bash
claude --dangerously-skip-permissions \
  --model claude-opus-4-6 \
  --effort high \
  --print \
  --output-format json \
  --json-schema '{"type":"object","properties":{"strengths":{"type":"array","items":{"type":"string"}},"issues":{"type":"array","items":{"type":"string"}},"recommendations":{"type":"array","items":{"type":"string"}}},"required":["strengths","issues","recommendations"],"additionalProperties":false}' \
  --tools Read,Grep \
  --add-dir /absolute/project/path \
  "Review the referenced UI files and give structured design feedback." | jq '.structured_output' > /absolute/output/path/design-opinion.json
```

## Plain Text Pattern

```bash
claude --dangerously-skip-permissions \
  --model claude-opus-4-6 \
  --effort high \
  --print \
  --output-format text \
  --tools Read,Grep \
  --add-dir /absolute/project/path \
  "task description" > /absolute/output/path/result.txt
```

## Common Variants

```bash
# Implement a feature
claude --dangerously-skip-permissions --model claude-opus-4-6 --effort high -p "implement X"

# Fix a bug
claude --dangerously-skip-permissions --model claude-opus-4-6 --effort high -p "fix Y"

# Write tests
claude --dangerously-skip-permissions --model claude-opus-4-6 --effort high -p "write tests for Z"

# Deterministic stateless run
claude --dangerously-skip-permissions --model claude-opus-4-6 --effort high --no-session-persistence -p "analyze X"
```

## Optional tmux Workflow

```bash
tmux new-session -d -s claude-opus46 -c ~/Documents/GitHub/<project> && \
  tmux send-keys -t claude-opus46 'claude --dangerously-skip-permissions --model claude-opus-4-6 --effort high -p "task description"' Enter

tmux capture-pane -t claude-opus46 -p | tail -50
tmux list-sessions
tmux kill-session -t claude-opus46
```

## Continue Work

```bash
tmux send-keys -t claude-opus46 'claude --dangerously-skip-permissions --model claude-opus-4-6 --effort high -c -p "follow-up task"' Enter
tmux send-keys -t claude-opus46 'claude --dangerously-skip-permissions --model claude-opus-4-6 --effort high -r <session-id> -p "continue work"' Enter
```

## Don’ts

- Never run Claude Code in the instance directory
- Never omit `--effort high` for this skill
- Never omit `--dangerously-skip-permissions` for automation
- Never rely on watching `tmux` output when deterministic file-based output is required
- Never ask Claude to write the final answer file itself when stdout redirection can capture it more deterministically
