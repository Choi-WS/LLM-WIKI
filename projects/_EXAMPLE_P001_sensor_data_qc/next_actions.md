# P001 Next Actions

최신 기준: 2026-08-20

1. [ ] `@qc_pipeline/loader.py`의 timestamp 파싱을 **UTC 고정**으로 변경 (장비 A/B는 +09:00 명시 후 변환).
2. [ ] 변경 후 2026-07 한 달치로 재실행 → 이전 결과와 diff. drift 판정이 몇 건 뒤집히는지 센다.
3. [ ] drift 임계값 0.8을 장비 B/C에서도 검증 (각 장비 정상 구간 2주치로 false positive 비율 측정).
4. [x] 장비별 결측 표기 통일 (`-999`/`NaN`/빈칸 → `NaN`) — 근거: [2026-08-18 run](runs/2026-08-18_timezone_contamination.md)

## 막힌 것 (blocked)

- 2026-06 이전 데이터는 원본 형식을 아직 못 봤다. `@sensor_raw/2026-05/` 샘플 1개를 확인해야 범위를 정할 수 있다.
