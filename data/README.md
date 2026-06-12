# data

MINI PF와 Data팀이 함께 MINI 서비스의 공식 분석 데이터를 축적하는 폴더입니다.  
MINI PFとDataチームが共同でMINIサービスの公式分析データを蓄積するフォルダです。

이를 기반으로 [MINI PF Dashboard](https://mini-pf-dashboard.website.line-apps-dev.com/#release-impact)를 함께 만들어나갑니다.  
これをもとに[MINI PF Dashboard](https://mini-pf-dashboard.website.line-apps-dev.com/#release-impact)を共同で構築していきます。

> **주의 / 注意:** Raw Data는 PIA/DD 이슈가 있으므로, **분석 결과 및 통계성 데이터만** 업로드합니다.  
> Raw DataはPIA/DDの問題があるため、**分析結果および統計データのみ**アップロードします。

## 구조 / 構造

```
data/
├── release-impact.json   ← 릴리즈별 효과 분석 수치 (자동 생성) / リリース別効果分析数値（自動生成）
├── releases/             ← 릴리즈별 상세 분석 MD (Data팀 작성) / リリース別詳細分析MD（Dataチーム記入）
│   ├── featured-mini-v1.md
│   ├── history-expansion-ph1.md
│   └── ...
├── kpi/                  ← 데이터 분석을 위한 테이블 정보 / データ分析のためのテーブル情報
└── queries/              ← 데이터 분석 활용 정보 및 참고 쿼리 / データ分析活用情報および参考クエリ
```

## 담당 / 担当

| 담당 / 担当 | 내용 / 内容 |
|------|------|
| Data팀 / Dataチーム | `release-impact.json` — 릴리즈 효과 분석 결과 / リリース効果分析結果 |
| Data팀 / Dataチーム | `kpi/` — 데이터 분석을 위한 테이블 정보 / データ分析のためのテーブル情報 |
| Data팀 / Dataチーム | `queries/` — 데이터 분석 활용 정보 및 참고 쿼리 / データ分析活用情報および参考クエリ |
| 프로젝트 담당 PM | push 확인 후 dashboard 업데이트 요청 / push確認後にdashboard更新依頼 |

## 운영 Flow / 運用フロー

```
Data팀 분석 완료 (→ wiki 업데이트, optional)
Dataチーム分析完了 (→ wiki更新, optional)
       ↓
Data팀이 담당 폴더에 직접 push (main)
Dataチームが担当フォルダに直接push (main)
       ↓
프로젝트 담당 PM이 push 확인
プロジェクト担当PMがpushを確認
       ↓
프로젝트 담당 PM이 Claude에게 요청 → pm2-dashboard 업데이트
プロジェクト担당PMがClaudeに依頼 → pm2-dashboard更新
```

> 각자 담당 폴더는 본인이 직접 push합니다. PM merge 대기 없이 독립적으로 운영합니다.  
> 各自の担当フォルダは本人が直接pushします。PMのmerge待ちなく独立して運用します。

## Data팀 메모 작성 가이드 / Dataチームメモ記入ガイド

`releases/` 폴더 내 해당 항목 MD 파일을 열어 **Data팀 메모** 섹션에 아래 내용을 채워주세요.  
`releases/` フォルダ内の該当項目MDファイルを開き、**Dataチームメモ** セクションに以下の内容を記入してください。

```
**판정: Major Impact / Limited Impact / Needs Further Analysis**

- 주요 지표 수치 (Session, DAU, CTR 등)
- 분석 기준 및 특이사항
- **결론:** 한 줄 요약
```

작성 완료 후 main 브랜치에 직접 push해주시면 됩니다 (PR 불필요).  
記入完了後、mainブランチに直接pushしてください（PR不要）。

기존에 wiki에 분석 결과가 올라와 있던 항목들은 이미 채워져 있습니다. 새로 완료되는 항목들만 채워주세요.  
wiki에 분석 결과가 있는 항목들 기준 기입. 新たに完了した項目のみ記入してください。

## release-impact.json 데이터 구조 / データ構造

| 필드 / フィールド | 설명 / 説明 |
|------|------|
| `version` | 배포 버전 / デプロイバージョン (예: v26.4.0) |
| `title` | 기능명 / 機能名 |
| `releaseDate` | 배포일 / デプロイ日 |
| `ctrDelta` | CTR 변화량 / CTR変化量 (예: +1.2%p) |
| `miniAuDelta` | MINI AU 변화량 / MINI AU変化量 |
| `dauDelta` | DAU 변화량 / DAU変化量 |
| `sessionDelta` | Session 변화량 / Session変化量 |
| `impact` | 판정 결과 / 判定結果 (Major Impact / Limited Impact / Needs Further Analysis / TBU / N/A) |
| `effectAnalysisUrl` | 효과 분석 Wiki 링크 / 効果分析Wikiリンク |
| `etc` | 분석 기준 영역 및 비고 / 分析基準領域および備考 |
