# Tasks: 테스트 결과 요약 리포트 CLI

**Input**: Design documents from `/specs/001-test-result-summary-cli/`

**Prerequisites**: [plan.md](./plan.md), [spec.md](./spec.md), [research.md](./research.md), [data-model.md](./data-model.md), [cli-contract.md](./contracts/cli-contract.md), [quickstart.md](./quickstart.md)

**Tests**: TDD(테스트 선작성 → 실패 확인 → 구현 → 통과 확인) 순서로 구성. AC-1~AC-10 및 `spec.md`의 모든 예외 / 경계 항목마다 대응하는 `unittest` 테스트 작업을 배치하고 각 작업에 대상 AC/경계를 표시함.

**Organization**: 사용자 스토리(US1, US2, US3)별 독립 구현·검증이 가능하도록 단계를 분리함.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: 서로 다른 파일을 다루며 선행 미완료 작업에 의존하지 않아 병렬 실행 가능
- **[Story]**: 해당 사용자 스토리 (`US1`, `US2`, `US3`). Setup / Foundational / Polish 단계는 생략
- 모든 작업에 정확한 파일 경로와 대상 AC/경계 표시 포함

## Path Conventions

`plan.md`에 따라 저장소 루트 단일 패키지 구조를 사용한다.

- 프로덕션 코드: `report_cli/`
- 자동 테스트: `tests/unit/`, `tests/integration/`
- 테스트 실행: `python -m unittest discover -v` (또는 `python -m unittest`)

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Python 표준 라이브러리 전용 패키지 및 테스트 디렉터리 골격 생성 (서드파티 의존성 없음, 헌법 원칙 I)

- [ ] T001 Create package directories and empty `__init__.py` files for `report_cli/__init__.py`, `tests/__init__.py`, `tests/unit/__init__.py`, and `tests/integration/__init__.py`
- [ ] T002 Create module entrypoint invoking `report_cli.cli.main()` in `report_cli/__main__.py`

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: 모든 사용자 스토리의 TDD Red 단계가 `ImportError`가 아닌 동작 실패로 검증되도록 데이터 모델·예외·함수 스텁 정의

**⚠️ CRITICAL**: 모든 사용자 스토리 작업은 Phase 2 완료 후 시작한다.

- [ ] T003 Define `TestCaseRow` dataclass citing `data-model.md` (`TestCaseRow.case_id`, `TestCaseRow.title`, `TestCaseRow.result`, `TestCaseRow.failure_reason`), Korean domain exceptions (`ReportError`, `InputFileError`, `CsvValidationError`), and stub `iter_test_cases()` raising `NotImplementedError` in `report_cli/parser.py`
- [ ] T004 [P] Define `FailureEntry` dataclass citing `data-model.md` (`FailureEntry.case_id`, `FailureEntry.title`, `FailureEntry.failure_reason`), `SummaryReport` dataclass citing `data-model.md` (`SummaryReport.total`, `SummaryReport.pass_count`, `SummaryReport.fail_count`, `SummaryReport.skip_count`, `SummaryReport.pass_rate`, `SummaryReport.fail_rate`, `SummaryReport.show_failure_warning`, `SummaryReport.failures`), and stub `summarize()` raising `NotImplementedError` in `report_cli/aggregator.py`
- [ ] T005 [P] Define stub `format_report()` raising `NotImplementedError` in `report_cli/formatter.py` and stub `main()` returning `1` in `report_cli/cli.py`

**Checkpoint**: 골격과 공용 타입/예외 준비 완료 — US1부터 TDD(Red → Green) 시작 가능

---

## Phase 3: User Story 1 - 요약 리포트 생성 (Priority: P1) 🎯 MVP

**Goal**: 테스트 결과 CSV(정상·데이터 0건·실패 0건·대량 실패·사사오입 반올림·중복 `case_id`·BOM·따옴표 쉼표·선택 열 `failure_reason` 부재/빈 값)에서 건수 요약, 통과율, 실패 목록 표(또는 `"실패 없음"`)를 출력하고 종료 코드 `0`으로 종료한다.

**Independent Test**: `PASS/FAIL/SKIP` 포함 CSV, 헤더만 있는 CSV, 실패 0건 CSV, `PASS 1/FAIL 15` CSV를 입력해 `stdout` 문구와 종료 코드 `0`을 검증한다.

### Tests for User Story 1 (Red — 구현 전 작성 및 실패 확인) ⚠️

> **NOTE: 아래 테스트를 구현보다 먼저 작성하고, T020에서 모두 실패함을 확인한 뒤 T021~T024를 진행한다.**

- [ ] T006 [P] [US1] **[AC-1]** Add unit test verifying `PASS 1 / FAIL 1 / SKIP 1` aggregates to `total=3`, `pass_count=1`, `fail_count=1`, `skip_count=1` in `tests/unit/test_aggregator.py`
- [ ] T007 [US1] **[AC-2]** Add unit test verifying pass rate `Decimal("50.0")` (`SKIP` excluded) for `PASS 1 / FAIL 1 / SKIP 1` in `tests/unit/test_aggregator.py`
- [ ] T008 [US1] **[AC-5 / Edge: 헤더만 있음]** Add unit test verifying zero-row input aggregates to `total=0`, `pass_rate=None`, `fail_rate=None`, `show_failure_warning=False`, `failures=[]` in `tests/unit/test_aggregator.py`
- [ ] T009 [US1] **[Edge: 모든 결과 SKIP]** Add unit test verifying all-`SKIP` input aggregates to `pass_rate=None`, `fail_rate=None`, `show_failure_warning=False` in `tests/unit/test_aggregator.py`
- [ ] T010 [US1] **[AC-10]** Add unit test verifying `ROUND_HALF_UP` rounding (`PASS 1 / FAIL 15` → `6.25%` → `Decimal("6.3")`) in `tests/unit/test_aggregator.py`
- [ ] T011 [US1] **[Edge: 같은 case_id 중복 (Q2)]** Add unit test verifying duplicate `case_id` rows are each counted separately in `tests/unit/test_aggregator.py`
- [ ] T012 [US1] **[Edge: FAIL인데 failure_reason 비어 있음 / failure_reason 열 없음]** Add unit test verifying `FailureEntry.failure_reason` becomes `"-"` when blank, whitespace-only, or column absent in `tests/unit/test_aggregator.py`
- [ ] T013 [P] [US1] **[AC-1, AC-2, AC-3]** Add unit test verifying `"전체 3건: 통과 1 / 실패 1 / 건너뜀 1"`, `"통과율: 50.0%"`, and failure table row `"TC-002 | 잘못된 비밀번호 | 오류 메시지 미노출"` in `tests/unit/test_formatter.py`
- [ ] T014 [US1] **[AC-5 / Edge: 헤더만 있음 / 모든 결과 SKIP]** Add unit test verifying `"전체 0건"` and `"통과율: 계산 불가 (대상 0건)"` formatting in `tests/unit/test_formatter.py`
- [ ] T015 [US1] **[AC-9 / Edge: FAIL 0건]** Add unit test verifying `"실패 없음"` is rendered instead of the failure list table when `fail_count == 0` in `tests/unit/test_formatter.py`
- [ ] T016 [US1] **[AC-10]** Add unit test verifying `"통과율: 6.3%"` formatted output for `PASS 1 / FAIL 15` in `tests/unit/test_formatter.py`
- [ ] T017 [US1] **[Edge: 실패 목록 500건 (Q1)]** Add unit test verifying all 500 failure rows are rendered in CSV order without truncation in `tests/unit/test_formatter.py`
- [ ] T018 [P] [US1] **[Edge: 제목에 쉼표 / UTF-8 BOM / failure_reason 열 없음 / duration_sec 무시 (Q3)]** Add unit tests for quoted-comma title, UTF-8 BOM (`utf-8-sig`), missing optional `failure_reason` column, and ignored extra columns in `tests/unit/test_parser.py`
- [ ] T019 [P] [US1] **[AC-1, AC-2, AC-3, AC-5, AC-9, AC-10]** Add CLI integration tests verifying `stdout` output and exit code `0` for `python -m report_cli <csv>` across US1 scenarios (including duplicate `case_id`, missing `failure_reason`, 500 failures, quoted comma, UTF-8 BOM) in `tests/integration/test_cli.py`
- [ ] T020 [US1] **[AC-1, AC-2, AC-3, AC-5, AC-9, AC-10]** Run `python -m unittest discover -v` and confirm all US1 tests (T006~T019) **FAIL** before implementation

### Implementation for User Story 1 (Green)

- [ ] T021 [US1] **[AC-1, AC-2, AC-3, AC-5, Edge: 제목에 쉼표 / UTF-8 BOM / failure_reason 열 없음 / duration_sec 무시]** Implement happy-path `iter_test_cases()` using `utf-8-sig` and `csv.reader` in `report_cli/parser.py`, honoring `data-model.md` (`TestCaseRow.case_id`, `TestCaseRow.title`, `TestCaseRow.result`, `TestCaseRow.failure_reason`)
- [ ] T022 [US1] **[AC-1, AC-2, AC-5, AC-9, AC-10, Edge: 모든 결과 SKIP / 중복 case_id / failure_reason 빈 값·열 없음 / 실패 목록 500건]** Implement `summarize()` with `Decimal` + `ROUND_HALF_UP` pass/fail rate calculation and `"-"` fallback for `FailureEntry.failure_reason` in `report_cli/aggregator.py` (keep `SummaryReport.show_failure_warning=False` until US2 T032), honoring `data-model.md` (`FailureEntry.case_id`, `FailureEntry.title`, `FailureEntry.failure_reason`, `SummaryReport.total`, `SummaryReport.pass_count`, `SummaryReport.fail_count`, `SummaryReport.skip_count`, `SummaryReport.pass_rate`, `SummaryReport.fail_rate`, `SummaryReport.failures`)
- [ ] T023 [US1] **[AC-1, AC-2, AC-3, AC-5, AC-9, AC-10, Edge: 실패 목록 500건]** Implement `format_report()` for count summary, pass rate (`"계산 불가 (대상 0건)"` when `None`), full CSV-ordered failure table, and `"실패 없음"` when `fail_count == 0` in `report_cli/formatter.py` (omit warning line until US2 T033)
- [ ] T024 [US1] **[AC-1, AC-2, AC-3, AC-5, AC-9, AC-10]** Implement happy-path `main()` connecting `sys.argv[1]` → `iter_test_cases()` → `summarize()` → `format_report()` → `stdout` returning exit code `0` in `report_cli/cli.py`
- [ ] T025 [US1] **[AC-1, AC-2, AC-3, AC-5, AC-9, AC-10]** Run `python -m unittest discover -v` and confirm all US1 tests (T006~T019) **PASS**

**Checkpoint**: User Story 1(MVP) 독립 동작 및 전체 통과 완료

---

## Phase 4: User Story 2 - 실패율 경고 표시 (Priority: P1)

**Goal**: 소수점 첫째 자리까지 사사오입한 표시 실패율이 `20.0%`를 초과하면 리포트 맨 위에 `"경고: 실패율 X.X% (기준 20% 초과)"`를 표시하고, `20.0%` 이하(예: 정확히 `20.0%`, `20.04%` → `"20.0%"`)면 경고를 표시하지 않는다.

**Independent Test**: `PASS 3 / FAIL 1` (`25.0%`), `PASS 4 / FAIL 1` (`20.0%`), 표시 값 `20.0%` 경계(`20.04%`) CSV를 입력해 맨 위 경고 유무를 검증한다.

### Tests for User Story 2 (Red — 구현 전 작성 및 실패 확인) ⚠️

> **NOTE: 아래 테스트를 T032~T033 구현 전에 작성하고, T031에서 실패함을 확인한다.**

- [ ] T026 [P] [US2] **[AC-7]** Add unit test verifying `PASS 3 / FAIL 1` (`25.0%`) sets `SummaryReport.show_failure_warning=True` and `fail_rate=Decimal("25.0")` in `tests/unit/test_aggregator.py`
- [ ] T027 [US2] **[AC-8]** Add unit test verifying `PASS 4 / FAIL 1` (`20.0%`) and `20.04%` (rounded to `"20.0%"`, e.g., `FAIL 2004 / PASS 7996`) both set `SummaryReport.show_failure_warning=False` in `tests/unit/test_aggregator.py`
- [ ] T028 [P] [US2] **[AC-7]** Add unit test verifying `"경고: 실패율 25.0% (기준 20% 초과)"` appears as the first line of the formatted report in `tests/unit/test_formatter.py`
- [ ] T029 [US2] **[AC-8]** Add unit test verifying no warning line is rendered when `show_failure_warning=False` (`20.0%` and `20.04%` display boundary) in `tests/unit/test_formatter.py`
- [ ] T030 [P] [US2] **[AC-7, AC-8]** Add CLI integration tests verifying warning output for `PASS 3 / FAIL 1` and no warning for `PASS 4 / FAIL 1` and `20.04%` CSV in `tests/integration/test_cli.py`
- [ ] T031 [US2] **[AC-7, AC-8]** Run `python -m unittest discover -v` and confirm new US2 tests (T026~T030) **FAIL** before implementation

### Implementation for User Story 2 (Green)

- [ ] T032 [US2] **[AC-7, AC-8]** Implement rounded-display-value warning check (`fail_rate is not None and fail_rate > Decimal("20.0")`) in `report_cli/aggregator.py`, honoring `data-model.md` (`SummaryReport.show_failure_warning`, `SummaryReport.fail_rate`)
- [ ] T033 [US2] **[AC-7, AC-8]** Implement conditional top-line warning `"경고: 실패율 {fail_rate:.1f}% (기준 20% 초과)"` in `report_cli/formatter.py`
- [ ] T034 [US2] **[AC-7, AC-8]** Run `python -m unittest discover -v` and confirm all US1 and US2 tests (**AC-1, AC-2, AC-3, AC-5, AC-7, AC-8, AC-9, AC-10**) **PASS**

**Checkpoint**: User Story 1 및 2 독립 동작 및 전체 통과 완료

---

## Phase 5: User Story 3 - 입력 CSV 오류 안내 (Priority: P1)

**Goal**: 인자 오류, 파일 없음, 빈 파일, 필수 열 누락, 허용되지 않은 `result` 값, UTF-8 디코딩 오류, 필수 열 값 누락 행 등 모든 오류 상황에서 `stdout` 출력 없이 한국어 오류 메시지를 `stderr`에 출력하고 종료 코드 `1`로 종료한다.

**Independent Test**: 필수 열 누락 CSV, 허용되지 않은 `result` 값 CSV, 없는 경로, 빈 파일(0바이트/BOM 전용), 잘못된 인자 개수로 실행해 `stderr` 한국어 메시지와 종료 코드 `1`을 검증한다.

### Tests for User Story 3 (Red — 구현 전 작성 및 실패 확인) ⚠️

> **NOTE: 아래 테스트를 T042~T043 구현 전에 작성하고, T041에서 실패함을 확인한다.**

- [ ] T035 [P] [US3] **[AC-4 / Edge: 필수 열 누락]** Add unit tests verifying missing `case_id`, `title`, or `result` column each raises `CsvValidationError` matching `"<col> 열이 없습니다"` (including `"result 열이 없습니다"`) in `tests/unit/test_parser.py`
- [ ] T036 [US3] **[AC-6 / Edge: 허용되지 않은 result 값]** Add unit test verifying lowercase `"pass"` on `TC-003` raises `CsvValidationError` matching `"TC-003: result 값 'pass'는 허용되지 않습니다 (PASS / FAIL / SKIP)"` in `tests/unit/test_parser.py`
- [ ] T037 [US3] **[Edge: 파일 없음]** Add unit test verifying missing file path raises `InputFileError` matching `"파일을 찾을 수 없습니다: <path>"` in `tests/unit/test_parser.py`
- [ ] T038 [US3] **[Edge: 빈 파일 (0바이트 / BOM 전용)]** Add unit test verifying both 0-byte and BOM-only files raise `InputFileError` matching `"빈 파일입니다"` in `tests/unit/test_parser.py`
- [ ] T039 [US3] **[Contract / 헌법 원칙 III: UTF-8 디코딩 오류 / 필수 열 값 부족 행]** Add unit tests verifying invalid UTF-8 bytes raise `InputFileError` and short data rows raise `CsvValidationError` with Korean error messages in `tests/unit/test_parser.py`
- [ ] T040 [P] [US3] **[AC-4, AC-6, Edge: 파일 없음 / 빈 파일, Contract: 인자 오류]** Add CLI integration tests verifying Korean `stderr`, empty `stdout`, and exit code `1` for 0 args, 2+ args, missing file, empty file, missing `result` column, invalid `result` value, and non-UTF-8 file in `tests/integration/test_cli.py`
- [ ] T041 [US3] **[AC-4, AC-6, Edge: 파일 없음 / 빈 파일 / 필수 열 누락 / 허용되지 않은 result 값]** Run `python -m unittest discover -v` and confirm new US3 tests (T035~T040) **FAIL** before implementation

### Implementation for User Story 3 (Green)

- [ ] T042 [US3] **[AC-4, AC-6, Edge: 파일 없음 / 빈 파일 / 필수 열 누락 / 허용되지 않은 result 값 / UTF-8 오류 / 필수 열 부족 행]** Implement file existence check, 0-byte/BOM-only empty check, `UnicodeDecodeError`/`OSError` Korean `InputFileError` wrapping, required header checks (`case_id`, `title`, `result`), short-row check, and strict `result` validation in `report_cli/parser.py`, honoring `data-model.md` (`TestCaseRow.case_id`, `TestCaseRow.title`, `TestCaseRow.result`) and `contracts/cli-contract.md`
- [ ] T043 [US3] **[AC-4, AC-6, Edge: 파일 없음 / 빈 파일, Contract: 인자 오류, 헌법 원칙 III]** Implement strict single-path `sys.argv` check and `ReportError` exception handling printing Korean message to `stderr` (empty `stdout`) and returning exit code `1` in `report_cli/cli.py`
- [ ] T044 [US3] **[AC-1~AC-10 및 모든 예외 / 경계]** Run `python -m unittest discover -v` and confirm all US1, US2, and US3 tests **PASS**

**Checkpoint**: AC-1~AC-10과 모든 예외 / 경계 항목 TDD 사이클 완료

---

## Phase 6: Polish & Cross-Cutting Concerns

**Purpose**: 비기능 요구사항(성능·헌법 준수) 검증 및 `quickstart.md` E2E 점검

- [ ] T045 [P] **[SC-002 / 비기능: 1만 행 5초 이내]** Add performance test generating a 10,000-row CSV in a temp directory and asserting CLI completes within 5 seconds in `tests/integration/test_cli.py`
- [ ] T046 [P] **[SC-003 / 헌법 원칙 I·II·III]** Audit all imports and error strings across `report_cli/` and `tests/` to verify Python standard library only and Korean-only error messages
- [ ] T047 **[SC-001, SC-002, SC-003 / AC-1~AC-10]** Run final verification (`python -m unittest discover -v` and manual scenario checklist from `specs/001-test-result-summary-cli/quickstart.md`)

---

## Dependencies & Execution Order

### Phase Dependencies

- **Phase 1 (Setup)**: 선행 조건 없음 — 즉시 시작
- **Phase 2 (Foundational)**: Phase 1 완료 필요 — 모든 사용자 스토리 차단
- **Phase 3 (US1, P1 — MVP)**: Phase 2 완료 필요 (`T006~T019` → `T020` Red 확인 → `T021~T024` → `T025` Green 확인)
- **Phase 4 (US2, P1)**: Phase 3 완료 필요 (`T026~T030` → `T031` Red 확인 → `T032~T033` → `T034` Green 확인) — 동일 모듈(`aggregator.py`, `formatter.py`, `test_*.py`) 확장
- **Phase 5 (US3, P1)**: Phase 4 완료 필요 (`T035~T040` → `T041` Red 확인 → `T042~T043` → `T044` Green 확인) — 동일 모듈(`parser.py`, `cli.py`, `test_*.py`) 확장
- **Phase 6 (Polish)**: Phase 5 완료 필요

### AC & Edge Case Traceability Summary

| 항목 | Red 테스트 작업 | 실패 확인 | 구현 작업 | 통과 확인 |
|------|----------------|-----------|-----------|-----------|
| AC-1 (건수 요약) | T006, T013, T019 | T020 | T021, T022, T023, T024 | T025, T044 |
| AC-2 (통과율) | T007, T013, T019 | T020 | T021, T022, T023, T024 | T025, T044 |
| AC-3 (실패 목록) | T013, T019 | T020 | T021, T022, T023, T024 | T025, T044 |
| AC-4 (필수 열 없음) | T035, T040 | T041 | T042, T043 | T044 |
| AC-5 (데이터 0건 / 헤더만) | T008, T014, T019 | T020 | T021, T022, T023, T024 | T025, T044 |
| AC-6 (허용되지 않은 result 값) | T036, T040 | T041 | T042, T043 | T044 |
| AC-7 (실패율 경고 25.0%) | T026, T028, T030 | T031 | T032, T033 | T034, T044 |
| AC-8 (실패율 20.0% / 20.04% 경계) | T027, T029, T030 | T031 | T032, T033 | T034, T044 |
| AC-9 (실패 0건) | T015, T019 | T020 | T022, T023, T024 | T025, T044 |
| AC-10 (사사오입 반올림 6.3%) | T010, T016, T019 | T020 | T022, T023, T024 | T025, T044 |
| Edge: 파일 없음 | T037, T040 | T041 | T042, T043 | T044 |
| Edge: 빈 파일 (0바이트 / BOM 전용) | T038, T040 | T041 | T042, T043 | T044 |
| Edge: 모든 결과 SKIP | T009, T014 | T020 | T022, T023 | T025, T044 |
| Edge: 제목에 쉼표 (따옴표) | T018, T019 | T020 | T021 | T025, T044 |
| Edge: FAIL인데 failure_reason 빈 값 | T012 | T020 | T022 | T025, T044 |
| Edge: failure_reason 열 없음 | T012, T018, T019 | T020 | T021, T022 | T025, T044 |
| Edge: 실패 목록 500건 전체 표시 (Q1) | T017, T019 | T020 | T022, T023 | T025, T044 |
| Edge: 같은 case_id 중복 (Q2) | T011, T019 | T020 | T022 | T025, T044 |
| Edge/NFR: UTF-8 BOM / 추가 열 무시 (Q3) | T018, T019 | T020 | T021 | T025, T044 |
| Contract: 인자 오류 / UTF-8 오류 / 짧은 행 | T039, T040 | T041 | T042, T043 | T044 |
| SC-002 (1만 행 5초 이내) | T045 | — | T021~T024 | T047 |

---

## Parallel Opportunities

- **Phase 2**: `T004` (`aggregator.py`) 와 `T005` (`formatter.py`, `cli.py`) 병렬 작성 가능
- **Phase 3 (Tests)**: `T006` (`test_aggregator.py`), `T013` (`test_formatter.py`), `T018` (`test_parser.py`), `T019` (`test_cli.py`) 서로 다른 파일이므로 동시 시작 가능
- **Phase 4 (Tests)**: `T026` (`test_aggregator.py`), `T028` (`test_formatter.py`), `T030` (`test_cli.py`) 병렬 가능
- **Phase 5 (Tests)**: `T035` (`test_parser.py`) 와 `T040` (`test_cli.py`) 병렬 가능
- **Phase 6**: `T045` (`test_cli.py`) 와 `T046` (코드 감사) 병렬 가능

### Parallel Example: User Story 1 (Red Tests)

```bash
# 서로 다른 테스트 파일의 첫 작업을 동시에 시작 가능:
Task: "T006 [P] [US1] [AC-1] tests/unit/test_aggregator.py"
Task: "T013 [P] [US1] [AC-1, AC-2, AC-3] tests/unit/test_formatter.py"
Task: "T018 [P] [US1] [Edge: 쉼표/BOM/선택 열/추가 열] tests/unit/test_parser.py"
Task: "T019 [P] [US1] [AC-1, AC-2, AC-3, AC-5, AC-9, AC-10] tests/integration/test_cli.py"
```

---

## Implementation Strategy

### MVP First (User Story 1)

1. Phase 1 (Setup: `T001~T002`) 및 Phase 2 (Foundational: `T003~T005`) 완료
2. Phase 3 (US1): `T006~T019` 테스트 작성 → `T020` 실패 확인 → `T021~T024` 구현 → `T025` 통과 확인
3. **STOP and VALIDATE**: 요약 리포트 생성(MVP) 독립 검증

### Incremental Delivery

1. US1 (MVP): 정상·경계 요약 리포트 생성 (`AC-1, AC-2, AC-3, AC-5, AC-9, AC-10`)
2. US2: 실패율 경고 표시 (`AC-7, AC-8` 및 `20.04%` 표시 값 경계)
3. US3: 입력 CSV 오류 한국어 안내 및 종료 코드 `1` (`AC-4, AC-6`, 파일/빈 파일/인자/디코딩 오류)
4. Polish: 1만 행 5초 이내 성능 검증(`SC-002`), 헌법 3대 원칙 점검(`SC-003`), `quickstart.md` E2E 검증

## Notes

- 동일 파일을 수정하는 연속 작업에는 `[P]`를 붙이지 않는다.
- 각 사용자 스토리에서 **실패 확인(`T020`, `T031`, `T041`)을 반드시 수행한 뒤** 구현 작업을 시작한다.
- 모든 오류 메시지는 한국어(`stderr`)로 출력하고 영어 기본 오류를 그대로 노출하지 않는다(헌법 원칙 III).
