---
owner: bokyung-park
last_updated: 2026-07-15
# ── source (팀공통/done 원본 필드) ──────────────────────────────────
name: "Ranking Tab_Expanding MINI Apps"
status: RELEASE
target: "26.5.0"
startDate: "2026-03-01"
endDate: "2026-04-07"
pic: 박보경
domain: PLATFORM
category: mini-pf-api
expectedImpact: "Ranking Tab 노출 MINI App 수 20개 → 50개로 확장 (데이터 관점 유의미한 개선 신호 미확인)"
expectedImpact_ja: "ランキングタブ表示MINIアプリ数を20個→50個に拡張（データ上の有意な改善シグナルは未確認）"
expectedImpact_en: "Expanded Ranking Tab MINI Apps from 20 to 50 (no significant data improvement signal confirmed)"
wikiUrl: "https://wiki.workers-hub.com/pages/viewpage.action?pageId=3973887924"
releaseAnalysisUrl: "https://wiki.workers-hub.com/display/CommunicationCompany/4.+FY26+Completed+Projects"
releaseAnalysisSummary: "Trending Now CTR +7.67% / 유의미한 DAU 개선 신호 미확인, CLOSED"

# ── release-impact (Data팀 작성 영역 / Dataチーム記入エリア) ────────
releaseVersion: "v26.5.0"
releaseMonth: "2026-04"
releaseCategory: "PLATFORM"
ctr: "+0.12%p"
ctrType: "positive"
dau: "-9.05%"
dauType: "negative"
sessionCnt: "-0.40%"
sessionType: "negative"
releaseStatus: "CLOSED"
effectAnalysisUrl: ""
improvedCategory: []
overview: "랭킹 탭 노출 아이템 20→50개 확장"
overview_ja: "ランキングタブ表示アイテム 20→50個に拡張"
overview_en: "Ranking tab items expanded from 20 to 50"
etc: "4/18~5/1 기준 (26.5.0 비중 충분 확보 후) / Needs Further Analysis / Ranking Tab 비중 1.37% (+0.70%p) / 미니탭 전체 감소 영향으로 절대 수치 제한적"
etc_ja: "4/18〜5/1基準（26.5.0比率十分確保後）/ Needs Further Analysis / Ranking Tab比率1.37%（+0.70%p）/ ミニタブ全体の減少影響により絶対数値は限定的"
etc_en: "Based on 4/18–5/1 (after 26.5.0 sufficiently deployed) / Needs Further Analysis / Ranking Tab share 1.37% (+0.70%p) / absolute impact limited due to overall Mini Tab decline"
---

## 개요 / 概要

- **문제점 / 問題点**: Trending Now Module의 Ranking Tab에 최대 20개까지만 노출되어 DAU가 높은 MINI App 확인이 제한적  
  Trending Now ModuleのRanking Tabに最大20個までしか表示されず、DAUが高いMINI Appの確認が制限的
- **솔루션 / ソリューション**: 노출되는 MINI App 수를 최대 50개로 확장 / 表示するMINI App数を最大50個に拡張

## 결과 / 結果

- 4/18~5/1 기준 (26.5.0 80%+ 도달 이후 재분석)
- Ranking Tab CTR +0.12%p (유의미한 개선으로 보기 어려움)
- Ranking Tab 비중 1.37% (+0.70%p): MINI Tab 전반적 감소 속에서 상대적으로 낮은 감소
- 데이터 관점의 유의미한 개선 신호 미확인 / データ上の有意な改善シグナルは未確認

---

## 효과 분석 / 効果分析

**판정 / 判定: Needs Further Analysis**

| 지표 / 指標 | 수치 / 数値 |
|------|------|
| CTR | +0.12%p |
| DAU | -9.05% |
| Session | -0.40% |

## 분석 기준 / 分析基準

**분석 기간**: 4/18~5/1 (26.5.0 비중 충분 확보 이후)  
**분析期間**: 4/18〜5/1（26.5.0比率十分確保後）

- 초기 롤아웃 느림: 4/14 기준 26.5.0 비중 약 14%에 불과  
  初期ロールアウトが遅く、4/14時点での26.5.0比率は約14%のみ
- 4/18 이후 80%+ 도달 → 해당 구간 기준으로 재분석  
  4/18以降80%+到達 → この期間を基準に再分析
- MINI Tab 전반적 트래픽 감소 영향 병행 관측  
  MINIタブ全体のトラフィック減少傾向と並行観測

## Data팀 메모 / Dataチームメモ

- **Ranking Tab 비중**: 1.37% (+0.70%p) — MINI Tab 전체가 감소하는 가운데 Ranking Tab의 절대적 감소 폭은 상대적으로 작았음  
  Ranking Tab比率 1.37%（+0.70%p）— MINIタブ全体が減少する中、Ranking Tabの絶対的な減少幅は相対的に小さかった
- **CTR +0.12%p**: 유의미한 수준의 개선으로 보기 어려움  
  CTR +0.12%p：有意な改善水準とは言えない
- **결론 / 結論**: Needs Further Analysis — 전반적 트래픽 감소 영향으로 기능 효과 단독 측정 어려움  
  Needs Further Analysis — 全体的なトラフィック減少の影響で機能効果の単独測定は困難
