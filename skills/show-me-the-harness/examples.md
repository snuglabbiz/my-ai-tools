# Show Me The Harness — Examples

## Example Output (This Environment, 2026-03-21)

The following is a representative output based on the actual environment where this skill was created.

---

# Show Me The Harness
> Available Capabilities Inventory — Claude Code Session · 2026-03-21

---

## 1. Summary

| Category | Count | Status |
|---|---|---|
| Built-in tools (confirmed) | ~10 | ✓ Active |
| Deferred tools (schema not loaded) | ~30 | ◌ On-demand |
| MCP servers | 4 | (see §6) |
| MCP-injected tools | ~25+ | ✓ Active (playwright) |
| Skills (plugin) | 24 | ✓ Active |
| Skills (user-defined) | 1 | ✓ Active (this skill) |
| Skills (project) | 0 | — |
| Commands (plugin) | 8 | ✓ Active |
| Commands (user/project legacy) | 0 | — |
| Subagents (plugin) | 12 | ✓ Active |
| Subagents (user/project) | 0 | — |
| Hooks configured | 0 | — |
| Installed plugins | 18 | ✓ user scope |

---

## 3. Skills (Partial List)

| Skill Name | Plugin | Invocation | Scope | Description |
|---|---|---|---|---|
| show-me-the-harness | (user) | "show me the harness" | user | This inventory skill |
| plugin-structure | plugin-dev | `plugin-dev:plugin-structure` | user | Plugin directory layout guidance |
| skill-development | plugin-dev | `plugin-dev:skill-development` | user | Skill creation best practices |
| hook-development | plugin-dev | `plugin-dev:hook-development` | user | Hook implementation guidance |
| agent-development | plugin-dev | `plugin-dev:agent-development` | user | Agent creation guidance |
| command-development | plugin-dev | `plugin-dev:command-development` | user | Command creation guidance |
| mcp-integration | plugin-dev | `plugin-dev:mcp-integration` | user | MCP server integration |
| plugin-settings | plugin-dev | `plugin-dev:plugin-settings` | user | Plugin settings pattern |
| skill-creator | skill-creator | `skill-creator:skill-creator` | user | Create / evaluate skills |
| karpathy-guidelines | andrej-karpathy-skills | `andrej-karpathy-skills:karpathy-guidelines` | user | LLM coding mistake prevention |
| mgrep | mgrep | `mgrep:mgrep` | user | Mandatory search replacement |
| agent-council | agent-council | `agent-council:agent-council` | user | Multi-AI opinion synthesis |
| metamedium | clarify | `clarify:metamedium` | user | Content vs form reframing |
| unknown | clarify | `clarify:unknown` | user | 4-quadrant blind spot analysis |
| vague | clarify | `clarify:vague` | user | Vague → actionable spec |
| dev-scan | dev | `dev:dev-scan` | user | Dev community reactions |
| tech-decision | dev | `dev:tech-decision` | user | Technical decision analysis |
| review | interactive-review | `interactive-review:review` | user | Interactive web UI review |
| kakaotalk | kakaotalk | `kakaotalk:kakaotalk` | user | KakaoTalk messaging |
| history-insight | session-wrap | `session-wrap:history-insight` | user | Session history capture |
| session-analyzer | session-wrap | `session-wrap:session-analyzer` | user | Post-hoc session analysis |
| session-wrap | session-wrap | `session-wrap:session-wrap` | user | Session wrap-up workflow |
| team-assemble | team-assemble | `team-assemble:team-assemble` | user | Dynamic agent team assembly |
| youtube-digest | youtube-digest | `youtube-digest:youtube-digest` | user | YouTube transcript + quiz |

---

## 4. Commands

| Command | Plugin | Invocation | Scope |
|---|---|---|---|
| create-plugin | plugin-dev | `/plugin-dev:create-plugin` | user |
| ralph-loop | ralph-loop | `/ralph-loop:ralph-loop` | user |
| cancel-ralph | ralph-loop | `/ralph-loop:cancel-ralph` | user |
| help (ralph) | ralph-loop | `/ralph-loop:help` | user |
| hookify | hookify | `/hookify:hookify` | user |
| configure (hookify) | hookify | `/hookify:configure` | user |
| list (hookify) | hookify | `/hookify:list` | user |
| help (hookify) | hookify | `/hookify:help` | user |
| setup (claude-hud) | claude-hud | `/claude-hud:setup` | user |
| configure (claude-hud) | claude-hud | `/claude-hud:configure` | user |
| wrap | session-wrap | `/session-wrap:wrap` | user |

---

## 5. Subagents (Plugin-Provided)

| Agent Name | Plugin | Description |
|---|---|---|
| agent-creator | plugin-dev | Generates plugin agent configurations |
| skill-reviewer | plugin-dev | Reviews skill quality and best practices |
| plugin-validator | plugin-dev | Validates plugin structure |
| automation-scout | session-wrap | Detects automation opportunities |
| doc-updater | session-wrap | Analyzes documentation update needs |
| duplicate-checker | session-wrap | Phase 2 validation for session wrap |
| learning-extractor | session-wrap | Extracts TIL-format learnings |
| followup-suggester | session-wrap | Suggests next-session tasks |
| decision-synthesizer | dev | Synthesizes technical decisions |
| codebase-explorer | dev | Deep codebase exploration |
| tradeoff-analyzer | dev | Analyzes architectural tradeoffs |
| docs-researcher | dev | Documentation research |

---

## 6. MCP Servers

| Server | Plugin-backed | Status | Notes |
|---|---|---|---|
| playwright | No | ✓ Connected | `npx @playwright/mcp@latest` |
| plugin:interactive-review:interactive_review | Yes (interactive-review) | ✓ Connected | `uv run ...server.py` |
| claude.ai Gmail | No | ⚠ Needs auth | Remote MCP, auth required |
| claude.ai Google Calendar | No | ⚠ Needs auth | Remote MCP, auth required |

---

## 7. Installed Plugins Registry

| Plugin | Marketplace | Version | Scope |
|---|---|---|---|
| ralph-loop | claude-plugins-official | 61c0597 | user |
| plugin-dev | claude-plugins-official | 61c0597 | user |
| skill-creator | claude-plugins-official | 61c0597 | user |
| explanatory-output-style | claude-plugins-official | 61c0597 | user |
| hookify | claude-plugins-official | 61c0597 | user |
| andrej-karpathy-skills | karpathy-skills | 1.0.0 | user |
| claude-hud | claude-hud | 0.0.10 | user |
| mgrep | Mixedbread-Grep | 0.0.0 | user |
| agent-council | team-attention-plugins | 1.0.0 | user |
| clarify | team-attention-plugins | 2.0.0 | user |
| dev | team-attention-plugins | 1.1.0 | user |
| doubt | team-attention-plugins | 1.0.0 | user |
| interactive-review | team-attention-plugins | 1.0.4 | user |
| kakaotalk | team-attention-plugins | 1.0.0 | user |
| say-summary | team-attention-plugins | 1.0.0 | user |
| session-wrap | team-attention-plugins | 1.0.0 | user |
| team-assemble | team-attention-plugins | 1.0.0 | user |
| youtube-digest | team-attention-plugins | 0.2.0 | user |

---

## Invocation Examples

```
User: "show me the harness"
User: "what can you use?"
User: "harness"
User: "available-tools"
User: "도구 목록 보여줘"
User: "뭘 쓸 수 있어?"
User: "list your capabilities"
User: "what plugins are active?"
User: "what MCP servers are running?"
```

All of the above should trigger the `show-me-the-harness` skill.
