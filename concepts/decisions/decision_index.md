# Global Decision Index

여러 프로젝트에 적용되는 운영 판단을 모은다.
한 프로젝트 안에서만 유효한 판단은 각 프로젝트의 `local_decisions.md`에 둔다.

| Decision | Status | Scope | Link |
|---|---|---|---|

> **연구/판단 실패 로그:** [research_failure_log.md](research_failure_log.md) — 방향·해석·판단의 실패를 모아 재발을 막는다.
> 코드·도구·환경 실패는 [concepts/methods/*_pitfalls.md](../methods/method_index.md)에 둔다. 둘은 cross-link한다.

## Decision 승격 기준

- 여러 번 반복 등장한 판단
- 프로젝트를 넘어서 재사용될 규칙
- 데이터 해석이나 결과 평가를 바꾸는 convention
- 나중에 결과를 재현할 때 반드시 알아야 하는 결정

## Status 기준

- `draft`: 아직 검증 또는 합의가 필요한 판단
- `accepted`: 현재 기본값으로 사용 중인 판단
- `deprecated`: 더 이상 기본값은 아니지만 rollback과 history를 위해 보존하는 판단

Decision이 바뀌면 기존 문서를 **삭제하지 말고** status와 대체 문서 링크를 남긴다.
