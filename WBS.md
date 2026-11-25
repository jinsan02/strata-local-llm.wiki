# <img src="https://raw.githubusercontent.com/jinsan02/strata-local-llm/main/assets/icons/calendar-range.svg" width="30" align="top"> WBS

8일(2026-11-18 ~ 11-25), 커밋 230개. 커밋 종류: `record` 측정 기록 · `feat` 기능 · `fix` 수정 · `docs` 문서 · `chore` 환경 · 설정 · `model` 모델 파일.

![원장 누적](https://raw.githubusercontent.com/jinsan02/strata-local-llm/main/reports/figures/10_ledger_growth.png)

| 날짜 | 단계 | 작업 | 산출물 | 커밋 (record · feat · fix · docs · chore) |
| --- | --- | --- | --- | --- |
| 11-18 | 1 환경 · 기준선 | PC 실측, conda 환경, 엔진 소스 빌드(E0), 모델 다운로드 · 해시 확인, 처리량 X0~X2, 출력 예산 XB, 하네스 첫 버전 → 도구로 편집(0/5 → 4/5) | 원장 스키마 · 커밋 훅 · 규칙 문서 | 82 (11 · 12 · 10 · 27 · 21, model 1) |
| 11-19 | 2 하네스 탐색 | H0~H4 · C1 A/B, '30회 확인' 규칙 확정, WMI 밤 체인 | `reports/x3-harness-summary.md` | 22 (4 · 9 · 0 · 5 · 4) |
| 11-20 | 3 샘플링 · 양자화 준비 | card-coding 채택(9 → 16/30), H2a 기각, BF16 원본 · llama.cpp 빌드 · 보정 세트 · imatrix | `docs/q1-plan-20261120.md` | 19 (2 · 8 · 1 · 6 · 2) |
| 11-21 | 4 양자화 · 편집 보강 | Q1 후보 생성 · KL · 커널 경로 분석 → 전부 탈락(M0 유지), H7 채택 | `docs/engine-kernels-20261121.md` | 37 (6 · 8 · 1 · 13 · 9) |
| 11-22 | 5 문맥 · 엔진 | 64K + 노력치 high(21/30), medium · xhigh 기각, E1 턴 체크포인트(보류), 저장소 공개 준비 | `reports/progress-20261122.md` | 21 (5 · 4 · 1 · 7 · 4) |
| 11-23 | 6 엔진 · 새 세트 | E2 커널 채택, H8 보류, H9 채택(24/30), T2 기각, Y 세트 설계 · 측정 | `docs/e2-…` · `docs/y-set-…` | 23 (4 · 6 · 1 · 8 · 4) |
| 11-24 | 7 실사용 · 출제 | X4 실제 클라이언트, E3 미채택, 워커 위임 규칙, F1 30과제 출제 · 검증(23 → 30/30), H10 · H11 구현 | `docs/x4-results-…` · `docs/final-eval-spec-…` | 19 (2 · 7 · 2 · 7 · 1) |
| 11-25 | 8 최종 평가 | H12 채택, F1 90회(68/90), 채점기 수정 · 재실행, 보고서 · README · 위키 | `docs/f1-results-…` | 7 (2 · 1 · 1 · 2 · 1) |

## 단계별 완료 조건

| 단계 | 완료 조건 | 상태 |
| --- | --- | --- |
| 환경 | 엔진 빌드 · 모델 해시 일치 · 서버 응답 | 완료 |
| 하네스 | 30회 확인으로 기준 조합 확정 | 완료 (H12) |
| 양자화 | 품질 관문(KL · X3) 통과 후보 또는 M0 유지 결정 | 완료 (M0 유지) |
| 엔진 | 수치 검사 + 품질 관문 | 완료 (E2) |
| 실사용 | 실제 클라이언트 경로 확인 | 완료 (워커가 주 경로) |
| 최종 평가 | 튜닝과 분리된 세트 한 번 | 완료 (68/90) |
| 라우팅 실사용 시연 | 실제 요청 5~10건 위임 기록 | 남음 |
