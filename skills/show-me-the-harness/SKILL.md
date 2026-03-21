---
name: show-me-the-harness
description: >
  Show all available capabilities in the current Claude Code session —
  an "available capabilities inventory" covering built-in tools, skills
  (plugin-sourced and user-defined), legacy commands, subagents, MCP servers,
  and plugin-backed tool surfaces. Trigger when user says "show me the harness",
  "harness", "/tools", "available-tools", "what can you use", "what tools do
  you have", "show capabilities", "list everything available", "내가 쓸 수 있는 게 뭐야",
  "뭘 쓸 수 있어", "사용 가능한 도구 보여줘", "도구 목록", or any variant asking
  Claude to enumerate its current session capabilities.
aliases:
  - harness
  - tools
  - available-tools
  - what-can-you-use
version: 1.0.0
author: show-me-the-harness
---

# Show Me The Harness

**Available Capabilities Inventory** — enumerate every tool surface accessible in the current Claude Code session and render a structured Markdown report.

---

## Purpose

When a user invokes this skill, Claude must self-inspect the current runtime environment and produce a human-readable, table-driven inventory of **everything callable in this session**. No guessing. No hallucinating tool names. Only items confirmed via runtime commands or actual filesystem paths.

---

## When to Invoke

Trigger this skill whenever the user's message clearly asks for an enumeration of available tools, capabilities, or extensions — regardless of exact phrasing. Common triggers:

- `show me the harness` / `harness`
- `what can you use` / `available-tools` / `/tools`
- `뭘 쓸 수 있어` / `도구 목록` / `사용 가능한 기능`
- "list everything available to you in this session"
- "what plugins / skills / MCP servers are active?"

Do NOT trigger for questions about a *specific* tool (e.g., "how do I use mgrep?") — those should be answered directly.

---

## Detection Protocol

Execute the following steps in order. Failures at any step are non-fatal — skip and continue.

### Step 1 — MCP Servers (runtime, highest confidence)

```bash
claude mcp list
```

Parse output for:
- Server name
- Transport / command
- Status (`✓ Connected` | `! Needs authentication` | other)
- Detect plugin-backed servers: name pattern `plugin:<plugin-name>:<server-name>`

### Step 2 — Installed Plugins (metadata, high confidence)

Read `~/.claude/plugins/installed_plugins.json`.

For each entry, extract:
- Plugin key format: `<plugin-name>@<marketplace>`
- `scope` (user / project)
- `installPath` — the **active** version path
- `version`

Use `installPath` for all subsequent file-system traversal. Ignore older cached versions (other subdirectories under the plugin name directory).

### Step 3 — Skills (filesystem, from active plugin paths)

For each active `installPath` from Step 2:

```
<installPath>/skills/<skill-name>/SKILL.md
```

From each `SKILL.md`, extract:
- `name:` field (frontmatter)
- `description:` field (frontmatter, first 80 chars)
- Invocation: `<plugin-name>:<skill-name>` (namespace format used in system prompt)

Also scan:
- `~/.claude/skills/` — user-defined skills (scope: user)
- `.claude/skills/` (relative to CWD) — project-level skills (scope: project)

### Step 4 — Commands (filesystem, from active plugin paths)

For each active `installPath`:

```
<installPath>/commands/<command-name>.md
```

Extract invocation name from filename (strip `.md`).
Invocation format: `/<plugin-name>:<command-name>`

Also scan:
- `~/.claude/commands/` — user commands
- `.claude/commands/` (relative to CWD) — project commands
- Flag as "legacy command" if outside plugin system

### Step 5 — Subagents (filesystem, from active plugin paths)

For each active `installPath`:

```
<installPath>/agents/<agent-name>.md
```

From each agent file, extract `description:` frontmatter line (first 60 chars).
Invocation: used by Claude automatically (not slash-invoked by user).

Also scan:
- `~/.claude/agents/`
- `.claude/agents/` (relative to CWD)

### Step 6 — Built-in Tools

Do NOT enumerate these from documentation memory. Instead, state:
> "The following tools were observed as callable in this session based on the tool list provided by the harness."

List the tools visible in the current session's tool list (the Agent tool list you can introspect). Categorize:
- **Core I/O**: Read, Write, Edit, Glob, Grep, Bash
- **Web**: WebFetch, WebSearch
- **Session management**: Agent, Task*, Cron*, ExitPlanMode, EnterPlanMode, Skill, ToolSearch
- **MCP-injected**: Any `mcp__*` tools
- **Deferred**: Tools listed in `<available-deferred-tools>` block (not yet schema-loaded)

### Step 7 — Hooks & Permissions (settings)

Read `~/.claude/settings.json`:
- `hooks` key → list configured event handlers
- `permissions` key → any allow/deny rules

If hooks are present, note which events are intercepted.

---

## Output Format

Render the full report in this exact structure. Do not skip sections — use "None detected" for empty sections.

```markdown
# Show Me The Harness
> Available Capabilities Inventory — Claude Code Session · {DATE}

---

## 1. Summary

| Category | Count | Status |
|---|---|---|
| Built-in tools (confirmed) | N | ✓ Active |
| Deferred tools (schema not loaded) | N | ◌ On-demand |
| MCP servers | N | (see §6) |
| MCP-injected tools | N | ✓ Active |
| Skills (plugin) | N | ✓ Active |
| Skills (user-defined) | N | — |
| Skills (project) | N | — |
| Commands (plugin) | N | ✓ Active |
| Commands (user/project legacy) | N | — |
| Subagents (plugin) | N | ✓ Active |
| Subagents (user/project) | N | — |
| Hooks configured | N | — |
| Unresolved items | N | ⚠ See §8 |

---

## 2. Built-in Tools

> These tools are confirmed callable in this session.

| Name | Category | Notes |
|---|---|---|
| Read | Core I/O | Read files |
| ... | | |

### Deferred Tools (available but schema not loaded)
> These appear in `<available-deferred-tools>`. Schema loads on first use via ToolSearch.

| Name | Notes |
|---|---|
| AskUserQuestion | Interactive prompts |
| ... | |

---

## 3. Skills

> Skills are auto-activated by Claude based on context match. Invocation: described in the skill's description.

| Skill Name | Plugin | Invocation | Scope | Description |
|---|---|---|---|---|
| show-me-the-harness | (user) | "show me the harness" | user | This skill |
| ... | | | | |

---

## 4. Commands (Slash-Invocable)

> Commands are explicitly invoked with `/plugin-name:command-name` or `/command-name`.

| Command | Plugin | Invocation | Scope | Notes |
|---|---|---|---|---|
| create-plugin | plugin-dev | `/plugin-dev:create-plugin` | user | |
| ... | | | | |

### Legacy Commands (outside plugin system)
| Command | Path | Invocation | Notes |
|---|---|---|---|
| (none detected) | — | — | |

---

## 5. Subagents

> Subagents are invoked automatically by Claude Code or via the Agent tool. Not directly slash-invocable by users.

| Agent Name | Plugin | Scope | Description |
|---|---|---|---|
| agent-creator | plugin-dev | user | Create new plugin agents |
| ... | | | |

---

## 6. MCP Servers & Plugin-Backed Tools

> MCP servers expose additional tools to Claude. Plugin-backed = installed via plugin system.

| Server | Plugin-backed | Scope | Transport | Status | Notes |
|---|---|---|---|---|---|
| playwright | No | user | npx | ✓ Connected | Provides browser automation tools |
| plugin:interactive-review:... | Yes (interactive-review) | user | uv run | ✓ Connected | |
| claude.ai Gmail | No | user | https | ⚠ Needs auth | |
| claude.ai Google Calendar | No | user | https | ⚠ Needs auth | |

### MCP-Injected Tools (mcp__ prefix)
| Tool Name | MCP Server | Status |
|---|---|---|
| mcp__playwright__browser_click | playwright | ✓ Active |
| ... | | |

---

## 7. Installed Plugins (Registry)

> Source of truth: `~/.claude/plugins/installed_plugins.json`

| Plugin | Marketplace | Scope | Version | Components |
|---|---|---|---|---|
| plugin-dev | claude-plugins-official | user | 61c0597... | 7 skills, 3 agents, 1 command |
| ... | | | | |

---

## 8. Hooks & Permission Overrides

| Event | Handlers | Effect |
|---|---|---|
| (none configured) | 0 | All tool calls proceed normally |

---

## 9. Unresolved / Needs Manual Check

| Item | Reason | Suggested Check |
|---|---|---|
| Built-in tool list completeness | Tool availability varies by session/permission | Check `/help` or ask Claude directly |
| MCP tool names for auth-gated servers | Cannot enumerate tools without auth | Authenticate and re-run `claude mcp list` |

---

## 10. Practical Usage — Quick Reference

Top callable items right now:

| What you want | How to invoke |
|---|---|
| Explore codebase | Ask naturally, or `/plugin-dev:create-plugin` |
| Review a file interactively | `interactive-review:review` skill |
| Wrap up session | `session-wrap:wrap` skill |
| Create a new agent | `plugin-dev:agent-creator` subagent |
| Run browser automation | `mcp__playwright__browser_*` tools |
| Search code | `mgrep:mgrep` skill |
| YouTube summary | `youtube-digest:youtube-digest` skill |
| Ask multiple AIs | `agent-council:agent-council` skill |
```

---

## Fallback Rules

| Condition | Behavior |
|---|---|
| `claude mcp list` fails / not available | Mark MCP section as "Runtime check unavailable — filesystem scan only" |
| `~/.claude/plugins/installed_plugins.json` missing | Skip plugin registry, note "Plugin manifest not found" |
| Permission denied on any path | Silently skip, add item to §9 Unresolved |
| Empty directory (no skills/agents/commands) | Omit the subsection, do not show empty tables |
| Skill found in multiple scopes (user + project) | Show both rows, note scope difference |
| Duplicate name across plugins | Show all rows with their respective plugin column |

**Never**:
- List tool names from memory that you cannot confirm are present
- Mark auth-required MCP tools as "✓ Active"
- Guess at plugin version numbers
- Show cached/older plugin versions as active

---

## Accuracy Badges

Use these inline to indicate confidence level:

- `✓ confirmed at runtime` — came from `claude mcp list` or active tool list
- `✓ confirmed on disk` — file was found and read
- `◌ metadata only` — sourced from installed_plugins.json, file not individually verified
- `⚠ needs auth` — MCP server listed but requires authentication
- `✗ not found` — path checked, nothing there

---

## Post-Output Note

After rendering the inventory, add this footer:

```
---
*Report generated by `show-me-the-harness` skill · Detection: runtime + filesystem + metadata*
*Re-run after installing plugins or restarting Claude Code for fresh results.*
```
