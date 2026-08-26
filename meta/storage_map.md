# Storage Map

외부 저장소 alias 정의 문서다. **대용량 raw file은 vault에 복사하지 말고** `@alias/path/to/file` 형식으로만 기록한다.
이 표가 alias의 정본이다.

## Alias Table

| Alias | External Root | Purpose | Owner | Status | Notes |
|---|---|---|---|---|---|
| `@example_raw` | 경로 입력 필요 | 원본 측정/수집 데이터 | | alias 정의 필요 | vault 복사 금지 |
| `@example_code` | 경로 입력 필요 | 분석·처리 코드 repo | | alias 정의 필요 | 코드 자체는 여기 두고 vault에는 판단만 |
| `@example_out` | 경로 입력 필요 | 실행 결과·리포트 | | alias 정의 필요 | 요약만 vault에 |

*(셋업 인터뷰에서 실제 alias로 교체한다. 모르면 `경로 입력 필요` 상태로 남겨 둔다.)*

## Alias 작성 예시

```text
@example_raw/2026-08/session_03.csv
@example_code/pipeline/loader.py
```

문서 안에서는 이렇게 쓴다:

> 입력은 `@example_raw/2026-08/` 전체, 결과는 `@example_out/qc_2026-08.csv`.

## 관리 규칙

- alias는 **root 폴더**를 가리킨다. 파일 하나마다 alias를 만들지 않는다.
- 경로가 바뀌면 이 표의 행만 고친다. 다른 문서를 일괄 수정하지 않는다(그게 alias를 쓰는 이유다).
- 더 이상 안 쓰는 alias는 **삭제하지 말고** `Status = deprecated`로 바꾸고 대체 alias를 Notes에 적는다.
- 외부 경로가 사라졌으면 `Status = missing since YYYY-MM-DD`로 표시한다. 지난 문서의 링크가 왜 안 열리는지 알 수 있다.
