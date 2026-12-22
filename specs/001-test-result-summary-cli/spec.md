# Feature Specification: 테스트 결과 요약 리포트 CLI

**Feature Branch**: `[001-test-result-summary-cli]`

**Created**: 2026-12-22

**Status**: Draft

**Input**: User description: "docs/spec.md (테스트 결과 요약 리포트 CLI - 스펙)"

## 개요

- **목적**: 테스트 실행 결과 CSV를 요약 리포트로 바꿔, 실패 케이스를 빠르게 공유한다
- **사용자**: 테스트를 수행하고 결과를 보고하는 QA 담당자

## User Scenarios & Testing *(mandatory)*

### User Story 1 - 요약 리포트 생성 (Priority: P1)

QA 담당자로서 테스트 결과 CSV를 넣으면 요약 리포트를 받고 싶다. 실패한 케이스를 개발자에게 빠르게 공유해야 하기 때문이다.

**Why this priority**: 테스트 결과 CSV에서 건수 요약, 통과율, 실패 목록을 생성하는 것이 이 기능의 핵심 목적이다.

**Independent Test**: PASS/FAIL/SKIP이 포함된 CSV와 헤더만 있는 CSV를 입력해 건수 요약, 통과율, 실패 목록 표 출력과 종료 코드를 확인한다.

**Acceptance Scenarios**:

1. **AC-1 (정상) 건수 요약**
   - **Given** PASS 1건, FAIL 1건, SKIP 1건인 CSV
   - **When** 리포트를 생성하면
   - **Then** "전체 3건: 통과 1 / 실패 1 / 건너뜀 1"이 표시된다

2. **AC-2 (정상) 통과율**
   - **Given** AC-1과 같은 CSV
   - **When** 리포트를 생성하면
   - **Then** "통과율: 50.0%"가 표시된다

3. **AC-3 (정상) 실패 목록**
   - **Given** AC-1과 같은 CSV
   - **When** 리포트를 생성하면
   - **Then** 실패 목록 표에 "TC-002 | 잘못된 비밀번호 | 오류 메시지 미노출" 1행만 표시된다

4. **AC-5 (경계) 데이터 0건**
   - **Given** 헤더만 있고 데이터 행이 없는 CSV
   - **When** 리포트를 생성하면
   - **Then** "전체 0건"과 "통과율: 계산 불가 (대상 0건)"이 표시되고 종료 코드 0으로 끝난다

---

### User Story 2 - 실패율 경고 표시 (Priority: P1)

QA 담당자로서 실패율이 기준(20%)을 초과할 때 리포트 맨 위에서 경고를 바로 확인하고 싶다.

**Why this priority**: 높은 실패율을 리포트 상단에서 즉시 식별해 공유하기 위함이다.

**Independent Test**: 실패율이 25.0%인 CSV와 정확히 20.0%인 CSV를 입력해 리포트 맨 위 경고 표시 여부를 확인한다.

**Acceptance Scenarios**:

1. **AC-7 (정상) 실패율 경고**
   - **Given** PASS 3건, FAIL 1건인 CSV (실패율 25.0%)
   - **When** 리포트를 생성하면
   - **Then** 리포트 맨 위에 "경고: 실패율 25.0% (기준 20% 초과)"가 표시된다

2. **AC-8 (경계) 실패율이 정확히 20%**
   - **Given** PASS 4건, FAIL 1건인 CSV (실패율 20.0%)
   - **When** 리포트를 생성하면
   - **Then** 경고가 표시되지 않는다

---

### User Story 3 - 입력 CSV 오류 안내 (Priority: P1)

QA 담당자로서 필수 열 누락이나 허용되지 않은 결과 값 등 입력 오류가 있을 때 명확한 한국어 메시지와 종료 코드 1로 문제를 파악하고 싶다.

**Why this priority**: 잘못된 입력으로 부정확한 리포트가 생성되지 않도록 방지하고, 원인을 한국어로 명확히 전달하기 위함이다.

**Independent Test**: 필수 열이 없는 CSV와 허용되지 않은 `result` 값을 포함한 CSV를 입력해 출력 메시지와 종료 코드 1을 확인한다.

**Acceptance Scenarios**:

1. **AC-4 (예외) 필수 열 없음**
   - **Given** result 열이 없는 CSV
   - **When** 리포트를 생성하면
   - **Then** "result 열이 없습니다"를 출력하고 종료 코드 1로 끝난다

2. **AC-6 (예외) 허용되지 않은 결과 값**
   - **Given** result 값이 "pass"(소문자)인 TC-003 행이 있는 CSV
   - **When** 리포트를 생성하면
   - **Then** "TC-003: result 값 'pass'는 허용되지 않습니다 (PASS / FAIL / SKIP)"를 출력하고 종료 코드 1로 끝난다

---

### Edge Cases (예외 / 경계)

- 파일이 없음: "파일을 찾을 수 없습니다: (입력한 경로)", 종료 코드 1
- 빈 파일(0바이트): "빈 파일입니다", 종료 코드 1
- 헤더만 있음: AC-5
- 모든 결과가 SKIP: 통과율 "계산 불가 (대상 0건)"
- 필수 열(case_id, title, result) 중 하나라도 없음: AC-4와 같은 형식의 메시지
- 허용되지 않은 result 값: AC-6
- 제목에 쉼표가 있음 (따옴표로 감싼 값): 정상 처리
- FAIL인데 failure_reason이 비어 있음: 실패 목록의 사유 칸에 "-" 표시
- 같은 case_id 중복: 각 행을 별도 건수로 센다 (Q2 참고)

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: 시스템은 입력 CSV의 테스트 결과를 집계하여 건수 요약을 `"전체 N건: 통과 X / 실패 Y / 건너뜀 Z"` 형식으로 표시해야 한다 (AC-1).
- **FR-002**: 시스템은 `PASS ÷ (PASS + FAIL) × 100`(소수점 첫째 자리까지 반올림, `SKIP` 제외)으로 계산한 통과율을 표시해야 한다 (AC-2, 용어 정의).
- **FR-003**: 시스템은 `result`가 `FAIL`인 행을 CSV 순서대로 나열한 실패 목록 표(`case_id / title / failure_reason`)를 표시해야 하며, `FAIL`인데 `failure_reason`이 비어 있으면 실패 목록의 사유 칸에 `"-"`를 표시해야 한다 (AC-3, 예외 / 경계, 용어 정의).
- **FR-004**: 시스템은 실패율(`FAIL ÷ (PASS + FAIL) × 100`, 소수점 첫째 자리까지 반올림, `SKIP` 제외)이 기준 20%를 초과하면 리포트 맨 위에 `"경고: 실패율 X.X% (기준 20% 초과)"`를 표시하고, 정확히 20.0%인 경우 경고를 표시하지 않아야 한다 (AC-7, AC-8, 용어 정의).
- **FR-005**: 시스템은 헤더만 있고 데이터 행이 없는 CSV에 대해 `"전체 0건"`과 `"통과율: 계산 불가 (대상 0건)"`을 표시하고 종료 코드 0으로 끝나야 하며, 모든 결과가 `SKIP`인 경우 통과율을 `"계산 불가 (대상 0건)"`으로 표시해야 한다 (AC-5, 예외 / 경계).
- **FR-006**: 시스템은 파일이 없으면 `"파일을 찾을 수 없습니다: (입력한 경로)"`를 출력하고 종료 코드 1로 끝나야 하며, 빈 파일(0바이트)이면 `"빈 파일입니다"`를 출력하고 종료 코드 1로 끝나야 한다 (예외 / 경계).
- **FR-007**: 시스템은 필수 열(`case_id`, `title`, `result`) 중 하나라도 없으면 AC-4(`"result 열이 없습니다"`)와 같은 형식의 메시지를 출력하고 종료 코드 1로 끝나야 한다 (AC-4, 예외 / 경계).
- **FR-008**: 시스템은 허용되지 않은 `result` 값이 있는 경우 AC-6(`"TC-003: result 값 'pass'는 허용되지 않습니다 (PASS / FAIL / SKIP)"`)과 같은 형식의 메시지를 출력하고 종료 코드 1로 끝나야 한다 (AC-6, 예외 / 경계).
- **FR-009**: 시스템은 제목에 쉼표가 있는 경우(따옴표로 감싼 값) 정상 처리해야 하며, 같은 `case_id`가 중복되면 각 행을 별도 건수로 세어야 한다 (예외 / 경계, Q2 참고).
- **FR-010**: 시스템은 UTF-8(BOM 포함) 인코딩을 처리해야 하며, 오류 메시지는 한국어로 출력해야 한다 (비기능 요구사항, constitution 원칙 III).

### 용어 정의

- **통과율**: `PASS ÷ (PASS + FAIL) × 100`, 소수점 첫째 자리까지 반올림. `SKIP`은 계산에서 제외
- **실패 목록**: `result`가 `FAIL`인 행을 CSV 순서대로 나열한 표 (`case_id` / `title` / `failure_reason`)
- **필수 열**: `case_id`, `title`, `result`
- **실패율**: `FAIL ÷ (PASS + FAIL) × 100`, 소수점 첫째 자리까지 반올림. `SKIP`은 계산에서 제외

### 비기능 요구사항

- 입력 인코딩: UTF-8 (BOM이 있는 파일도 처리)
- 1만 행 CSV를 5초 안에 처리한다 (GitHub Codespaces 2코어 기준)
- 오류 메시지는 한국어 (constitution 원칙 III)

### Key Entities *(include if feature involves data)*

- **테스트 결과 CSV**: 필수 열(`case_id`, `title`, `result`)과 실패 사유(`failure_reason`)를 포함하는 UTF-8(BOM 포함) 입력 파일
- **요약 리포트**: 건수 요약, 통과율, 실패 목록 표, 실패율 경고(기준 초과 시)를 포함하는 출력 결과

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: 인수조건 AC-1~AC-8 및 예외 / 경계에 정의된 모든 시나리오에서 명세된 출력 문구와 종료 코드가 정확히 일치한다.
- **SC-002**: 1만 행 CSV를 5초 안에 처리한다 (GitHub Codespaces 2코어 기준).
- **SC-003**: 모든 오류 메시지가 한국어로 출력된다 (constitution 원칙 III).

## 범위 밖

- HTML, Excel 형식 리포트
- 여러 CSV 파일 합치기
- Excel(.xlsx) 입력
- UTF-8 외 인코딩 (CP949 등)

## 열린 질문

- Q1. 실패 목록이 매우 길면(예: 500건) 모두 표시하나, 상위 N건만 표시하나?
- Q2. 같은 case_id 중복을 오류로 볼 것인가? (현재 결정: 각각 센다)
- Q3. 총 소요 시간(duration_sec 합계)도 요약에 넣을 것인가?
