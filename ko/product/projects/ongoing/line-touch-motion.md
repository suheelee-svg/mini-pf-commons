---
name: "LINE Touch Motion"
status: "PLAN"
target: "26.15.0"
startDate: ""
endDate: ""
pic: "천경민"
domain: "PLATFORM"
expectedImpact: "LINE Touch(NFC) 경유 MINI App 실행 후 닫을 때 My MINI 하이라이트 애니메이션으로 재방문 유도 — Touch 유입 경로 식별 포함"
expectedImpact_ja: "LINE Touch(NFC)経由でMINI App起動後に閉じる際、My MINIハイライトアニメーションで再訪誘導 — Touch流入経路識別を含む"
expectedImpact_en: "Improve revisit rate by showing My MINI highlight animation after closing LINE Touch-launched MINI Apps — includes Touch entry-path identification"
wikiUrl: "https://wiki.workers-hub.com/pages/viewpage.action?pageId=4156460554"
milestones:
  devStart: ""
  devEnd: ""
  qaStart: ""
  qaEnd: ""
owner: kyungmin-chune
last_updated: 2026-07-15
---

> 실무 PM: 장소라 (MINI Tab팀) — 기획 전반 리딩, MINI PF 사양 포함 PRD 작성 담당
> MINI PF PM: 천경민 — MINI PF 개발 리소스 팔로업 (My MINI Improvement와 동일한 역할 구조)
> 슬랙 메인 스레드: https://group-workers-hub.slack.com/archives/C08P8RNNJLE/p1779756122574109

LINE Touch(NFC 태그) 경유로 MINI App을 실행했을 때, 앱을 닫으면 Mini Tab My MINI 섹션으로 전환되며 해당 앱에 하이라이트 애니메이션을 재생하는 기능. MINI PF 서버/LIFF 서버 작업이 필요하여 MINI PF 리소스 투입 예정.

---

## 관련 문서

| 문서 | URL |
|------|-----|
| 기획 위키 | https://wiki.workers-hub.com/pages/viewpage.action?pageId=4156460554 |
| Scheme URL & Sequence 정의 | https://wiki.workers-hub.com/pages/viewpage.action?pageId=4256501513 |
| Jira (WALLETPLAN-857) | https://jira.workers-hub.com/browse/WALLETPLAN-857 |
| Jira (WALLETPLAN-889) | https://jira.workers-hub.com/browse/WALLETPLAN-889 |
| iOS: LINEIOS-220632 | https://jira.workers-hub.com/browse/LINEIOS-220632 |
| Android: LINEAND-224977 | https://jira.workers-hub.com/browse/LINEAND-224977 |

---

## 1. 배경 및 목적

LINE Touch(NFC 태그)로 MINI App을 실행한 사용자가 앱을 닫을 때, My MINI 섹션으로 자동 전환하여 해당 앱에 하이라이트 애니메이션을 재생함으로써 재방문을 유도한다.

## 2. 기능 요구사항

### 2.1 Scheme URL 정의

Mini app browser → Mini Tab 전환 시 사용하는 URL:

```
https://line.me/nv/minitab/mymini2?[highlight=<UNIQUE_ID>]&[focus=<TYPE>]
```

| 파라미터 | 필수 여부 | 설명 |
|---------|---------|------|
| `highlight` | 선택 | My MINI 내 해당 앱의 unique ID (`v1_{liff_id}_{basicSearchId}` 형식). 있으면 하이라이트 애니메이션 재생. `highlight`와 `focus`가 동시에 있으면 `highlight`가 우선, `focus`는 무시됨 |
| `focus` | 선택 | 포커스할 카드 유형 (`history` / `favorite` / `recommendation`). 해당 카드가 있으면 해당 카드로 스크롤 |

> unique ID 인식 불가 케이스: `focus=history`를 전달하여 recent card로 포커스

### 2.2 적용 범위

- **적용 대상**: OA LIFF (쿠폰, 샵카드, 멤버십) — LINE Profile LIFF 제외
- **MINI_HISTORY_PAGE flag 없는 앱**: Touch로 실행 후 닫을 때 Mini Tab 이동 없이 브라우저를 닫음 (LIFF FE 처리)
- **CRM Plus**: 적용 제외 확정

### 2.3 OA LIFF Unique ID 인식 가능 비율 (현재 기준)

| OA 유형 | basicSearchId 인식 가능 비율 |
|--------|--------------------------|
| 쿠폰 | **3.22%** (대부분 인식 불가) |
| 샵카드 | **99.47%** |
| 멤버십 | **100%** |

→ 쿠폰은 unique ID 인식 불가 케이스가 대부분 → `focus=history` 폴백 적용

### 2.4 Touch 경유 식별 이슈 (논의 중)

Universal Link 특성으로 Touch 이벤트가 3가지 패턴으로 분기됨. 전체 Touch 이벤트의 약 10%가 패턴 2·3에 해당 (iOS는 약 20%):

| 패턴 | MINI 측 Touch 식별 |
|------|-----------------|
| 1. LINE App 직접 실행 | ✅ 가능 |
| 2. 브라우저 열림 → LINE App 자동 실행 | ❌ 불가 |
| 3. LIFF LP 표시 → 유저 조작으로 실행 | ❌ 불가 |

**현재 논의 방향** (2026-07-09 오카모토상 제안):
- Touch server가 LIFF URL에 `liff.*` 예약어 파라미터를 추가하는 방향 검토
- `liff.*` 네임스페이스는 CP 개발자 사용 금지 예약어 → LY 내부 사용 가능
- 패턴 2, 3은 Touch server에서 서버 사이드 판별 가능 → 선택적 param 부여 가능 (Touch 개발팀 확인)
- param 상세 사양은 MINI 측이 정의하여 Sequence 위키에 기재 예정

## 3. MINI PF 작업 범위

### 3.1 확정된 작업

**LIFF 서버 — `MINI_HISTORY_PAGE` thrift 매핑 추가 (공수 소)**

`MINI_HISTORY_PAGE` 플래그(`dbCode = "MHP"`)는 이미 서버 내부에 존재하지만 FE에 전달되지 않는 상태.
`LiffNativeFeature` enum에 `thriftValue`가 없기 때문이며, `LiffViewResponse.features`에 포함시키려면 두 가지 변경이 필요:

1. Thrift 프로토콜 (`LiffFeature` enum) — `MINI_HISTORY_PAGE` 값 추가
2. `LiffNativeFeature.kt` — `MINI_HISTORY_PAGE`에 thriftValue 매핑 추가
   ```kotlin
   // Before
   MINI_HISTORY_PAGE(dbCode = "MHP")
   // After
   MINI_HISTORY_PAGE(LiffFeature.MINI_HISTORY_PAGE, dbCode = "MHP")
   ```

이 변경 후 FE(LIFF)는 `features` 배열에서 `MINI_HISTORY_PAGE` 유무를 보고 close 시 MINI Tab 이동 여부를 분기할 수 있음.

> Thrift 프로토콜 변경이 포함되므로 iOS/AOS 클라이언트 호환성 확인 필요 (오노우에상 등 서버 개발팀 담당)

### 3.2 Touch 경유 식별 (MINI PF 서버 관여 없음)

슬랙 스레드(2026-05-28) 및 개발팀 확인으로 아래 사실이 확정됨:
- **LINE Touch 측 변경 불필요** — LIFF 브라우저가 네이티브 context에서 Touch 유입을 직접 감지
- **MINI PF 서버 관여 없음** — 유입 감지는 LIFF 브라우저(FE) 레이어에서만 처리
- 예외: universal link 경유 케이스(전체의 ~10%)는 query param 보완 검토 중 (LINE Touch 팀 — 미확정)

## 4. 일정

| 타겟 | 상태 |
|------|------|
| 26.15.0 | 확정 (2026-07-08 Go 결정) — 개발 세부 일정 TBD |

## 5. 리스크 및 이슈

- **Touch 팀과 설명 미팅 미진행**: LINE Touch PdM이 전체 사양 설명 자리 요청 중
- **param 사양 미정**: MINI 측이 아래 2가지 정의 필요 (2026-07-10 나카무라상 요청)
  1. MINI app browser가 Touch server로부터 받고 싶은 param 이름/값
  2. 패턴 1~3 모두 또는 패턴 2,3에만 param 필요 여부

---

## 진행 로그

| 날짜 | 내용 | 슬랙 |
|------|------|------|
| 2026-07-15 | MINI PF 서버 작업 범위 확정: `MINI_HISTORY_PAGE` thrift 매핑 추가 (FE 전달용). Touch 유입 감지는 LIFF 브라우저 레이어만, MINI PF 서버 무관 확인 | — |
| 2026-07-10 | 나카무라상이 MINI 측에 param 사양 정의 요청 (Sequence 위키에 기재) | [스레드](https://group-workers-hub.slack.com/archives/C08P8RNNJLE/p1783650474799309?thread_ts=1779756122.574109&cid=C08P8RNNJLE) |
| 2026-07-09 | 오카모토상이 `liff.*` 예약어 param 사용 방향 제안 | [스레드](https://group-workers-hub.slack.com/archives/C08P8RNNJLE/p1783560170742549?thread_ts=1779756122.574109&cid=C08P8RNNJLE) |
| 2026-07-08 | **Go 확정** — 오카모토상: "공수 작고 LIFF Browser→MINI Tab 전환 로직 재사용 가능성 있다" 판단. MINI Tab PM이 MINI PF 사양 포함 PRD 작성 담당 | [스레드](https://group-workers-hub.slack.com/archives/C08P8RNNJLE/p1783501353547379?thread_ts=1780992677.052109&cid=C08P8RNNJLE) |
| 2026-07-07 | 장소라님이 26.15.0 진행 가능 여부 확인 요청 | [스레드](https://group-workers-hub.slack.com/archives/C08P8RNNJLE/p1783402272860549?thread_ts=1780992677.052109&cid=C08P8RNNJLE) |
| 2026-07-03 | Universal Link 10% 식별 불가 이슈 공론화 — Touch PdM이 전체 Touch 이벤트의 10%는 MINI 측이 Touch 경유 식별 불가임을 지적 | [스레드](https://group-workers-hub.slack.com/archives/C08P8RNNJLE/p1783064574954789?thread_ts=1779756122.574109&cid=C08P8RNNJLE) |
