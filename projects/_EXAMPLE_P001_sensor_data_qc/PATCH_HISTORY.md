# P001 PATCH_HISTORY

## PATCH-002: drift window 6h 시도 후 rollback

- 날짜: 2026-08-14
- 대상: `@qc_pipeline/drift.py`
- 증상 / 이유: 24h window가 짧은 이상 구간을 놓친다고 판단해 6h로 축소.
- 변경: `WINDOW_HOURS = 24 → 6`
- 검증: 장비 A 7월 데이터에서 false positive 12건 → 47건. **악화되어 되돌림.**
- 되돌리기: `WINDOW_HOURS = 24` (현재 값)

## PATCH-001: 장비 C 파서 추가

- 날짜: 2026-08-11
- 대상: `@qc_pipeline/loader.py`
- 증상 / 이유: 장비 C export가 UTC + `NaN` 표기라 기존 파서가 전부 결측 처리.
- 변경: 장비별 파서 dispatch 추가.
- 검증: 3종 각 1개월치 로드 후 행 수가 원본 CSV 행 수와 일치.
- 되돌리기: `git revert` (commit 해시는 repo 참조)
