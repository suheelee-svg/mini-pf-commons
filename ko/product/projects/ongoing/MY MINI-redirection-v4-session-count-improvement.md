---
title: MY MINI Redirection Ver.4 — Session 수 카운팅 로직 개선
owner: bokyung-park
last_updated: 2026-07-21
status: IN PROGRESS
domain: PLATFORM
target: "TBD"
startDate: "2026-07-02"
endDate: ""
---

## 관련 문서

- 관련 Slack: https://group-workers-hub.slack.com/archives/C08EQC9QZRD/p1782880054896589

---

## 1. 배경 및 목적

MY MINI Redirection (26.9.0~) 이후 효과 분석 시 session 수 집계 구조상 캐시 복원 케이스가 미집계되는 문제 확인. KPI에 Redirection 기여도를 정식 반영하기 위한 로직 개선 검토.

## 2. 집계 구조 이슈

- `mini_session_from_minitab` (주 지표): `issueLiffView` 기반 → 캐시 복원 시 미호출 → 미집계
- Redirection이 많이 발생할수록 session 수가 오히려 줄어보이는 구조

## 3. 단기 대응 (2026-07-15)

26.11.0부터 `recordHistory` API 호출 시 `liff.liff_web_log`에 로그 출력 → 7/15 롤아웃으로 캐시 복원 발생 건수 확인 가능. 데이터팀(유진님)이 session 단위 분석 예정.

## 4. 장기 대응

UTS 기반 로그 집약 방향 (onoue-san 제안). 추가 논의 예정.

## 진행 로그

- **7/2** 집계 구조 이슈 발견 (캐시 복원 시 session 미집계). 유진님과 간접 추정 방법 논의 시작
- **7/3** 유진님 최종 답변 — click 수 ≒ session 수 확인. KPI 공식 반영 보류
- **7/10** MTG 결론 — 유저 관점 크리티컬 이슈 없음. Top Page 랜딩 UI 개선 시점에 맞춰 진행 여부 검토
- **7/15** 단기 대응 확정: `liff_web_log` 활용 (26.11.0 롤아웃). 장기 대응: UTS 기반 로그 집약 추가 논의 예정
