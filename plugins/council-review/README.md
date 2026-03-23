# council-review

Claude가 생성한 스펙/계획/코드를 **gemini + codex가 병렬로 비평**하고,
사용자 승인 게이트 후 Claude가 수정하는 반복 검증 루프 플러그인.

## 기능

- `/council-review [spec|plan|code]` 슬래시 커맨드로 수동 호출
- gemini + codex 병렬 비평 → Claude가 합산 리포트 생성
- 심각도별 이슈 분류: 🔴 Critical / 🟠 Major / 🟡 Minor
- 승인 게이트 → Claude 수정 → 재검증 루프 (최대 3회)
- Critical/Major 없으면 ✅ LGTM 자동 종료

## 전제 조건

- **agent-council 플러그인** 설치 권장 (`team-attention-plugins`)
  - 미설치 시 Claude가 gemini/codex 역할을 시뮬레이션하는 폴백 모드로 동작

## 사용 예시

```
/council-review spec        ← 최근 생성한 요구사항 명세 검증
/council-review plan        ← 구현 계획 검증
/council-review code        ← 최근 생성 코드 검증
/council-review             ← 인자 없이 호출 시 최근 아티팩트 자동 감지
```

트리거 키워드로도 자동 활성화됩니다:
- "검증 돌려줘", "빡빡하게 검토해줘"
- "gemini codex 리뷰", "멀티모델 리뷰"
- "council review"

## 구조

```
council-review/
├── .claude-plugin/plugin.json
└── skills/council-review/
    ├── SKILL.md                        ← 실행 프로토콜
    └── references/
        └── review-prompts.md           ← 단계별 검증 체크리스트
```
