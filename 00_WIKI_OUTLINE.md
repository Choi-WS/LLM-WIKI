# 00_WIKI_OUTLINE.md — 전체 구조

> AI agent 진입점. 여기서 **필요한 문서만 골라** 읽는다. 전체를 로드하지 않는다.

## Tier 0 — 항상 먼저

| 목적 | 문서 |
|---|---|
| 행동 지침 | [AGENTS.md](AGENTS.md) |
| 운영 규칙 | [00_RULES_FOR_LLM.md](00_RULES_FOR_LLM.md) |
| 지금 이어갈 프로젝트·다음 행동 | [00_CURRENT_PROJECTS.md](00_CURRENT_PROJECTS.md) |

## 프로젝트 (Tier 1: overview / Tier 2: runs)

| ID | 주제 | overview | 다음 행동 |
|---|---|---|---|

프로젝트 목록 정본: [projects/project_index.md](projects/project_index.md)
새 프로젝트는 [projects/_TEMPLATE/](projects/_TEMPLATE/)를 복사해 만든다.

## 개념 / 지식 (concepts)

| 범주 | entry |
|---|---|
| 학습 노트 전체 | [learning_index](concepts/learning_index.md) |
| 용어(이해함) | [Terms](concepts/Terms/term_index.md) |
| 용어(공부 중) | [Terms_Under_Study](concepts/Terms_Under_Study/term_index.md) |
| 방법·schema·**함정 로그** | [method_index](concepts/methods/method_index.md) |
| 전역 decision · 연구 실패 로그 | [decision_index](concepts/decisions/decision_index.md) |
| convention·단위 | [conventions](concepts/conventions.md) |

## 메타 / 외부 저장소

| 범주 | 문서 |
|---|---|
| 외부 저장소 alias | [storage_map](meta/storage_map.md) |
| compact data catalog | [data_catalog](meta/data_catalog.md) |

## 로그 / 이력 (Tier 2 — 필요할 때만)

- 프로젝트별 실행 로그: 각 프로젝트 `runs/`
- 열린 질문: [open_questions](archive/research_log/open_questions.md)
- vault 변경 이력: [archive/research_log/log.md](archive/research_log/log.md)
- 자유 작업 일지: [daily_notes](archive/daily_notes/)
- 유지보수 기록: [maintenance](archive/maintenance/index.md)

## 사용법 문서 (사람용, agent는 읽지 않아도 됨)

- [docs/METHOD_PHILOSOPHY.md](docs/METHOD_PHILOSOPHY.md) — 왜 이 구조인가
- [docs/DAILY_USAGE.md](docs/DAILY_USAGE.md) — 매일 어떻게 쓰는가
