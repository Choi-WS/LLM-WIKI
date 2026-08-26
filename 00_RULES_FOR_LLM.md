# 00_RULES_FOR_LLM.md — 운영 규칙 (요약본)

> agent가 세션당 1회 읽는 압축 규칙. **이 요약본이 정본이다.** 충돌 시 이 문서와 [AGENTS.md](AGENTS.md)를 우선한다.

## 1. Token 효율 (핵심)

- vault 전체 로드 금지 → [00_WIKI_OUTLINE.md](00_WIKI_OUTLINE.md)에서 필요한 문서만.
- **3계층으로 읽는다:**
  - Tier 0(항상): WIKI OUTLINE · RULES · [00_CURRENT_PROJECTS.md](00_CURRENT_PROJECTS.md) · 해당 프로젝트 overview+next.
  - Tier 1(필요 시): `issues`, `local_decisions`, `current_conclusion`, 개념 노트.
  - Tier 2(명시적 요청 시만): `runs/` 로그, 500줄 이상 대형 문서.

## 2. 로그·기록 보존

- dated 파일(`runs/YYYY-MM-DD_*.md`, `archive/`)은 **append-only**. 수정·삭제·요약 금지.
- 일반 프로그램 패치는 `PROGRAM_LOG.md`에 한 줄을 append하고 관련 `PATCH_HISTORY.md`를 갱신한다.
- 단순 패치 적용 성공은 별도 dated 파일을 만들지 않는다.
- 실제 실행, 실패, rollback, benchmark, 재현 검증만 `runs/YYYY-MM-DD_*.md`로 남긴다.
- 통합 LOG/PATCH 문서는 원본 로그를 대체하지 않으며 근거 링크를 유지한다.
- 정리는 삭제보다 **archive** 우선.

## 3. 파일 배치

- **living 문서(날짜 없음):** `project_overview`, `current_conclusion`, `issues`, `local_decisions`, `data_links`, index → 계속 갱신.
- **program history:** `PROGRAM_LOG.md` + `PATCH_HISTORY.md` → 일반 패치를 누적하고 원본 evidence를 링크.
  patch event가 적은 프로그램은 이 두 파일만 쓴다. **문서 수를 늘리기 위한 분리는 금지.**
  patch가 많고 독립 module이 여러 개인 프로그램만 `patches/`를 기능별로 나눈다.
- **snapshot(날짜 있음):** 실행·실패·rollback·benchmark·재현 검증 → `runs/`.
- 새 문서 만들기 전 검색으로 같은 목적 문서를 찾는다. 있으면 새로 만들지 말고 갱신.
- 프로젝트 상태의 정본은 [00_CURRENT_PROJECTS.md](00_CURRENT_PROJECTS.md) 한 곳.

## 4. Raw data / 대용량

- 원본 PDF, 측정 raw 파일, 실행 output, 대용량 바이너리(수백 MB↑) = vault에 복사 금지. 이동·이름변경·삭제도 금지.
  *(셋업에서 소유자 도메인의 실제 예시로 바꾼다.)*
- 외부 대용량은 `@alias/path/to/file` 형식으로만 기록. alias 정의는 [meta/storage_map.md](meta/storage_map.md).
- vault에는 요약, 작은 CSV, 작은 figure, 판단 기록만.

## 5. 작성 스타일

- 서술은 한국어. 전문용어·software·변수·식·metric·model 이름은 영어. *(셋업에서 변경 가능)*
- 인코딩 깨진 문자열 금지. 불확실하면 단정하지 말고 `확인 필요` / `가정` / `decision 후보`로 표시.
- 파일은 **UTF-8**로 저장(BOM·CP949 혼입 주의).

## 6. 프로젝트 규칙

- 프로젝트는 `P00N_<slug>` 번호. 새 프로젝트는 사용자가 명시적으로 요청할 때만 생성.
- 반복 확인된 판단은 프로젝트 `local_decisions.md`, 2개 이상 프로젝트에 걸치면
  [concepts/decisions](concepts/decisions/decision_index.md)로 승격.
- 도구를 쓰다 터진 오류의 원인·재발 방지 규칙은 `concepts/methods/<tool>_pitfalls.md`로 승격한다.
  코드를 건드리기 전 그 문서를 먼저 읽는 것이 이 vault의 핵심 게이트다.
