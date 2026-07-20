---
title: Renewed Sally Campaign
owner: bokyung-park
last_updated: 2026-07-20
status: QA
domain: PLATFORM
target: 26.13.0
startDate: 2026-05-12
endDate: 2026-08-01
---


## 목적

MINI Tab Sally Campaign 리뉴얼에 맞춰, 신규 Daily Mission(MINI Tab 통한 MINI App 방문) 연동을 위한 MINI PF BE Spec 재검토 및 구현.


## 배경

Sally Campaign은 MINI Tab에서 정기적으로 운영하는 스탬프형 캠페인으로, MINI App은 2026년 4월(202604-1)에 처음 참여.  
당시 연동을 위해 MINI PF BE Spec이 구현되었으며, 관련 Spec은 [기존 MINI Sally Campaign Spec Wiki](https://wiki.workers-hub.com/pages/viewpage.action?pageId=3633675032)에 기재.

이후 Wallet Planning(장소라, JP)에서 캠페인 구조 리뉴얼을 추진하면서, 신규 MINI App 미션 방식에 대한 MINI PF 측 연동 검토 요청.
> Slack 논의 스레드: https://group-workers-hub.slack.com/archives/C08P8RNNJLE/p1778560009904859?thread_ts=1777273307.507299


## 리뉴얼 캠페인 변경 사항

| 항목 | 기존 (202604-1) | 리뉴얼 후 |
|---|---|---|
| 캠페인 운영 주기 | 월 2회 (각 15일) | 월 1회 |
| MINI 미션 방식 | 사전 지정된 특정 MINI App 방문 | 아무 MINI App 1개 방문 (Daily Mission) |
| 미션 트리거 | 스탬프 N번째에 특정 앱 방문 | 당일 MINI Tab을 통해 최초 방문한 MINI App에서 체크 |
| 기존 MINI 미션 | — | Weekly Mission 중 하나로 유지 |


## 신규 MINI 미션 스펙 (Daily Mission)

- **미션 내용**: MINI Tab을 통해 아무 MINI App 1개를 방문하면 미션 참여로 인정
- **미션 주기**: 일 1회
- **1st party / 3rd party 구분 없음**
- **체크 방법**: 당일 MINI Tab을 통해 최초 방문한 MINI App이 있는지 여부 확인

### 연동 필요 사항

MINI PF에서 "MINI Tab을 통한 MINI App 방문 이력"을 Wallet Campaign BE로 전달하는 API 연동 신규 개발 필요.
- 기존 202604-1 MINI Sally Campaign Spec 방식 기반으로 MINI PF Spec 재정의 예정
- UX Flow 확정본: Wallet Planning 측 Campaign Spec Wiki 참고

### MINI PF Dev. Feasibility 확인 결과 (2026-05-14)

| 항목 | 결론 |
|---|---|
| MINI Tab 경유 감지 | `liff.utm_medium` 활용으로 감지 가능. MINI Tab 구현도 이미 준수 중 |
| Daily Mission 연동 방식 | **Option A 채택** — MINI Tab 경유 MINI App 오픈 시 항상 Wallet Campaign 서버에 유저 정보 송신 (Option B: mid 전달은 리스크 높아 비채택) |
| API Traffic | max rps 기준 100 미만으로 문제 없음 (Wallet Campaign Server 측도 문제 없을 것으로 예상) |
| Weekly Mission | 기존 Spec 그대로 사용 가능 |
| 추가 검토 필요 | MINI App Home (2nd depth), Editors Pick 등 진입 경로 구분 필요 → utm_medium으로 대응 가능 |


## 진행 계획

| 기간 | 내용 |
|---|---|
| 2026-05-12 ~ 이번주 | 박보경 (MINI PF PIC): Spec Wiki 구체화 → 완료 |
| 이번주 ~ | MINI PF Dev.와 feasibility 확인 완료 → Wallet측과 Spec 합의 MTG 필요 |
| 2026-05 중순 ~ 07 초 | 개발 진행 (Wallet Tab 측 일정 기준) |
| 2026-07 | QA |
| 2026-12 | 서비스 오픈 타겟 |

## 2026-05-21 현황

- Wallet측 개발 검토 진행 중
- 다음주 중 검토 결과 나오면 전체 개발 일정 확인 예정 (Wallet측 PM과 확인 완료)

## 2026-05-29 현황

- MINI Tab측(장소라님, 한솔님) 개발 검토 아직 진행 중
- 보경님이 **다음주 중 spec 검토 결과 공유** 요청 완료 → MINI Tab측 확인 중, 일정 조정 필요 시 별도 연락 예정
- Slack: https://group-workers-hub.slack.com/archives/C08P8RNNJLE/p1780035077869889?thread_ts=1778657964.009709&cid=C08P8RNNJLE

## 2026-06-01 현황

- **Daily Mission 연동 방식 최종 확정: Option A (API Call 방식)**
  - WalletCampaign BE(문범우님, 한솔님) 내부 검토 결과, Kafka 도입은 일정상 이번에는 어렵다는 결론
  - 기존 제안대로 MINI App 오픈 시 API Call 방식으로 진행 (TPS ~100은 WalletCampaign 서버에서 수용 가능 확인)
  - Kafka는 향후 TPS 증가로 감당 어려운 수준이 되면 별도 일정 검토 예정
- **6/5(금) 13:30 - 14:30 MTG 예정**: MINI PF Dev.와 WalletCampaign BE 간 구현 인식 맞추기
  - 참여: 보경님, 오노우에 san, 소라님, 문범우님, 한솔님
- Slack: https://group-workers-hub.slack.com/archives/C08P8RNNJLE/p1780290291534599?thread_ts=1778657964.009709&cid=C08P8RNNJLE

## 2026-06-05 MTG 정리 (MINI PF Dev. × WalletCampaign BE)

참여: 보경님, 오노우에 san, 소라님, 문범우님, 한솔님

### 방향 확정
- Kafka 도입은 일정 이슈로 이번에는 불가 → **Option A (API Call 방식) 최종 확정**

### API Spec / Traffic
- 평상시 TPS 약 15, OA 발송 시 peak 약 100
- 장기적 트래픽 이슈 여부는 추가 검토 예정
- 공수가 크지 않으므로 일정 내 구현 가능 판단

### Sequence
- MINI App 방문 → MINI PF가 Wallet에 API 호출
- Wallet에서 당일 미션 참여 여부 + 진행 중인 캠페인 여부 validation
- 중복 방문 시에도 API Call은 항상 발생 → Wallet이 duplicate response code로 반환
- **MINI PF는 Wallet response 값 사용 불필요** — 캠페인 상태 정보는 LIFF Server에서 필요 없으므로 response 안 줘도 됨

### Weekly + Daily API 호출
- **2개의 API를 각각 별도 호출**하는 방식으로 진행
- 미션 리스트에서 진입하는 flow이므로 중복 호출되어도 무방

### Daily Mission UTM 처리
- Wallet campaign 서버는 parameter 처리를 하지 않음
- Daily Mission 참여 처리 조건: UTM parameter 확인 → MINI Tab 경유 확인 → MINI PF가 Wallet에 request
- Daily Mission은 MINI Tab 경유 접근일 때만 MINI PF가 Wallet으로 호출하는 것으로 양측 이해 동일 확인
- **Daily Mission은 subEventId 받지 않음** (확정)

### Server Down 시 영향 범위
- MINI PF에서 Wallet API 호출 중 server down 발생 시 MINI App 실행에 영향 없도록 **비동기 호출로 처리** (별도 API 분리)

### 일정
- 한솔님 통해 최종 확정 예정
- 목표: **2026-07-25**

_마지막 확인: 2026-07-10_


## 2026-06-12 현황

### MINI PF 개발 일정 확정

Wallet Planning(장소라님) 공유 기준으로 전체 일정 확정:

| 항목 | 일정 |
|---|---|
| Wallet Campaign BE 개발 완료 | ~2026-07-27 |
| MINI PF BETA 반영 목표 | ~2026-06-26 |
| MINI PF REAL 반영 목표 | **2026-08-26** (MINI Tab 일정 지연으로 변경) |
| Wallet QA (전체 캠페인 플로우) | 2026-07-28 ~ 2026-08-24 |
| 릴리즈 | **2026-08-27** (Wallet 릴리즈 일정 변경) |
| 실제 캠페인 운영 시작 | 2026-09-01 |

- MINI PF QA: MINI PF 내부적으로 BE 동작 확인 (Wallet측 별도 지원 불필요)
- Wallet QA 기간 중 이슈 발생 시 MINI PF Dev.와 대응
- Dev.측 일정 확인 후 wiki 업데이트 예정
- Slack: https://group-workers-hub.slack.com/archives/C08P8RNNJLE/p1781256808047649?thread_ts=1778657964.009709&cid=C08P8RNNJLE

### UTM 파라미터 관련 추가 확인 사항 (Wallet Planning 문의)

Wallet Planning(소라님 팀)에서 아래 2건 문의 → 개발자 확인 필요:

**Q1. Trending Now(2-depth) 진입 시 UTM 유지 여부**
- Trending Now 자체에 별도 parameter 없음
- MINI Tab 캠페인 URL 경유 진입 시 `liff.utm_medium`이 2-depth에서도 유지되는지 여부 확인 필요
- Spec: MINI Tab 경유 → 2-depth 포함 어느 화면에서든 MINI App 클릭 시 참여 인정 (보경님이 Spec Wiki 명시 완료)
- **→ MINI PF Dev.에 동작 확인 요청 필요**

**Q2. Wallet Tab Mini 모듈 경유 구버전 유저 Tracking 불가 여부**
- MINI Tab = Wallet Tab 전제 하에, 캠페인 URL을 통해 MINI Tab으로 진입하지 않은 경우 MID 등 식별자 없이는 별도 Tracking 불가
- Edge case로 Spec Wiki 추기 필요
- 추가로 Wallet Tab Mini 모듈에서 utm_medium = "wallet"이 동일하게 세팅되는지도 확인 필요 (의도치 않은 참여 처리 방지)
- Slack: https://group-workers-hub.slack.com/archives/C08P8RNNJLE/p1781254620920779?thread_ts=1781254584.776179&cid=C08P8RNNJLE

## 2026-06-29 현황

### MINI PF 서버 작업 Beta 배포 완료

| 항목 | 당초 일정 | 실제 |
|---|---|---|
| MINI PF BETA 반영 | ~2026-06-26 | **2026-06-22 완료** (일정 앞당김) |
| MINI PF REAL 반영 | ~2026-07-27 | **~2026-07-09 예정** (일정 앞당김) |

## 2026-07-10 진행 현황

- MINI PF 서버 사이드 Beta 배포 완료 (6/22)
- MINI PF QA: `ONLY_DEV_TEST` 설정으로 QA팀 확인 대상 아님 (이전 Sally Campaign과 동일 방식 확인)
  - 관련 Jira: LIFF-1463, LIFF-1465
- 현재 Wallet Tab 측 QA 진행 중 — 이슈 발생 시 MINI PF 측 대응 대기 상태
- **MINI PF / LIFF Server REAL 배포: 8/26으로 변경** (MINI Tab 일정 지연으로 Wallet 릴리즈 8/27로 변경됨에 따라)
- Slack: https://group-workers-hub.slack.com/archives/C08P8RNNJLE/p1783659033252529?thread_ts=1778657964.009709&cid=C08P8RNNJLE


## 2026-07-15 현황

### Universal Search 경유 유저 캠페인 참여 범위 검토 → **Scope 제외 확정**

- MINI Tab 개발자(suchino san)가 Universal Search 팀에 UTM parameter 추가 구현 검토 요청
  - 현재 Universal Search 경유 접근에는 UTM parameter가 없어 캠페인 참여 처리 불가 상태
- Universal Search 개발자로부터 "SLM에서 LIFF URL에 UTM 붙이면 대응 가능"이라는 의견이 먼저 나왔으나, suchino san이 아래 이유로 불가함을 확인:
  1. Universal Search는 MINI Tab 외 Talk Tab 등에서도 동작 → SLM에서 UTM을 일괄 붙이면 MINI Tab 이외 경로 유저도 캠페인 대상이 돼버림 (MINI Tab에서만 붙이는 로직을 SLM이 구현 불가)
  2. SLM은 Abyss 검색엔진을 Universal Search Server가 직접 호출하는 구조 → SLM 측에서 query parameter 추가 자체가 구조적으로 어려움
- **결론: Universal Search 경유 유저는 Sally Campaign Scope 제외**
  - 대응하려면 Universal Search 서버/클라이언트 측에서 "MINI Tab에서의 검색 요청"임을 감지해 UTM을 붙이는 별도 작업이 필요하나, 이번 캠페인 일정 내 대응 범위 외로 판단
- 보경님이 Search PM에게 배경 공유 완료 (cc. 소정님)
- Slack: https://group-workers-hub.slack.com/archives/C08P98ADE8Y/p1784104395929499?thread_ts=1784102733.538979&cid=C08P98ADE8Y


## 참고 링크

| 구분 | URL |
|---|---|
| 기존 MINI Sally Campaign Spec (202604-1) | https://wiki.workers-hub.com/pages/viewpage.action?pageId=3633675032 |
| 리뉴얼 MINI PF Spec Wiki | https://wiki.workers-hub.com/pages/viewpage.action?pageId=4109829517 |
| 리뉴얼 Campaign Spec (Wallet Planning, JP) | https://wiki.workers-hub.com/pages/viewpage.action?pageId=1688948687 |
| 신규 Mini Mission Flow (Wallet Planning, JP) | https://wiki.workers-hub.com/pages/viewpage.action?pageId=4047463690 |
| Slack 논의 스레드 (장소라 → 보경) | https://group-workers-hub.slack.com/archives/C08P8RNNJLE/p1778560009904859?thread_ts=1777273307.507299&cid=C08P8RNNJLE |
| Slack 논의 스레드 (보경 → MINI PF Dev.) | https://group-workers-hub.slack.com/archives/C08P8RNNJLE/p1778657964009709 |
