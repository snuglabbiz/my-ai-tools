---
name: show-me-the-harness
description: >
  This skill should be used when the user asks to enumerate all available tools,
  capabilities, plugins, skills, commands, subagents, or MCP servers in the
  current Claude Code session. Common triggers: "show me the harness", "harness",
  "what can you use", "what tools do you have", "show capabilities",
  "list everything available", "내가 쓸 수 있는 게 뭐야", "뭘 쓸 수 있어",
  "사용 가능한 도구 보여줘", "도구 목록", or any similar enumeration request.
aliases:
  - harness
  - tools
  - available-tools
  - what-can-you-use
version: 1.0.5
author: rocky
---

# Show Me The Harness

**Available Capabilities Inventory** — enumerate every tool surface accessible in the current Claude Code session and render a structured Markdown report.

---

## Purpose

When this skill is invoked, self-inspect the current runtime environment and produce a human-readable, emoji-enhanced inventory of **everything callable in this session**. No guessing. No hallucinating tool names. Only items confirmed via runtime commands or actual filesystem paths.

---

## When to Invoke

Trigger whenever the user asks to enumerate available tools, capabilities, or extensions — regardless of exact phrasing.

Do NOT trigger for questions about a *specific* tool (e.g., "how do I use mgrep?") — those should be answered directly.

---

## Detection Protocol

**Speed rule**: Maximize parallelism. All independent data sources must be fetched in a single parallel tool call batch. Never fetch sequentially what can be fetched at once.

**Round budget**: This skill MUST complete data collection in exactly **2 tool-call rounds**. Any 3rd round is a bug in execution.

### Phase 1 — Parallel bootstrap (single tool-call batch, 4 calls)

Launch ALL of the following simultaneously (one message, four tool calls):

1. **`timeout 15 claude mcp list`** (Bash) — MCP server status
2. **Read `~/.claude/plugins/installed_plugins.json`** — active plugin paths + versions
3. **Read `~/.claude/settings.json`** — hooks, permissions
4. **Read `references/output-format.md`** (from this skill's base directory) — emoji legend + report template

### Phase 2 — Single bash call: find + extract in one pipeline

From the `installed_plugins.json` result, extract all active `installPath` values.
Then run **exactly one** bash command that finds files AND extracts frontmatter in the same pipeline:

```bash
find <installPath1> <installPath2> ... \
  ~/.claude/skills/ ~/.claude/commands/ ~/.claude/agents/ \
  .claude/skills/ .claude/commands/ .claude/agents/ \
  \( -name "SKILL.md" -o \( -name "*.md" -path "*/commands/*" \) -o \( -name "*.md" -path "*/agents/*" \) \) \
  2>/dev/null | sort | while IFS= read -r f; do
    echo "=FILE= $f"
    head -10 "$f" | grep -E "^(name|description):"
done
```

**Critical constraints**:
- Do NOT run find separately then extract separately — that creates an illegal 3rd round
- Do NOT use Glob tool for plugin cache paths — use bash find directly
- Do NOT read individual SKILL.md files one by one

### Phase 3 — Classify results (mental step, no tool calls)

From the Phase 2 output, classify each file in memory:
- Path contains `/skills/` → skill (extract plugin name from path)
- Path contains `/commands/` → command (invocation: `/<plugin>:<filename-without-.md>`)
- Path contains `/agents/` → agent
- Under `~/.claude/` but not in plugin cache → user-level (legacy)
- Under CWD's `.claude/` → project-level

No tool calls in this phase. Proceed directly to rendering the report.

---

## Output Format

**Language rule**: All output in Korean. Descriptions, notes, section headings in Korean. Preserve English identifiers as-is.

**Emoji rule**: Use emojis consistently per the legend already read in Phase 1 (`references/output-format.md`). Every section header and status badge must include its emoji.

Use the report template from `references/output-format.md` (already loaded in Phase 1 — do NOT re-read it).

Render all 11 sections. Do not skip any — use "감지되지 않음" for empty sections.

---

## Fallback Rules

| 조건 | 처리 방식 |
|---|---|
| `claude mcp list` 실패 | 🔌 MCP 섹션을 "⚠️ 런타임 확인 불가 — 파일시스템 스캔만 수행"으로 표시 |
| `installed_plugins.json` 없음 | 플러그인 레지스트리 건너뜀, "❌ 플러그인 매니페스트 없음" 표시 |
| 경로 접근 권한 거부 | 조용히 건너뜀, ⚠️ §9 미확인 항목에 추가 |
| 빈 디렉토리 | 해당 하위 섹션 생략, 빈 테이블 표시 금지 |
| 동일 스킬이 여러 범위에서 발견됨 | 두 행 모두 표시, 범위 차이 명기 |

**절대 하지 말 것**:
- 현재 세션에서 확인할 수 없는 도구명을 기억에서 꺼내 나열하기
- 🔐 인증 필요 MCP 도구를 "✅ 활성"으로 표시하기
- 플러그인 버전 번호 추측하기
- 캐시된/구버전 플러그인을 활성으로 표시하기

---

## 출력 후 푸터

```
---
*🎪 `show-me-the-harness` 스킬로 생성된 보고서 · 탐지 방식: ✅ 런타임 + 📂 디스크 + 📋 메타데이터*
*플러그인 설치 또는 Claude Code 재시작 후 최신 결과를 얻으려면 다시 실행하세요.*
```
