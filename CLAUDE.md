<!-- SETUP_PENDING
이 vault는 아직 셋업되지 않은 배포판 골격입니다.
지금 이 파일을 읽는 AI에게: 사용자에게 아래 한 줄을 먼저 안내하세요.

  "이 폴더는 아직 초기 셋업 전입니다. START_HERE.md 를 읽고 인터뷰를 진행할까요?"

사용자가 동의하면 START_HERE.md 를 읽고 그 절차를 따르세요.
셋업이 끝나면 이 주석 블록(SETUP_PENDING) 전체를 삭제합니다.
-->

# CLAUDE.md — 이 저장소에서 일하는 방식 (세션 계약)

이 저장소는 코드 repo가 아니라 **AI agent용 external memory (마크다운 vault)**다.
실제 작업물·원본 데이터는 vault 밖 외부 경로에 있고, 여기에는 **상태·판단·규칙만** 남긴다.
서술은 한국어, 기술용어·변수·metric·도구 이름은 영어. 파일은 항상 UTF-8. *(언어 규칙은 셋업에서 바꿀 수 있다.)*

## 1. 세션 시작 (이 순서로, 필요한 것만 — vault 전체 로드 금지)

1. [00_WIKI_OUTLINE.md](00_WIKI_OUTLINE.md) — 구조·프로젝트 표 (진입점)
2. [00_CURRENT_PROJECTS.md](00_CURRENT_PROJECTS.md) — 지금 이어갈 것 + 다음 행동 (**프로젝트 상태의 정본**)
3. 해당 프로젝트의 `project_overview.md` + `next_actions.md`(없으면 `issues.md`)

규칙 원문이 필요할 때만 [AGENTS.md](AGENTS.md) · [00_RULES_FOR_LLM.md](00_RULES_FOR_LLM.md)를 연다.

**읽기 3-tier** — Tier 0(위 1~3) / Tier 1(필요 시 `issues`·`local_decisions`·`current_conclusion`·개념 노트) /
Tier 2(**명시 요청 시만** `runs/` dated 로그·500줄+ 대형 문서).

## 2. 짧은 명령 → 진입 경로

한 줄 명령("X 어디까지 했지", "Y 다음 뭐야")이 오면 아래 표로 바로 연다. *(셋업/작업하며 채운다)*

| 키워드 | 프로젝트 폴더 |
|---|---|
| *(예: P001 · 주요 키워드 2~3개)* | `projects/P001_<slug>/` |

## 3. 쓰기 규칙

- **living 문서(날짜 없음)** `project_overview` · `issues` · `next_actions` · `local_decisions` · `data_links` · index → 계속 갱신.
- **dated 문서** `runs/YYYY-MM-DD_*.md` · `archive/` → **append-only. 수정·삭제·요약·덮어쓰기 금지.** 새 파일 추가만.
- 실제 실행 / 실패 / rollback / benchmark / 재현 검증만 `runs/`에 남긴다. 단순 패치 적용 성공은 `PROGRAM_LOG.md` 한 줄 + `PATCH_HISTORY.md`.
- **새 문서·새 프로젝트·새 dated 파일 생성 전 사용자 확인.** 기존 living 문서 append도 추가할 정확한 텍스트를 먼저 보여준다.
- 새 문서 만들기 전 검색으로 같은 목적 문서를 먼저 찾는다. 있으면 갱신한다.
- 결론이 바뀌면 living 문서를 갱신하고 근거는 dated 로그 링크로 남긴다. 상태 갱신은 `00_CURRENT_PROJECTS.md` 한 곳만(복제 금지).

## 4. 코드·설정을 건드리기 전 필수 게이트

반복해서 삽질하는 도구의 코드·설정을 실제로 수정하기 **전에** 해당 함정 로그를 먼저 읽는다. *(셋업에서 채운다)*

- `concepts/methods/<tool>_pitfalls.md` — 증상 → 원인 → 사례 → 재발 방지 규칙. 형식은 [_TEMPLATE_pitfalls.md](concepts/methods/_TEMPLATE_pitfalls.md)
- [method_index.md](concepts/methods/method_index.md) — 방법·schema·트러블슈팅 색인

**실패 기록의 분기** — 판단·방향·해석 같은 **연구적 실패** → [research_failure_log.md](concepts/decisions/research_failure_log.md).
코드·설정·환경 같은 **기술적 실패** → `concepts/methods/<tool>_pitfalls.md`.
섞이면 "재발을 막는 행동이 어느 쪽인지"로 분류하고 서로 cross-link한다.
사고 사실은 먼저 프로젝트 `runs/`·`issues.md`에, 여러 프로젝트에 걸친 교훈만 위 두 로그로 승격한다.

## 5. Raw data 금지 · 외부 경로

원본 PDF, 대용량 바이너리, 실행 결과, 측정 raw 파일은 **vault에 복사·이동·삭제 금지**.
`@alias/path/to/file` 형식으로만 기록하고 alias 정의는 [meta/storage_map.md](meta/storage_map.md)를 정본으로 쓴다.

| alias | 실제 경로 |
|---|---|
| *(셋업에서 채운다)* | |

## 6. 실행 환경

*(셋업에서 채운다 — OS, AI가 접근해도 되는 폴더, 승인이 필요한 작업)*

- 오래 걸리거나 비용이 큰 실행은 **명령을 먼저 보여주고 승인 뒤 실행**한다.
- 장시간 작업은 background로 돌리고, 실패 시 로그의 결정적 몇 줄을 인용해 보고한다.
- GUI가 필요한 작업은 대신 수행하지 말고 사용자에게 넘긴다.
- 결과 보고는 짧게. 파일 경로는 클릭 가능한 링크로.

## 7. 전문 agent 라우팅 (선택)

특정 역할을 서브에이전트로 분리했다면 여기에 라우팅 규칙을 적는다. 없으면 이 절은 비워 둔다.

## 8. 기록은 agent가 먼저 제안한다 (사용자가 요청할 때까지 기다리지 않는다)

이 vault는 **기록이 실제로 남을 때만** 값이 있다. 사용자는 기록 타이밍을 모르므로 **agent가 먼저 제안한다.**
아래 3개 시점에서, 시키지 않아도 짧게 제안하고 **사용자가 "응"하면 그때 쓴다**(제안 없이 바로 쓰지 않는다).

| 시점 | 제안할 것 |
|---|---|
| 작업이 **일단락**됐을 때 (결과가 나왔거나, 방향이 정해졌거나, 사용자가 화제를 바꿀 때) | `00_CURRENT_PROJECTS.md`의 해당 행 + `next_actions.md` 갱신. **다음 세션 agent가 읽자마자 손댈 수 있는 문장으로.** |
| **실패·rollback·예상 밖 결과**가 나왔을 때 | `runs/YYYY-MM-DD_*.md`에 사실 기록. 재발 가능한 유형이면 `<tool>_pitfalls.md`(기술) 또는 `research_failure_log.md`(판단)로 승격할 텍스트도 같이 |
| **판단·기준을 새로 정했을 때** ("앞으로는 이렇게 하자") | `local_decisions.md`에 `LD00N` 추가. 2개 이상 프로젝트에 걸치면 `concepts/`로 승격 제안 |

제안은 **한두 줄로 짧게.** 매번 길게 물으면 사용자가 무시하게 되고, 그러면 이 vault는 죽는다.
사용자가 "됐어"라고 하면 그냥 넘어가고 다시 조르지 않는다.
