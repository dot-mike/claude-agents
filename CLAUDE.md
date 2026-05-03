# claude-agents

A personal collection of Claude Code subagents.

## Project Structure

```
claude-agents/
├── <agent-name>/                  # One directory per subagent
│   └── <agent-name>.md            # Required: frontmatter + system prompt
└── README.md
```

Each agent directory at the repo root is a self-contained subagent package.
The `.md` filename must match the `name` in the frontmatter so it can be
dropped into `~/.claude/agents/` directly.

## Subagent .md frontmatter

Every agent needs at minimum:

```yaml
---
name: agent-name
description: When to trigger this agent. Include concrete examples.
model: sonnet        # or opus / haiku / inherit
---
```

Optional fields: `color`, `tools` (comma-separated allowlist), `memory`.

## Installing an agent

Copy the `.md` into the agents directory:

```bash
cp <agent-name>/<agent-name>.md ~/.claude/agents/
```

Project-scoped install: copy into `<repo>/.claude/agents/` instead.

## Adding a new agent

1. Create a new top-level directory: `claude-agents/<agent-name>/`
2. Add `<agent-name>.md` with the frontmatter above and the system prompt body
3. Update the root `README.md` with a one-line description and install snippet
