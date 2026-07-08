---
# ── source (팀공통/done 원본 필드) ──────────────────────────────────
name: MINI AOA Update
status: RELEASE
target: "26.7.0"
startDate: "2026-05-06"
endDate: "2026-05-13"
pic: 박보경
domain: PLATFORM
category: mini-pf-api
expectedImpact: "AOA를 통한 MINI Tab 진입 +11K, CTR 10% 달성"
wikiUrl: "https://wiki.workers-hub.com/pages/viewpage.action?spaceKey=CommunicationCompany&title=MINI+AOA+Landing+URL"
jira: "https://jira.workers-hub.com/browse/LINEPLAN-82667"
releaseDate: "2026-05-13"

# ── release-impact (Data팀 작성 영역 / Dataチーム記入エリア) ────────
releaseVersion: "v26.7.0"
releaseMonth: "2026-05"
releaseCategory: "PLATFORM"
ctr: "-0.30%p"
ctrType: "negative"
dau: "-"
dauType: "none"
sessionCnt: "-"
sessionType: "none"
releaseStatus: "RELEASED"
effectAnalysisUrl: ""
overview: "AOA 알림을 통한 MINI Tab 진입 유도 및 CTR 개선"
overview_ja: "AOA通知によるMINI Tab誘導およびCTR改善"
overview_en: "Drive MINI Tab entry via AOA notification and improve CTR"
etc: "CTR Button 1(MINI Tab) :  0.98% → 0.77%, Button 2(LINE MINI OA) :  0.43% → 0.36%, Button 3 (MINI User Guide by MKT team) :  0.45% → 0.43% / MINI Tab 유입 중 AOA를 통한 유입 비중은 약 0.015%~0.03% / Limited Impact"
etc_ja: "CTR Button 1(MINI Tab) :  0.98% → 0.77%, Button 2(LINE MINI OA) :  0.43% → 0.36%, Button 3 (MINI User Guide by MKT team) :  0.45% → 0.43% / MINI Tab流入に占めるAOA経由の流入比率は約0.015%〜0.03%である / Limited Impact"
etc_en: "CTR Button 1(MINI Tab) :  0.98% → 0.77%, Button 2(LINE MINI OA) :  0.43% → 0.36%, Button 3 (MINI User Guide by MKT team) :  0.45% → 0.43% / The share of AOA-driven traffic within MINI Tab is appx. 0.015%–0.03% / Limited Impact"
---
<!-- auto-translated: 2026-06-26 -->


## 概要 / 개요

- **目的 / 목적**: AOA通知によるMINI Tab誘導およびCTR改善  
  AOA 알림을 통한 MINI Tab 진입 유도 및 CTR 개선
- **Expected Impact**: AOA経由でのMINI Tab流入ユーザー +11K / CTR 10%達成

## 主な内容 / 주요 내용

- AOA Rich Menu Button A（1番）のランディングURLをMINI Tabに設定
- LINE < 26.2.0: MINI タブへの正常遷移不可（Known Issue、ユニーク基準 約550人/日の影響と推定）
- LINE >= 26.2.0: MINI タブ正常表示
- 2026-05-13 10:00 新Rich Menuデザインおよびランディング URL更新完了

---

## 効果分析 / 효과 분석

**判定 / 판정: TBU**

| 指標 / 지표 | 数値 / 수치 |
|------|------|
| CTR | -0.30%p |
| DAU | - |
| Session | - |

## 分析基準 / 분석 기준

**分析期間**: Before release: 4/29-5/12, After release: 5/14-5/27
**분석 기간**: Before release: 4/29-5/12, After release: 5/14-5/27

- MINI Appセッションへの影響把握が困難
- ランディングページ変更により同条件での比較が困難なため、MINI Tab流入数および流入比率で代替分析
- 랜딩 페이지 변경으로 동일 조건 비교가 어려워, MINI Tab 유입 수 및 유입 비중으로 대체 분석
- PVはgnb_tab、app_resume、otherを含めて集計 (minitab uts)
- PV는 gnb_tab, app_resume, other를 모두 포함하여 집계 (minitab uts)
- 実際の流入経路はweb_linkを基準に判別
- 실제 유입 경로는 web_link 기준으로 구분

## Dataチームメモ / Data팀 메모

- **MINI Tab セッション影響**: AOA経由流入比率は約0.015%〜0.03%と非常に限定的  
  MINI Tab 세션 영향: AOA 유입 비중은 약 0.015%~0.03% 수준으로 매우 제한적
- **MINI App セッション影響**: AOA経由流入比率は約0.015%〜0.03%にとどまっており、MINI App全体セッションへの影響は限定的と判断  
  MINI App 세션 영향: AOA 유입 비중이 약 0.015%~0.03% 수준에 불과하여, 전체 MINI App 세션에 미치는 영향은 제한적일 것으로 판단
- **CTR**: 絶対的な減少幅は-0.30%pで大きくないものの、相対的には約16%の減少を確認、Button 1〜3すべてでCTR低下傾向が見られ、Button 1で最も大きな減少幅を確認  
  CTR: 절대적 감소폭은 -0.30%p로 크지 않으나, 상대적으로는 약 16% 감소 확인, Button 1~3 모두 감소 경향을 보였으며, Button 1에서 가장 큰 감소폭 확인
- **結論 / 결론**: Limited Impact — AOA経由流入規模が非常に小さく、MINI Appセッションへの影響は限定的  
  Limited Impact — AOA 유입 규모가 매우 작아 MINI App 세션에 대한 영향은 제한적
- **追加検討 / 추가 검토**: CTR低下の要因特定は困難だが、改善余地は存在する  
  CTR 하락 원인 특정은 어려우나, 추가 개선 여지가 존재
