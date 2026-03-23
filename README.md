# my-ai-tools

Rocky의 개인 Claude Code 플러그인 마켓플레이스 — 여러 플러그인을 관리하는 모노레포.

## 플러그인 목록

| 플러그인 | 버전 | 설명 |
|---|---|---|
| `harness` | 1.0.5 | 현재 세션에서 사용 가능한 모든 도구/스킬/MCP 서버 목록 출력 |
| `council-review` | 0.1.0 | Gemini + Codex 병렬 비평 루프 (사용자 승인 게이트 포함) |

## 설치

```bash
# 1. 로컬 마켓플레이스로 등록
claude plugin marketplace add /Users/rocky/Documents/dev/resources/plugin/claude/my-ai-tools

# 2. 플러그인 설치
claude plugin install harness@rocky-personal
claude plugin install council-review@rocky-personal
```

## 구조

```
my-ai-tools/
├── .claude-plugin/
│   └── marketplace.json        ← 로컬 마켓플레이스 레지스트리
├── plugins/
│   ├── harness/                ← 도구/스킬 목록 조회 플러그인
│   │   ├── .claude-plugin/plugin.json
│   │   └── skills/show-me-the-harness/
│   └── council-review/         ← 멀티모델 코드 리뷰 플러그인
│       ├── .claude-plugin/plugin.json
│       └── skills/council-review/
└── README.md
```
