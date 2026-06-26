<!-- auto-translated: 2026-06-24 -->

---
# ── source (팀공통/done 원본 필드) ──────────────────────────────────
name: History Expansion (LIFF 5件追加)
status: RELEASE
target: "26.5.0"
startDate: "2026-03-01"
endDate: "2026-04-23"
pic: 김소정
domain: PLATFORM
category: mini-pf-api
expectedImpact: ""
wikiUrl: "https://wiki.workers-hub.com/display/CommunicationCompany/LINE+MINI+PF_MINI+Tab+History+Expansion+-+Specification"
releaseAnalysisUrl: "https://wiki.workers-hub.com/display/DataI/%5B2026-05%5D%5BApp+Update%5D+MINI+%7C+History+Expansion+in+My+MINI+Phase+2"
releaseAnalysisSummary: "Mini_History CTR 5.1%(-0.0%p), My MINI CTR 23.5%(-1.2%p), MINI AU 624.8K(-2.6%); LIFF 5種の比重0.1%で影響は限定的、サービス追加のみではCTR改善の限界を確認"

# ── release-impact (Data팀 작성 영역 / Dataチーム記入エリア) ────────
releaseVersion: "v26.5.0"
releaseMonth: "2026-05"
releaseCategory: "PLATFORM"
ctr: "-0.0%p"
ctrType: "none"
dau: "-2.9%"
dauType: "negative"
sessionCnt: "-1.0%"
sessionType: "negative"
releaseStatus: "CLOSED"
effectAnalysisUrl: "https://wiki.workers-hub.com/display/DataI/%5B2026-05%5D%5BApp+Update%5D+MINI+%7C+History+Expansion+in+My+MINI+Phase+2"
improvedCategory: []
overview: "My MINI History에 신규 LIFF 5종 추가"
overview_ja: "My MINI HistoryにLIFF 5種追加"
overview_en: "Added 5 new LIFF types to My MINI History"
etc: "신규 LIFF 5종 일평균 View 4.6K · Click 0.1K (전체 비중 0.1%) · 상위 지표 개선 미확인"
etc_ja: "新規LIFF 5種 日平均View 4.6K · Click 0.1K（全体比0.1%）· 上位指標の改善なし"
etc_en: "New LIFF 5 types daily avg View 4.6K · Click 0.1K (0.1% of total) · No uplift in top-level KPIs"
---

## 개요 / 概要

MY MINI 히스토리 커버리지 확대 — OA LIFF 3件（Phase 1）に続き追加5件をデプロイ

---

## 효과 분석 / 効果分析

**판정 / 判定: Limited Impact**

| 지표 / 指標 | 수치 / 数値 |
|------|------|
| CTR | -0.0%p |
| DAU | -2.9% |
| Session | -1.0% |

## 분석 기준 / 分析基準

JP / Android only · Before 2026-04-02~04-21 → After 2026-04-23~05-12  
新規LIFF 5種 日平均View 4.6K · Click 0.1K（全体比0.1%）· 上位指標の改善なし

## Data팀 메모 / Dataチームメモ

**判定: Limited Impact**

- My MINI History Session -1.0%, DAU -2.9% (有意な変化なし)
- 新規LIFF 5種 日平均View 4.6K · Click 0.1K（全体比0.1% 程度）
- Mini_History CTR 5.1% (-0.0%p), My MINI CTR 23.5% (-1.2%p), MINI AU 624.8K (-2.6%)
- CTR -0.0%p で実質的な変化なし
- サービス追加のみではMy MINI CTR改善に限界確認 → 表示構造及びクリック誘導方式の改善が必要
- **結論 / 結論:** 新規LIFFを追加したが、全体のHistoryの指標改善には繋がらなかった。

### 후속 결정 / 後続決定 (2026-05-13)

- 3rd Party LIFFのヒストリー除外ポリシーを正式確定（山崎さん + 岡本さん同意）
- 根拠: CPデータ同意未取得 / Apple審査リスク / トラフィック規模微小 (View 30~50人/日, Click 5人未満/日)
- 該当5件 (LIFF #7/#12/#20/#21/#25) Feature Flag OFF 完了