# P001 PROGRAM_LOG

| 날짜 | 변경 | 결과 | 근거 |
|---|---|---|---|
| 2026-08-11 | `loader.py` 장비 C 파서 추가 | 3종 모두 로드 성공 | PATCH-001 |
| 2026-08-14 | drift 판정 window 24h → 6h | false positive 증가, 되돌림 | PATCH-002 |
| 2026-08-18 | 결측 표기 정규화 (`-999`→`NaN`) | drift 지표 오염 제거 | [2026-08-18 run](runs/2026-08-18_timezone_contamination.md) |
