# P001 Issues

상태: active

## Open Issues

| ID | Issue | Current status | Next check |
|---|---|---|---|
| I001 | 장비 B/C에서 drift 임계값 0.8 미검증 | A만 검증됨 | 정상 구간 2주치 false positive 비율 |
| I002 | 2026-06 이전 펌웨어 데이터 형식 불명 | 원본 미확인 | `@sensor_raw/2026-05/` 샘플 1개 열어보기 |

## Watch Points

- 장비 C의 결측이 연속 6시간 이상 나타나는 구간이 7월에 3번 있었다. 장비 문제인지 export 문제인지 미확정.

## Failure Pattern Notes

- **"판정 로직을 의심하기 전에 입력 정렬을 의심한다."** 2026-08-18에 drift 알고리즘을 이틀 동안
  뜯어고쳤는데 원인은 timestamp였다. 같은 유형이 다른 프로젝트에서도 반복되면
  [research_failure_log.md](../../concepts/decisions/research_failure_log.md)로 승격한다.
