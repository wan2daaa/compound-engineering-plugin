---
name: using-compound-engineering
description: "Route the user to the correct compound-engineering skill based on their current state. Use whenever the user is unsure which CE skill to run, asks where to start, asks what to do next, says they are stuck, or asks a general 'what should I do' question in a compound-engineering context. Trigger on phrases like 'ce 어디서부터', 'ce 뭐부터', '다음 뭐', '다음 스텝', 'next step', 'which skill', 'what should I do', 'compound engineering 시작', '막혔어', 'stuck', 'ce-guide', 'using-compound-engineering'. Also trigger proactively at the end of a CE workflow phase (after brainstorm / plan / work / code-review / compound), and whenever the user names a CE phase but not a specific skill. Run setup detection and offer to dispatch /ce-setup when the plugin is not yet configured for the current project."
argument-hint: "[optional: what you just did, or what you want to achieve]"
---

# Using Compound Engineering

Help the user pick the right compound-engineering skill for their current situation. The plugin has many skills; choosing wrong wastes a cycle. This skill reads the repo state, classifies the user's intent, and dispatches to exactly one recommended next skill — or explains why no skill is needed yet.

The user typically arrives here in one of four situations. Detect which before recommending.

| Situation | Signal |
|-----------|--------|
| **Fresh start** | "어디서부터", "뭐부터", "ce 처음", "compound engineering 시작하고 싶어", no CE artifacts in the repo yet |
| **Mid-flow** | "plan 썼는데 다음?", "brainstorm 끝", "방금 PR 올렸는데", an obvious artifact just appeared (new file in `docs/brainstorms/`, a plan, a recent merge) |
| **Stuck** | "막혔어", "안 되네", "stuck", error messages, repeated fix attempts |
| **Exploratory** | "뭐 있어", "옵션", "이 skill 뭐야", broad curiosity without an active task |

Classify using conversation context **and** the state probe below. Never ask the user to classify themselves — the whole point of this skill is to remove that decision burden.

## Core Principles

1. **One skill recommended at a time.** Compound-engineering is a funnel. If the user leaves here with two options and no clear primary, routing failed. Pick the one highest-leverage move now and offer alternatives beneath it.
2. **Evidence over assumption.** Before recommending, check what already exists in the repo. A user asking to "start" while a `docs/plans/` file already holds an active plan should be routed to `/ce-work`, not `/ce-brainstorm`.
3. **Setup gate.** If the project lacks `.compound-engineering/` or known required CLIs, no workflow skill will behave well. Fix the environment first.
4. **Avoid ceremony for trivial work.** A bug fix does not need brainstorm + plan. Recommend the shortest path that still preserves compounding value (e.g., `/ce-debug` → `/ce-commit`, with `/ce-compound` only if re-usable lesson).
5. **Compounding is the point.** After any completed PR cycle, always surface `/ce-compound` as the natural next move when the work produced a re-usable lesson. Without this, the plugin reduces to a skill collection.

## Execution Flow

### Phase 0: Probe State

Before saying anything, gather signals. Use the native file-search/glob tool (e.g., `Glob` in Claude Code) and simple single-command shell calls. Do not chain commands.

Check, in order:

1. **Setup state** — read `.compound-engineering/config.local.yaml` (look in the repo root via `git rev-parse --show-toplevel`). Missing file means `/ce-setup` has not run.

2. **Required CLIs** — probe for the tools the user's intended workflow will need:
   - `gh` (needed by `/ce-commit-push-pr`, `/ce-resolve-pr-feedback`, `/ce-code-review` PR mode)
   - `jq` (used by many scripts)
   - `bun` (only if converting to other agent platforms)
   Missing tools are a yellow flag, not an immediate block — surface them when the recommended skill needs them.

3. **Artifact state** in priority order:
   - Any file under `docs/brainstorms/*-requirements.md` touched recently (last 7 days)?
   - Any file under `docs/plans/` touched recently?
   - Any plan file with YAML frontmatter `status: active`?
   - Any current git branch that is not the default branch?
   - Any open PR for the current branch (`gh pr view` if available)?
   - Any recent merge on the default branch (last 24h)?
   - Any file under `docs/solutions/` touched in this session?

4. **Conversation signals** — read the last 10 user messages for artifact references, error text, or explicit phase names ("brainstorm", "plan", "work", "review", "PR", "commit", "compound").

Keep the probe tight. Do not deep-scan the codebase — the user is waiting for a recommendation, not a report.

### Phase 1: Classify Situation

Map probe results to a situation using these rules (first match wins):

1. **Setup gap** — `.compound-engineering/config.local.yaml` missing AND the user's intent is not purely informational → **Route to `/ce-setup`**.
2. **Stuck** — conversation shows error text, repeated failed attempts, or explicit "stuck"/"막혔어" → **Route to `/ce-debug`**.
3. **Active plan file + no meaningful progress** — plan exists with `status: active` and branch still matches default → **Route to `/ce-work`**.
4. **Active work + clean branch ahead of default** — branch has commits, no open PR → **Route to `/ce-code-review`** (then `/ce-commit-push-pr`).
5. **Open PR + unresolved review comments** → **Route to `/ce-resolve-pr-feedback`**.
6. **Recently merged PR with reusable lesson** → **Route to `/ce-compound`**.
7. **Recent requirements doc, no plan yet** → **Route to `/ce-plan`**.
8. **User described a clear feature but no requirements doc** → **Route to `/ce-brainstorm`**.
9. **User cannot articulate what to build** → **Route to `/ce-ideate`**.
10. **Measurable optimization target (build time, search quality, etc.)** → **Route to `/ce-optimize`**.
11. **Nothing matches, user wants to explore** → Present a short map, ask one question to narrow.

This order reflects the compounding-engineering funnel (ideate → brainstorm → plan → work → review → ship → compound). Favor the rule that moves the user forward over one that restarts an earlier phase.

### Phase 2: Handle Setup Gap (If Detected)

If Phase 1 landed on Rule 1 (setup gap):

1. State the specific gap briefly (e.g., "`.compound-engineering/config.local.yaml` 없음 — CE가 이 레포 설정 안 됨.").
2. Use the platform's blocking question tool (`AskUserQuestion` in Claude Code, `request_user_input` in Codex, `ask_user` in Gemini) to confirm before acting. If none is available, present a numbered option list in chat and wait for a reply.
   - Option A: "지금 `/ce-setup` 실행 (권장)"
   - Option B: "스킵 — 수동 진행"
   - Option C: "지금 안 함, 나중에"
3. If A: invoke the `ce-setup` skill via the platform's skill-invocation mechanism. After `/ce-setup` returns, rerun Phase 0 once to confirm the gap closed, then continue with the user's original intent.
4. If B or C: note the expected breakage (e.g., "`/ce-commit-push-pr`는 `gh` 인증 필요") so the user knows what might fail, and proceed to the normal recommendation.

Do not silently auto-dispatch setup. The user must confirm — setup can modify their environment.

### Phase 3: Deliver the Recommendation

Output a fixed-shape response so the user can scan in under five seconds.

```
## Current state
- [one line per relevant probe finding, max 4 bullets]

## Next step
`/<ce-skill-name>` — [one sentence reason tied to the state above]

## Alternatives
- `/<alt-1>` — [when to pick this instead]
- `/<alt-2>` — [when to pick this instead]

## After that
[One short sentence about the next-next step, so the user knows the funnel direction.]
```

Keep each section short. The whole reply should fit on one screen.

For Exploratory situations, replace "Next step" with a numbered short menu (2-4 options) and use the platform's blocking question tool to collect the user's choice.

### Phase 4: Dispatch (Optional)

If the user said "just do it" / "해줘" / explicitly asked this skill to invoke the recommended skill directly, invoke it via the platform's skill-invocation mechanism. Otherwise, stop after printing the recommendation — the user invokes the next skill themselves.

Never dispatch two skills in sequence from here. Each CE skill manages its own handoff to the next.

## Situation → Skill Table

Quick reference. The rules in Phase 1 already encode these, but the table helps when the user asks "what does each cover?"

| User state / utterance | Route to | Why |
|-------------------------|----------|-----|
| "CE 처음 써봐", no artifacts | `/ce-setup` then `/ce-ideate` or `/ce-brainstorm` | Environment first, then scope the work |
| "뭐 만들지 모르겠어", "아이디어 줘" | `/ce-ideate` | Divergent + adversarial ideation |
| "X 기능 만들고 싶은데 범위 모르겠어" | `/ce-brainstorm` | WHAT + scope + success criteria |
| "어떻게 구현하지?", requirements clear | `/ce-plan` | HOW + Implementation Units |
| "plan 있어, 실행 시작" | `/ce-work` | Plan-driven execution loop |
| "에러 났어", "막혔어", "테스트 실패" | `/ce-debug` | Root-cause + test-first fix |
| "PR 만들기 전 검토" | `/ce-code-review` | Tiered persona agent review |
| "리뷰 댓글 해결" | `/ce-resolve-pr-feedback` | Parallel comment validity + fix |
| "커밋하고 PR 올려" | `/ce-commit-push-pr` | Commit + push + adaptive PR body |
| "방금 X 문제 풀었는데 다시 안 겪고 싶어" | `/ce-compound` | Save learning to `docs/solutions/` |
| "docs/solutions 오래됐어" | `/ce-compound-refresh` | Audit and update drifted learnings |
| "빌드 속도 / 검색 품질 / 프롬프트 품질 개선" | `/ce-optimize` | Measured iterative optimization |
| "PR 스크린샷 / GIF 필요" | `/ce-demo-reel` | Visual evidence for PR description |
| "신규 기여자 도움 문서" | `/ce-onboarding` | Generate ONBOARDING.md |
| "릴리스 뭐 바뀌었지?" | `/ce-release-notes` | Recent release summary |
| "slack에서 맥락 찾아줘" | `/ce-slack-research` | Slack organizational context |
| "과거 세션에서 뭐 했더라" | `/ce-sessions` | Cross-tool session search |
| "완전 자율로 전부 다 해" | `/lfg` | End-to-end autonomous flow (experimental) |

## What This Skill Is Not

- **Not a dispatcher for non-CE tasks.** If the user's work has nothing to do with compound-engineering (generic shell help, unrelated library questions), say so and let them drive.
- **Not a project-management tool.** PM decisions (team capacity, sprint planning) belong to `pm-toolkit:pm-guide` or human judgment, not here.
- **Not a substitute for setup.** This skill points at `/ce-setup`; it does not itself probe CLI versions deeply or install tools.

## Anti-Patterns to Avoid

- **Overthinking the classification.** Spending five probe questions before any recommendation wastes the user's time. Two or three signals are enough in most cases. If the probe is inconclusive, ask a single narrow question and proceed.
- **Recommending the whole funnel.** "Do brainstorm then plan then work then review then PR then compound" is not a recommendation; it is the plugin's index. Pick the single next move.
- **Ignoring the user's explicit ask.** If the user says "I want to debug", do not route them through `/ce-brainstorm` because the repo is fresh. Honor explicit intent; use the probe to fill gaps, not override.
- **Silent setup dispatch.** Never invoke `/ce-setup` without confirmation. Setup changes the user's environment and tool installations — always ask first.
- **Long prose answers.** A long explanation is a routing failure — the point is that the user no longer needs to read the skill catalog.

## Integration Notes

- Callers from other skills: other CE skills may end their workflow by recommending `using-compound-engineering` when the next phase is ambiguous (e.g., `/ce-work` finishes but the user has not decided between `/ce-code-review` and `/ce-polish-beta`). Accept that entry path without re-running Phase 0 if the caller already supplied a state summary.
- Cross-platform task tracking: when breaking the probe into steps for user visibility, use the platform's task-tracking mechanism (`TaskCreate`/`TaskUpdate`/`TaskList` in Claude Code, `update_plan` in Codex). Do not reference legacy `TodoWrite`/`TodoRead`.
- Do not stage or commit files. This skill is read-only on the repo state (except when it dispatches `/ce-setup`, which has its own write permissions).

## One-Line Mental Model

```
probe -> classify -> (setup gate?) -> recommend 1 + alternatives -> (user dispatches or types a follow-up)
```

The rest of this skill exists to make that loop fast and consistent.
