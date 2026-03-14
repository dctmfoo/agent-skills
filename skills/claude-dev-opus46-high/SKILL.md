---
name: claude
description: "Runs deterministic one-shot Claude Code CLI tasks with Claude Opus 4.6 and high effort using claude -p. Use only when the user explicitly asks for Claude/Anthropic coding-agent execution."
---

# Claude Dev Opus 4.6 High

Activated for **Claude Code CLI** runs using **Claude Opus 4.6** with **high effort**.

## Core Rule

Use one-shot `claude -p` runs only. Capture stdout to a known file and read that file back.

Always run Claude Code from the target project directory, never from the instance directory.

## Standard Structured Pattern

```bash
claude --dangerously-skip-permissions \
  --model claude-opus-4-6 \
  --effort high \
  --print \
  --output-format json \
  --json-schema '{"type":"object","properties":{"result":{"type":"string"}},"required":["result"],"additionalProperties":false}' \
  --tools Read,Grep \
  --add-dir /absolute/project/path \
  --no-session-persistence \
  -p "task description" \
  > /absolute/output/path/result-envelope.json

jq '.structured_output' /absolute/output/path/result-envelope.json \
  > /absolute/output/path/result.json
```

`--output-format json` returns a Claude result envelope. Read `.structured_output` when you want only the schema-constrained payload.

## Plain Text Pattern

```bash
claude --dangerously-skip-permissions \
  --model claude-opus-4-6 \
  --effort high \
  --print \
  --output-format text \
  --tools Read,Grep \
  --add-dir /absolute/project/path \
  --no-session-persistence \
  -p "task description" \
  > /absolute/output/path/result.txt
```

## Prompt From File Pattern

```bash
claude --dangerously-skip-permissions \
  --model claude-opus-4-6 \
  --effort high \
  --print \
  --output-format text \
  --tools Read,Grep \
  --add-dir /absolute/project/path \
  --no-session-persistence \
  -p "$(cat /absolute/path/prompt.md)" \
  > /absolute/output/path/result.txt
```

Use this when the prompt is too long or awkward to maintain inline.

## Image Input Pattern

Claude accepts screenshot context reliably when the prompt contains a Markdown image with a `data:image/...;base64,...` URL.

```bash
sips -s format jpeg -s formatOptions 60 /absolute/path/screenshot.png --out /tmp/claude-image.jpg >/dev/null

python3 - <<'PY'
import base64
from pathlib import Path

image_bytes = Path('/tmp/claude-image.jpg').read_bytes()
image_uri = 'data:image/jpeg;base64,' + base64.b64encode(image_bytes).decode()

prompt = f"""Review this macOS UI screenshot.
Answer in 2 short sentences: what feels wrong, and what one layout change would you make first?

![]({image_uri})
"""

Path('/tmp/claude-prompt.md').write_text(prompt)
PY

claude --dangerously-skip-permissions \
  --model claude-opus-4-6 \
  --effort high \
  --print \
  --output-format text \
  --no-session-persistence \
  -p "$(cat /tmp/claude-prompt.md)" \
  > /tmp/claude-image-review.txt
```

For structured image review, combine the same prompt-file pattern with `--output-format json` and `--json-schema`.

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
  --no-session-persistence \
  -p "$(cat /absolute/path/prompt.md)" \
  > /absolute/output/path/review-envelope.json

jq '.structured_output' /absolute/output/path/review-envelope.json \
  > /absolute/output/path/review.json
```

## Common Variants

```bash
# Implement a feature
claude --dangerously-skip-permissions --model claude-opus-4-6 --effort high --print --no-session-persistence -p "implement X"

# Fix a bug
claude --dangerously-skip-permissions --model claude-opus-4-6 --effort high --print --no-session-persistence -p "fix Y"

# Write tests
claude --dangerously-skip-permissions --model claude-opus-4-6 --effort high --print --no-session-persistence -p "write tests for Z"

# Deterministic stateless analysis
claude --dangerously-skip-permissions --model claude-opus-4-6 --effort high --print --no-session-persistence -p "analyze X"
```

## Don’ts

- Never use `tmux` for this skill
- Never omit `--effort high` for this skill
- Never omit `--dangerously-skip-permissions` for automation
- Never rely on interactive watching when stdout can be redirected to a file
- Never ask Claude to write the final result file itself when stdout redirection can capture it deterministically
