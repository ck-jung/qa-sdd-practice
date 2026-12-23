# Quickstart Validation Guide: 테스트 결과 요약 리포트 CLI

**Feature**: `001-test-result-summary-cli` | **Date**: 2026-12-23 | **Spec**: [spec.md](./spec.md) | **Contract**: [cli-contract.md](./contracts/cli-contract.md)

이 문서는 구현 완료 후 기능이 명세대로 동작하는지 종단 간(E2E)으로 검증하는 절차다.

## 1. 사전 조건

- Python 3 (현재 환경: `Python 3.14.2`)
- 별도 서드파티 패키지 설치 불필요 (Python 표준 라이브러리 전용)
- 작업 디렉터리: 저장소 루트(`/workspaces/qa-sdd-practice`)

## 2. 자동 테스트 실행 (`unittest`)

```bash
python -m unittest discover -v
```

또는 간단히:

```bash
python -m unittest
```

검증 확인 항목:
- 단위 테스트(`tests/unit/`)와 통합 테스트(`tests/integration/`)가 모두 자동 탐색·통과한다.
- 인수조건 AC-1~AC-9, 예외/경계 사례, 1만 행 5초 이내 처리(SC-002), 한국어 오류 메시지(SC-003)가 검증된다.

## 3. 수동 CLI 검증 시나리오

임시 샘플 CSV를 만들어 CLI를 직접 실행한다. 상세 입출력 규격은 [cli-contract.md](./contracts/cli-contract.md)를 참고한다.

```bash
python -m report_cli <샘플_csv_경로>
```

| 시나리오 | 입력 조건 | 기대 결과 |
|----------|-----------|-----------|
| AC-1, AC-2, AC-3 (기본 + 실패 목록) | PASS 1, FAIL 1(`TC-002`, `잘못된 비밀번호`, `오류 메시지 미노출`), SKIP 1 | `전체 3건: 통과 1 / 실패 1 / 건너뜀 1`, `통과율: 50.0%`, `TC-002 \| 잘못된 비밀번호 \| 오류 메시지 미노출` 출력, 종료 코드 `0` |
| AC-4 (필수 열 누락) | `result` 열 없음 | `stderr`에 `result 열이 없습니다`, 종료 코드 `1` |
| AC-5 (데이터 0건) | 헤더만 존재 | `전체 0건`, `통과율: 계산 불가 (대상 0건)`, `실패 없음`, 종료 코드 `0` |
| AC-6 (허용되지 않은 `result`) | `TC-003`의 `result`가 `pass` | `stderr`에 `TC-003: result 값 'pass'는 허용되지 않습니다 (PASS / FAIL / SKIP)`, 종료 코드 `1` |
| AC-7 (실패율 경고) | PASS 3, FAIL 1 (25.0%) | 리포트 맨 위에 `경고: 실패율 25.0% (기준 20% 초과)`, 종료 코드 `0` |
| AC-8 (실패율 정확히 20%) | PASS 4, FAIL 1 (20.0%) | 경고 미표시, 종료 코드 `0` |
| AC-9 (실패 0건) | PASS 3, FAIL 0 | 실패 목록 표 대신 `실패 없음`, 종료 코드 `0` |
| 파일 없음 | 존재하지 않는 경로 | `stderr`에 `파일을 찾을 수 없습니다: <입력한 경로>`, 종료 코드 `1` |
| 빈 파일 | 0바이트 파일 | `stderr`에 `빈 파일입니다`, 종료 코드 `1` |
| `failure_reason` 열 누락 / 빈 값 | 선택 열 없음 또는 빈 칸 | 정상 처리, 실패 목록 사유 칸에 `-`, 종료 코드 `0` |
| UTF-8 BOM / 따옴표 쉼표 제목 | BOM 포함 + `"로그인, 회원가입"` | 정상 파싱 및 출력, 종료 코드 `0` |
| 중복 `case_id` / 대량 실패(500건) | 동일 ID 2행 / FAIL 500행 | 중복 행 각각 집계, 500건 생략 없이 CSV 순서대로 전체 출력, 종료 코드 `0` |

## 4. 헌법 준수 점검

- **의존성 점검**: `report_cli/`와 `tests/` 내 모든 `import`가 Python 표준 라이브러리만 참조하는지 확인한다.
- **테스트 점검**: `python -m unittest` 실행 결과 모든 테스트가 통과하는지 확인한다.
- **오류 메시지 점검**: 모든 오류 경로의 `stderr` 출력이 한국어로 작성되어 있는지 확인한다.
