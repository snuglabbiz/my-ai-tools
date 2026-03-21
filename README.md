# my-ai-tools

Rocky's personal Claude Code plugin — available capabilities inventory and utilities.

## Skills

### `show-me-the-harness`

Produces a complete, session-accurate inventory of every callable capability in the current Claude Code environment.

**Invoke**: say `"show me the harness"`, `"harness"`, `"available-tools"`, or `"what can you use"`

Detects:
- Built-in tools (confirmed at runtime)
- Skills (plugin + user-defined + project)
- Commands (plugin + legacy)
- Subagents
- MCP servers and plugin-backed tools
- Configured hooks and permissions

## Installation

```bash
# 1. Register as local marketplace
claude plugin marketplace add /Users/rocky/Documents/dev/resources/plugin/claude/my-ai-tools

# 2. Install the plugin
claude plugin install my-ai-tools@rocky-personal
```

## Structure

```
my-ai-tools/
├── .claude-plugin/
│   ├── plugin.json         ← plugin manifest
│   └── marketplace.json    ← self-hosted local marketplace
├── skills/
│   └── show-me-the-harness/
│       ├── SKILL.md
│       ├── examples.md
│       └── README.md
└── README.md
```
