---
name: council-review
description: >
  Use this skill when the user wants strict multi-model validation of a spec,
  implementation plan, or generated code. Natural language triggers: "council review",
  "검증 돌려줘", "빡빡하게 검토해줘", "gemini codex 리뷰", "멀티모델 리뷰",
  "다른 모델한테 검토받자", "크로스 리뷰". Slash command: /council-review.
  Runs gemini and codex in parallel as critics, presents a severity-ranked
  feedback report, waits for user approval, then Claude revises and re-runs
  until no Critical/Major issues remain.
argument-hint: "[spec|plan|code] [파일경로 or 인라인 내용]"
allowed-tools:
  - Bash
  - Read
  - Write
  - Edit
  - AskUserQuestion
---

# Council Review

gemini + codex를 병렬 비평가로 실행하여 Claude가 생성한 아티팩트를 엄격히 검증하고,
승인 게이트 기반 수정 루프를 반복한다.

## 실행 프로토콜

### Step 0 — 검증 대상 파악

인자가 제공된 경우 그대로 사용한다. 인자가 없으면 다음 순서로 자동 감지한다:

1. 최근 대화에서 Claude가 작성한 마지막 아티팩트 (스펙 문서 / 계획 / 코드 블록)
2. 없으면 AskUserQuestion으로 사용자에게 검증 대상 입력 요청

**단계 분류**:
- `spec` — 요구사항 문서, 기능 명세, API 계약
- `plan` — 구현 계획, 단계별 전략, 아키텍처 결정
- `code` — 실제 코드 파일, 함수, 모듈

### Step 1 — 비평 프롬프트 구성

`references/review-prompts.md`에서 해당 단계의 체크리스트를 로드한다.
검증 대상 텍스트와 체크리스트를 결합하여 council 프롬프트를 구성한다:

```
당신은 엄격한 시니어 엔지니어 비평가입니다.
아래 [단계]를 다음 관점에서 빡빡하게 검토하세요.

[체크리스트]

[검증 대상 텍스트]

각 이슈를 다음 형식으로 출력하세요:
🔴 Critical | 🟠 Major | 🟡 Minor
이슈 번호. [관점] [제목]: [구체적 설명] → [개선 방향]

이슈가 없는 항목은 생략하고, 마지막에 총평 한 줄을 추가하세요.
```

### Step 2 — gemini + codex 병렬 실행

**전제 조건 확인**: `agent-council` 플러그인(team-attention-plugins) 설치 여부를 먼저 확인한다.
- 설치됨: council.sh를 통해 실제 gemini + codex 병렬 실행
- 미설치: Claude가 두 모델 역할을 시뮬레이션 (gemini 역할=아키텍처/설계, codex 역할=코드품질/테스트)

agent-council의 council.sh를 사용하여 병렬 실행한다.

```bash
COUNCIL=$(ls -d ~/.claude/plugins/cache/team-attention-plugins/agent-council/*/skills/agent-council 2>/dev/null | sort -V | tail -1)

JOB_DIR=$("$COUNCIL/scripts/council.sh" start "$PROMPT")

# 완료까지 폴링 (최대 5분)
for i in $(seq 1 60); do
  sleep 5
  STATE=$(node "$COUNCIL/scripts/council-job.js" status --json "$JOB_DIR" 2>/dev/null \
    | python3 -c "import sys,json; print(json.load(sys.stdin).get('overallState',''))" 2>/dev/null)
  [ "$STATE" = "done" ] || [ "$STATE" = "error" ] && break
done

"$COUNCIL/scripts/council.sh" results "$JOB_DIR"
"$COUNCIL/scripts/council.sh" clean "$JOB_DIR"
```

council.sh가 없거나 실패하면, Claude가 직접 각 모델 관점에서 시뮬레이션한다
(gemini 역할: 아키텍처·설계, codex 역할: 코드품질·테스트).

### Step 3 — 비평 합산 리포트 생성

두 모델의 결과를 합산하여 다음 형식으로 리포트를 출력한다:

```
## 🔍 Council Review Report — [단계] ([날짜])

### 🔴 Critical (즉시 수정 필수)
1. [이슈] (gemini + codex 공통 지적)

### 🟠 Major (수정 강력 권장)
2. [이슈] (gemini 지적)
3. [이슈] (codex 지적)

### 🟡 Minor (선택적 개선)
4. [이슈]

---
gemini 총평: [한 줄]
codex 총평: [한 줄]

**이슈 요약**: 🔴 N개 · 🟠 N개 · 🟡 N개
```

중복 이슈는 "gemini + codex 공통"으로 표시하여 병합한다.
이슈가 전혀 없으면 `✅ LGTM — 두 모델 모두 문제 없음`으로 종료한다.

### Step 4 — 승인 게이트

Critical 또는 Major 이슈가 존재하면 AskUserQuestion으로 확인한다:

```
질문: "수정을 진행할까요?"
옵션:
  - "수정 진행" → Step 5로
  - "리포트만 확인" → 리포트 전달 후 종료
  - "Minor만 남겼으면 충분" → 종료 (LGTM 처리)
```

Critical/Major가 없으면 자동으로 `✅ LGTM` 종료한다.

### Step 5 — Claude 수정 및 재검증

1. 리포트의 Critical/Major 이슈를 반영하여 아티팩트를 수정한다
2. 수정 내역을 간략히 설명한다 (`[이슈 번호] → [수정 내용]` 형식)
3. Step 1로 돌아가 재검증을 실행한다
4. 루프는 Critical/Major가 0이 될 때까지 반복한다 (최대 3회)
5. 3회 후에도 Critical이 남으면 사용자에게 수동 검토를 요청한다

## 단계별 검증 체크리스트 요약

체크리스트 전문은 `references/review-prompts.md`를 참조한다.

| 단계 | 주요 검증 항목 |
|---|---|
| `spec` | 요구사항 완결성, 모순·누락, 비기능 요구사항, 경계 조건 |
| `plan` | 단계 순서 논리, 리스크 식별, 롤백 전략, 의존성 |
| `code` | 로직 정확성, 아키텍처 원칙, 테스트 커버리지, 에러 처리 |

## 예시

```
/council-review spec

/council-review plan

/council-review code src/service/UserService.java

/council-review  ← 인자 없이 호출 시 최근 아티팩트 자동 감지
```
