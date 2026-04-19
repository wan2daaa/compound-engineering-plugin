# Compound Engineering 개발(Develop) Skills 가이드 (한국어)

이 문서는 `compound-engineering` 플러그인이 제공하는 "개발(develop)" 관련
skills 전체를 한국어로 정리한 레퍼런스다. 플러그인에는 단일 `ce-develop`
skill이 없다. 대신 **Core Workflow 9개** + **다양한 보조 skills**로 개발
사이클 전반을 구성한다.

원본 정의는 각 skill의 `SKILL.md` 프론트매터와
[`plugins/compound-engineering/README.md`](../../../plugins/compound-engineering/README.md)를
따른다. 이 문서는 그 내용을 한국어 사용자 관점에서 요약·재구성한 것이다.

## 철학 요약: Compounding Engineering

Compounding Engineering의 핵심 전제: **매 개발 단위가 이전보다 쉬워져야 한다.**

- 반복되는 작업은 skill로 캡슐화한다.
- 문제를 해결할 때마다 교훈을 `docs/solutions/`에 문서화한다.
- 다음 번 유사 문제에 다시 부딪히면 기존 학습을 재활용하거나
  `/ce-compound-refresh`로 갱신한다.

즉, "하나의 기능을 만든다"로 끝나지 않고 **팀 지식과 자동화가 같이 축적되는
개발 파이프라인**을 지향한다.

## 1. Core Workflow — 개발 사이클

실제 피처 개발 흐름에서 가장 많이 쓰이는 9개 skill이다. 아래 순서가 기본
진행이며, 필요에 따라 특정 단계만 사용해도 무방하다.

### 1.1 `/ce-ideate` — 아이디어 발산 + 비판

- 위치: `plugins/compound-engineering/skills/ce-ideate/SKILL.md`
- 목적: 특정 주제/제품 영역에서 근거 있는 아이디어를 생성하고, 적대적 필터로
  강한 후보만 남긴다.
- 트리거: "뭐 개선할까", "아이디어 줘", "ideate on X", "surprise me".
- 인자: `[feature, focus area, or constraint]`.
- 산출물: 날짜 기반 ideation 문서.
- 언제 쓰나: 무엇을 만들지조차 모를 때, 가장 먼저.

### 1.2 `/ce-brainstorm` — 요구사항/범위 탐색

- 위치: `skills/ce-brainstorm/SKILL.md`
- 목적: 대화형 탐색을 거쳐 right-sized 요구사항 문서를 만든다. 문제 framing과
  방향 결정에 초점.
- 트리거: "let's brainstorm", 모호한 피처 요청, "help me think through X".
- 인자: `[feature idea or problem to explore]`.
- 산출물: 요구사항(brainstorm) 문서. `docs/brainstorms/` 권장.
- 언제 쓰나: 해야 할 일은 정해졌지만 **어떻게 정의할지** 모를 때.

### 1.3 `/ce-plan` — 구조화된 실행 계획

- 위치: `skills/ce-plan/SKILL.md`
- 목적: 다단계 작업(피처/연구/공부/이벤트)을 구조화하여 실행 가능한 plan으로
  만든다. 신뢰도(confidence) 자동 체크, 기존 plan을 "deepen"하는 모드도 지원
  (sub-agent 리뷰 반영).
- 트리거: "plan this", "create a plan", "break this down", "deepen the plan".
- 인자: `[feature description, requirements doc path, plan path to deepen, or any task]`.
- 산출물: 실행 가능 plan 문서. `docs/plans/` 권장.
- 언제 쓰나: brainstorm이 끝났거나, 요구사항이 분명하고 실행 경로만 필요할 때.

### 1.4 `/ce-work` — 계획 실행

- 위치: `skills/ce-work/SKILL.md`
- 목적: plan 문서를 기준으로 work item을 체계적으로 실행한다. 품질 유지와
  완료까지 끌고 가는 것이 목표.
- 트리거: 계획 문서 준비 완료 후.
- 인자: plan 문서 경로 또는 설명. 비우면 최신 plan을 자동 사용.
- 관련: `ce-work-beta` — 실험판 (본류 프로모션 대상).

### 1.5 `/ce-debug` — 근본 원인 기반 수정

- 위치: `skills/ce-debug/SKILL.md`
- 목적: 버그의 인과 사슬을 끝까지 추적하고, 테스트로 검증 가능한 가설을 세운
  뒤 test-first로 수정한다.
- 트리거: 에러 메시지/스택 트레이스/테스트 실패/"why is this failing"/
  "fix this bug".
- 인자: `[issue reference, error message, test path, or description of broken behavior]`.
- 언제 쓰나: `/ce-work` 도중 실패가 반복되거나, 외부 이슈 트래커(GitHub,
  Linear, Jira)에서 버그를 받았을 때.

### 1.6 `/ce-code-review` — PR 전 리뷰

- 위치: `skills/ce-code-review/SKILL.md`
- 목적: tiered persona agent를 병렬 실행 → 구조화된 JSON → merge/dedup 파이프
  라인 → 하나의 종합 리포트. 신뢰도 기반 gating.
- 트리거: PR 생성 직전, 또는 현재 브랜치 점검.
- 인자: 비우면 현재 브랜치 전체, 또는 PR 링크 직접 지정.
- 관련 agent: `agents/review/ce-*-reviewer.md` 20여개 (보안/성능/마이그레이션/
  테스트/아키텍처 등).

### 1.7 `/ce-compound` — 학습 문서화

- 위치: `skills/ce-compound/SKILL.md`
- 목적: 방금 해결한 문제를 `docs/solutions/`에 문서로 남겨 팀 지식으로
  축적한다. 병렬 sub-agent로 여러 관점에서 요약.
- 트리거: 디버깅/리뷰/기능 완료 후, 배운 점이 재사용 가치가 있을 때.
- 언제 쓰나: 같은 문제가 **다시 발생할 가능성이 있을 때** — 단일 패치로
  끝나면 PR 메시지로 충분, 반복 이슈면 compound 대상.

### 1.8 `/ce-compound-refresh` — 기존 학습 유지보수

- 위치: `skills/ce-compound-refresh/SKILL.md`
- 목적: `docs/solutions/`의 학습/패턴 문서를 현재 코드베이스와 대조해
  update/consolidate/replace/archive 여부를 결정.
- 트리거: "refresh my learnings", "audit docs/solutions/", ce-compound가
  구식 문서를 명시적으로 지목했을 때.
- 주의: 일반 리팩토링/디버깅/리뷰에는 동작시키지 않는다. `docs/solutions/`
  자체에 명시적으로 초점을 맞춘 경우만 사용.

### 1.9 `/ce-optimize` — 측정 기반 최적화 루프

- 위치: `skills/ce-optimize/SKILL.md` (사용 가이드:
  [`skills/ce-optimize/README.md`](../../../plugins/compound-engineering/skills/ce-optimize/README.md))
- 목적: measurable goal 정의 → 측정 scaffolding 구축 → 병렬 실험 →
  hard gates + LLM-as-judge → 수렴. Karpathy autoresearch에 영감.
- 대상 예: 클러스터링 품질, 검색 관련성, 빌드 성능, 프롬프트 품질, 다수의
  non-ML 측정 가능 목표.
- 인자: `[optimization spec YAML 경로 또는 목표 설명]`.

## 2. Research & Context — 외부 맥락 수집

| Skill | 한 줄 요약 |
|-------|-----------|
| `/ce-sessions` | Claude Code / Codex / Cursor 과거 세션을 질문 기반으로 검색. "전에 뭘 시도했지?" 류 질문에 답한다. |
| `/ce-slack-research` | Slack을 검색해 의사결정·제약·논의 흐름을 해석한 digest를 생성. 개별 메시지 나열이 아니라 종합 분석. |

`/ce-sessions`는 brainstorm/plan 단계에서 과거 시도를 확인할 때,
`/ce-slack-research`는 조직적 맥락(누가 무엇을 결정했나)이 필요할 때.

## 3. Git Workflow — 커밋·PR

| Skill | 요약 |
|-------|------|
| `ce-commit` | 가치 전달형 커밋 메시지로 단일 커밋 생성. |
| `ce-commit-push-pr` | 커밋 + push + PR 생성(또는 기존 PR 설명 갱신)을 한 번에. 설명 생성은 `ce-pr-description`에 위임. |
| `ce-pr-description` | 현재 브랜치 혹은 지정 PR에 대해 value-first 제목/본문을 생성. 다른 skill이 내부적으로 호출. |
| `ce-worktree` | Git worktree를 생성/전환/정리. 병렬 개발 격리. |
| `ce-clean-gone-branches` | 원격 tracking branch가 사라진 로컬 브랜치 정리. 관련 worktree도 함께 제거. |

일반 흐름: `/ce-work` → `/ce-code-review` → `/ce-commit-push-pr`.

## 4. Workflow Utilities — 개발 주변 작업

| Skill | 요약 |
|-------|------|
| `/ce-demo-reel` | UI/CLI 변경에 대한 GIF·터미널 녹화·스크린샷을 PR 설명용으로 수집. |
| `/ce-changelog` | 최근 main merge 기반 변경 로그 생성. 일/주 단위 옵션. |
| `/ce-resolve-pr-feedback` | PR 리뷰 코멘트의 타당성을 평가하고 병렬 수정. |
| `/ce-test-browser` | 현재 PR/브랜치에 영향받는 페이지만 골라 브라우저 테스트 수행. |
| `/ce-test-xcode` | XcodeBuildMCP로 iOS 시뮬레이터에서 빌드·테스트·크래시 확인. |
| `/ce-onboarding` | 신규 기여자를 위한 `ONBOARDING.md` 생성/갱신. |
| `/ce-setup` | 환경 진단 + 누락 CLI 설치 안내 + 저장소 로컬 설정 부트스트랩. |
| `/ce-update` | 플러그인 버전 확인 및 stale cache 정리(Claude Code 전용). |
| `/ce-release-notes` | 최근 플러그인 릴리스 요약, 또는 과거 릴리스에 대한 질문 답변(버전 인용 포함). |
| `/ce-report-bug` | 플러그인 자체의 버그 리포트 작성. |
| `/ce-todo-create` | 파일 기반 todo 생성. 세션 간 유지되는 durable work item. |
| `/ce-todo-triage` | pending todo를 리뷰·우선순위화·분류. |
| `/ce-todo-resolve` | 승인된 todo를 배치로 해결 (주로 리뷰·triage 이후). |

## 5. Development Frameworks — 언어·스택별 스타일

해당 스택으로 코드를 쓸 때 자동 또는 명시 호출된다.

| Skill | 요약 |
|-------|------|
| `ce-agent-native-architecture` | 에이전트가 일급 시민인 앱을 설계. MCP 도구, self-modifying 시스템, 루프 기반 outcome. |
| `ce-andrew-kane-gem-writer` | Andrew Kane 스타일의 미니멀한 Ruby gem 작성. |
| `ce-dhh-rails-style` | DHH/37signals 스타일 Ruby on Rails 코드 — REST 정통, fat model / thin controller, Hotwire. |
| `ce-dspy-ruby` | DSPy.rb로 type-safe LLM 애플리케이션 구축 (signatures, modules, agents, optimization). |
| `ce-frontend-design` | "AI slop"을 피한 진짜 디자인 품질의 웹 인터페이스 빌드. 스크린샷으로 검증. |

## 6. Review & Quality — 리뷰 계열

| Skill | 요약 |
|-------|------|
| `ce-doc-review` | 요구사항·계획 문서를 병렬 persona agent로 리뷰. 역할별(product/design/security 등) 피드백. |

코드 리뷰 본체는 `/ce-code-review`(Core Workflow). `ce-doc-review`는 **문서**
리뷰 전용.

## 7. Content & Collaboration — 글쓰기·협업

| Skill | 요약 |
|-------|------|
| `ce-every-style-editor` | Every 스타일 가이드에 맞춘 카피 라인-바이-라인 리뷰. |
| `ce-proof` | Proof 협업 에디터 기반 HITL(문서 공유·코멘트·반복). ce-brainstorm/ce-ideate/ce-plan 산출물의 리뷰 surface로 사용. |

## 8. Automation & Tools

| Skill | 요약 |
|-------|------|
| `ce-gemini-imagegen` | Gemini API(Nano Banana Pro)로 이미지 생성·편집·스타일 전이·로고·목업. |

## 9. Beta / Experimental

| Skill | 요약 |
|-------|------|
| `/ce-polish-beta` | `/ce-code-review` 이후 dev server를 띄워 브라우저에서 직접 확인하며 다듬는 HITL polish 단계. 과도하게 큰 작업에 대해 stacked-PR seed 출력. |
| `/lfg` | 완전 자율 엔지니어링 워크플로. 피처 설명 하나로 ideate → plan → work → review → PR까지. |

Beta skill은 `-beta` suffix를 붙이고 자동 트리거를 막기 위해
`disable-model-invocation: true`를 쓸 수 있다. 자세한 규칙은
`docs/solutions/skill-design/` 참고.

## 10. 전형적 개발 Flow

```
/ce-ideate          (선택)       # 무엇을 할지 모를 때
      ->
/ce-brainstorm                    # 요구사항·범위 정의
      ->
/ce-plan                          # 실행 계획 수립
      ->
/ce-work            <-> /ce-debug # 실행 (막히면 디버그 루프)
      ->
/ce-code-review                   # PR 전 병렬 리뷰
      ->
/ce-commit-push-pr                # 커밋 + push + PR (설명은 ce-pr-description)
      ->
/ce-compound                      # 재사용 가능한 학습 문서화
      ->
/ce-compound-refresh (주기)       # 학습 노화 방지
```

PR 생성 직후에는 보통 다음 순서로 마무리한다.

```
/ce-demo-reel          # 시각적 증거 추가 (UI/CLI 변화가 있다면)
/ce-resolve-pr-feedback# 리뷰 코멘트 반영
/ce-test-browser       # 영향 받는 페이지 브라우저 테스트
```

## 11. 어디서 무엇을 더 볼 수 있나

- 전체 스킬·에이전트 카탈로그:
  [`plugins/compound-engineering/README.md`](../../../plugins/compound-engineering/README.md)
- 플러그인 기여 규약:
  [`plugins/compound-engineering/AGENTS.md`](../../../plugins/compound-engineering/AGENTS.md)
- Skill 설계 규칙(beta, sync, 레퍼런스 포함 방식 등):
  [`docs/solutions/skill-design/`](../skill-design/)
- Agent-friendly CLI 원칙:
  [`docs/solutions/agent-friendly-cli-principles.md`](../agent-friendly-cli-principles.md)

## 12. 요약 한 줄

> 아이디어(`/ce-ideate`)에서 시작해 `/ce-brainstorm` → `/ce-plan` →
> `/ce-work` ⇄ `/ce-debug` → `/ce-code-review` → `/ce-commit-push-pr`로
> 흐르고, 끝에 `/ce-compound`로 학습을 남겨 다음 사이클을 더 쉽게 만든다.
