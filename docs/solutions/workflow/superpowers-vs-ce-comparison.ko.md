# Superpowers vs Compound Engineering Plugin 비교 (한국어)

이 문서는 Claude Code 생태계의 두 공개 플러그인을 비교한다.

- **Compound Engineering (CE)**: 이 리포지토리.
  `plugins/compound-engineering/` + 멀티 플랫폼 변환 CLI.
- **Superpowers**: [obra/superpowers](https://github.com/obra/superpowers).
  범용 개발 워크플로 skills 라이브러리. 로컬 경로:
  `/Users/jaewan.park/Documents/ai/opensource/superpowers/`.

두 프로젝트 모두 "skill" 개념을 공유하지만 **철학과 커버리지가 다르다**.

## 1. 한 줄 정의

| 항목 | Compound Engineering | Superpowers |
|------|---------------------|-------------|
| 정체 | 도메인·워크플로 양쪽 커버하는 플러그인 + 멀티 플랫폼 변환 CLI | 범용 엔지니어링 방법론 skills 라이브러리 |
| 타깃 사용자 | 여러 agent 플랫폼을 혼용하는 엔지니어링 팀 | Claude Code 중심으로 TDD/디버깅/계획 규율 자동화하려는 개인·팀 |
| 핵심 가치 | **지식 축적**(compounding) + 멀티 플랫폼 배포 | **프로세스 자동화**(triggering) + 최소 의존성 |

## 2. 철학·설계 원칙

### Compound Engineering

- "매 개발 단위가 이전보다 쉬워져야 한다." 80% 계획·리뷰, 20% 실행.
- 해결한 문제를 `docs/solutions/`에 학습으로 축적 → 다음 사이클 재활용.
- 기능 전문화된 agent로 병렬 처리 (보안/성능/마이그레이션/아키텍처 등).
- 단일 source를 **10+ agent 플랫폼**(OpenCode, Codex, Gemini CLI, Copilot,
  Cursor, Windsurf, Qwen, Kiro, OpenClaw, Droid, Pi)으로 **CLI 변환**.
- Proof HITL 통합으로 요구사항/계획 리뷰에 사람 개입 surface 제공.

### Superpowers

- 컨텍스트 기반 **자동 skill triggering**. 기능 구현 시 brainstorm → plan →
  TDD를 agent가 자율적으로 로드.
- **제로 의존성**: 마크다운 + bash + JSON만. 서드파티 패키지 없음.
- 절제된 언어 규칙: `description:` 필드는 트리거 조건만 기술 (워크플로 요약
  금지 — agent가 skill 본문을 스킵하는 경향 방지).
- RED-GREEN-REFACTOR + systematic-debugging + verification-before-completion
  으로 프로세스 규율을 강제.

## 3. 인벤토리 규모

| 항목 | Compound Engineering | Superpowers |
|------|---------------------|-------------|
| Skills 수 | 42+ (`ce-` prefix) | 14 (prefix 없음) |
| Agents 수 | 50+ (6개 카테고리: review/document-review/research/design/docs/workflow) | 0 (subagent dispatch는 `dispatching-parallel-agents` skill이 일반화) |
| Commands | 6+ 활성 (skill이 command 역할; v2.39.0에서 통합) | 3개 레거시 (brainstorm/write-plan/execute-plan → skills로 위임) |
| Hooks | 없음 (CLI 변환 단계에서 오케스트레이션) | `hooks/session-start` — 매 세션 시작 시 `using-superpowers` skill 컨텍스트 주입 |
| MCP 서버 | Proof HITL, ce-setup이 권장하는 외부 도구 (gh, vhs, silicon, ffmpeg 등) | 없음 (플러그인 내장 없음) |
| 보조 플러그인 | `plugins/coding-tutor/` 등 | 없음 (단일 플러그인) |

## 4. Skills 커버리지 비교

### CE — 범용 워크플로 + 도메인·스타일 전문

Core Workflow 9개: `/ce-ideate`, `/ce-brainstorm`, `/ce-plan`, `/ce-work`,
`/ce-debug`, `/ce-code-review`, `/ce-compound`, `/ce-compound-refresh`,
`/ce-optimize`.

그 외:

- Git: `ce-commit`, `ce-commit-push-pr`, `ce-pr-description`, `ce-worktree`.
- 언어·스택 스타일: `ce-dhh-rails-style`, `ce-andrew-kane-gem-writer`,
  `ce-dspy-ruby`, `ce-frontend-design`, `ce-agent-native-architecture`.
- 문서·협업: `ce-doc-review`, `ce-proof`, `ce-every-style-editor`,
  `ce-changelog`, `ce-release-notes`, `ce-onboarding`.
- 유틸: `ce-demo-reel`, `ce-resolve-pr-feedback`, `ce-test-browser`,
  `ce-test-xcode`, `ce-todo-*`.
- 자동화: `ce-gemini-imagegen`.
- Beta: `/ce-polish-beta`, `/lfg`.

### Superpowers — 범용 엔지니어링 방법론

| 카테고리 | Skills |
|---------|--------|
| Testing | `test-driven-development` |
| Debugging | `systematic-debugging`, `verification-before-completion` |
| Workflow | `brainstorming`, `writing-plans`, `executing-plans`, `dispatching-parallel-agents`, `subagent-driven-development`, `requesting-code-review`, `receiving-code-review`, `using-git-worktrees`, `finishing-a-development-branch` |
| Meta | `writing-skills`, `using-superpowers` |

언어·프레임워크·도메인 종속 skill 없음. **어떤 프로젝트에서도 재사용 가능한
엔지니어링 규율**에 집중.

## 5. 플랫폼 지원 방식

```
Compound Engineering
  authoring: plugins/compound-engineering/ (Claude Code 포맷)
    -> src/ Bun/TS CLI 변환
      -> Claude / Cursor / OpenCode / Codex / Gemini / Copilot / Kiro /
         OpenClaw / Windsurf / Qwen / Droid / Pi

Superpowers
  authoring: 플랫폼별 매니페스트를 리포에 직접 병존
    .claude-plugin/ / .cursor-plugin/ / .opencode/ / .codex/ /
    gemini-extension.json / GEMINI.md / AGENTS.md / CLAUDE.md
```

- **CE**: 단일 source → CLI가 포맷을 만들어냄. 새 플랫폼 추가 시 컨버터만
  작성. 변환 시 필요한 제약이 많아짐 (cross-platform 변수 금지, 상대 경로
  강제 등).
- **Superpowers**: 모든 플랫폼 매니페스트를 리포에 동봉. 플랫폼별 관용구를
  자연스럽게 쓸 수 있지만, 신규 플랫폼 추가 시 수동 작업 다수.

## 6. 설치·배포 UX

| 상황 | Compound Engineering | Superpowers |
|------|---------------------|-------------|
| Claude Code | 마켓플레이스 등록 + `/plugin install` + `/ce-setup` 권장 | Anthropic 공식 마켓 또는 `superpowers-marketplace`로 한 방에 |
| Cursor | `/add-plugin compound-engineering` | `/add-plugin superpowers` |
| OpenCode | `bunx @every-env/compound-plugin install --to opencode` (변환) | `opencode.json` plugin array에 `superpowers@git+https://...` |
| Gemini | CLI 변환 실행 | `gemini extensions install https://github.com/obra/superpowers` |
| Codex | CLI 변환 실행 | `/plugins` UI에서 검색·설치 |
| 추가 셋업 | `/ce-setup` (외부 CLI 점검, 로컬 config 부트스트랩), `bunx sync`로 `~/.claude/` 개인 설정 타 도구로 복제 | 대부분 자동 등록, 별도 셋업 없음 |

**요약**: CE 설치는 단계 많지만 환경 진단·외부 도구 연계가 강함. Superpowers
는 플랫폼별로 거의 "설치 한 줄"에 가까움.

## 7. 문서 컨벤션

| 레포 | 구조 |
|------|------|
| CE | `docs/brainstorms/` `docs/plans/` `docs/specs/` `docs/solutions/{skill-design,integrations,workflow,best-practices,developer-experience}/` + `plugins/compound-engineering/AGENTS.md` 플러그인별 overlay |
| Superpowers | `docs/architecture-and-philosophy.md`, `docs/testing.md`, `docs/README.{codex,opencode}.md`, `docs/plans/`. `CLAUDE.md`가 메인 기여자 가이드, `AGENTS.md`는 symlink |

- **CE**: 4분류 폴더 + "solutions" 패턴 라이브러리. 교훈을 체계적으로 분류.
- **Superpowers**: 평탄한 문서 구조. 아키텍처·철학 문서가 중심.

## 8. 장단점 대조

### Compound Engineering — 장점

- **광범위한 skill 커버리지**: 아이디어에서 PR·학습 축적까지 end-to-end.
- **50+ 전문화된 agent**: 리뷰/리서치/디자인 domain별 병렬 가능.
- **멀티 플랫폼 배포**: 단일 source로 10+ 플랫폼 커버.
- **지식 축적 loop**: `ce-compound`/`ce-compound-refresh`로 팀 학습이 자산화.
- **도메인 스타일 가이드 내장**: DHH Rails, Andrew Kane gems, DSPy.rb 등.

### Compound Engineering — 단점·리스크

- **표면적 복잡도 큼**: 42+ skills, 50+ agents → 신규 기여자 러닝 커브.
- **CLI 변환 단계 필수**: Claude Code 외 플랫폼 배포 시 Bun 설치 필요,
  변환 규약(상대 경로·ASCII 식별자·플랫폼 변수 금지) 따라야 함.
- **명명 혼선 위험**: 모든 skill에 `ce-` prefix 달아 중복 제거 (Claude Code
  기본 `/plan` 충돌 회피) — 단축 이름 기대와 어긋남.
- **테스트 범위**: 주로 변환·파싱·writer 레벨 테스트. skill 자체 triggering
  테스트는 Superpowers만큼 깊지 않음.
- **버전 체제 복잡**: cli/plugin/marketplace/하위 플러그인 각기 버전 관리
  (`linked-versions`로 cli+ce 묶음).

### Superpowers — 장점

- **설치 단순**: 플랫폼별 원-라이너. 자동 skill triggering으로 사용자가
  "언제 뭘 호출해야 하는지" 고민 불필요.
- **제로 의존성**: 마크다운·bash·JSON만. 보안·감사 부담 최소.
- **방법론 중심**: 언어·스택에 종속되지 않아 어떤 프로젝트에도 즉시 적용.
- **Skill triggering 테스트 + token analysis**: skill 호출 신뢰성을 정량적
  으로 검증.
- **문서화 원칙이 명확**: `writing-skills` skill이 자기복제(bootstrap) 가능.

### Superpowers — 단점·리스크

- **도메인 커버리지 부족**: 언어·프레임워크 관용구, 릴리스 노트·창의 커밋
  메시지 등 도메인 작업은 플러그인 밖에서 해결.
- **전문화된 agent 부재**: 리뷰/리서치에서 "구조화된 JSON + dedup" 같은
  compound-engineering 스타일 파이프라인 직접 구현 필요.
- **멀티 플랫폼 정합성**: 매니페스트를 수동으로 각 플랫폼에 맞추므로 drift
  위험. 플랫폼 추가 비용 높음.
- **지식 축적 메커니즘 없음**: `ce-compound`/`docs/solutions/` 같은 학습
  저장 루프가 없어 교훈이 팀에 남지 않음.
- **상업화된 통합 없음**: Proof 같은 HITL 협업 surface는 직접 붙여야 함.

## 9. 서로에게서 보강할 점

### CE가 Superpowers에서 가져올 만한 것

1. **Skill triggering 테스트**: `tests/`에 실제 agent가 skill을
   자동 호출하는지 검증하는 harness 추가. 현재 CE는 주로 파서/writer 테스트
   중심.
2. **Description 규율 강화**: `description:` 필드를 트리거 조건 전용으로
   좁히는 린트 규칙 추가. 긴 요약이 description에 섞이면 agent가 본문 skip.
3. **세션 시작 hook**: `hooks/session-start`처럼 "ce를 이렇게 쓰세요" 주입
   가능. 사용자가 많은 skill을 발견하지 못하는 문제 완화.
4. **제로 의존성 경로 유지 가이드**: CE의 경우 Bun/npm 의존이 있지만,
   플러그인 콘텐츠 자체는 순수 마크다운을 유지하는 경계 명확화.
5. **플랫폼별 README**: `docs/README.codex.md`, `docs/README.opencode.md`
   같은 플랫폼별 "시작하기" 문서. 현재는 변환 규약 중심.

### Superpowers가 CE에서 가져올 만한 것

1. **Agent 전문화**: `agents/review/`, `agents/research/` 같은 domain agent
   카테고리 도입. 범용 subagent dispatch만으로 부족한 구조화된 리뷰/리서치
   파이프라인 제공.
2. **지식 축적 loop**: `ce-compound` + `docs/solutions/` + `ce-compound-refresh`
   루프를 벤치마크. 풀리는 문제를 자산화.
3. **Domain skill 세트**: 언어·프레임워크 관용구(릴리스 노트, 변경 로그, PR
   설명)용 skill. 범용성은 유지하되 선택적 확장 패키지로.
4. **멀티 플랫폼 자동 변환**: 매니페스트 중복을 줄이기 위한 경량 컨버터 or
   생성 스크립트. 지금은 플랫폼마다 수동 동기화 부담.
5. **외부 도구 통합 계층**: Proof / gh / vhs 등 외부 tool 진단·설치 부트
   스트랩. 현재는 "각자 알아서".

## 10. 선택 가이드

아래 기준으로 프로젝트 성격에 맞는 쪽을 고르거나 **공존**시킨다.

| 필요 | 우선 |
|------|------|
| Claude Code 단일 환경 + 방법론 규율만 필요 | Superpowers |
| 여러 agent 플랫폼을 같이 쓰는 팀 | Compound Engineering |
| 도메인·스타일(Rails/DSPy 등) 지원이 필요 | Compound Engineering |
| 팀 교훈을 자산화하고 싶음 | Compound Engineering |
| 가볍게 시작하고 싶음, 의존성 최소 | Superpowers |
| 병렬 전문화된 code review pipeline | Compound Engineering |
| 자동 triggering으로 사용자 암묵지 최소화 | Superpowers |

**공존 전략**: 두 플러그인 모두 Claude Code에 설치해도 이름 충돌은 없다.
Superpowers는 `/brainstorm`/`/plan` 등 범용 prefix, CE는 `/ce-*` prefix. 실제
업무에서는:

- **규율 강제**는 Superpowers의 `test-driven-development`,
  `systematic-debugging`, `verification-before-completion`.
- **도메인·학습 축적**은 CE의 `/ce-code-review`, `/ce-compound`, 스타일 skill.

## 11. 참고 링크

- Compound Engineering 전체 카탈로그:
  [`plugins/compound-engineering/README.md`](../../../plugins/compound-engineering/README.md)
- CE 기여 규약:
  [`AGENTS.md`](../../../AGENTS.md),
  [`plugins/compound-engineering/AGENTS.md`](../../../plugins/compound-engineering/AGENTS.md)
- CE Core Workflow 상세:
  [`docs/solutions/workflow/ce-develop-skills.ko.md`](./ce-develop-skills.ko.md)
- Superpowers 리포: https://github.com/obra/superpowers
- 로컬 Superpowers checkout:
  `/Users/jaewan.park/Documents/ai/opensource/superpowers/`
