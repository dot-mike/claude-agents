# Agent Subagents

A collection of Claude Code subagents authored by [dot-mike](https://github.com/dot-mike).

Each directory at the repo root is a self-contained subagent. To install one,
copy its `.md` file into `~/.claude/agents/` (user scope) or `.claude/agents/`
(project scope).

## Elasticsearch

- `elastic-integration-developer` — experienced engineer for developing,
  testing, building, and reviewing Elastic integrations (elastic-package,
  ingest pipelines, ECS, Fleet).

```bash
curl -fsSL https://raw.githubusercontent.com/dot-mike/claude-agents/main/elastic-integration-developer/elastic-integration-developer.md \
  -o ~/.claude/agents/elastic-integration-developer.md
```
