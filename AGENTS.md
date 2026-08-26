# AGENTS.md — 에이전트 행동 지침

이 저장소는 원본 데이터 창고가 아니라, AI coding agent(Claude Code · Codex · 기타)가 작업 맥락을 이어가기 위한
**token-efficient external memory**다.

## 반드시 지킬 5가지

1. **vault 전체를 먼저 읽지 마라.** 통째로 로드하면 token만 낭비되고 정확도도 떨어진다.
2. **[00_WIKI_OUTLINE.md](00_WIKI_OUTLINE.md)에서 시작하라.** 전체 구조를 보고 필요한 문서만 고른다.
3. **관련 프로젝트의 overview와 next_actions만 읽어라.** 나머지 상세·로그는 명시적으로 필요할 때만 로드한다.
4. **원본 로그를 보존하라.** `runs/`의 날짜별 노트, `archive/`, dated snapshot은 수정·삭제·요약하지 않는다.
5. **역사를 다시 쓰지 말고 정해진 로그에 append 하라.** 기존 기록을 덮어쓰지 않으며, 일반 프로그램 패치는
   `PROGRAM_LOG.md`와 기능별 `PATCH_HISTORY.md`에 누적한다.

## 최소 시작 루틴 (이만큼만 읽고 작업 시작)

1. [00_WIKI_OUTLINE.md](00_WIKI_OUTLINE.md) — 전체 구조
2. [00_RULES_FOR_LLM.md](00_RULES_FOR_LLM.md) — 운영 규칙(세션당 1회)
3. [00_CURRENT_PROJECTS.md](00_CURRENT_PROJECTS.md) — 지금 이어갈 프로젝트와 다음 행동
4. 해당 프로젝트의 `project_overview.md` + `next_actions.md`(없으면 `issues.md`)

→ 프로그램 개발 맥락은 해당 프로젝트의 `PROGRAM_LOG.md`와 `PATCH_HISTORY.md`를 먼저 읽는다.
더 깊은 실행·디버그 증거만 `runs/`에서 **필요할 때** 연다.

→ **재발 방지 게이트:** 반복해서 삽질하는 도구의 코드·설정을 건드리기 **전에**
`concepts/methods/<tool>_pitfalls.md`를 먼저 읽어 알려진 함정과 재발 방지 규칙을 확인한다.
새 실수는 사고 사실을 `runs/`에 짧게 남기고, 원인·규칙은 해당 pitfalls 문서로 승격한다.

## 쓸 때

- 일반 프로그램 패치 = `PROGRAM_LOG.md` 한 줄 + 관련 `PATCH_HISTORY.md` 갱신.
  단순 적용 성공만으로 새 dated 파일을 만들지 않는다.
- 실제 실행 / 실패 / rollback / benchmark / 재현 검증 = 프로젝트 `runs/`에 새 dated 파일을 추가한다.
- 기존 dated 로그는 수정·삭제하지 않고, 통합 문서에서 근거 링크로만 연결한다.
- 결론이 바뀌면 living 문서(`project_overview.md`, `current_conclusion.md`)를 갱신하고 근거는 dated 로그 링크로 남긴다.
- 상세 규칙(파일 배치 · raw data 금지 · `@alias` · 작성 스타일)은 [00_RULES_FOR_LLM.md](00_RULES_FOR_LLM.md)를 따른다.
- **기록 시점은 agent가 먼저 제안한다.** 작업이 일단락됐을 때 · 실패가 났을 때 · 새 기준을 정했을 때,
  사용자가 요청하기 전에 짧게 제안하고 동의를 받아 쓴다. 상세는 `CLAUDE.md` §8.
