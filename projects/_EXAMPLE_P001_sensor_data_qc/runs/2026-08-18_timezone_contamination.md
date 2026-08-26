# 2026-08-18 drift 오판의 진짜 원인 — timestamp 규약 불일치

상태: 원인 확정, 수정 대기

## 목적

drift 판정이 장비 B에서만 비정상적으로 많이 뜨는 이유를 찾는다.
8/14~8/17 사이 drift 알고리즘 쪽을 의심해서 3번 고쳤지만 개선되지 않았다.

## 입력

- `@sensor_raw/deviceB/2026-07/` 전체 (31일치)
- 비교군: `@sensor_raw/deviceA/2026-07/`

## 실행 명령

```bash
python -m sensor_qc.drift --device B --month 2026-07 --dump-intermediate
```

## 결과

- 중간 산출물을 덤프해 보니 **정렬된 시계열의 순서가 뒤섞여** 있었다.
  장비 B는 local time(KST), 장비 C는 UTC로 기록하는데 파이프라인이 둘 다 naive datetime으로 읽고 있었다.
- 9시간 어긋난 채로 merge → 정렬 → 이동평균이 계산되면서, 실제로는 연속인 구간이
  불연속으로 보였고 그게 drift로 잡혔다.
- 추가로 장비 B의 결측 표기 `-999`가 숫자로 평균에 섞여 있었다. 이건 별개의 오염원.

## 판단

- **drift 알고리즘은 무죄다.** 3일 동안 엉뚱한 곳을 팠다.
- 실패 유형: *판정 로직을 의심하기 전에 입력 전처리를 의심하지 않았다.*
  중간 산출물을 처음부터 덤프했으면 30분이면 찾았을 문제다.
- 재발 방지 규칙 2개를 승격했다 → [python_data_pitfalls.md](../../../concepts/methods/python_data_pitfalls.md)
  (1) 시계열은 내부 표현을 UTC로 고정하고 naive datetime을 금지한다.
  (2) 판정 결과가 이상하면 **판정 로직보다 입력 중간 산출물을 먼저 덤프한다.**

## 다음 작업

- `loader.py` UTC 고정 (→ [next_actions.md](../next_actions.md) 1번)
- 수정 후 7월 재실행, 뒤집히는 판정 건수 집계
