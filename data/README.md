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
├── releases/             ← 릴리즈별 상세 분석 MD / リリース別詳細分析MD
│   │                       ※ 원본: mini-pm-docs/팀공통/projects/done/ 에서 복사
│   │                       ※ 原本: mini-pm-docs/팀공통/projects/done/ からコピー
│   ├── featured-mini-v1.md
│   ├── history-expansion-ph1.md
│   └── ...
├── kpi/                  ← 데이터 분석을 위한 테이블 정보 / データ分析のためのテーブル情報
└── queries/              ← 데이터 분석 활용 정보 및 참고 쿼리 / データ分析活用情報および参考クエリ
```

## releases/ 파일 출처 / releases/ ファイルの出典

`releases/` 안의 MD 파일은 **`mini-pm-docs/팀공통/projects/done/`** 의 완료 프로젝트 파일을 원본으로 합니다.  
`releases/` 内のMDファイルは **`mini-pm-docs/팀공통/projects/done/`** の完了プロジェクトファイルを原本としています。

원본 파일을 그대로 복사하되, data 분석용 YAML 필드(`ctr`, `dau`, `sessionCnt` 등)와 분석 섹션이 추가된 형태입니다.  
原本ファイルをそのままコピーし、データ分析用YAMLフィールド（`ctr`、`dau`、`sessionCnt`など）と分析セクションを追加した形式です。

```
mini-pm-docs/팀공통/projects/done/
        │  (원본 / 原本)
        │  프로젝트 개요, 결과, wiki 링크 등
        │
        ▼  PM이 /data-release-add 커맨드로 복사
           PMが /data-release-add コマンドでコピー
        │
        ▼
mini-pf-commons/data/releases/[feature].md
        │  (원본 내용 + data 분석 필드 추가)
        │  (原本内容 + データ分析フィールド追加)
        │
        ▼  Data팀이 분석 수치 직접 입력
           DataチームがYAMLと分析セクションに数値を記入
        │
        ▼  PM이 /data-release-sync 커맨드 실행
           PMが /data-release-sync コマンドを実行
        │
        ▼
release-impact.json → MINI PF Dashboard 반영
                       MINI PF Dashboardに反映
```

> **원본 파일(`done/`)은 이 repo에서 수정하지 않습니다.**  
> Data팀의 분석 내용은 `releases/` 파일에만 추가합니다.  
> **原本ファイル（`done/`）はこのrepoでは変更しません。**  
> Dataチームの分析内容は `releases/` ファイルにのみ追加します。

## 담당 / 担当

| 담당 / 担当 | 내용 / 内容 |
|------|------|
| Data팀 / Dataチーム | `release-impact.json` — 릴리즈 효과 분석 결과 / リリース効果分析結果 |
| Data팀 / Dataチーム | `kpi/` — 데이터 분석을 위한 테이블 정보 / データ分析のためのテーブル情報 |
| Data팀 / Dataチーム | `queries/` — 데이터 분석 활용 정보 및 참고 쿼리 / データ分析活用情報および参考クエリ |
| 프로젝트 담당 PM | push 확인 후 dashboard 업데이트 요청 / push確認後にdashboard更新依頼 |

## 운영 Flow / 運用フロー

```
① 릴리즈 완료 / リリース完了
       ↓
② PM이 /data-release-add 실행
   PMが /data-release-add を実行
   → mini-pm-docs/팀공통/done/ 원본을 읽어
     releases/ 에 data 분석 필드가 추가된 MD 파일 생성
   → mini-pm-docs/팀공통/done/ の原本を読み取り
     releases/ にデータ分析フィールドを追加したMDファイルを生成
       ↓
③ Data팀이 releases/ 파일에 분석 수치 직접 입력 후 push (main)
   Dataチームが releases/ ファイルに分析数値を直接記入してpush (main)
   · YAML: ctr / dau / sessionCnt + releaseStatus → CLOSED
   · 본문: 효과 분석 / 분석 기준 / Data팀 메모 섹션
       ↓
④ PM이 push 확인 후 /data-release-sync 실행
   PMがpushを確認後、/data-release-sync を実行
   → releases/ MD 파싱 → release-impact.json 자동 갱신
   → dashboard build & 반영
   → releases/ MDをパース → release-impact.jsonを自動更新
   → dashboardをbuild & 反映
```

> 각자 담당 폴더는 본인이 직접 push합니다. PM merge 대기 없이 독립적으로 운영합니다.  
> 各自の担当フォルダは本人が直接pushします。PMのmerge待ちなく独立して運用します。

## Data팀 분석 추가 가이드 / Dataチーム 분석 追加ガイド

`releases/` 폴더 내 해당 항목 MD 파일을 열어 **2곳**에 분석 내용을 추가해주세요.  
`releases/` フォルダ内の該当項目MDファイルを開き、**2箇所**に分析内容を追加してください。

---

### 1. YAML — 메인 수치 3종 / メイン数値3種

파일 상단 YAML의 `release-impact` 영역에 아래 6개 필드를 채워주세요.  
ファイル上部 YAMLの `release-impact` エリアで以下の6フィールドを記入してください。

```yaml
ctr: "+1.2%"        # 수치 입력 / 数値を入力、해당없으면 "N/A" / 該当なしは "N/A"
ctrType: "positive" # positive / negative / none 중 선택 / から選択
dau: "+3.5%"
dauType: "positive"
sessionCnt: "-0.8%"
sessionType: "negative"
```

> 분석이 완료되면 `releaseStatus` 를 `RELEASED` → `CLOSED` 로 바꿔주세요.  
> 分析が完了したら `releaseStatus` を `RELEASED` → `CLOSED` に変更してください。

---

### 2. 본문 섹션 — 상세 분석 / 本文セクション — 詳細分析

파일 하단 `## 효과 분석` · `## 분석 기준` · `## Data팀 메모` 섹션을 채워주세요.  
ファイル下部の `## 효과 분석` · `## 분석 기준` · `## Dataチームメモ` セクションを記入してください。

```
## 효과 분석 / 効果分析

**판정 / 判定: Major Impact / Limited Impact / Needs Further Analysis**

| 지표 / 指標 | 수치 / 数値 |
|------|------|
| CTR | |
| DAU | |
| Session | |

## 분석 기준 / 分析基準

(분석 대상 기간, 비교 기준, 특이사항 / 分析対象期間、比較基準、特記事項)

## Data팀 메모 / Dataチームメモ

- 주요 지표 수치 및 해석 / 主要指標数値と解釈
- 분석 기준 및 특이사항 / 분析 기준 및 특이사항
- **결론 / 結論:** 한 줄 요약 / 一行要約
```

---

### 작성 완료 후 / 記入完了後

작성 완료 후 main 브랜치에 직접 push해주시면 됩니다 (PR 불필요).  
記入完了後、mainブランチに直接pushしてください（PR不要）。

기존에 wiki에 분석 결과가 올라와 있던 항목들은 이미 채워져 있습니다. 새로 완료되는 항목들만 채워주세요.  
既にwikiに分析結果が掲載されている項目は記入済みです。新たに完了した項目のみ記入してください。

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
