---
owner: bokyung-park
last_updated: 2026-07-15
# ── source (팀공통/done 원본 필드) ──────────────────────────────────
name: "MY MINI Redirection v1 — 마지막 조회 페이지 복원"
status: RELEASE
target: "26.9.0"
startDate: "2026-04-01"
endDate: "2026-07-21"
pic: 박보경
domain: PLATFORM
category: mini-pf-api
expectedImpact: "mini_app_click_session +31K/day (Moderate) ~ +72K/day (Optimistic)"
wikiUrl: "https://wiki.workers-hub.com/pages/viewpage.action?pageId=3365002101"
releaseAnalysisUrl: ""
releaseAnalysisSummary: ""

# ── release-impact (Data팀 작성 영역 / Dataチーム記入エリア) ────────
releaseVersion: "v26.9.0"
releaseMonth: "2026-06"
releaseCategory: "PLATFORM"
ctr: ""
ctrType: ""
dau: ""
dauType: ""
sessionCnt: ""
sessionType: ""
releaseStatus: "OPEN"
effectAnalysisUrl: ""
improvedCategory: ["MINI Tab/My MINI/History"]
overview: "MINI Tab History 재진입 시 마지막 조회 페이지 복원 (세션 살아있는 경우)"
overview_ja: "MINI Tab Historyから再入場時、最後に閲覧したページを復元（セッション有効時）"
overview_en: "Restore last viewed page when re-entering MINI app from History (if session is alive)"
etc: ""
etc_ja: ""
etc_en: ""
---

## 개요 / 概要

- **솔루션 / ソリューション**: MINI Tab History에서 미니앱 재진입 시, 세션이 살아있는 경우 Top Page 대신 마지막 조회 페이지로 복원  
  MINI Tab Historyからミニアプリに再入場した際、セッションが有効な場合はTop Pageではなく最後に閲覧したページを復元

- **구현 방식 / 実装方式**: MINI PF BE가 History API 응답에 `liff.preferCachedInstance=true` 파라미터 주입 → LIFF Browser가 활성 WebView Instance 감지 후 복원  
  MINI PF BEがHistory APIレスポンスに`liff.preferCachedInstance=true`パラメータを注入 → LIFF Browserが有効なWebView Instanceを検出して復元

- **Known Limitation**: 캐시 복원 시 이력 순위 미갱신 (v26.11.0에서 대응 예정)  
  キャッシュ復元時に履歴順位が更新されない（v26.11.0で対応予定）

---

## 효과 분석 요청 / 効果分析依頼

- 분석 기준 지표: `mini_app_click_session`, `mini_tab_session`
- 릴리즈 시점: 2026-06 (v26.9.0)
- 분석 대상 기간: 릴리즈 후 2~4주
- 참고 예상 수치 (릴리즈 전 추정):
  - `mini_app_click_session`: Moderate +31,758/day, Optimistic +72,590/day
  - `mini_tab_session`: Moderate +246,766/day, Optimistic +616,916/day

## Data팀 메모 / Dataチームメモ

> **[PM 퀵 확인 — 2026-06-30]** 정식 분석 전 사전 데이터 확인 메모. 요일 보정 없는 단순 전후 비교이므로 참고용.

### 데이터 소스 확인

- **MINI App Session (history 경유)**: `line_minitab_pro.mini_session_from_minitab` (`utm_content = 'app-suggestions_history'`)
- **Click (1-depth / 2-depth)**: `line_minitab.uts_line_minitab_v2` (`event_category = 'my_mini'` / `'my_mini_seemore'`)

### 26.9.0 배포 현황

| 시점 | 26.9.0 비중 |
|---|---|
| ~6/15 | ~0% (Pre) |
| 6/16~6/22 | 1~20% (전환 구간) |
| 6/23~ | 44%→95% (Post) |

### 수치 현황 (단순 전후 평균)

| 지표 | Pre (6/1~6/15) | Post (6/23~6/28) | 변화 |
|---|---|---|---|
| session_history (일평균) | **613K** | **594K** | -3% |
| click_1depth (일평균) | **1,048K** | **1,124K** | +7% |
| click_2depth (일평균) | **327K** | **353K** | +8% |

### 현재 판단

- Post 구간이 **6일**밖에 없고 요일 보정 미적용 → 효과 판단 이름
- Expected: Moderate +31K/day → **아직 수치상 명확한 uplift 미확인**
- **7월 초 데이터 축적 후 (2주 이상) 정식 전후 비교 분석 예정**
