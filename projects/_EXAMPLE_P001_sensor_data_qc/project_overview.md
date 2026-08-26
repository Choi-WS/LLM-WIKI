# P001 Sensor Data QC Project Overview

> ⚠️ **이건 예시 프로젝트입니다.** 이 골격을 어떻게 채우는지 보여주려고 넣어 둔 샘플이고,
> 도메인은 일부러 중립적으로(센서 로그 품질 검사) 잡았습니다. 감을 잡은 뒤 폴더째 지우세요.

> [!tip] 빠른 진입
> - 프로그램 흐름: [PROGRAM_LOG.md](PROGRAM_LOG.md)
> - 열린 문제: [issues.md](issues.md)
> - 다음 행동: [next_actions.md](next_actions.md)

상태: active implementation
최신 기준: 2026-08-20

## 목적

3개 실험실의 온습도 로거가 뱉는 CSV를 하나의 신뢰 가능한 시계열로 합친다.
장비 3종의 export 형식·timezone·결측 표기가 서로 달라서, 지금은 사람이 매번 눈으로 확인하고 있다.
목표는 **"이 구간 데이터를 믿어도 되는가"를 자동으로 판정**하는 QC 파이프라인이다.

## 현재 한 줄 결론

drift 판정 자체는 잘 되는데, **판정 이전 단계인 timestamp 정렬에서 값이 오염**되고 있었다
(2026-08-18 확인). 정렬 규약을 UTC 고정으로 바꾼 뒤 재실행이 필요하다.

## 현재 코드·데이터 위치

실제 파일은 vault에 복사하지 않는다. alias 정의는 [meta/storage_map.md](../../meta/storage_map.md).

```text
@sensor_raw     D:/Lab/sensor_export      (장비 export 원본 CSV, 약 40 GB — 복사 금지)
@qc_pipeline    D:/Code/sensor_qc         (Python 파이프라인)
@qc_results     D:/Lab/qc_out             (판정 결과, 리포트)
```

## 현재 확인된 상태

- 장비 A/B는 local time, 장비 C는 UTC로 기록한다 — **확인됨** (2026-08-18 run note).
- 결측 표기가 장비마다 다르다: 빈 칸 / `-999` / `NaN` — **확인됨**.
- drift 임계값 0.8은 장비 A 기준으로만 검증됐다 — **확인 필요** (B/C 미검증).
- 2026-06 이전 데이터는 로거 펌웨어가 달라 형식이 또 다르다 — **가정**, 실제 파일 미확인.

## 다음 작업

timestamp 규약을 UTC로 통일하고 전체 재실행. 상세는 [next_actions.md](next_actions.md).
