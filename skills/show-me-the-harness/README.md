# show-me-the-harness

**Available Capabilities Inventory for Claude Code**

A user-level skill that produces a complete, session-accurate inventory of every callable capability in the current Claude Code environment.

## What it does

When invoked, Claude:
1. Runs `claude mcp list` to detect connected MCP servers at runtime
2. Reads `~/.claude/plugins/installed_plugins.json` to identify active plugin versions
3. Scans active plugin paths for skills, commands, and agents
4. Checks user-level and project-level directories for custom components
5. Reads `~/.claude/settings.json` for hooks and permission context
6. Renders a structured Markdown report with tables for each capability category

## Invocation

Say any of the following:
- `show me the harness`
- `harness`
- `available-tools`
- `what can you use`
- `도구 목록 보여줘` / `뭘 쓸 수 있어`

## Files

| File | Purpose |
|---|---|
| `SKILL.md` | Main skill definition — detection protocol, output format, fallback rules |
| `examples.md` | Representative output from the environment where this skill was created |
| `README.md` | This file |

## Detection Sources

| Source | Confidence | Method |
|---|---|---|
| MCP servers | ✓ Runtime | `claude mcp list` |
| Plugin registry | ✓ High | `~/.claude/plugins/installed_plugins.json` |
| Plugin skills/agents/commands | ✓ Filesystem | `<installPath>/skills|agents|commands/` |
| User skills | ✓ Filesystem | `~/.claude/skills/` |
| Project skills | ✓ Filesystem | `.claude/skills/` (CWD-relative) |
| Hooks/permissions | ✓ Filesystem | `~/.claude/settings.json` |
| Built-in tools | ✓ Runtime | Session tool list introspection |

## Design Principles

- **No hallucination**: Only report what can be confirmed via runtime or filesystem
- **Active versions only**: Uses `installPath` from plugin manifest, not cached older versions
- **Graceful degradation**: Any step failing silently falls back — nothing breaks
- **Accuracy badges**: Each item marked with its evidence source
