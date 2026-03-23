# my-ai-tools

Rocky's personal Claude Code plugin marketplace — a mono-repo of Claude Code plugins.

## Repo Structure

```
my-ai-tools/
├── .claude-plugin/
│   └── marketplace.json        ← self-hosted local marketplace registry
├── plugins/
│   ├── harness/                ← show-me-the-harness capability inventory skill
│   │   ├── .claude-plugin/plugin.json
│   │   └── skills/show-me-the-harness/
│   └── council-review/         ← multi-model (gemini + codex) review loop
│       ├── .claude-plugin/plugin.json
│       └── skills/council-review/
└── README.md
```

## Plugin Development Conventions

- Each plugin lives under `plugins/<plugin-name>/`
- Plugin manifest: `plugins/<plugin-name>/.claude-plugin/plugin.json`
- Skills live at: `plugins/<plugin-name>/skills/<skill-name>/SKILL.md`
- Register new plugins in `.claude-plugin/marketplace.json`

## Local Installation

```bash
# Register this repo as a local marketplace
claude plugin marketplace add /Users/rocky/Documents/dev/resources/plugin/claude/my-ai-tools

# Install a specific plugin
claude plugin install harness@rocky-personal
claude plugin install council-review@rocky-personal
```

## Plugins

| Plugin | Version | Description |
|---|---|---|
| `harness` | 1.0.5 | Enumerates all tools/skills/MCP servers in the current session |
| `council-review` | 0.1.0 | Gemini + Codex parallel critic loop with user approval gate |
