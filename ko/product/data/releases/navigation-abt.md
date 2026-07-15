---
owner: kyungmin-chune
last_updated: 2026-07-15
# ── source (팀공통/done 원본 필드) ──────────────────────────────────
name: "Navigation ABT Implementation"
status: RELEASE
target: "26.7.0"
startDate: "2026-04-07"
endDate: "2026-05-26"
pic: 김소정
domain: UX
category: mini-app-browser
expectedImpact: "Nav Bar ABT → Full-Flex / Family Service 확장"
wikiUrl: "https://wiki.workers-hub.com/display/CommunicationCompany/LINE+MINI+PF+-+Navigation+ABT+Implementation"
releaseAnalysisUrl: ""
releaseAnalysisSummary: "Navigation Bar ABT 업데이트 결과에 따라 Full-Flex View, Family Service 확대 적용으로 UI 일관성 확보, FFV (Full-Flex View) 프로젝트 수행 기반 마련"

# ── release-impact (Data팀 작성 영역 / Dataチーム記入エリア) ────────
releaseVersion: "v26.7.0"
releaseMonth: "2026-05"
releaseCategory: "UX"
ctr: "0.01%"
ctrType: "positive"
dau: "-3.33%"
dauType: "negative"
sessionCnt: "-1.57%"
sessionType: "negative"
releaseStatus: "CLOSED"
effectAnalysisUrl: ""
improvedCategory: ["MINI app"]
overview: "LIFF Browser 내비게이션 UI 개선"
overview_ja: "LIFF Browser ナビゲーション UI 改善"
overview_en: "LIFF Browser navigation UI improvement"
etc: 'FFV(Full-Flex View) 기반 마련 / 26.7.0 비중 79%(5/27 기준) 확보 / Needs Further Analysis / "Session/User"는 지역별로 상이한 추이를 보여 유의미한 변화로 해석하기 어려움(JP +2.17%, TW +4.04%, TH -1.38%, Others -6.99%) / See More CTR 0.01%'
etc_ja: "FFV (Full-Flex View) 基盤整備 / 26.7.0比率79%(5/27時点)確保 /  Needs Further Analysis / 「Session/User」は地域ごとに異なる傾向を示しており、有意な変化と解釈することは困難（JP +2.17%、TW +4.04%、TH -1.38%、Others -6.99%） / See More CTR 0.01%"
etc_en: 'FFV (Full-Flex View) foundation established / 26.7.0 adoption reached 79% (as of May 27) /  Needs Further Analysis / "Session/User" showed different trends across regions, making it difficult to conclude a meaningful impact (JP +2.17%, TW +4.04%, TH -1.38%, Others -6.99%). / See More CTR 0.01%'
---

## 개요 / 概要

- **배경 / 背景**: Navigation A/B Test 중간 분석에서 T1 그룹이 Close/Minimize 역할 분리를 더 명확히 인지하는 패턴 확인  
  Navigation A/BテストのT1グループがClose/Minimizeの役割をより明確に認識するパターンを確認
- **솔루션 / ソリューション**: T1 승자안을 전체 사용자 기준 navigation 구조로 적용, Full-Flex View / Family Service까지 확장  
  T1勝利案を全ユーザー基準のnavigation構造として適用、Full-Flex View / Family Serviceまで拡大

## 주요 변경 / 主な変更

- T1 기준 Header: `Back + See More + Close` / Swipe Down: `Minimize`
- Full-Flex View 및 Family Service에 동일 정책 확장 적용
- ABT 실험용 ESC 제어 코드 및 C/T2 전용 코드 제거 (v26.7.0)

---

## 효과 분석 / 効果分析

**판정 / 判定: TBU**

| 지표 / 指標 | 수치 / 数値 |
|------|------|
| CTR | 0.01% |
| DAU | -3.33% |
| Session | -1.57% |

## 분석 기준 / 分析基準

FFV(Full-Flex View) 기반 마련 / FFV（Full-Flex View）基盤整備
**분석 기간 / 分析期間**: Before release: 4/29-5/12, After release: 5/27-6/9
- 릴리즈 이전 Full-Flex는 Family Service에 해당하는 JP 3개 앱에만 적용되어 있었으므로, Family Service와 기존 Full-Flex 적용 앱을 구분하지 않고 함께 분석
- リリース前のFull-FlexはFamily Serviceに該当するJPの3アプリにのみ適用されていたため、Family Serviceと既存Full-Flex適用アプリを区別せず分析

## Data팀 메모 / Dataチームメモ

> 분석 완료 후 아래 항목을 채워주세요. / 分析完了後、以下の項目を記入してください。

## Data팀 메모 / Dataチームメモ

- **주요 지표 수치 / 主要指標数値**
	- Session/User: JP 2.17%, TW 4.04%, TH -1.38%, Others -6.99%
		- 14일 평균 Session/User를 비교한 결과, JP(+2.17%)와 TW(+4.04%)에서는 소폭 증가한 반면 TH(-1.38%)와 Others(-6.99%)에서는 감소하였다. 지역별로 일관된 증가 추세가 확인되지 않아 네비게이션 바 변경이 Session 증가에 유의미한 영향을 미쳤다고 보기에는 어려웠다.
	-  Header CTR
		- Header Close CTR: JP +2.79%p, TW -1.07%p, TH -0.10%p
		- Header See More CTR: JP 0.01%, TW 0.19%, TH 0.01%
		- Close CTR은 All 기준 46.94%→53.78%로 증가하였으나, 지역별로는 JP(+2.79%p), TW(-1.07%p), TH(-0.10%p)로 일관된 추이가 확인되지 않았다. 또한 기존 Multi-tab 이용 로그가 없어 See More와 직접 비교는 어려우며, 신규 See More CTR은 All 기준 0.01%(JP 0.01%, TW 0.19%, TH 0.01%) 수준으로 확인되었다. 따라서 네비게이션 바 변경에 따른 Header 이용 패턴의 유의미한 변화는 확인하기 어려웠다.

- **분석 기준 및 특이사항 / 分析基準および特記事項**
	- 릴리즈 이전 Full-Flex는 Family Service에 해당하는 JP 3개 앱에만 적용되어 있었으므로, Family Service와 기존 Full-Flex 적용 앱을 구분하지 않고 함께 분석하였다.
	- リリース前のFull-FlexはFamily Serviceに該当するJPの3アプリにのみ適用されていたため、Family Serviceと既存Full-Flex適用アプリを区別せずに分析した。
	  - 네비게이션 변경 전후 Session/User 및 Header 이용 패턴을 비교하였으나, 브라우저 UI 변경이 이후 Session 증가에 미친 영향을 직접적으로 확인하기에는 한계가 있다.
	- ブラウザUI変更前後のSession/UserおよびHeader利用パターンを比較したが、ブラウザUI変更がその後のSession増加に与えた影響を直接確認するには限界があるため、前後比較を中心に確認した。
 
- **결론 / 結論:**
	- 이번 변경은 Navigation UI를 Full-Flex View 및 Family Service로 확장하여 UI 일관성을 확보하기 위한 릴리즈로, Header 이용 패턴 및 Session/User에 유의미한 변화는 확인되지 않았다.