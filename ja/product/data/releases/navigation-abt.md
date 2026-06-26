<!-- auto-translated: 2026-06-24 -->

---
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
ctr: "-"
ctrType: "none"
dau: "+"
dauType: "positive"
sessionCnt: "-"
sessionType: "none"
releaseStatus: "CLOSED"
effectAnalysisUrl: ""
improvedCategory: ["MINI app"]
overview: "LIFF Browser 내비게이션 UI 개선"
overview_ja: "LIFF Browser ナビゲーション UI 改善"
overview_en: "LIFF Browser navigation UI improvement"
etc: "FFV(Full-Flex View) 기반 마련"
etc_ja: "FFV (Full-Flex View) 基盤整備"
etc_en: "FFV (Full-Flex View) foundation established"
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
| CTR | - |
| DAU | + |
| Session | - |

## 분석 기준 / 分析基準

FFV(Full-Flex View) 기반 마련 / FFV（Full-Flex View）基盤整備

## Data팀 메모 / Dataチームメモ

> 분석 완료 후 아래 항목을 채워주세요. / 分析完了後、以下の項目を記入してください。

- 주요 지표 수치 / 主要指標数値
- 분석 기준 및 특이사항 / 分析基準および特記事項
- **결론 / 結論:**