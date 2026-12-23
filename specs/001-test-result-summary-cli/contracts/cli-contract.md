# CLI Interface Contract: 테스트 결과 요약 리포트 CLI

**Feature**: `001-test-result-summary-cli` | **Date**: 2026-12-23 | **Spec**: [spec.md](./spec.md)

## Invocation

```text
python -m report_cli <csv_path>
```

- **Arguments**:
  - `<csv_path>` (필수, 정확히 1개): 분석할 UTF-8(BOM 포함 가능) CSV 파일 경로.
- **Options**:
  - 별도 기능 옵션 없음 (실패 목록 전체 표시 고정, `duration_sec` 제외).
  - 인자가 0개이거나 2개 이상이면 한국어 오류 메시지를 `stderr`에 출력하고 종료 코드 `1`로 종료한다.

## Input CSV Contract

| Column | Required | Description |
|--------|----------|-------------|
| `case_id` | Yes | 테스트 케이스 식별자 (중복 허용) |
| `title` | Yes | 테스트 케이스 제목 (따옴표로 감싼 쉼표 허용) |
| `result` | Yes | `"PASS"`, `"FAIL"`, `"SKIP"` 중 하나 (대소문자 구분) |
| `failure_reason` | No | 실패 사유. 열이 없거나 값이 비어 있으면 실패 목록에 `"-"`로 표시 |
| 기타 열 | No | 무시 (예: `duration_sec` 등) |

- 인코딩: UTF-8 (BOM 포함 파일 허용)
- 헤더만 존재(데이터 0건): 정상 처리 (종료 코드 `0`)

## Output Contract (`stdout`, 종료 코드 `0`)

### 구성 순서

1. **실패율 경고** (조건부: `FAIL + PASS > 0`이고 `FAIL / (PASS + FAIL) > 0.2`일 때만 리포트 맨 위 1행)
   ```text
   경고: 실패율 X.X% (기준 20% 초과)
   ```
   - 실패율이 정확히 `20.0%`이면 이 줄을 출력하지 않는다 (AC-8).
   - `PASS + FAIL == 0`이면 이 줄을 출력하지 않는다.
2. **건수 요약** (항상 1행)
   ```text
   전체 N건: 통과 X / 실패 Y / 건너뜀 Z
   ```
3. **통과율** (항상 1행)
   - `PASS + FAIL > 0`:
     ```text
     통과율: X.X%
     ```
   - `PASS + FAIL == 0` (헤더만 있거나 모든 결과가 `SKIP`):
     ```text
     통과율: 계산 불가 (대상 0건)
     ```
4. **빈 줄** 1행
5. **실패 목록**
   - `FAIL == 0` (AC-9):
     ```text
     실패 없음
     ```
   - `FAIL >= 1` (AC-3, 생략 없이 CSV 순서대로 전체 출력):
     ```text
     실패 목록:
     case_id | title | failure_reason
     <case_id> | <title> | <failure_reason>
     ...
     ```

### 예시 출력

#### 정상 (AC-1, AC-2, AC-3, AC-7 해당: PASS 1 / FAIL 1 / SKIP 1 → 실패율 50.0%)

```text
경고: 실패율 50.0% (기준 20% 초과)
전체 3건: 통과 1 / 실패 1 / 건너뜀 1
통과율: 50.0%

실패 목록:
case_id | title | failure_reason
TC-002 | 잘못된 비밀번호 | 오류 메시지 미노출
```

#### 실패 0건 (AC-9: PASS 3 / FAIL 0)

```text
전체 3건: 통과 3 / 실패 0 / 건너뜀 0
통과율: 100.0%

실패 없음
```

#### 데이터 0건 (AC-5: 헤더만 존재)

```text
전체 0건: 통과 0 / 실패 0 / 건너뜀 0
통과율: 계산 불가 (대상 0건)

실패 없음
```

## Error Contract (`stderr`, 종료 코드 `1`)

모든 오류 상황에서 `stdout`에는 리포트를 출력하지 않고, `stderr`에 한국어 메시지 1행을 출력하며 종료 코드 `1`로 종료한다.

| 조건 | `stderr` 메시지 | Exit Code |
|------|-----------------|-----------|
| 인자 누락 또는 2개 이상 | `사용법: python -m report_cli <CSV 파일 경로>` (또는 인자 개수 안내 한국어 메시지) | `1` |
| 파일 없음 | `파일을 찾을 수 없습니다: <입력한 경로>` | `1` |
| 빈 파일 (0바이트 또는 BOM만 존재) | `빈 파일입니다` | `1` |
| 필수 열 누락 (`case_id`, `title`, `result`) | `<열 이름> 열이 없습니다` (예: `result 열이 없습니다`) | `1` |
| 허용되지 않은 `result` 값 | `<case_id>: result 값 '<값>'는 허용되지 않습니다 (PASS / FAIL / SKIP)` (예: `TC-003: result 값 'pass'는 허용되지 않습니다 (PASS / FAIL / SKIP)`) | `1` |
| UTF-8 디코딩 오류 | `UTF-8 인코딩으로 파일을 읽을 수 없습니다: <입력한 경로>` | `1` |
| 기타 파일 읽기 오류 (`OSError` 등) | `파일을 읽을 수 없습니다: <입력한 경로>` | `1` |
| 데이터 행의 필수 열 개수 부족 | `<행 번호>행: 필수 열 값이 누락되었습니다` | `1` |
