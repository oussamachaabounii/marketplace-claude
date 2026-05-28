# marketplace-claude

A curated marketplace of **skills** and **agents** for [Claude Code](https://docs.claude.com/en/docs/claude-code).

Browse, copy, and adapt — everything here is a plain markdown file you can drop into your own `~/.claude/` directory.

## What's inside

- **Skills** (`skills/`) — packaged capabilities Claude Code can invoke. Each skill lives in its own folder with a `SKILL.md` and any supporting files.
- **Agents** (`agents/`) — specialized subagents with their own tool sets and prompts. Each agent is a single markdown file.

## Index

### Skills

| Name | Description |
| ---- | ----------- |
| [example-skill](skills/example-skill/) | Template showing the expected structure of a skill. |

### Agents

| Name | Description |
| ---- | ----------- |
| [example-agent](agents/example-agent.md) | Template showing the expected structure of an agent. |

## How to install

### Skill

```bash
cp -r skills/<name> ~/.claude/skills/
```

### Agent

```bash
cp agents/<name>.md ~/.claude/agents/
```

Then restart Claude Code (or open a new session) — the skill/agent will be auto-discovered.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for the format and conventions used here.

## License

MIT — see [LICENSE](LICENSE).
