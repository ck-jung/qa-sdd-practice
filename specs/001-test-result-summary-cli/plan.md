# Implementation Plan: 테스트 결과 요약 리포트 CLI

**Branch**: `001-test-result-summary-cli` | **Date**: 2026-12-23 | **Spec**: [spec.md](./spec.md)

## Summary

테스트 실행 결과 CSV(단일 파일 경로 인자)를 읽어 건수 요약, 통과율, 실패 목록(또는 `"실패 없음"`), 실패율 경고(20% 초과 시)를 표준 출력으로 생성하는 Python 표준 라이브러리 전용 CLI를 구현한다. 모든 오류 메시지는 한국어로 표준 오류에 출력하고 종료 코드 `1`로 종료하며, `unittest` 기반 단위·통합 테스트로 인수조건(AC-1~AC-10), 예외/경계 사례, 1만 행 성능 기준을 검증한다.

## Technical Context

**Language/Version**: Python 3.14 (현재 작업 환경: Python 3.14.2; 표준 라이브러리 호환 범위 Python 3.10+ 수준)

**Primary Dependencies**: Python 표준 라이브러리 전용 (`csv`, `dataclasses`, `decimal`, `pathlib`, `sys`, `typing`) — 서드파티 패키지 없음

**Storage**: 파일 시스템 기반 단일 입력 CSV 읽기 전용 (영구 저장소 없음)

**Testing**: Python 표준 `unittest` (`python -m unittest` 자동 탐색 및 실행)

**Target Platform**: Linux CLI (GitHub Codespaces 2코어 기준; 표준 라이브러리 전용으로 크로스 플랫폼 동작)

**Project Type**: CLI (단일 패키지)

**Performance Goals**: 1만 행 CSV를 5초 안에 처리 (GitHub Codespaces 2코어 기준)

**Constraints**:
- Python 표준 라이브러리만 사용 (헌법 원칙 I)
- `unittest` 자동 테스트 필수, `pytest` 등 외부 프레임워크 금지 (헌법 원칙 II)
- 모든 오류 메시지는 한국어 출력 (헌법 원칙 III)
- 입력은 CSV 파일 경로 1개, 인코딩 UTF-8(BOM 포함)
- 실패 목록 생략 없이 CSV 순서대로 전체 표시 (Q1)
- 같은 `case_id` 중복은 각 행을 별도 건수로 집계 (Q2)
- 총 소요 시간(`duration_sec` 합계) 출력 제외 (Q3)

**Scale/Scope**: 단일 CSV 입력(검증 목표 1만 행 이상), 단일 CLI 명령어, 4개 핵심 모듈(`parser`, `aggregator`, `formatter`, `cli`) + `__main__` 진입점

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

### Phase 0 사전 점검

| 헌법 원칙 | 게이트 기준 | 상태 | 근거 |
|-----------|-------------|------|------|
| I. Python 표준 라이브러리 전용 (NON-NEGOTIABLE) | 프로덕션·테스트 코드 모두 표준 라이브러리만 사용, 서드파티 의존성/선언 없음 | PASS | `csv`, `dataclasses`, `decimal`, `pathlib`, `sys`, `typing`, `unittest`만 사용하며 외부 패키지 설정 파일 없음 |
| II. unittest 자동 테스트 필수 (NON-NEGOTIABLE) | 모든 기능·경계·오류 경로를 `unittest`로 작성하고 `python -m unittest`로 자동 탐색·실행 | PASS | `tests/unit/` 및 `tests/integration/`에 `unittest` 테스트 배치, 루트 패키지 구조로 별도 환경변수 없이 자동 탐색 가능 |
| III. 한국어 오류 메시지 (NON-NEGOTIABLE) | 모든 오류 출력·예외 메시지를 한국어로 작성하고 영어 기본 문구 노출 금지 | PASS | 입력 검증·파일 오류·인자 오류 모두 한국어 메시지로 `stderr` 출력 및 커스텀 예외 메시지 사용 |

### Phase 1 설계 후 재점검

| 헌법 원칙 | 설계 반영 확인 | 상태 |
|-----------|----------------|------|
| I. Python 표준 라이브러리 전용 | `research.md`, `data-model.md`, `contracts/cli-contract.md` 어디에도 서드파티 패키지 참조 없음 | PASS |
| II. unittest 자동 테스트 필수 | `quickstart.md`에 `python -m unittest` 실행 및 AC-1~AC-10/경계/성능 검증 절차 정의 | PASS |
| III. 한국어 오류 메시지 | `contracts/cli-contract.md`에 모든 오류 상황의 한국어 메시지 규격 명시 (`sys.argv` 직접 검증으로 기본 영어 오류 방지) | PASS |

게이트 위반 사항 없음.

## Project Structure

### Documentation (this feature)

```text
specs/001-test-result-summary-cli/
├── plan.md              # 이 파일 (/speckit-plan 산출물)
├── research.md          # Phase 0 설계 결정 기록
├── data-model.md        # Phase 1 데이터 모델 및 검증 규칙
├── quickstart.md        # Phase 1 실행 및 검증 가이드
├── contracts/
│   └── cli-contract.md  # Phase 1 CLI 인터페이스 계약
└── tasks.md             # Phase 2 작업 목록 (/speckit-tasks에서 생성 예정)
```

### Source Code (repository root)

```text
report_cli/
├── __init__.py          # 패키지 공개 인터페이스
├── __main__.py          # python -m report_cli 진입점
├── cli.py               # 인자 파싱(단일 CSV 경로), 오류 처리(stderr/종료 코드), 오케스트레이션
├── parser.py            # CSV 스트리밍 파싱(utf-8-sig), 빈 파일·필수 열·result 검증
├── aggregator.py        # 건수 집계, 통과율·실패율 계산, 실패 목록 수집
└── formatter.py         # 경고/요약/통과율/실패 목록("실패 없음") 리포트 포매팅

tests/
├── __init__.py
├── unit/
│   ├── __init__.py
│   ├── test_parser.py       # BOM, 따옴표 쉼표, 빈 파일, 필수 열 누락, result 오류, failure_reason 선택 열
│   ├── test_aggregator.py   # 집계, 통과율/실패율(사사오입·0건·SKIP 전체·표시 값 20.0% 경계), 중복 case_id
│   └── test_formatter.py    # 경고 문구, AC-1~AC-3/AC-5/AC-7~AC-10 출력 형식, 대량 실패 전체 출력
└── integration/
    ├── __init__.py
    └── test_cli.py          # python -m report_cli 서브프로세스/main E2E, 종료 코드, stderr 한국어 오류, 1만 행 성능
```

**Structure Decision**: 별도 패키징/설치 도구(`pyproject.toml` 등)나 `PYTHONPATH` 설정 없이도 저장소 루트에서 `python -m report_cli <csv_path>`와 `python -m unittest`가 즉시 동작하도록 루트 수준 단일 패키지(`report_cli/`) 구조를 채택한다. 파싱(`parser`), 집계(`aggregator`), 출력(`formatter`), CLI 제어(`cli`)로 책임을 분리해 단위 테스트 가능성과 가독성을 확보하면서도 과도한 계층화를 피한다.

## Complexity Tracking

헌법 게이트 위반 사항 없음.
