---
owner: bokyung-park
last_updated: 2026-07-15
# ── source (팀공통/done 원본 필드) ──────────────────────────────────
name: History Expansion (LIFF 5건 추가)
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
releaseAnalysisSummary: "Mini_History CTR 5.1%(-0.0%p), My MINI CTR 23.5%(-1.2%p), MINI AU 624.8K(-2.6%); LIFF 5종 비중 0.1%로 영향 제한, 서비스 추가만으로는 CTR 개선 한계 확인"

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

MY MINI 히스토리 커버리지 확대 — OA LIFF 3건(Phase 1)에 이어 추가 5건 배포  
MY MINI ヒストリーカバレッジ拡大 — OA LIFF 3件（Phase 1）に続き追加5件をデプロイ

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
신규 LIFF 5종 일평균 View 4.6K · Click 0.1K (전체 비중 0.1%) · 상위 지표 개선 미확인

## Data팀 메모 / Dataチームメモ

**판정: Limited Impact**

- My MINI History Session -1.0%, DAU -2.9% (유의미한 변화 없음)
- 신규 LIFF 5종 일평균 View 4.6K · Click 0.1K (전체 비중 0.1% 수준)
- Mini_History CTR 5.1% (-0.0%p), My MINI CTR 23.5% (-1.2%p), MINI AU 624.8K (-2.6%)
- CTR -0.0%p로 사실상 변화 없음
- 서비스 추가만으로는 My MINI CTR 개선에 한계 확인 → 노출 구조 및 클릭 유도 방식 개선이 필요
- **결론 / 結論:** 신규 LIFF 추가는 됐으나 전체 History 지표 개선으로 이어지지 않음。新規LIFFを追加したが、全体のHistoryの指標改善には繋がらなかった。

### 후속 결정 / 後続決定 (2026-05-13)

- 3rd Party LIFF 히스토리 제외 정책 공식 확정 (야마사키상 + 오카모토상 동의)  
  3rd Party LIFFのヒストリー除外ポリシーを正式確定（山崎さん + 岡本さん同意）
- 근거: CP 데이터 동의 미취득 / Apple 심사 리스크 / 트래픽 규모 미미 (View 30~50명/일, Click 5명 미만/일)
- 해당 5건 (LIFF #7/#12/#20/#21/#25) Feature Flag OFF 완료
