# P001 Data Links

상태: current

## External Code / Data

| Alias | Path | Meaning |
|---|---|---|
| `@sensor_raw` | `D:/Lab/sensor_export` | 장비 export 원본 CSV (~40 GB). **읽기 전용, vault 복사 금지** |
| `@qc_pipeline` | `D:/Code/sensor_qc` | Python QC 파이프라인 source |
| `@qc_results` | `D:/Lab/qc_out` | 판정 결과 CSV, 리포트 HTML |

## Expected Input Layout

| Item | Expected path | Note |
|---|---|---|
| 장비 A 월별 export | `@sensor_raw/deviceA/YYYY-MM/*.csv` | local time, 결측 = 빈 칸 |
| 장비 B 월별 export | `@sensor_raw/deviceB/YYYY-MM/*.csv` | local time, 결측 = `-999` |
| 장비 C 월별 export | `@sensor_raw/deviceC/YYYY-MM/*.csv` | **UTC**, 결측 = `NaN` |

## Output Policy

- 판정 결과 전체 CSV는 `@qc_results`에만 둔다.
- vault에는 월별 요약 표와 판단만 남긴다.
