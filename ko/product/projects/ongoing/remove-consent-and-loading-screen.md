---
name: Remove Consent and Loading Screen for Verified MINI Apps
status: IN PROGRESS
target: "TBD"
startDate: "2026-07-10"
endDate: ""
pic: 박보경
domain: PLATFORM
expectedImpact: "세션(실행) 수 증가 — 동의/로딩 화면으로 인한 이탈 감소 (오카모토상: Tab·광고 유입 저해 요소 제거로 수치 개선 기대)"
wikiUrl: "https://wiki.workers-hub.com/pages/viewpage.action?pageId=4321420687"
prdUrl: "https://wiki.workers-hub.com/pages/viewpage.action?pageId=4321420687"
jiraUrl: ""
milestones:
  devStart: ""
  devEnd: ""
  qaStart: ""
  qaEnd: ""
owner: bokyung-park
last_updated: 2026-07-15
---

## 관련 문서

- PRD Wiki: https://wiki.workers-hub.com/pages/viewpage.action?pageId=4321420687
- Spec Wiki: https://wiki.workers-hub.com/pages/viewpage.action?pageId=4343112030
- Slack 스레드: https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1782435863415139

---

## 1. 배경 및 목적

인증된 MINI 앱 실행 시 포괄 동의 화면과 로딩 화면이 매번 표시되어 사용자 이탈 및 세션 저하 발생. MINI PF의 핵심 KPI가 세션 수(Tab + 전체)인 만큼, 실행 흐름의 마찰 요소 제거가 직접적 지표 개선으로 이어짐.

- PIA 승인 완료: 인증 MINI에 한해 UID 취득까지는 개인정보 처리방침 포괄 동의로 충분하다는 해석 (JP only)
- 유입 경로 무관하게 폐지 적용 (talk 내 링크, Tab 등 동일)
- 개발 규모: 1 sprint 예상 (오노우에상 확인)

## 2. 기능 요구사항

인증 MINI 앱(JP) 대상으로 포괄 동의 화면과 로딩 화면 폐지.

## 6. KPI / 성과 측정

- 인증 MINI 앱의 세션 수 증가 (CBD 분석치 기준 83% 유입률 관련 데이터 있음 — muroi상에게 세션 예상치 추가 요청 중)
- Tab 및 광고 유입 시 전환율 개선

## 7. 일정

- 릴리즈 버전: TBD (담당자 배정 후 확정)

---

## 진행 로그

- **7/2** 오카모토상 Go 결정 — 우선순위 높게 설정 요청
- **7/10** 보경님 담당 배정 확정

## 관련 Slack 논의

- https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1782435863415139
