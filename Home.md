# strata-local-llm 위키

RTX 5070 Ti 16GB · RAM 32GB PC 한 대에서 Qwen3.6-35B-A3B 를 STRATA 엔진으로 돌려 **로컬 코딩 워커**를 만든 실험(2026-11-18 ~ 11-25, 후속 ~ 12-10)의 상세 설명이다. 요약은 [README](https://github.com/jinsan02/strata-local-llm#readme), 수치 원본은 [`experiments/LEDGER.tsv`](https://github.com/jinsan02/strata-local-llm/blob/main/experiments/LEDGER.tsv), 결정 기록은 [`STATE.md`](https://github.com/jinsan02/strata-local-llm/blob/main/STATE.md).

## 결과 한눈에

| 항목 | 값 |
| --- | --- |
| 운영 설정 | M0 `UD-Q4_K_XL` · 엔진 E2 · 64K · 노력치 high · 하네스 H12 + H13a · card-coding |
| 튜닝 세트 | X3 16/30 → 23~24/30, Y 21/30 → 24/30 → 27/30(12-08 H13a) |
| 테스트 작성 (12-08) | 테스트 작성 세트 T 8/30 → **27/30** (쓴 테스트를 돌려 보는 도구를 테스트 작성 과제에만) |
| 최종 평가 F1 | **68/90 (75.6%)** — 튜닝에 안 쓴 저장소 4개, Codex 출제 30과제 × 3회 |
| 무학습 지침 H15 (12-10) | 스스로 뽑은 글 지침 ACE · TF-GRPO 둘 다 기각 (X3 15/23 vs 17/23 · 16/30 vs 26/30) → GEPA 없이 종료 |
| 공개 데이터셋 | 튜닝 · 학습 과제 42개(F1 제외) [haribomalibu/strata-coding-tasks](https://huggingface.co/datasets/haribomalibu/strata-coding-tasks) (Apache-2.0) |
| 엔진 E2 | 디코드 8K +14% · 24K +37% · 40K +97%, 출력 비트 동일 |
| 기록 (12-10) | 원장 1,796행 · 커밋 311개 · 판정한 변경 21개 |

![기준 조합의 변화](https://raw.githubusercontent.com/jinsan02/strata-local-llm/main/reports/figures/06_baseline_progress.png)

## 페이지

| 묶음 | 페이지 | 내용 |
| --- | --- | --- |
| 구조 | [[시스템 구조\|시스템-구조]] | 지휘자 · 워커 · 하네스 · 서버, 자원 배치 |
| | [[데이터 흐름\|데이터-흐름]] | 측정 한 회가 과제에서 원장 · 판정까지 가는 과정 |
| | [[실험 데이터 모델\|실험-데이터-모델]] | 원장 한 행을 중심으로 한 데이터 모델 (ERD) |
| 계획 | [[요구사항 명세\|요구사항-명세]] | 사용 시나리오 · 관점별 요구사항 · 판정 기준 |
| | [[WBS]] | 날짜별 작업과 커밋 |
| 실험 | [[하네스 실험\|하네스-실험]] | H0 → H12 · H13a · H15, 채택 · 기각 근거 |
| | [[엔진 · 양자화 실험\|엔진-양자화-실험]] | E1 · E2 · E3, 맞춤 양자화 Q1 |
| | [[평가 설계\|평가-설계]] | X3 · Y · T · F1 · H15 학습 세트, 채점, 판정 규칙, 데이터 분리, 공개 데이터셋 |
| | [[F1 최종 평가\|F1-최종-평가]] | 유형별 · 저장소별 결과, 비용, 한계 |
| 운영 | [[운영 가이드\|운영-가이드]] | 서버 · 워커 실행, 무인 체인 |
| 정리 | [[최종 보고서\|최종-보고서]] | 계획 대비 점검 · 한계 · 남은 일 |
| | [[시각화 가이드\|시각화-가이드]] | 그림 톤 · 아이콘 · 다시 만드는 법 |


[프로젝트 설계와 검증](Portfolio-Guide)
