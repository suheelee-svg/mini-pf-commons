---
name: Refine Redirection Logic for MINI App History
status: RELEASE
target: "26.9.0"
startDate: "2026-04-01"
endDate: "2026-07-21"
pic: 박보경
domain: PLATFORM
expectedImpact: "mini_app_click_session +31K/day (Moderate) ~ +72K/day (Optimistic)"
wikiUrl: "https://wiki.workers-hub.com/pages/viewpage.action?pageId=3365002101"
jira: "https://jira.workers-hub.com/browse/LINEPLAN-82865"
milestones:
  devStart: "2026-05-14"
  devEnd: "2026-05-28"
  qaStart: "2026-05-29"
  qaEnd: "2026-06-12"
owner: bokyung-park
last_updated: 2026-07-15
---

## 목적

MINI Tab History에서 미니앱 재진입 시 항상 Top Page로 돌아가는 현재 스펙을 개선하여,
세션이 살아있는 미니앱은 유저가 마지막으로 보던 페이지로 복원

## Expected Impact

| # | KPI | Scenario | Est. Uplift (Daily) |
|---|---|---|---|
| 1 | mini_app_click_session | Moderate | +31,758 / day |
|   |                        | Optimistic | +72,590 / day |
| 2 | mini tab session       | Moderate | +246,766 / day |
|   |                        | Optimistic | +616,916 / day |

---

## Spec 개요

### 대상 범위

| # | 영역 | 랜딩 | 비고 |
|---|---|---|---|
| 1-1 | MINI Tab History — MINI App (Legacy MINI 포함) | **마지막 조회 페이지** | 세션 살아있을 때 |
| 1-2 | MINI Tab History — OA LIFF (Coupon / ShopCard / Membership) | **Top Page** | 동일 LIFF ID를 여러 OA가 공유 → Brand 간 캐시 충돌 방지 |
| 1-3 | MINI Tab History — LIFF | **Top Page** | LIFF CP 동의 미취득 (PIA 제약) |
| 2 | Featured MINI Apps | Top Page | 대상 외 |
| 3 | Trending Now | Top Page | 대상 외 |

### 구현 방식 (Option 2-2 채택)

- **MINI PF BE**가 History API 응답에 `liff.preferCachedInstance=true` 파라미터를 URL에 주입
- MINI Tab Client는 표준 URL 호출만 수행 (클라이언트 수정 없음)
- LIFF Browser가 파라미터를 감지 → 활성 WebView Instance 검색
  - Found: 마지막 조회 페이지 복원
  - Not found / 만료: Top Page로 Fallback

---

## PIA 현황

### 결론 (2026-05 확정)

| # | 이슈 | 결론 | 다음 액션 |
|---|---|---|---|
| 1 | MY MINI LIFF 5종 표시 | Flag OFF로 대응 가능 → 실무상 문제 없음 | 야마사키상·오카모토상과 MINI Tab에서 LIFF 제외 컨센서스 확인 |
| 2 | Redirection — LIFF | LIFF를 로직에서 제외하면 문제 없음 | 컨센서스 확인 후 LIFF 제외 방향으로 Spec 확정 |
| 3 | MultiTab — LIFF session 표시 | 미해결, 별도 논의 필요 | 오카모토상과 별도 논의 후 진행 |

### 앞으로 진행 Step

1. **[Step 1]** 야마사키상·오카모토상 대상으로 **MINI Tab에서 LIFF 제외** 컨센서스 맞춤
2. **[Step 2]** 컨센서스 확인 후 **Redirection에서 LIFF 제외** 방향으로 Spec 확정
3. **[Step 3]** MultiTab의 LIFF session 표시 이슈 → **오카모토상과 별도 논의** 후 진행

---

### PIA 판단 기준 (Seki-san 확인, 2026-05)

- 데이터가 어디서 생성되었는가(client vs. server)는 판단 기준이 **아님**
- **"특정 통신(유저↔CP)과 연결되어 사용된 데이터인가"** 가 기준
  - 예: "이 유저가 스타벅스 LIFF에서 마지막으로 본 페이지" = 특정 통신과 연결 → 通信の秘密 해당
- MINI App은 CP 동의 취득 완료 → 전체 구현 가능
- LIFF는 to-C 유저 동의 없으면 제공 불가

| 대상 | CP 동의 | 처리 가능 여부 |
|---|---|---|
| MINI App (ミニアプリ) | **O** 취득 완료 | 가능 |
| LIFF | **X** 미취득 | 불가 |

### 1차 PIA 리뷰 (골든위크 이전)

- LIFF CP의 **통신의 비밀(通信の秘密)** 관련 동의 미취득 이슈 확인
- 핵심 이슈: `liff.preferCachedInstance=true`로 인해 LIFF ID ↔ LIFF Session ID 매핑이 발생하며, 이는 CP 동의 없이 통신 관련 메타데이터를 처리하는 것에 해당

### Client Dev. 논의 경과

- Client Dev.(morikubo-san) 반론: "판정 처리가 클라이언트 내에서만 이루어지며 LY 서버로 새로 전송되는 정보 없음 → Multi Tab과 동일하게 이슈 없지 않나?"
- 확인 결과:
  - Multi Tab: WebView Instance의 OS 메모리 포인터 사용 → 통신과 무관한 내부 식별자 → OK
  - Redirection: "이 유저가 이 CP의 어떤 페이지에 있었는가"라는 **특정 통신 맥락 데이터**를 사용 → NG
  - morikubo-san도 "MultiTab도 내부적으로 LIFF ID + cached instance 식별자 매칭을 수행"한다고 확인 → MultiTab 이슈(Step 3)로 연결
- Dev. 논의 Thread: https://group-workers-hub.slack.com/archives/C08P8RNNJLE/p1778552090844329?thread_ts=1776911111.898189&cid=C08P8RNNJLE

### LIFF 8종 표시 PIA 현황

- MY MINI의 LIFF 5종(→최종 확인 필요) 표시에 대해 CBD/biz/ope 측 **모두 PIA 검토 미진행**으로 확인
- Flag OFF로 실무상 해소

- 상세 내용: [PIA_LIFF_Consent_Issue.md](../MINI%20PF/PIA_LIFF_Consent_Issue.md)
- PIA 상담 Slack: https://group-workers-hub.slack.com/archives/C060CRYGM0V/p1778550444736359?thread_ts=1777357425.641329&cid=C060CRYGM0V

---

## 참고 링크

- Spec Wiki: https://wiki.workers-hub.com/pages/viewpage.action?pageId=3365002101
- PIA 정리 Wiki: https://wiki.workers-hub.com/pages/viewpage.action?pageId=4105833219
- PIA 상담 Slack: https://group-workers-hub.slack.com/archives/C060CRYGM0V/p1778550444736359?thread_ts=1777357425.641329&cid=C060CRYGM0V
- Dev. 논의 Thread: https://group-workers-hub.slack.com/archives/C08P8RNNJLE/p1778552090844329?thread_ts=1776911111.898189&cid=C08P8RNNJLE
- Product 2-a 팀 Thread: https://group-workers-hub.slack.com/archives/C0AK2BBRAAD/p1778550813368329

## 2026-05-20 CBD MTG

- 5/20 09:00 MTG에서 Redirection Logic의 scope에 대해 CBD 측과 sync
- Table Order나 Offline으로 유입되는 유저들이 빈 화면을 보는 케이스는 이번 아젠다의 의도와 다소 맞지 않으므로, 추후 별도 agenda로 논의 예정
- CBD에서 Table Order류 MINI App에 대해 확인 / 조사 중

## 2026-05-21 Abuse RA 완료

- Abuse Risk Assessment 완료
- RA Wiki: [2026-05-21 ABUSERA-513 MINI PF_MY MINI History Redirection Logic](https://wiki.workers-hub.com/display/techstgy/2026-05-21+ABUSERA-513+MINI+PF_MY+MINI+History+Redirection+Logic)

## 2026-05-27 세션 생존 시간 확인 및 Server Dev. 작업 누락 이슈

### 세션(캐시 인스턴스) 생존 시간 확인

- morikubo-san 확인 결과: **기본적으로 최초 실행 시점부터 12시간 후 캐시 파기**
- 단, 아래 케이스에서는 12시간보다 짧게 캐시 소멸 가능:
  - 유저가 Multi Tab 화면에서 캐시된 탭을 직접 삭제하는 경우
  - 유저가 단기간에 10개 이상의 MINI를 표시하는 경우 (캐시 인스턴스 상한 10개)
- Wiki의 "12시간" 기재는 유지 (기본값 기준), 단 예외 케이스 존재함을 인지

### Server Dev. 작업 누락 → 즉시 착수, 일정 영향 없음

- QA팀(오노에 san)이 `liff.preferCachedInstance=true` 파라미터의 **Server 측 URL 부여 구현 티켓을 발견하지 못함**
- 확인 결과: Server Dev.(onoue san)가 PIA 검토 중으로 오해해 미착수 상태였음
- onoue san이 즉시 개발 착수 확인 및 Jira 티켓 생성: [LIFF-1405](https://jira.workers-hub.com/browse/LIFF-1405)
- 일정에 크게 이슈 없음 (Native 수동 파라미터 부여로 QA 병행 가능)
- Slack: https://group-workers-hub.slack.com/archives/C08P8RNNJLE/p1779860161752529?thread_ts=1776911111.898189&cid=C08P8RNNJLE

_마지막 확인: 2026-05-27_

---

## QA 중 이슈 (2026-06-04)

### 현상

캐시가 남아 있는 MINI 앱을 이력 화면에서 클릭해서 열고 → 닫았을 때, **이력 리스트의 순위가 갱신되지 않음** (맨 위로 이동 안 됨)

- 대상: MINI Tab > 내 MINI 앱 / 더 보기 / 최근 기록 (`lineb://nv/miniapphome/youractivity`)
- reload가 발생하는 경우(캐시 파기 후 기동, Action Menu '갱신' 등)는 정상적으로 순위 갱신됨

### 원인 분석

현재 이력 순위 갱신은 LIFF Reload 발생 시 서버 요청을 통해 트리거되는 구조. 이번 기능 도입으로 캐시 있는 앱은 reload 없이 마지막 페이지 복원이 되기 때문에, BE가 "이 앱이 이용됐다"는 것을 인식하지 못해 순위 갱신이 발생하지 않음.

| 케이스 | 흐름 |
|---|---|
| 캐시 없음 (As-Is) | MINI App 기동 → LIFF Reload → LIFF 서버 요청 → BE 인식 → 이력 순위 갱신 |
| 캐시 있음 (현재 QA 중) | MINI App 기동 → 캐시 복원 (reload 없음) → LIFF 서버 요청 없음 → BE 미인식 → 이력 순위 갱신 안 됨 |

### 대응 방향 검토 (2026-06-04~05)

이력 순위 갱신 + 마지막 페이지 복원 **양립을 전제**로 이하 2안을 검토.

- **안1**: 캐시 복원은 그대로 행하면서, LIFF Browser가 별도로 "이 앱이 이용됐다" 시그널을 BE에 송신 (LIFF 팀 + MINI PF BE 수정 필요)
- **안2**: 이력 화면에서 앱 클릭 시, MINI Tab Client가 MINI PF BE에 "이용됐음" API를 직접 호출 (LIFF 팀 의존 없음, 단 클릭 시점 기준)

- 관련 Slack: https://group-workers-hub.slack.com/archives/C08P8RNNJLE/p1780562962599869?thread_ts=1780561383.032979&cid=C08P8RNNJLE

### PV 카운팅 논의 결과 (2026-06-05)

- PV (`issueLiffView` 호출) 카운팅 여부를 검토한 결과, **카운트 하지 않는 방향**으로 결론
- 근거:
  - KPI인 `mini_app_click_session`은 Native click 이벤트 기반으로 집계 → 캐시 복원 여부와 무관하게 이미 카운트됨 → 영향 없음
  - MultiTab 전환 / Minimize 복원 시에도 PV 카운트 안 함 → 동일 동작으로 맞추는 것이 일관성 있음
- MUX 팀(이가인) 의견: MY MINI History에서의 재진입은 유저가 이력을 통해 **의도적으로 재진입**한 것으로 MultiTab/Minimize의 포커스 전환과는 다르므로 이력 순위 갱신을 권장

### 최종 결론 (2026-06-05) — **안2(MultiTab 동일 동작)로 26.9.0 릴리즈**

QA 기간 내 전용 API 개발 일정 확보가 어렵다는 개발팀 확인에 따라, 이하 방침으로 확정.

| 구분 | 내용 |
|---|---|
| 26.9.0 릴리즈 사양 | 캐시 복원 시 이력 순위 갱신 **없음** (MultiTab과 동일 동작) |
| 이후 대응 | MY MINI / MINI Tab 전체 UX Flow 재검토 후 이력 순위 갱신 일괄 업데이트 |

- 기획 의도(세션 살아있을 때 마지막 페이지 복원)는 Spec Wiki 기재 내용과 동일하며 변경 없음
- 이력 순위 갱신 개선은 UX 리뷰 완료 후 별도 일정으로 진행
- 관련 Slack: https://group-workers-hub.slack.com/archives/C08P8RNNJLE/p1780647319991799?thread_ts=1780561383.032979&cid=C08P8RNNJLE

---

## QA Sign Off (2026-06-12)

- QA 정상 완료 및 Sign Off 확인
- Known Limitation(`DISABLE_MULTI_TAB=true` 앱 미지원) 명기 완료
- 26.9.0 릴리즈 준비 완료 → **READY TO RELEASE**

_마지막 확인: 2026-06-12_

---

## 효과 분석 데이터 참고사항 (2026-07-01)

### 데이터 소스 확인

- **MINI App Session (MY MINI history 경유)**: `line_minitab_pro.mini_session_from_minitab` (`utm_content = 'app-suggestions_history'`)
  - 기반 테이블: `liff_pro.liff_event_log_minimum_columns` (`LiffView Start` 이벤트)
- **Click (1-depth / 2-depth)**: `line_minitab.uts_line_minitab_v2`
  - 1-depth: `event_category='my_mini'`, `target_id LIKE '1depth%'`
  - 2-depth: `event_category='my_mini_seemore'`, `target_id LIKE '2depth%'`

### 핵심 이슈: 캐시 복원 케이스는 session으로 카운트되지 않음

LIFF Dev팀 확인 결과 (2026-07-01):

- **캐시 복원 시** → `issueLiffView` 자체가 호출되지 않아 `LiffView Start` 로그 **미기록**
- **캐시 없이 Top Page fallback 시** → `LiffView Start` 기록됨
- **MINI Tab history 이외 진입점** (다른 탭, OA 등) → 캐시 미사용이므로 기록됨

→ Redirection V1 효과가 클수록 `mini_session_from_minitab` 기준 session 수가 오히려 줄어보이는 구조. **session 감소 = 효과 없음이 아닐 수 있음.**

### 릴리즈 전후 수치 현황 (단순 전후 비교, 요일 보정 없음)

| 구간 | 26.9.0 비중 | session_history 일평균 | click_1depth 일평균 | click_2depth 일평균 |
|---|---|---|---|---|
| Pre (6/1~6/15) | ~0% | 613K | 1,048K | 327K |
| Post (6/23~6/28) | 44~95% | 594K (-3%) | 1,124K (+7%) | 353K (+8%) |

- session -3%는 요일 변동폭(~10%) 내 → 릴리즈 영향으로 단정 불가
- click은 소폭 증가 추세이나 변동 범위 내

### 현재 상태

- 효과 측정 지표 기준을 데이터팀(유진님)과 재협의 중
- 관련 Slack: https://group-workers-hub.slack.com/archives/C08EQC9QZRD/p1782880054896589
- 7월 데이터 2주 이상 축적 후 정식 전후 비교 분석 예정

### 내부 논의 (2026-07-01)

- 기능 자체의 문제가 아니라 KPI 측정 방식에서 redirection 케이스가 빠지는 구조임을 내부 확인
- 장기적으로 "redirection이 main KPI에 기여했냐"에 답이 안 나올 수 있는 구조
- **단기 대응**: session 외 다른 지표로 Redirection 효과를 볼 수 있는 방향을 데이터팀에 검토 요청 중

_마지막 확인: 2026-07-01_
