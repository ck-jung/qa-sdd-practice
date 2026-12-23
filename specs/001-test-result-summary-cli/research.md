# Phase 0 Research: 테스트 결과 요약 리포트 CLI

**Feature**: `001-test-result-summary-cli` | **Date**: 2026-12-23 | **Spec**: [spec.md](./spec.md)

요구사항과 기술 스택(Python 표준 라이브러리 전용, 단일 CSV 경로 입력, `unittest` 테스트)이 명확하므로 미확정 `NEEDS CLARIFICATION` 항목은 없다. 구현 설계 결정을 아래와 같이 정리한다.

## 1. 패키지 배치 및 실행 진입점

- **Decision**: 저장소 루트에 `report_cli/` 패키지를 두고 `python -m report_cli <csv_path>`로 실행한다.
- **Rationale**: 외부 패키징 도구 없이 표준 Python만으로 즉시 실행 가능하며, `tests/`에서 `PYTHONPATH` 지정이나 `sys.path` 수정 없이 `python -m unittest` 자동 탐색이 동작한다.
- **Alternatives considered**:
  - `src/report_cli/` 레이아웃: 표준 설치 단계가 없으면 `python -m unittest` 시 `PYTHONPATH=src`가 필요해 헌법 원칙 II(단순한 `python -m unittest` 실행) 관점에서 마찰이 있다.
  - 단일 스크립트 파일(`summary.py`): 파일 수는 줄지만 파싱·집계·포매팅 단위 테스트 경계가 흐려지고 추후 변경 시 충돌이 커진다.

## 2. CLI 인자 파싱 및 한국어 오류 처리

- **Decision**: `sys.argv` 기반 단일 위치 인자 검증으로 CSV 파일 경로 정확히 1개만 허용하고, 오류 시 한국어 메시지를 `stderr`에 출력하며 종료 코드 `1`로 종료한다.
- **Rationale**: 기본 `argparse`는 인자 누락/초과 시 영어 메시지(`error: the following arguments are required...`)와 종료 코드 `2`를 내보낸다. 이는 헌법 원칙 III(한국어 오류 메시지) 및 명세의 오류 종료 코드 `1` 관례와 충돌할 수 있으므로, 오류 처리를 직접 한국어로 제어한다.
- **Alternatives considered**:
  - 기본 `argparse.ArgumentParser()` 그대로 사용: 영어 오류 문구가 그대로 노출되어 헌법 원칙 III 위반.
  - 외부 CLI 라이브러리(`click`, `typer`): 헌법 원칙 I 위반.

## 3. CSV 파싱, 인코딩, 빈 파일 검증

- **Decision**: `open(path, mode="r", encoding="utf-8-sig", newline="")`와 표준 `csv.reader`를 사용해 행 단위로 스트리밍 처리한다.
- **Rationale**:
  - `utf-8-sig`는 UTF-8 BOM(`\ufeff`)이 있으면 자동으로 제거하고, 일반 UTF-8 파일도 동일하게 읽는다(FR-010).
  - `newline=""` + `csv.reader`는 따옴표로 감싼 쉼표 포함 제목 등 RFC 4180 규칙을 정확히 처리한다(FR-009).
  - `csv.DictReader` 대비 행마다 dict를 생성하지 않아 메모리와 처리 시간이 절감되어 1만 행 5초 이내 기준(SC-002)을 여유 있게 충족한다.
  - 0바이트 파일(`stat().st_size == 0`) 및 BOM만 있어 헤더 행이 없는 파일 모두 `"빈 파일입니다"`(종료 코드 `1`)로 처리한다(FR-006).
  - `UnicodeDecodeError` 발생 시 영어 트레이스백 대신 한국어 오류 메시지(`"UTF-8 인코딩으로 파일을 읽을 수 없습니다: {path}"`)를 출력하고 종료 코드 `1`로 종료한다(원칙 III).
- **Alternatives considered**:
  - `csv.DictReader`: 가독성은 좋으나 대량 행 처리 시 dict 할당 오버헤드가 있고, 중복 헤더 감지나 누락 열 구분이 번거롭다.
  - `path.read_text().splitlines()` 수동 분할: 따옴표로 감싼 쉼표·줄바꿈 처리에서 버그가 발생한다.

## 4. 필수 열 / 선택 열 / `result` 검증

- **Decision**:
  - 필수 열 `("case_id", "title", "result")`를 헤더에서 순서대로 확인해 하나라도 없으면 `f"{col} 열이 없습니다"` 오류를 발생시킨다(AC-4, FR-007).
  - `failure_reason`은 선택 열로 취급한다. 열 자체가 없거나, 행의 길이가 짧아 해당 칸이 없거나, 값이 공백뿐이면 실패 목록 사유에 `"-"`를 저장한다(FR-003).
  - `result` 값은 대소문자 구분하여 `{"PASS", "FAIL", "SKIP"}`와 정확히 일치하는지 검사하고, 불일치 시 `f"{case_id}: result 값 '{result}'는 허용되지 않습니다 (PASS / FAIL / SKIP)"` 오류를 발생시킨다(AC-6, FR-008).
  - 헤더의 앞뒤 공백은 임의로 변형하지 않고 원문 열 이름을 기준으로 매핑하며, 데이터 행의 `case_id`·`title`·`failure_reason`은 `csv.reader`가 파싱한 문자열을 그대로 사용한다(`failure_reason` 빈 값 판별 시에만 `strip()` 확인).
  - 데이터 행에 필수 열 값이 없으면 `f"{row_num}행: 필수 열 값이 누락되었습니다"` 오류를 발생시킨다. 이때 `row_num`은 파일의 줄 번호(헤더가 1행) 기준이다.
  - 같은 `case_id`가 중복되어도 오류로 처리하지 않고 각 행을 독립 건수로 집계한다(FR-009, Q2).
- **Alternatives considered**:
  - `result.upper()` 자동 보정: AC-6(`"pass"` 소문자를 오류로 처리)에 위배되므로 기각.
  - `failure_reason`을 필수 열로 강제: 명확화 세션 결정(Option A)에 위배되므로 기각.

## 5. 통과율·실패율 계산 및 20% 임계치 판정

- **Decision**:
  - 집계 대상 `target = pass_count + fail_count` (`SKIP` 제외).
  - `target == 0`(데이터 0건 또는 전체 `SKIP`)이면 통과율 문자열은 `"계산 불가 (대상 0건)"`, 실패율 경고는 미표시(AC-5, FR-005).
  - `target > 0`이면 표준 라이브러리 `decimal.Decimal`과 `ROUND_HALF_UP`으로 사사오입(`0.05` 이상 올림)해 소수점 첫째 자리까지 반올림한다.
    - 통과율: `(Decimal(pass_count) * Decimal(100) / Decimal(target)).quantize(Decimal("0.1"), rounding=ROUND_HALF_UP)` (예: `PASS=1, FAIL=15` → `6.25%` → `"6.3%"`, AC-10).
    - 실패율: `(Decimal(fail_count) * Decimal(100) / Decimal(target)).quantize(Decimal("0.1"), rounding=ROUND_HALF_UP)`.
    - 경고 여부 판정: 화면에 표시하는 반올림 값 기준으로 `fail_rate > Decimal("20.0")`을 검사한다 (예: `20.04%`는 `"20.0%"`로 표시되고 경고 없음).
- **Rationale**:
  - 화면 표시 값(`"20.0%"`)과 경고 여부(`"기준 20% 초과"`)가 서로 모순되지 않도록 일치시킨다.
  - Python 기본 `round()`/`f"{x:.1f}"`는 짝수 반올림(Banker's rounding)이라 `6.25%`가 `"6.2%"`가 되므로, `Decimal` + `ROUND_HALF_UP`을 사용해 이진 부동소수점 오차 없이 사사오입을 정확히 구현한다.
- **Alternatives considered**:
  - 정수 교차 곱셈 `fail_count * 100 > target * 20`: 수학적으로 엄밀하지만 `20.04%`처럼 화면에 `"20.0%"`로 표시되는 값에도 경고가 출력되어 표시 값과 불일치한다.
  - `float`의 `round()` / `{rate:.1f}`: 짝수 반올림 방식이라 사사오입 요구사항(AC-10: `6.25%` → `"6.3%"`)을 충족하지 못한다.

## 6. 리포트 출력 형식 및 대량 실패 처리

- **Decision**:
  - 경고(반올림된 표시 실패율이 `20.0%` 초과 시에만 리포트 맨 위): `경고: 실패율 {fail_rate:.1f}% (기준 20% 초과)`
  - 건수 요약: `전체 {total}건: 통과 {pass_count} / 실패 {fail_count} / 건너뜀 {skip_count}`
  - 통과율: `통과율: {pass_rate:.1f}%` 또는 `통과율: 계산 불가 (대상 0건)`
  - 빈 줄 1개 후 실패 목록 섹션:
    - `FAIL` 0건: `실패 없음`
    - `FAIL` 1건 이상 (생략 없이 CSV 순서대로 전체):
      ```text
      실패 목록:
      case_id | title | failure_reason
      {case_id} | {title} | {failure_reason}
      ...
      ```
  - 출력 시 리스트에 줄을 모아 `"\n".join(...)` 후 `print()`하거나, 실패 목록을 순회하며 `stdout`에 출력해 500건~1만 건에서도 빠르게 출력한다.
- **Rationale**: AC-1, AC-2, AC-3, AC-5, AC-7, AC-8, AC-9, AC-10에 명시된 모든 문구와 정확히 일치하며, Q1 결정(항상 전체 표시)과 Q3 결정(`duration_sec` 제외)을 충실히 반영한다.
- **Alternatives considered**:
  - 실패 목록 상위 N건 절삭: 명확화 세션 결정(Q1 Option A)에 위배되므로 기각.
  - ASCII 박스 테두리 표: 불필요한 문자열 폭 계산(한글 전각 문자 폭 문제)이 생기고 AC-3 형식(`"TC-002 | 잘못된 비밀번호 | 오류 메시지 미노출"`)과 어긋날 수 있어 파이프(` | `) 구분 표를 채택한다.

## 7. 테스트 전략

- **Decision**:
  - 단위 테스트(`tests/unit/`): `parser`, `aggregator`, `formatter`를 각각 독립 검증 (인메모리/임시 파일 `tempfile` 사용).
  - 통합 테스트(`tests/integration/test_cli.py`): `report_cli.cli.main()` 및 `subprocess.run([sys.executable, "-m", "report_cli", ...])`로 실제 CLI 실행의 `stdout`, `stderr`, 종료 코드 검증.
  - 성능 테스트: 임시 디렉터리에 1만 행 CSV를 생성해 5초 이내 처리 여부를 검증.
  - 한국어 오류 테스트: 모든 오류 시나리오에서 `stderr`에 기대한 한국어 메시지가 출력되는지 검증(헌법 원칙 III).
- **Rationale**: `python -m unittest` 단일 명령으로 전체 기능·경계·오류·성능·헌법 준수를 자동 검증할 수 있다.
