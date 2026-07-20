---
title: "Favorite Nudge"
owner: yongmin-kim
last_updated: 2026-07-20
name: Favorite Nudge
status: IN PROGRESS
domain: UX
target: "26.14.0"
startDate: "2026-06-12"
endDate: "2026-10-20"
pic: 김용민
expectedImpact: "일간 Favorite 순증 ~10만 건 (잠정)"
wikiUrl: "https://wiki.workers-hub.com/display/CommunicationCompany/LINE+MINI+PF+-+Favorite+Nudge"
milestones:
  kickoff: "2026-06-19"
  designStart: "2026-06-16"
  designEnd: "2026-06-30"
  devStart: "2026-07-27"
  devEnd: "2026-08-07"
  qaStart: "2026-08-14"
  qaEnd: "2026-08-28"
  release: "2026-08-31"
  abtStart: "2026-09-28"
  # 위키 Schedule 기준으로 동기화 (2026-07-02). 이전값: devStart=7/14, devEnd=8/11, qaStart=8/13, qaEnd=8/27
---

## 관련 문서

- 📄 [스펙 위키](https://wiki.workers-hub.com/display/CommunicationCompany/LINE+MINI+PF+-+Favorite+Nudge)
- 📄 [디자인 위키](https://wiki.workers-hub.com/display/CommunicationCompany/260601+Favorite+Nudge)
- 🎨 [iOS Design Guide (Figma)](https://www.figma.com/design/AlLMcRJA9yqCgzKEOqaUTH/-MUX-1546--LINE-MINI-App--Favorite-Nudge)
- 🎨 [Android Design Guide (Figma)](https://www.figma.com/design/bmeWSSIOpLZXvCswMqbOhg/-MUX-1547--LINE-MINI-App--Favorite-Nudge)
- 📊 [ABT Design Draft (유진님)](https://wiki.workers-hub.com/display/linecpo/20260520+MINI+Favorite+Nudge+AB+Test+Design)
- 🎫 [Plan Ticket: LINEPLAN-82448](https://jira.workers-hub.com/browse/LINEPLAN-82448)
- 🎫 [WALLETPLAN-873](https://jira.workers-hub.com/browse/WALLETPLAN-873) (미니탭팀용, 경진님 생성)
- 📄 [Impact Analysis 위키](https://wiki.workers-hub.com/display/linecpo/20260421+MINI+PF+-+Favorite+Nudge+Impact+Analysis)
- 📄 [Non-triggering cases (Open Questions)](https://wiki.workers-hub.com/display/frontier/%28Open+Questions%29+Non-triggering+cases)
- 📄 [LINE Touch Motion 스펙](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4156460554)

---

## 1. 배경 및 목적

Favorite의 quality add를 늘리고, Favorite 추가 이후 온보딩 경험을 개선하여 실제 재방문으로 연결해 MINI 전체 세션 증가에 기여.

- Net Active Favorite: 880K (26.04.12 기준)
- **Favorite 유저 재방문율: 77.6% vs 전체 평균 44.8% (+32.8%p)**
- 현재는 기능 가치를 체감하기 전에 이탈하는 유저가 많고, Favorite 추가 이후 실제 재진입으로 충분히 연결되지 않음
- 따라서 필요한 것은 단순히 Favorite add를 늘리는 것이 아니라 **의미 있는 Favorite add를 늘리고 실제 재실행으로 이어지게 만드는 것**

**Goal**

| 구분 | 내용 |
|------|------|
| UX Goal | 사용자가 Favorite을 추가하고 싶은 시점에 빠르게 추가할 수 있다 |
| Product Goal | quality add (추가 후 유지율·재사용률이 높은) 증가 |
| Business Goal | Favorite 기반 재방문으로 MINI 전체 세션 수 증가 |

## 2. 기능 요구사항

### 2.1 트리거 조건

**Scope**

| Category | Scope | Note |
|----------|-------|------|
| Country / Region | JP only | — |
| LINE App Version | 26.14.0 | — |
| OS / Device | iOS, Android | — |
| MINI App | `MINI_FAVORITE = ON`인 모든 MINI/LIFF 앱 | LIFF Feature flag 기준 |
| Supported Mode | Landscape ✓ / Accessibility ✓ / Dark mode ✓ / Theme ✗ | — |

**Final Triggers**

| # | Trigger | 조건 | Estimated Reach |
|---|---------|------|----------------|
| T1 | repeat_use | 클라이언트 로컬 history 범위 내, 7일 이내 동일 MINI 앱 2회 이상 방문 후 종료. 방문 카운트 기준: 세션 단위; multi tab 전환 포함, LIFF A→B→A 전환 제외 | 1,195,701 user×app (전체 대비 44%) |
| T2 | history_reentry | History 경로를 통해 재진입 후 종료 | 298,503 user×app (전체 대비 11%) |
| T3 | category_task | 카테고리별 task 완료 후 종료 | Backlog |
| T4~T6 | search_entry / share_action / add_to_home | — | **Deprioritize** (각 0.2~0.8%) |

- T1 threshold: 2회 이상 (2026-05-18 유진님 분석 결과)
- T1 기간: 7일 이내 (2026-05-18 유진님 분석 결과)
- T4~T6 제외 확정 (2026-05-11 분석)
- **Non-triggering cases 합의 (2026-06-30)**: Android swipe dismiss 포함 트리거 O. 기존 "close button only" → "swipe dismiss 포함"으로 변경. Reach 재산정 및 스펙 위키 반영 필요

**Evaluation Timing**

MINI app **종료 이벤트** 발생 시 판정:
- Close button click (전체 세션 약 51%)
- Android: swipe down = Close button과 동일하게 종료 이벤트로 판정
- Back 조작(1st page 뒤로가기) 및 `liff.closeWindow()` JS는 **미포함** (추적 수월성 및 측정 일관성 목적)

**Exclusion 조건**

| Case | Description | Config key | Default |
|------|-------------|-----------|---------|
| 이미 해당 MINI가 Favorite에 등록된 경우 | 해당 MINI 노출 금지 | — | — |
| Add 후 Remove한 경우 | 동일 MINI **720시간** (30일) 재노출 금지 | `remove_cooldown_hours` | 720 |
| Favorite Nudge Dismiss한 경우 | 동일 MINI **336시간** (14일) 재노출 금지 (Not Now 클릭 기준). Android back button도 동일 처리 | `dismiss_cooldown_hours` | 336 |
| 배경 탭 / 화면 이탈 | dismiss 처리 없음 — 노출 횟수 미차감, 다음 타이밍에 재노출 | — | — |
| 사용자당 동일 MINI 노출 제한 | 최대 2회. 2회 모두 dismiss 시 이후 영구 제외 | `per_app_lifetime_cap` | 2 |
| 당일 이미 Favorite Nudge 노출된 경우 | 동일 사용자 동일 일자 최대 1회. 일자 기준: 마지막 노출 시점으로부터 24시간 (자정 기준 아님) | `per_duration_nudge_cap` | 1 |
| Secondary device (Android Secondary) / iPad | MINI Tab 미지원 기기 — Nudge 비표시 | — | — |
| `MINI_FAVORITE = OFF`인 앱 | LIFF feature flag 기준 Favorite 기능 비활성화 앱 — Nudge 대상 제외 | — | — |

**Config Key (Trigger Design)**

| Config key | Type | Default | Description |
|-----------|------|---------|-------------|
| `enable_repeat_use_trigger` | bool | true | T1 repeat_use ON/OFF |
| `repeat_use_min_count` | int | 2 | T1 반복 사용 최소 횟수 |
| `enable_history_trigger` | bool | true | T2 history_reentry ON/OFF |
| `remove_cooldown_hours` | int | 720 | Remove 후 해당 앱 재노출 금지 기간 |
| `dismiss_cooldown_hours` | int | 336 | Not Now 클릭 기준 재노출 금지 기간 |
| `per_app_lifetime_cap` | int | 2 | 앱당 평생 최대 노출 횟수 |
| `per_duration_nudge_cap` | int | 1 | 당일 최대 노출 횟수 (rolling 24h, 자정 기준 아님) |

### 2.2 UX 플로우

**Solution 방향**

| 항목 | 내용 |
|------|------|
| Nudge popup | MINI App 종료 시점에 **Full Screen 오버레이** (풀스크린 단일 타입 확정, 2026-06-19) |
| Post-add feedback | Favorite 추가 완료 후 MINI Tab으로 즉시 Landing (Draft A 채택) |
| Favorite Add Snackbar | 기존 Action menu 경로 Toast → Snackbar 교체 (MINI Tab Landing 버튼 포함) — ABT 제외 범위, Deferred |

**Post-add 모션**

- Mini tab client 구현: **LINE Touch Motion과 동일** (참조: [LINE Touch Motion 스펙](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4156460554))
- URL scheme:
  - Unique ID 취득 가능: `https://line[-beta|-rc].me/nv/minitab/mymini2?highlight_app={UNIQUE_ID}` → 모션 연출
  - Unique ID 취득 불가: `https://line[-beta|-rc].me/nv/minitab/mymini2` → MyMini 이동만, 모션 미노출
- Unique ID 형식: `v1_<liffId>_<basicSearchId>` (issueLiffView 경유 제공)

**Unique ID 취득 가능 여부**

| MINI App 유형 | 취득 가능 비율 |
|--------------|--------------|
| Membership | 100% |
| Shopcard | 99.47% |
| **Coupon** | **3.22%** ← OA 경유 쿠폰은 basicSearchId 미포함 케이스 다수 |

- OA Liff는 즐겨찾기 지원 불가 → Fav Nudge 대상 외. 범위 외 확정 (2026-06-30)

**Android 동작**

- 뒤로가기 버튼: Dismiss 처리 확정 (2026-06-30, 윤정님 이견 없음). dismiss_cooldown 적용. 스펙 위키 반영 완료

**Error Case (확정, 2026-07-01)**

| # | Case | Spec |
|---|------|------|
| 1 | 즐겨찾기 추가 API 실패 (네트워크/서버 오류) | 에러 팝업 표시 + Nudge 팝업 유지 + retry 없음. [확인] 탭 시: 에러 팝업 닫힘, Nudge 팝업 유지. 메시지: "즐겨찾기 등록에 실패했습니다. 다시 시도해 주세요." |
| 2 | API 호출 중 (Loading) | 기본 로딩 표시. disabled 동안 중복 탭 불가. 5초 이상 지속 시 Cancel 버튼 표시 (iOS/Android 공통). Cancel 탭 시 로딩 중단, 즐겨찾기 추가 버튼으로 복귀 (retry 가능) |

**LINE Touch × Favorite Nudge 우선순위**

Favorite Nudge 조건 동시 해당 시 **Favorite Nudge 우선** (확정, 경진님 동의, 2026-05-27)

| # | Case | Behavior |
|---|------|----------|
| 1 | Fav Nudge 조건 해당 + **Add Favorite** 클릭 | Favorite 추가 → MINI Tab 이동 + 방금 추가한 Favorite 앱 강조 모션 |
| 2 | Fav Nudge 조건 해당 + **Dismiss** 클릭 | Favorite 미추가 → LINE Touch 발동 → MINI Tab 이동 + Recent 앱 강조 모션 |
| 3 | Fav Nudge 조건 미해당 (LINE Touch 단독) | LINE Touch 발동 → MINI Tab 이동 + Recent 앱 강조 모션 |

### 2.3 UI 스펙

- **풀스크린 단일 타입** 확정 (2026-06-19 킥오프) — UI 타입은 ABT 검증 대상 아님
- 문구: "MY MINI" → "Apps tab" 변경 확정 (MINI 탭 상단 UI 개선으로 MY MINI 영역 삭제에 따른 반영)
- Dark mode: ✓ (지원, 2026-07-20 가이드 완료 — 주윤정님이 케이스+시멘틱 컬러 Figma 추가, 검수 불필요) / Landscape: ✓ (지원) / Accessibility: ✓
- 디자인 담당: ~~이지연 san~~ → **주윤정님** (2026-06-09 이후 변경). Accessibility 검수 포함. 마감: 6/30

**XLT 문구 (EN 기준)**

| # | EN |
|---|----|
| Message | "Use this MINI App often? Add it to Favorites." |
| Sub | "Add it to Favorites and access it faster from Apps tab next time." |
| CTA 1 | "Add to Favorite" |
| CTA 2 | "Not now" |

### 2.4 정책

- LINE Touch × Favorite Nudge 우선순위: **Favorite Nudge 우선** 확정 (경진님 동의, 2026-05-27)
- ESC Config vs LIFF Admin: ESC 확정 (Configlet: `mini_favorite_nudge`)
- 에러 케이스 처리 (확정, 2026-07-01): 에러 팝업 + 로딩 disabled 방식. 스펙 위키 반영 완료

## 4. ESC Config

**Configlet**: `mini_favorite_nudge`

| # | Config Key | Type | Default | 용도 |
|---|-----------|------|---------|------|
| 1 | `function.mini_favorite_nudge.repeat_use` | Boolean | false | Exp1 — C: 로그만 / T1: Nudge 노출 |
| 2 | `function.mini_favorite_nudge.history_reentry` | Boolean | false | Exp2 — C: 로그만 / T1: Nudge 노출 |
| 3 | `function.mini_favorite_nudge.enable_repeat_use_trigger` | Boolean | true | T1 repeat_use 트리거 ON/OFF |
| 4 | `function.mini_favorite_nudge.repeat_use_min_count` | int | 2 | T1 반복 사용 최소 횟수 |
| 5 | `function.mini_favorite_nudge.enable_history_trigger` | Boolean | true | T2 history_reentry 트리거 ON/OFF |
| 6 | `function.mini_favorite_nudge.remove_cooldown_hours` | int | 720 | Remove 후 재노출 금지 기간 (시간) |
| 7 | `function.mini_favorite_nudge.dismiss_cooldown_hours` | int | 336 | Not Now 클릭 후 재노출 금지 기간 (시간) |
| 8 | `function.mini_favorite_nudge.per_app_lifetime_cap` | int | 2 | 앱당 평생 최대 노출 횟수 |
| 9 | `function.mini_favorite_nudge.same_day_nudge_cap` | int | 1 | 당일 최대 노출 횟수 |

**단계별 상태**

| Config Key | AA Test | AB Test (C) | AB Test (T1) | Rollout |
|-----------|---------|------------|--------------|---------|
| `repeat_use` | false | false | **true** | true |
| `history_reentry` | false | false | **true** | true |

**ESC 조건 (미정 항목 포함)**
- APP_TYPE: iOS, ANDROID (iOSIPAD, ANDROIDSECONDARY 제외 — MINI Tab 미지원)
- APP_VERSION: >= {target_version} — 개발 공수 확인 후 확정
- REGION: JP
- LIBRA_ABTEST_GROUP: {Exp1/Exp2 Libra ID} — EPC 실험 생성 후 발급

**TBD**
- `{target_version}` 개발 확인 후 확정
- `{Exp1 Libra ID}` / `{Exp2 Libra ID}` — EPC 실험 생성 후 발급
- "종료 시점"에 ESC값 전달 방식 개발 확인 필요

## 5. UTS 정의

**최종 UTS 이벤트 (확정, 2026-06-30)**: impression / add / dismiss 3종
- `favorite_nudge_trigger_evaluated` 삭제 확정
- LIFF 레이어 귀속 확정 (2026-06-19 킥오프)
- C/T 그룹 정보: experiment 컬럼 활용 (event params 중복 불필요)
- UTS 로그 설계·Portal 등록: TPM(마루상) 담당 확정 (2026-05-27)

| Event | Log Name | Trigger Timing | Purpose | Required Params | Target Group |
|-------|----------|---------------|---------|-----------------|--------------|
| Nudge impression | `favorite_nudge_impression` | Nudge 팝업 표시 시 | impression 수 및 트리거 유형 분포 측정 | mini_app_id | T group only |
| "Add to Favorites" 탭 | `favorite_nudge_add` | Add 버튼 탭 시 | nudge → add 전환율 (Primary metric) | mini_app_id | T group only |
| "Not Now" 탭 / Android back button | `favorite_nudge_dismiss` | Dismiss 버튼 탭 또는 Android 뒤로가기 시 | nudge 이탈률 측정 | mini_app_id | T group only |

> **Android back button UTS cancel 처리 방향**: dismiss 이벤트 수집 확정 (오가와상 Q2 해결)

## 6. KPI / 성과 측정

| KPI | Baseline | Target |
|-----|----------|--------|
| 일간 Favorite 순증 수 | TBD (유진님 분석 중) | **~10만 건/일** (잠정, organic add율 차감 전) |
| Nudge CTR | TBD | **10%** (Navigation Bar ABT T1 결과 9.35% 참고) |
| Favorite 14일 remove율 | TBD | Control 대비 악화 없음 |

- Net Active Favorite: 880K (26.04.12), Favorite 보유 유저 Weekly Retention: **79.31%**
- 계산식: Effective Reach(T1+T2 ~1.5M) × Nudge CTR 10% − Baseline organic add율

## 6.5 Test Plan (ABT)

**Hypothesis**
- Primary: Favorite nudge에 노출된 유저는 Control 그룹 대비 Favorite add rate 증가
- Secondary (Follow-up): Nudge로 발생한 Favorite add는 Mini app 재사용·재방문 증가로 이어짐

**Success Metrics**

| Type | Metric | Decision Rule |
|------|--------|--------------|
| Success | Favorite add rate (UU) | Nudge를 통해 Favorite add 유저 비율 상승 확인 |
| Sub | Favorite 영역 진입 DAU | Favorite 추가 후 실제 활용 유저 증가 확인 |
| co-Success | Favorite 경로 App CTR | Favorite shortcut을 통한 App 재실행 증가 확인 |
| Sub | 유저당 평균 Favorite add 수 | Nudge 노출이 개수 증가로 이어지는지 확인 |
| Sub | 유저당 평균 Favorite remove 수 | 저품질 add로 인한 remove 증가 여부 확인 |
| Guardrail | MINI 전체 DAU / Session | Nudge 도입으로 전체 사용량 감소 없는지 확인 |
| Follow-up (P0) | MINI Tab 재방문율, Favorite 영역 재방문율 | Rollout 결정은 Stage 1에서 완결. Stage 2는 방향성 확인 목적으로만 모니터링 |

**Libra Setting**

| Category | Experiment 1 (repeat_use) | Experiment 2 (history_reentry) |
|----------|--------------------------|-------------------------------|
| Salt key | `EXPCENTER_abt_favorite_nudge` | `EXPCENTER_abt_favorite_nudge` (공통) |
| Type | ab_test | ab_test |
| Period | 2026-09-28 ~ 2026-10-16 (3 weeks) | 2026-09-28 ~ 2026-10-16 (3 weeks) |
| Number of groups | 2 (C / T) | 2 (C / T) |
| Target user slot | C: 0–119 / T: 120–239 | C: 501–745 / T: 746–990 |

**Decision Criteria** _(2026-07-03 업데이트, 위키 v185 반영)_

| Stage | Category | Metric | Criteria | Outcome |
|---|---|---|---|---|
| Stage 1 / AB Test → 100% Rollout | Success | Favorite add rate | p < 0.05, uplift +10% 이상 (AA 후 확정) | 두 지표 모두 Up → 100% Rollout. 상세 Scenarios: [유진님 위키](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4182639256) |
| | co-Success | Favorite App CTR | 방향성 상승 (기준 유진님 협의) | ↑ |
| | Guardrail | per-user session | C 대비 유의미한 악화 없음 | 악화 시 → 릴리즈 보류 |
| Stage 2 / Follow-up Monitoring *(Rollout 결정은 Stage 1에서 완결. Stage 2 결과는 방향성 확인 목적으로만 모니터링)* | P0 | 14일 간의 MINI 전체 Session 수 | 방향성 확인 | - |
| | P0 | MINI Tab 1일/7일 이내 재방문율 | 방향성 확인 | - |
| | P1 | Favorite 영역 App Click rate (1일/7일) | 방향성 확인 | - |

## 7. 일정

> 공식 타겟: **v26.14.0 (잠정)** | Dev: 7/27~8/7 | QA: 8/14~8/28 | Release: ~8/31 | ABT: 9/28~10/16

**Dev & Release**

| Part | Task | 날짜 | 담당 | 비고 |
|------|------|------|------|------|
| Plan | Go/No-Go, Kickoff, UTS requirement | 6/19 완료 | Yongmin | — |
| Design | Design guide (Full screen) | ~6/26 | 윤정님 | Accessibility 포함 |
| PIA/Legal | PIA / Legal / Patent / Security check | TBD | Yongmin | — |
| DA | Baseline data, ABT Test Design | — | 유진님 | — |
| UTS | UTS spec / portal / PIA | ~7/24 | Maru san | — |
| Plan | ABT design fix, EPC ABT Setting | ~7/24 | Yongmin + 유진님 | — |
| XLT | Key prep + Translation | ~7/24 | Yongmin | — |
| ESC BETA | ESC BETA 생성 + ON 활성화 | Dev 착수 전 (~7/24) | Yongmin | 개발 중 기능 확인용 |
| ESC RC | ESC RC 생성 + ON 활성화 | Dev 착수 전 (~7/24) | Yongmin | RC 빌드 기능 확인용 |
| Dev | iOS + Android + Server | 7/27~8/7 | morikubo/Android Dev/onoue | — |
| ESC REAL | ESC REAL 생성 | BETA QA 완료 후 | Yongmin | — |
| Prep release | Gray PPT / CS공유 / Pre-QA / JIRA fix version / Release·Rollback scenario | ~8/13 | Yongmin | — |
| QA | 기능/Design/Data/LQA + ESC BETA·RC ON 검증 + ESC OFF 영향 확인 | 8/14~8/28 | QA | — |
| Release | Release | ~8/31 | — | ESC=OFF 상태로 릴리즈 |

**ABT 일정**

| Phase | 날짜 | 기간 |
|-------|------|------|
| Release | ~2026-08-31 | — |
| AA Test | 2026-09-14 ~ 09-23 | 10일 |
| AA Analysis | 2026-09-24 ~ 09-25 | 2일 |
| AB Test | 2026-09-28 ~ 10-19 | 3주 |
| AB Analysis | 2026-10-19 ~ 10-23 | 1주 |
| Rollout (100%) | 2026-10-26 ~ 11-06 | 2주 |
| Stage 2 Follow-up Monitoring | 2026-10-26 ~ 11-06 | 2주 |

## 8. 엣지케이스

- **Favorite 불가 MINI 앱 처리**: `MINI_FAVORITE=OFF` 앱은 Nudge 대상 제외 (Exclusion 조건에 포함)
- **Unique ID 취득 불가 케이스**: 모션 미노출(무시) 처리 — 가장 단순하고 QA 부담 낮음
- **즐겨찾기 지원 앱 범위**: KPI 앱 = Fav 지원 전체? 퍼스트파티(라인 솔리테어 등) 포함 여부 확인 필요
- **릴리즈 판단 기준**: 1차 AB 결과만으로 판단 vs 후속 분석(재방문·Fav 품질) 확인 후 판단 — 미결
- **MINI Tab reload**: MINI Tab 진입 후 앱을 실행했다가 종료하고 즐겨찾기 추가 시, URL 스킴으로 MINI Tab 재오픈 시 reload 필요 여부 개발 확인 필요 (오노우에상)

## Deferred (Out of ABT Scope)

**Post-add Snackbar** — Action menu 경로 통해 Favorite 추가한 경우 기존 Toast → Snackbar로 교체
- Snackbar 메시지: "Added to favorites. You can find it in Apps tab."
- Button: "Go to Apps" → MINI Tab 이동 (Unique ID 취득 시 앱 강조 모션 연출)
- ABT 범위 외. 향후 별도 릴리즈 검토.

---

## 체크리스트

> 최종 업데이트: 2026-07-01 | 완료 시 체크, 신규 태스크 발생 시 추가. 이번 주 분은 개인TODO.md에 pull.

### 🔴 즉시 처리 (미결)

- [x] **[유진님] Non-triggering cases 합의 확인** — Android swipe dismiss 포함 트리거 O로 합의 완료 (2026-06-30). 스펙 반영 필요 (Reach 재산정 포함)
- [x] **[오가와상] Q1 에러 케이스 PM 결정 후 답변** — 에러 팝업 + 로딩 disabled 방식으로 스펙 확정 (2026-07-01). 위키 반영 완료, 윤정님 UI 작업 요청, 오가와상 개발 확인 요청 중
- [x] **[오가와상] Q2 Android back button UTS cancel 처리 방향** — dismiss 이벤트 수집 확정
- [ ] **[유진님] UTS liff_id 결과 회신** — 구현 가능 확인 완료, PIA 검토 필요 여부 안내
- [x] **[shuhei.nakano] OA Liff 외 unique ID 취득 불가 케이스 범위 확인** — OA Liff는 즐겨찾기 지원 불가로 Fav Nudge 대상 외. 이슈 범위 외 확정 (2026-06-30)

### 🟡 Phase 1: Design 완료 (~ 6/30)

- [x] **디자인 가이드 완료 확인** (윤정님) — Accessibility 검수 포함. **Darkmode 가이드 완료 (2026-07-20)** — 케이스+시멘틱 컬러 Figma 추가, 검수 불필요 (주윤정님)
- [x] **Android 뒤로가기 버튼 동작** — Dismiss 처리 확정. 스펙 위키 반영 완료 (2026-06-30)
- [ ] **스펙 위키 업데이트** — Post-add 모션 URL scheme, unique ID 방식(`v1_<liffId>_<basicSearchId>`) 반영. Reach 재산정(swipe dismiss 포함) 반영
- [ ] **[PIA] 사전 검토 요청** — UTS 로그(트리거 조건·클릭 행동) 신규 수집 해당. **PIA 검토 포인트 개발팀(Ogawa/Morikubo/Onoue) 공유 완료 (2026-07-16). 이번 주(7/20~) 내 PIA 신청 완료 목표**
- [x] **[XLT] 팝업 문구 다국어 번역 요청** — UXWL-2689 생성, XLT Request Wiki(4453735982) 작성, pj-mini-localization 발송 완료 (2026-07-15). Key 7/24 / All 7/31. **언어 범위: 19개 언어 전체 확정** (2026-07-16, Ted님 MINI PF 정책 기준)
- [x] **[디바이스 대응] Dark mode 지원 확정** — 가이드 완료 (2026-07-20, 주윤정님). 스펙 위키 반영 필요
- [ ] **[특허/상표권] 검토 요청** — Nudge UI 패턴 대상, 지적재산부 의뢰

### 🟡 Phase 2: Dev 준비 (7/1 ~ 7/26)

- [ ] **ABT 구조 최종 확정** — 오노우에상 답변 수신 후 (2개 실험 동시 진행 기술 검토)
- [ ] **Config 관리 방식 확정** — ESC Configlet `mini_favorite_nudge` 확정. target_version 개발 확인 필요
- [x] **UTS 트리거 조건 로그** — `favorite_nudge_trigger_evaluated` 삭제 확정. 최종 이벤트: impression / add / dismiss 3종
- [ ] **Favorite 불가 MINI 앱 처리 방법 결정**
- [ ] **Baseline 수치 확보** (유진님) — organic add율, 14일 remove율, MINI Tab 재방문율
- [ ] **즐겨찾기 지원 앱 범위 확인**
- [ ] **릴리즈 판단 기준 결정**
- [ ] **유진님 ABT Design 위키 검토 + PM 의견 전달**
- [ ] **EPC ABT Setting** — `#help_experimentcenter` > Request AB test 워크플로우 제출. **이번 주(7/20~) 내 완료 목표**
- [ ] **[QA] Beta/RC/Real QA 일정 확정** — QA 담당자와 협의. **이번 주(7/20~) 내 완료 목표**
- [ ] **ESC BETA 생성 + ON 활성화** — Dev 착수 전 (~7/24)
- [ ] **ESC RC 생성 + ON 활성화** — Dev 착수 전 (~7/24)
- [ ] **개발 킥오프 스펙 최종 확정 + 공유** — 에러 케이스 전체 리스트업 포함
- [ ] **[ABT] Test Requirement 문서 작성** — Background/Hypothesis/Target User/Key Metric/Schedule
- [ ] **[ABT] Test Design 문서 작성** — Sampling rate·SRM level·MDS·유의수준·통계검정력·Success Metric·Guardrail Metric (유진님 협업)
- [ ] **[릴리즈] 릴리즈 시나리오 작성** — Server/App 순서, ESC 퍼블리시 타이밍 포함
- [ ] **[릴리즈] 릴리즈팀에 ESC=OFF 출시 사실 사전 공유** — Gray PPT 제출 시 함께 명시
- [ ] **[릴리즈] 롤백 시나리오 작성**
- [ ] **[보안] 보안 컨설팅 의뢰**
- [ ] **[사업팀] 글로벌/JP 사업팀 릴리즈 전 최종 싱크** (야마사키상 등)
- [ ] **[LMP] 모니터링 영향 확인** — 기존 MINI Tab 지표에 ABT 영향 없는지 사전 확인

### ⚪ Phase 3: Dev (7/27 ~ 8/7)

- [ ] **EPC CMS 실험 상세 스펙 입력** — Libra V1 / LINE Application(ESC) 설정, C/T1/T2 각 10%, UTS 연결
- [ ] **ESC Config 세팅** — AA Test 준비용 Control/T 동일값 입력 (repeat_use=false, history_reentry=false)
- [ ] **개발 진행 블로커 모니터링**
- [ ] **[JIRA] Fix version 확인 및 Plan BTS 업데이트**
- [ ] **Pre-QA (Beta)** — Beta 배포 후 스펙·XLT·디자인 이슈 직접 확인
- [ ] **[ABT] 모니터링 대시보드 구축 확인** (유진님)
- [ ] **[보안] 보안 검수 의뢰**
- [ ] **ESC REAL 생성** — BETA QA 완료 후

### ⚪ Phase 4: QA (8/14 ~ 8/28)

- [ ] **QA 시나리오 준비** — 트리거 조건(T1/T2)별, 에러, 에지 케이스
- [ ] **AA Test 운영** — ESC 동일값 세팅(false), 최소 3일 운영 후 결과 확인
- [ ] **QA 완료 확인**
- [ ] **QA 요청 메일 발송** — LIFF 기반이므로 별도 요청 필요
- [ ] **LQA** (UXLT팀)
- [ ] **Data QA** — UTS 로그 정상 수집 확인 (impression/add/dismiss)
- [ ] **디자인 QA 완료 확인**
- [ ] **ESC BETA/RC ON 상태 검증**
- [ ] **ESC OFF 상태 영향 확인** — 기존 기능 영향 없는지

### ⚪ Phase 5: ABT & Release (9/1~)

- [ ] **AB Test 개시** — ESC repeat_use / history_reentry T 그룹 = true로 변경 (9/28)
- [ ] **AB Test 운영** — 3주 (9/28~10/16), 중간 결과 모니터링
- [ ] **Final Approver 승인 취득 후 릴리즈 결정**
- [ ] **릴리즈 후 후속 분석** — MINI Tab 재방문율, Favorite 영역 재방문율 (방향성 확인)
- [ ] **CS/운영/PR 사전 공유**
- [ ] **SRM 확인**
- [ ] **Test break 모니터링**
- [ ] **AB Test 종료 처리** — Libra Inactive → ESC Config OFF
- [ ] **최종 리포트 작성** (DA, 유진님)

## 진행 로그

_마지막 확인: 2026-07-20_

- **2026-07-20**: Dark mode 가이드 완료 — 주윤정님이 케이스+시멘틱 컬러 Figma 추가 완료 (검수 불필요). [iOS Figma](https://www.figma.com/design/AlLMcRJA9yqCgzKEOqaUTH/-MUX-1546--LINE-MINI-App--Favorite-Nudge) / [Android Figma](https://www.figma.com/design/bmeWSSIOpLZXvCswMqbOhg/-MUX-1547--LINE-MINI-App--Favorite-Nudge). Dark mode scope ✗ → ✓ 변경. 스펙 위키 반영 필요. [Slack 스레드](https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1784511958137209?thread_ts=1784184477.621339)
- **2026-07-15**: XLT 번역 요청 완료 — UXWL-2689 생성, XLT Request Wiki(4453735982, [LINE MINI app] 하위) 작성 (6개 키: 팝업 메인/서브/CTA Add/CTA Dismiss + 에러 메시지/확인 버튼), 스펙 위키 UXLT 행 업데이트(v198), pj-mini-localization 채널 발송 완료. 데드라인: Key 7/24 / All 7/31
- **2026-07-03**: Decision Criteria 내부 논의 완료 (경민님 협업). co-Success로 Favorite App CTR 추가, Stage 2 Follow-up Monitoring으로 변경 (pass/fail 기준 없이 방향성 모니터링만), Scenarios 테이블 추가. 위키 v185 반영 완료. 유진님에게 변경 내용 공유 및 CTR 기준값 협의 요청 발송
- **2026-07-01**: [오가와상] Q1 에러 케이스 — 에러 팝업 + 로딩 disabled 방식으로 스펙 확정. 위키 반영 완료, 윤정님 UI 작업 요청, 오가와상 개발 확인 요청 중
- **2026-06-30**: Non-triggering cases 합의 완료 (유진님) — Android swipe dismiss 포함 트리거 O. Reach 재산정 및 스펙 위키 반영 필요
- **2026-06-30**: Android 뒤로가기 버튼 Dismiss 처리 확정 (윤정님 이견 없음). 스펙 위키 반영 완료
- **2026-06-30**: OA Liff 외 unique ID 취득 불가 케이스 — OA Liff는 즐겨찾기 지원 불가로 Fav Nudge 대상 외 확정 (shuhei.nakano)
- **2026-06-29**: ESC=OFF 상태로 릴리즈, ABT 시작 시 ON 변경 방식 추가 (지연 오픈 기준 추가)
- **2026-06-19**: 킥오프 완료 — 큰 틀 이슈 없음. 26.14.0 유지. UI 타입 풀스크린 단일 확정. UTS LIFF 레이어 귀속 확정
- **2026-06-16**: Post-add 모션 동작 방식 확정 (Jeff san × 경진님) — LINE Touch Motion과 동일. Unique ID 방식 `v1_<liffId>_<basicSearchId>` 잠정 확정
- **2026-06-11**: 일본팀(야마사키상·오카모토상·타니구치상) 공유 완료. 특이사항 없음
- **2026-06-09~11**: 타겟 26.13.0 → 26.14.0 변경 (6/9 MINI Tab Bi-weekly). UI 타입 풀스크린 vs 센터팝업으로 변경 (하프모달 제외)
- **2026-06-04**: UI 디자인 완료 (지연님, Full Screen / Half Modal 두 타입). Stakeholder 공유 완료
- **2026-05-27**: LINE Touch Motion MTG — Favorite Nudge post-add feedback을 Touch Motion과 동일 패턴 재사용 방향 확정. Unique ID 취득 가능 여부 오노우에상 확인 예정
- **2026-05-27**: UTS 로그 설계·Portal 등록 TPM(마루상) 담당 확정. LINE Touch × Favorite Nudge 우선순위 — Favorite Nudge 우선 확정 (경진님 동의)
- **2026-05-26**: ESC Config 구조 확정 (유진님 리뷰) — 독립 실험 2개 방식. UTS 로그 3종 확정 (impression/add/dismiss)
- **2026-05-19**: Onoue san — "Libra로 충분, EPC 특별 기능 불필요하면 Libra로" 의견. EPC vs Libra 최종 결정 보류
- **2026-05-18**: T1 조건 확정 — 7일 이내 2회 이상 (유진님 분석 결과). ABT 구조 변경 검토 중
- **2026-05-13**: EPC Operator 권한 신청 완료 (`#help_experimentcenter`)
- **2026-05-11**: 유진님 DA 분석 결과 수령. T1/T2 Primary 확정, T4/T5/T6 제외 권고

### 인수인계 이력 (2026-05-28~06-12)

> 📋 [인수인계 위키](https://wiki.workers-hub.com/display/CommunicationCompany/Product+2-A+-+Handover+-+26.05.28~06.12)

| Task | 결과 |
|------|------|
| 유진님 DA 분석 회신 확인 | ✅ T1 threshold 분석 + Baseline 수치는 복귀 후 처리 |

## 관련 Slack 논의

| 날짜 | 내용 | 링크 |
|------|------|------|
| 2026-05-18 | T1 조건 확정 (7일 이내 2회) + ABT 구조 논의 | [pj-miniplatform_browser](https://group-workers-hub.slack.com/archives/C08EQC9QZRD/p1779087765561889?thread_ts=1776386998.936899) |
| 2026-05-20 | 개발팀 ESC Config 명명 규칙 + UTS 스펙 논의 | [team-mini_platform](https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1779271776370789?thread_ts=1776999890.346869) |
| 2026-05-27 | UTS design 마루상 확인 — impression/add/dismiss 로그 설계 | [team-mini_platform](https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1779790251822659) |
| 2026-06-04 | UI 공유 및 UX 피드백 — 풀스크린/하프모달 옵션, 툴팁 드롭·센터팝업 검토 | [C08DKSGGEES](https://group-workers-hub.slack.com/archives/C08DKSGGEES/p1780281258390809?thread_ts=1780281040.502219) |
| 2026-06-04 | 미니탭팀 일정 문의 (경진님) — 26.13.0 잠정 타겟 공유 | [pj-minipf_minitab](https://group-workers-hub.slack.com/archives/C08P8RNNJLE/p1780537504800939) |
| 2026-06-09 | MINI Tab Bi-weekly — 타겟 26.13.0 → 26.14.0 변경 확정 | — |
| 2026-06-09~11 | UI 타입 확정 (풀스크린 vs 센터팝업), 디자인 가이드 요청 | [C08DKSGGEES](https://group-workers-hub.slack.com/archives/C08DKSGGEES/p1780281040502219) |
| 2026-06-11 | 일본팀 공유 완료 — 특이사항 없음 | [C08DKSGGEES](https://group-workers-hub.slack.com/archives/C08DKSGGEES/p1781143518704159) |
