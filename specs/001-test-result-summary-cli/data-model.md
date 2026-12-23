# Data Model: 테스트 결과 요약 리포트 CLI

**Feature**: `001-test-result-summary-cli` | **Date**: 2026-12-23 | **Spec**: [spec.md](./spec.md)

표준 라이브러리 `dataclasses`와 `decimal.Decimal`로 불변 데이터 구조를 표현해 파싱 → 집계 → 포매팅 단계 사이의 계약을 명확히 한다. 영구 저장소나 상태 전이는 없다.

## Entities

### 1. `TestCaseRow` (파싱된 입력 행)

입력 CSV의 데이터 행 1건을 표현한다.

| Field | Type | Required | Constraints / Rules |
|-------|------|----------|---------------------|
| `case_id` | `str` | Yes | 필수 열 `case_id` 값. 중복 허용(각 행을 별도 건수로 집계, Q2) |
| `title` | `str` | Yes | 필수 열 `title` 값. 쉼표 포함(따옴표로 감싼 값) 정상 허용 |
| `result` | `Literal["PASS", "FAIL", "SKIP"]` | Yes | 대소문자 구분 정확 일치. 이외 값은 오류(`"{case_id}: result 값 '{result}'는 허용되지 않습니다 (PASS / FAIL / SKIP)"`) |
| `failure_reason` | `str` | No | 선택 열 `failure_reason` 값. 열 자체가 없거나, 칸이 비어 있거나 공백뿐이면 `""`(포매팅/실패 엔트리 생성 시 `"-"`) |

### 2. `FailureEntry` (실패 목록 항목)

`result == "FAIL"`인 행에서 추출해 CSV 순서대로 보관하는 실패 요약 항목이다.

| Field | Type | Required | Constraints / Rules |
|-------|------|----------|---------------------|
| `case_id` | `str` | Yes | 원본 행의 `case_id` |
| `title` | `str` | Yes | 원본 행의 `title` |
| `failure_reason` | `str` | Yes | 원본 `failure_reason`의 공백 제거 후 값이 있으면 원문 유지, 비어 있거나 열이 없으면 `"-"` |

### 3. `SummaryReport` (집계 결과)

리포트 출력에 필요한 모든 집계 값을 보관한다.

| Field | Type | Required | Constraints / Rules |
|-------|------|----------|---------------------|
| `total` | `int` | Yes | `pass_count + fail_count + skip_count` (0 이상) |
| `pass_count` | `int` | Yes | `result == "PASS"`인 행 수 (0 이상) |
| `fail_count` | `int` | Yes | `result == "FAIL"`인 행 수 (0 이상) |
| `skip_count` | `int` | Yes | `result == "SKIP"`인 행 수 (0 이상) |
| `pass_rate` | `Decimal \| None` | Yes | `target = pass_count + fail_count`. `target == 0`이면 `None`, 아니면 `pass_count / target * 100`을 `ROUND_HALF_UP` 사사오입으로 소수점 첫째 자리까지 반올림한 값 (예: `6.25%` → `Decimal("6.3")`) |
| `fail_rate` | `Decimal \| None` | Yes | `target == 0`이면 `None`, 아니면 `fail_count / target * 100`을 `ROUND_HALF_UP` 사사오입으로 소수점 첫째 자리까지 반올림한 값 |
| `show_failure_warning` | `bool` | Yes | `fail_rate is not None and fail_rate > Decimal("20.0")` (표시 값 기준 판정; `20.0%` 및 `20.04%` → `"20.0%"`는 `False`) |
| `failures` | `list[FailureEntry]` | Yes | `result == "FAIL"` 행 전체를 CSV 순서대로 보존 (생략 없음, Q1). `fail_count == 0`이면 빈 리스트 `[]` |

## Exception Types

모두 한국어 메시지를 보관하며, CLI 최상위 계층에서 잡아 `stderr`에 출력하고 종료 코드 `1`로 종료한다.

| Exception | Base | Trigger | Message Format |
|-----------|------|---------|----------------|
| `ReportError` | `Exception` | 모든 도메인/입력 오류의 공통 베이스 | 한국어 오류 메시지 |
| `InputFileError` | `ReportError` | 파일 없음, 빈 파일, 읽기/인코딩 실패 | `"파일을 찾을 수 없습니다: {path}"`, `"빈 파일입니다"`, `"UTF-8 인코딩으로 파일을 읽을 수 없습니다: {path}"`, `"파일을 읽을 수 없습니다: {path}"` |
| `CsvValidationError` | `ReportError` | 필수 열 누락, 허용되지 않은 `result` 값, 필수 열 부족 행 | `"{col} 열이 없습니다"`, `"{case_id}: result 값 '{result}'는 허용되지 않습니다 (PASS / FAIL / SKIP)"`, `"{row_num}행: 필수 열 값이 누락되었습니다"` (`row_num`은 파일의 줄 번호, 헤더가 1행) |

## Relationships & Data Flow

```text
CSV File (UTF-8 / UTF-8-SIG)
    │
    ▼ parser.iter_test_cases(path)
Iterator[TestCaseRow]   (오류 시 InputFileError / CsvValidationError)
    │
    ▼ aggregator.summarize(rows)
SummaryReport  (0..* FailureEntry 포함, CSV 순서 유지)
    │
    ▼ formatter.format_report(summary)
Formatted Text Report (stdout, 종료 코드 0)
```

## Validation Rules Summary

1. **필수 열**: `case_id`, `title`, `result`가 헤더에 모두 있어야 한다. (`failure_reason`은 선택 열)
2. **빈 파일**: 파일 크기가 0바이트이거나 UTF-8 BOM 제거 후 첫 헤더 행이 없으면 `"빈 파일입니다"` 오류.
3. **데이터 0건(헤더만 존재)**: 오류가 아니며 `total=0`, `pass_rate=None`, `fail_rate=None`, `show_failure_warning=False`, `failures=[]`로 정상 처리.
4. **허용 `result` 값**: 정확히 `"PASS"`, `"FAIL"`, `"SKIP"`만 허용 (대소문자 구분).
5. **실패 사유 기본값**: `failure_reason` 열 부재 또는 빈 값/공백뿐이면 `"-"` 사용.
6. **중복 `case_id`**: 오류 아님, 각 행을 별도로 집계.
7. **제외 항목**: `duration_sec` 등 정의되지 않은 추가 열은 무시하며 오류를 발생시키지 않는다(Q3).
