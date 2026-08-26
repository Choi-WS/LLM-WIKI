# Methods and Schemas Index

method와 schema는 **여러 프로젝트를 넘어 반복 재사용되는 규칙**을 둔다.
특정 프로젝트에서만 유효한 판단은 먼저 그 프로젝트의 `local_decisions.md`에 기록하고,
2개 이상의 프로젝트에서 반복 사용될 때 이 폴더로 승격한다.

## Schemas

*(데이터 형식 정의. 예: 측정 결과 CSV의 열 이름·단위·필수 필드)*

## Protocols and Templates

*(반복하는 절차. 예: 실행 기록 템플릿, 비교 실험 프로토콜)*

## 함정 로그 (도구별 재발 방지)

실사용에서 터진 오류의 원인과 재발 방지 규칙을 **도구별로 하나씩** 모은다.
사고가 난 프로젝트 run note에는 사실만 짧게 남기고, 원인 분석과 규칙은 여기로 승격한다.
새 도구가 늘면 [_TEMPLATE_pitfalls.md](_TEMPLATE_pitfalls.md)를 복사해 `<tool>_pitfalls.md`를 추가한다.

- [_TEMPLATE_pitfalls.md](_TEMPLATE_pitfalls.md) — 형식 정본
- [python_data_pitfalls.md](python_data_pitfalls.md) — *(예시 문서. 예시 프로젝트와 함께 삭제 가능)*

## Software Troubleshooting

일반 컴퓨팅·환경 문제는 `<topic>_troubleshooting.md`로 두고 여기에 등록한다.
