---
title: Remove Consent and Loading Screen for Verified MINI Apps
owner: bokyung-park
last_updated: 2026-07-20
status: IN PROGRESS
domain: PLATFORM
target: TBD
startDate: 2026-07-10
---


## 관련 문서

- PRD Wiki: https://wiki.workers-hub.com/pages/viewpage.action?pageId=4321420687
- Spec Wiki: https://wiki.workers-hub.com/pages/viewpage.action?pageId=4343112030
- MINI PF 내부 정리 Wiki: https://wiki.workers-hub.com/display/CommunicationCompany/LINE+MINI+PF+-+Deleting+Persistent+Consent+Screen
- LINE Developers 참고 문서: https://developers.line-beta.biz/ja/docs/line-mini-app/develop/channel-consent-simplification/#authorization-flow-enabled
- Slack 스레드: https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1782435863415139


## 1. 배경 및 목적

인증된 MINI 앱 실행 시 포괄 동의 화면과 로딩 화면이 매번 표시되어 사용자 이탈 및 세션 저하 발생. MINI PF의 핵심 KPI가 세션 수(Tab + 전체)인 만큼, 실행 흐름의 마찰 요소 제거가 직접적 지표 개선으로 이어짐.

- PIA 승인 완료: 인증 MINI에 한해 UID 취득까지는 개인정보 처리방침 포괄 동의로 충분하다는 해석 (JP only)
- 유입 경로 무관하게 폐지 적용 (talk 내 링크, Tab 등 동일)
- 개발 규모: 1 sprint 예상 (오노우에상 확인)

## 2. 기능 요구사항

인증 MINI 앱(JP) 대상으로 포괄 동의 화면과 로딩 화면 폐지.

### 2.1 트리거

| 트리거 | 조건 | 비고 |
|--------|------|------|
| MINI App 실행 | Simplification ON + 인증 MINI + JP | 유입 경로 무관 (Talk 링크, Tab 등 동일 적용) |

### 화면 구조

| # | Screen Name | JP | Target | Role | This Initiative |
|---|---|---|---|---|---|
| 1 | Consent Simplification Screen | 簡略化同意画面 / 包括同意画面 | Simplification ON | Full-screen consent shown once on first launch for `openid` scope (UID). Once agreed, skipped on subsequent launches. | **Removed** |
| 2 | Loading Screen | 読み込み画面 | Simplification ON | Transition screen displayed after consent, before app launch. | **Removed** |
| 3 | Access Permission Request Screen | アクセス許可要求画面 | Simplification ON | Half-modal shown when the app requires scopes beyond `openid` (e.g. profile, OA friend add). Displayed at point of need. | **Remains** |
| 4 | Channel Consent Screen | チャネル同意画面 | Simplification OFF / Unverified | Full-screen consent on every launch, covering all required scopes at once. | No change |

### AS-IS / TO-BE 플로우

| Condition | | AS-IS | TO-BE |
|---|---|---|---|
| Verified MINI | Simplification ON | Entry → Consent → Loading → Launch | Entry → Launch |
| Verified MINI | Simplification ON (UID 이외 scope 있음) | Entry → Consent → Loading → Access Permission → Launch | Entry → Access Permission → Launch |
| Verified MINI | Simplification OFF | Entry → Channel consent → Launch | No change |
| Unverified MINI | - | Entry → Channel consent → Launch | No change |

### 2.4 정책

| 케이스 | 동작 / 정책 | 예외 |
|--------|------------|------|
| 인증 MINI + Simplification ON | 포괄동의 화면 및 로딩 화면 미표시 → 바로 실행 | - |
| 인증 MINI + Simplification ON + 추가 scope | 포괄동의/로딩 생략, アクセス許可要求画面만 표시 | - |
| 인증 MINI + Simplification OFF | 변경 없음 (チャネル同意画面 유지) | - |
| 비인증 MINI | 변경 없음 | - |
| JP 외 국가 | 변경 없음 (JP only 적용) | - |

## 3. 비기능 요구사항

| 항목 | 요건 | 비고 |
|------|------|------|
| LINE Login 연동 | 포괄동의/로딩 화면 제거 구현은 LINE Login 팀 참여 필요 | Mitsuya-san 확인 중 |
| messaging PF 연동 | 동의 상태가 talk-server에 저장됨 — 처리 방식 결정 필요 | 담당자 확인 중, 당시 기획자 집합 필요 |
| 簡略化同意済み 플래그 처리 | 화면 제거 후 기존/신규 유저 플래그 처리 방식 결정 필요 | Display AD 오디언스 카테고리 영향 있음 |
| Display AD 오디언스 카테고리 | "LINEミニアプリ簡略化同意ユーザー" 카테고리 유지 여부 확인 필요 | muroi-san 확인 요청 (2026/6/17 신설) |

## Deferred

| 항목 | 상태 | 담당 |
|------|------|------|
| 개발 담당자 배정 | 확인 중 — LINE Login(Mitsuya-san), messaging PF 담당자 미정 | 보경님 |
| 簡略化同意済み 플래그 처리 방식 | 미결 — 담당자 배정 후 확인 필요 | TBD |
| Display AD 오디언스 영향 | 미결 — muroi-san 확인 요청 중 | TBD |
| Target Version | TBD (다음 주 중 확정 목표) | 보경님 |

## 6. KPI / 성과 측정

- 인증 MINI 앱의 세션 수 증가 (CBD 분석치 기준 83% 유입률 관련 데이터 있음 — muroi상에게 세션 예상치 추가 요청 중)
- Tab 및 광고 유입 시 전환율 개선

## 7. 일정

- 릴리즈 버전: TBD (담당자 배정 후 확정)


## 진행 로그

- **7/2** 오카모토상 Go 결정 — 우선순위 높게 설정 요청
- **7/10** 보경님 담당 배정 확정
- **7/15** MINI BE/FE 영향 범위 확인 요청 Slack 스레드 시작
- **7/15** 내부 개발팀/TPM 대상 담당 개발자 문의 스레드 시작 (aCI 영역 포함 확인)
- **7/15** muroi-san 확인: 포괄동의 화면과 アクセス許可要求画面은 별개 화면, OA 친구추가는 アクセス許可要求画面에서 계속 처리됨
- **7/15** MINI PF 내부 Wiki 작성 시작
- **7/16** LINE Login 팀(Mitsuya-san) 포함 Feasibility Check 진행 방향 결정 — 포괄동의/로딩 화면 모두 LINE Login 측 구현
- **7/16** messaging PF(talk-server)에 동의 상태 저장 사실 확인 — 담당자 미상, 당시 포괄동의 기획자 집합 필요 (onoue-san 답변)
- **7/16** muroi-san 추가 확인 요청: 簡略化同意済み 플래그 처리 및 Display AD 오디언스 카테고리("LINEミニアプリ簡略化同意ユーザー") 영향
- **7/16** messaging PF(talk-server) 팀에 배경 공유 및 영향 확인 요청 Slack 스레드 시작 (yuka.sudo-san, Maya Fujiwara-san cc)

## 관련 Slack 논의

- https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1782435863415139
- https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1784085711166429 (내부 개발팀/TPM — 담당 개발자 및 aCI 영향 범위 확인)
- https://group-workers-hub.slack.com/archives/C08P8RNNJLE/p1784078886183169?thread_ts=1784078882.764379&cid=C08P8RNNJLE (MINI BE/FE 영향 범위 확인 — 킥오프 준비)
- https://group-workers-hub.slack.com/archives/C08P8RNNJLE/p1784094794763679?thread_ts=1784078882.764379&cid=C08P8RNNJLE (화면 구조 확인 — muroi-san 답변: 포괄동의 vs アクセス許可要求画면 구분, OA 친구추가 처리 방식)
- https://group-workers-hub.slack.com/archives/C08P8RNNJLE/p1784181214040239?thread_ts=1784078882.764379&cid=C08P8RNNJLE (muroi-san: 簡略化同意済み 플래그 처리 및 Display AD 오디언스 카테고리 영향 확인 요청)
- https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1784195554200029?thread_ts=1784085711.166429&cid=C08G6L1FFUJ (onoue-san: messaging PF 담당자 미상, 당시 포괄동의 기획자 집합 필요)
- https://group-workers-hub.slack.com/archives/C05UWBKEX0A/p1784196748515789 (messaging PF 팀 — 배경 공유 및 talk-server 영향 확인 요청)
