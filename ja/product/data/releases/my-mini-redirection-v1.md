<!-- auto-translated: 2026-06-30 -->

---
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

(분석 결과 기입 예정 / 分析結果記入予定)
