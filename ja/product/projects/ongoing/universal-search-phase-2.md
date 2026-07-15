<!-- auto-translated: 2026-07-15 -->
---
name: "Universal Search (Phase 2)"
status: "IN PROGRESS"
target: "TBD"
startDate: "2026-04-28"
endDate: "2026-07-07"
pic: "김소정"
domain: "PLATFORM"
expectedImpact: "SLM依存の縮小とMINI APIベースの検索・推薦運営の一元化、並び替え・メタデータ改善によるMINI探索効率・流入強化"
wikiUrl: "https://wiki.workers-hub.com/pages/viewpage.action?pageId=4062650936"
milestones:
  devStart: ""
  devEnd: ""
  qaStart: ""
  qaEnd: ""
owner: Jean.sjkim
last_updated: 2026-07-15
---

# Universal Search (Phase 2) Spec & Status

- Local alias: `Universal Search (Phase 2)`
- Year: `2026`
- PIC: `김소정`
- Document Category: `企画仕様 / 状態追跡 / 履歴基準文書`
- Target Reader: `企画 / 開発 / QA / 検索運営`
- Primary Source: `MINI PF - Universal Search (Phase2)_MINI Search Enhancement` (`pageId=4062650936`, `v44`)
- Related Docs: `Universal Search Phase1 analysis wiki`, `0527 Universal Search`, `MINI x Universal Search (Phase 2)_Sync_Up_Meeting Note_260608`, `MINI Cross-functional - FY26 1H MINI Tab Action Item Progress`, `LINEPLAN-82463`, `MINIPF-103`, `Slack thread C08P98ADE8Y / 1782107057.023599`
- Status Supplements: [ongoing.md](/Users/user/aiwork/md/me/ongoing.md), `Slack thread C08P98ADE8Y / 1779770757.653439`, `Slack thread C08P98ADE8Y / 1782107057.023599`, `last-week wrap-up files` (`2026-06-22 ~ 2026-06-23`)
- Source Updated At: `2026-06-29確認基準v44、visible HistoryはBlue0622 scope維持、Search PM / DEV回答待ち維持`
- スキル実行日: `260629`

## スキル実行時の更新1行要約

- `v44基準Phase 2はUniversal SearchとMINI Tab検索を一緒に適用する方向を維持、target versionはTBD維持、Entry Page推薦MINI App UIを開発する場合はUniversal Search UTSサポートが必要`

## 一目でわかる

| 項目 | 内容 |
| --- | --- |
| 企画書ステータス | `GreyPLAN` |
| 状態現況 | `IN PROGRESS`、`Phase 2 scope再整理中`、`Universal SearchとMINI Tab検索を一緒に適用する方向で再整理`、`Search PM/DEV意見待ち` |
| ターゲットバージョン | `TBD` |
| ターゲットスケジュールメモ | `Phase 1.5事前準備作業Dev ~ 2026-05-01`、`Phase 2 TBD`、`2026-06-16週次会議でSearch PM / DEVとMINI PF PM / DEV Phase 2認識整合予定` |
| 関連チケット | `LINEPLAN-82463`、`MINIPF-103` |
| 関連承認/チェック | `LY PIA API DONE`、`IU External Use DONE`、`Solution DONE`、`UTS / UTM DD Review必要`、`Accessibility TBD`、`Release Checklist未記載` |
| 核心変化軸 | `Blue0622 scope統合`、`Universal Search + MINI Tab検索同時適用`、`MINI API転換`、`検索結果並べ替え基準`、`推薦MINI App表示`、`検索クリックデータベースの機会`、`メタデータ表示`、`ハイライト除外`、`Entry Page推薦MINI App UI開発時UTSサポート必要`、`Search PM/DEV scopeおよびfeasibility回答tracking` |

## 文書目的

- Universal Search Phase 2の最新検索仕様と状態を素早く確認するための基準文書
- Universal SearchとMINI Tab検索を一緒に適用する最新scope、適用画面、未確定項目を追跡するための参照文書

## この文書ですぐ答えられる質問

- Universal SearchとMINI Tab検索を一緒に適用する最新scopeとは何か
- MINI API転換後に検索結果ソースと並べ替え基準がどう変わるか
- Universal SearchとMINI Tab検索で推薦MINIとメタデータがどのように提案されたか
- UTM / UTSでどのイベントと流入経路を測定する必要があるか
- まだ確定していないtarget version、XLT、log source、API wikiとは何か

## 適用範囲 / 非対象

- 適用範囲: Universal SearchとMINI Tab検索をともにMINI APIベース検索構造に転換
- 適用範囲: `JP + target version以上`のMINI検索結果API転換、検索結果並べ替え変更、Universal Search / MINI Tab流入UTM定義
- 適用範囲: 検索前推薦MINI App情報表示、検索結果並べ替え、Category、Description、Text Badge表示
- 条件付き適用範囲: `推薦MINI APP情報表示: Entry Page - MINI Tabからの検索Only`を開発する場合はUniversal Search UTSサポートが必要
- 条件付き非対象範囲: 上記Entry Page UIを開発しない場合は該当UTS業務依頼scopeアウト予定
- 非対象範囲: `HomeTab UTM`、`SLM固定UTM`、`HomeTab entry区分`の議論はUniversal Searchと関連するが소정님担当プロジェクトとして分類しない
- 後続検討範囲: Phase 3の個人化推薦、ユーザーコンテキスト反映、検索範囲拡張、メタデータ活用高度化
- 未確定範囲: target version、API wiki、推薦MINI log source、Click / Impression UTS source、一部XLTと省略基準

## 状態現況

- Wiki文書ステータス `GreyPLAN`
- `ongoing.md`基準 現在project status `IN PROGRESS`、target `TBD`、schedule `Phase 1.5 Dev ~ 2026-05-01 / Phase 2 TBD`
- Wiki `v37`基準 `2026-06-11` HistoryにSearch PM議論ベースのPhase 2分離内容追加
- Wiki `v44`基準 `Blue0622 Updated`でUniversal SearchとMINI Tab検索を一緒に適用する方向維持
- Wiki `v44`基準 推薦MINI App表示根拠としてMINI Tab内Search クリックデータ維持
- `LY PIA`、`IU External Use`、`Solution`はWiki基準 `DONE`
- `2026-06-11`のAPI / UI施策分離案は最新source of truthではなく過去履歴として維持
- `Blue0622 Updated`基準 Phase 2はUniversal SearchとMINI Tab検索を一緒に適用する方向で整理
- Title Matchハイライトは現在scopeから除外された状態
- `Release Checklist`はまだ未記載状態
- `2026-06-22`新規Slack threadでSearch PM / DEVにPhase 2方向、適用ソリューション範囲、開発検討項目の意見を依頼
- 該当threadはSearch PM / DEV回答trackingの対象であり、現在は`let-me-check`と確認reactionのみで具体的な回答はまだない
- 回答受信後にscope合意、API下位バージョン一元化、UTM Parameter所有範囲、Entry Page推薦MINI App表示feasibilityをそれぞれ分けて反映が必要

## 背景

- Universal Search Phase 1分析結果、MINIをより前面に表示するだけでは全体検索成果改善に限界があることを確認
- Search/SLM中心の構造ではMINI要件を柔軟に反映しにくく、検索結果情報と推薦運営をMINI観点から調整しにくい状態
- MINI Tab推薦とUniversal Search検索結果が互いに異なるデータ・運営基準で動いているとdiscovery体験が分断される問題がある
- Metadata Survey基準、アプリ名称とアイコンだけの場合よりDescription / Badge等の情報があるほうがMINI Appクリック意向が上昇
- Search PM議論後 `2026-06-11`にはAPI構造転換とUI表示改善を分離する案が提案されたが、`Blue0622 Updated`基準でUniversal SearchとMINI Tab検索を一緒に適用する方向で再整理

## 問題点

### 1. 既存検索結果運営構造の限界

- SLM中心の構造のためMINI要件を反映する際にMINI PFとUniversal Search両側の作業が必要
- 検索結果表示情報、推薦結果、並べ替え基準をMINIが直接調整しにくい構造
- 最新順中心の結果のためユーザーが実際によく使うMINIを素早く見つけにくい構造

### 2. MINI検索結果の理解度不足

- 検索結果にCategory、Description、Text Badge等の判断情報が不足している状態
- ユーザーがその結果がなぜ表示されているのかすぐ理解しにくい構造
- 推薦MINI Appが検索進入前の探索行動を十分に引き出せていない状態

### 3. 測定基準未定

- 推薦MINI AppのClick / Impression sourceがまだ`TBD`
- UTS Log Designがまだ`TBD`
- 実際の流入検索語を収集・伝達できるか確認が必要

## 目標

- Search/SLM依存度を下げてMINI APIベース検索構造に転換
- 利用ユーザー数が多いMINI Appをより素早く見つけられるよう検索結果並べ替え基準を変更
- Universal SearchとMINI Tab検索で推薦MINI App情報を表示して新規MINI発見の機会を拡大
- Universal SearchとMINI Tab検索結果でCategory、Description、Text Badgeを表示して検索結果選択の根拠を補強
- Title Matchハイライトは現在scopeから除外し、推薦MINI Appとメタデータ表示中心で検索結果選択の根拠を補強
- Universal Search / MINI Tab流入と条件付き推薦領域のクリック・表示を測定できるUTM / UTSの基盤整備

## KPI / Expected Impact

| 指標 | 仮説 / 目標 | 目標値 / 基準値 |
| --- | --- | --- |
| `MINI Search Click UU` | MINI APIベース転換と並べ替え改善により検索を通じたMINI流入貢献度を拡大 | `Search MINI inflow ratio + N%`、`TBD` |
| `MINI検索結果CTR` | 利用ユーザー数ベースの並べ替えにより上位結果クリック率が上昇 | `CTR +5%`、`Top Result CTR + N%`、データ分析可否の協議が必要 |
| `推薦MINI App CTR` | 推薦MINI App表示で新規MINI発見の機会を拡大 | `推薦MINI App CTR N%`、`MINI App Session + N%`、`TBD` |

### 現在企画書上のデータ根拠

| 根拠データ | 現在の数値 / 状態 | 解釈 |
| --- | --- | --- |
| 最近のMINI検索語クリック | `Chat tab日平均1,950名`、`Home tab日平均982名` | 検索進入規模に対して推薦MINIまたは最近のMINI検索語を選択する行動は限定的 |
| 最近のMINI検索語CTR | `Chat tab 0.03%`、`Home tab 0.1%` | 単純な表示や固定推薦だけではユーザーの選択を十分に引き出しにくい状態 |
| MINI検索結果クリックユーザー | 日平均`4,137名`、`Chat tab 2,786名`、`Home tab 1,351名` | 検索結果ページ進入後に結果を選択する行動が存在するため、結果情報と並べ替え改善の検証対象が存在 |
| MINI検索結果CTR | `Chat tab 10.8%`、`Home tab 7.9%` | 結果情報と並べ替え改善の効果を見ることができる基準値 |
| MINI Tab Searchクリック | 26.05月累計`1.3M`（`1,347,965`） | MINI Tab内でSearchはFeatured MINI `1.5M`、Trending Now `1.3M`と同規模の大きな接点であり、推薦MINI App表示の機会が存在 |
| MINI Tab主要モジュールクリック | `MyMINI 90.5M`、`Featured MINI 1.5M`、`Search 1.3M`、`Trending Now 1.3M`、`BannerCarouselTop 1.1M`、`Game 0.8M`、`Ongoing Campaign 0.2M` | AI抽出ベースの数値のため絶対値より傾向参考、Search領域の利用規模が大きいことの根拠 |
| Metadata Survey | クリック意向`28.2% -> 60.4%`、`+32.2%p`、回答者`149名` | Description / Badge等の説明情報がアプリ理解とクリック意向に役立つ |
| MINI PF Dashboard | `2026-06-09`基準 Daily Session `5M` | 推薦MINI App表示後のSession変化確認が必要 |

### Expected Impact

- SLM依存構造の削減とMINI APIベースの検索運営制御権の確保
- 利用ユーザー数ベースの並べ替えにより実際の利用度が高いMINI Appの発見性を強化
- 推薦MINI App表示で検索前段階の新規MINI発見の機会を拡大
- MINI Tab Searchは26.05月累計クリック数が1.3M水準で高く、推薦MINI Appを追加した際に新規流入を生み出せる機会領域
- Category、Description、Text Badge表示で検索結果の理解度と選択根拠を強化
- Click / Impression / UTM測定を通じた検索流入と推薦領域成果確認の基盤確保

## 仕様

### 1. MINI専用APIベース検索構造への転換

| 項目 | As-Is | To-Be |
| --- | --- | --- |
| 検索結果ソース | `SLM` | `MINI API` |
| 検索対象 | `MINI`、`Family Service`、`App type`、`Web URL` | 同じ範囲を維持 |
| JP target version以上 | `SLM`中心 | `MINI API` |
| JP target version未満 | `SLM` | `SLM`維持 |
| Others | `SLM` | `SLM`維持 |

#### MINI APIで必要なデータ

- `Status`: SLMの`searchable`フィールドを基準に検索結果表示可否を判断
- `MINI App Name`: Channel Name基準表示、LINE設定言語に応じた多言語表示
- `MINI App Icon`: Channel Icon使用、値がない場合はdefault画像を適用
- `MINI App URL`: MINI App選択時に移動するURL
- `Search Country`: LINEアカウント国基準、SLM category country情報のマイグレーション
- `Search Keyword`: SLM Search keyword値のマイグレーション
- `Description`: LIFF Admin登録値を活用、Metadata Migrationプロジェクトと連携
- `Category`: LIFF Admin登録値を活用、Metadata Migrationプロジェクトと連携
- `Text Badge`: LIFF Admin登録値を活用、Metadata Migrationプロジェクトと連携
- `Back-End Dev Comment`: JP MINI App検索表示可否はChannel StatusではなくSLM `searchable`基準で判断

### 2. 検索結果並べ替え

| 項目 | As-Is | To-Be |
| --- | --- | --- |
| 並べ替え基準 | 最新順、SLM serviceID昇順 | 利用ユーザー数が多いMINI App順 |
| 計算方式 | 確認必要 | `(similarity score) + {(DAU) + (MAU / 30)} / (constant value)` |
| データ更新 | 確認必要 | 1日1回データ更新 |

#### 並べ替え変更の背景

- 検索結果の下位に配置された結果ほどCTRが低い問題がある
- 順序自体がCTRに影響を与えるという既存Search分析を参考
- Tab UI導入で下位検索結果のアクセス性が良くなった際にCTRが改善された事例がある

### 3. UTM Parameter

| パラメーター | 値 | 用途 |
| --- | --- | --- |
| `liff.utm_source` | `line` | LINE流入source識別 |
| `liff.utm_medium` | `universal_search` | Universal SearchからMINI App / LIFFへ進入した流入経路測定 |
| `liff.utm_medium` | `mini_tab_search` | MINI Tab検索からMINI App / LIFFへ進入した流入経路測定 |
| `liff.utm_team` | `mini` | MINIチーム流入識別 |

### 4. 推薦MINI App情報表示: Result Page

| 項目 | 仕様 |
| --- | --- |
| 表示位置 | 推薦MINI検索結果 / Result Page |
| 推薦ソース | MINI TabのDaily Top Trends rankingのみ |
| 表示件数 | 合計50件表示 |
| データ取得 | MINI APIを通じて推薦MINI App情報を取得 |
| 表示根拠 | Universal Search検索結果データ提供方式の変更、MINI Tab Searchクリックが26.05月累計`1.3M`水準であり推薦MINI App表示による流入拡大の機会が存在 |
| GreenDot | 更新完了時に最初の1回ON、推薦MINI領域選択時OFF、その他OFF条件なし |

#### 推薦MINI検索結果の動作

- 推薦MINI領域選択時にMINI API推薦検索結果を呼び出し
- 呼び出し成功時に推薦MINI検索結果データを表示
- 呼び出し失敗時はUniversal Search既存仕様に準拠
- 推薦MINI結果のメタデータ表示は検索結果メタデータ表示仕様と同一

### 5. 推薦MINI App情報表示: Entry Page - MINI Tabからの検索Only

| 項目 | 仕様 |
| --- | --- |
| 表示位置 | MINI Tab Search Entry Page |
| 開発状態 | `TBD`、`RedSearch DEV Check` |
| 推薦ソース | MINI TabのDaily Top Trends ranking |
| 表示件数 | 1位から10位まで表示 |
| データ取得 | MINI APIを通じて推薦MINI App情報を取得 |
| Title XLT | iOS `TBD`、Android `TBD` |
| Icon | MINI App Icon表示、値がない場合はdefault画像表示 |
| Name | APIに内在する多言語情報を表示 |
| Name省略 | `N文字TBD`超過時に省略処理、最大2行表示、3行処理は不可 |

#### 推薦MINI選択時の動作

- 推薦MINI App選択時に該当MINI Appへ移動
- 該当MINI App Browserで`閉じる`選択時に既存Entry Pageへ移動
- Search領域の月累計クリック規模が高いため、Entry Pageで推薦MINI Appを一緒に表示すると検索意図のあるユーザーを新規MINI探索へ誘導できる
- `もっと見る`選択時にMINI TabのDaily Top Trendsへ移動する案を提案
- Daily Top Trends移動時に該当領域anchor interactionを含む
- `もっと見る`選択時に検索Entry Pageが閉じる
- `もっと見る`ボタン名XLTはiOS / Androidともに`TBD`
- このEntry Page UIを開発する場合はUniversal Search UTSサポートが必要
- このEntry Page UIを開発しない場合はUTS業務依頼scopeアウト予定

### 6. メタデータ情報表示

| 項目 | Server | Client |
| --- | --- | --- |
| `Category` | 保有データを伝達 | MINI APIで取得したCategoryを表示、データがない場合は非表示 |
| `Description` | 保有データを伝達 | API提供情報を表示、データがない場合は非表示 |
| `Text Badge` | MINI Appごとに最小0個、最大2個の情報を伝達 | 保有数に応じて0〜2個表示、API提供順序に準拠 |

#### 表示ルール

- CategoryはXLTではなくAPIに内在する情報を表示
- Descriptionは`N文字TBD`超過時に省略処理
- Descriptionは最大1行表示、2行処理は不可
- Text Badgeデータの提供順序はText Badge登録順で伝達
- ClientはAPIが提供するText Badge順序に準拠

### 7. 検索語ハイライト除外

| 項目 | As-Is | To-Be |
| --- | --- | --- |
| Title Match | マッチキーワードのハイライトなし | 今回のscopeから除外 |
| マッチ基準 | なし | 未適用 |
| 最小検索語長 | なし | 未適用 |

#### 現在の状態

- `2026-06-02` Kick-offではUniversal Search使いやすさの一貫性観点から`SPEC OUT`を決定
- `2026-06-11`更新基準ではMINI Tab検索限定UIに変更予定という過去の議論が存在
- 最新ユーザー更新基準ではハイライト仕様を再度除外
- 現在Phase 2は推薦MINI App、Category、Description、Text Badge、条件付きUTS定義を中心に維持

### 8. UTS

| イベント | 目的 | Source |
| --- | --- | --- |
| 推薦MINI App Click Event | 推薦MINI Appへの関心度、クリック誘導効果、実際のサービス流入、表示対比クリック転換率の確認 | `TBD` |
| 推薦MINI App Impression Event | 推薦MINI Appの表示規模、ユーザーリーチ状況、探索対比実際のサービス進入比率の確認 | `TBD` |

#### 現在の状態

- `推薦MINI APP情報表示: Entry Page - MINI Tabからの検索Only`を開発する場合はUniversal SearchのClick / Impression UTSサポートが必要
- 上記Entry Page UIを開発しない場合は本UTS業務依頼scopeアウト予定
- UTS sourceはまだ`TBD`

## 影響範囲 / 依存関係

- MINI PF Server: MINI API提供、SLM searchableベース検索表示可否判断、メタデータ伝達
- Universal Search Client: MINI API結果表示、検索結果並べ替え反映、推薦MINI Appとメタデータ表示
- Universal Search / Search PM: Phase 2統合scope確認、条件付きClick / Impression UTS source定義、Entry Page UI feasibility確認
- MINI Tab: Daily Top Trends推薦情報、MINI Tab Search Entry / Result Page UIへの影響
- Metadata Migration: Description、Category、Text Badgeデータの品質と登録状態に依存
- DD Review: UTS / UTM Parameter設計レビューが必要
- LY PIA / IU External Use / Solution: Wiki基準完了

## 現在の確認ポイント

- target version確定が必要
- API wiki確定が必要
- Universal SearchとMINI Tab検索同時適用基準の実行順序とtarget確認が必要
- `JP >= 15.16.0`表記と`target version以上`表記の基準整合性確認が必要
- SLM `searchable`基準とChannel Status未参照ポリシーの最終開発合意確認が必要
- DAU / MAUベース並べ替え計算式の`constant value`確定が必要
- DAU / MAUデータ1日1回更新方式のsourceとバッチ基準確認が必要
- 推薦MINI App Title / もっと見るボタンXLT確定が必要
- MINI App Name / Description省略基準`N文字`確定が必要
- Entry Page推薦MINI App UI開発有無の確認が必要
- 推薦MINI App Click / Impression UTS source確定が必要
- Release Checklist作成が必要
- Search PM / DEVがPhase 2方向性に異見があるか確認が必要
- API下位バージョン一元化がService → MINI Collection転換時点から可能か確認が必要
- UTM ParameterをUniversal SearchではなくMINI PF APIから直接提供する方式に異見がないか確認が必要
- MINI Tab Search Entry Page推薦MINI App表示のコード / 運営負担と開発可否確認が必要
- Search PM / DEV回答後にWiki scope、API wiki、UTS / UTM DDレビュー対象の更新が必要

## サポート範囲 / ロールアウト条件

- Region: `JP`中心、`TW / TH / Others`はSLM維持
- App Version: `JP >= 15.16.0`またはtarget version以上はMINI API、下位バージョンはSLM維持
- Search Collection: `All`、`MINI`、`Others`軸の確認が必要
- Supported Search Service: Universal SearchとMINI Tab検索を一緒に適用する基準
- Conditional Search Service: `MINI Tab Search Entry Page`推薦MINI App UIは`TBD`、開発時はUTSサポートが必要
- Search Result Page: 推薦MINI検索結果はMINI Tab Daily Top Trends ranking基準で合計50件表示
- Supported LIFF: `LIFF`サポート、`non-LIFF (IAB)`非サポート
- Supported MINI LIFF Service Type: `MINI App 3rd party Verified`、`MINI App 3rd party Unverified`、`Legacy MINI App`、`Family Service 1&2nd party`サポート
- Unsupported MINI LIFF Service Type: `Other 3rd Party LIFF`

## 現在基準で把握しておくべき未確定事項

- `Target Version` `TBD`
- `API Wiki` `TBD`
- `Design` `TBD`
- `Accessibility` `TBD`
- `Release Checklist` 未記載
- 推薦MINI App Title XLT `TBD`
- `もっと見る`ボタン名XLT `TBD`
- MINI App Name省略基準 `N文字TBD`
- Description省略基準 `N文字TBD`
- 新規Click / Impression UTS source `TBD`
- Entry Page推薦MINI App UI開発有無 `TBD`
- UTS / UTM Parameter DDレビュー結果の確認が必要

## 仕様変更事項

### Wikiに明示された変更履歴

| 日付 | 内容 | 備考 |
| --- | --- | --- |
| `2026-04-29` | Wiki作成 | `Create a WIKI` |
| `2026-06-02` | 欠落仕様の更新 | `UTS`、`API Response`、`0602 Updated` |
| `2026-06-05` | `2026-06-02` kick-off meeting議論ポイントの更新 | `0605 Updated` |
| `2026-06-11` | Search PM議論ベースでPhase 2をAPI updateとUI updateに分離 | `0611 Updated`、`MINI x Universal Search (Phase 2)_Sync_Up_Meeting Note_260608`参照 |
| `2026-06-11` | Title Matchハイライト仕様を再除外 | ユーザー更新基準のローカル反映 |
| `2026-06-22` | Universal SearchとMINI Tab検索を一緒に適用する方向に反映 | `Blue0622 Updated`、`v42` |

### 現在の追跡メモ

- 現在確認ページバージョン `v44`
- ローカル追跡文書基準 `v42 -> v44`更新を観測
- `v44`基準 History sectionの表には`2026-06-22`以降の追加visible history行がなく、本文`Blue0622 Updated`マーカーで最新scope維持を確認
- `2026-06-11` API / UI分離案は取り消し線処理されて過去履歴として維持
- 推薦MINI App表示根拠としてMINI Tab Searchクリックデータ追加内容を維持
- 最新Phase 2はMINI API転換、利用ユーザー数ベース並べ替え、Universal Search / MINI Tab Search UTM定義を中心
- 推薦MINI Appとメタデータ表示はUniversal SearchとMINI Tab検索を一緒に適用する方向で整理
- Entry Page推薦MINI App UIはMINI Tabからの検索Onlyであり開発有無は`TBD`
- 既存`検索語ハイライターSPEC OUT`履歴は最新ユーザー更新基準で再維持される状態
- ハイライト再提案に関するローカルメモは除外状態で整理完了
- Wiki metadataのupdated timestampはblankのためHistory section基準で変更日を確認
- `2026-06-22` Slack thread `C08P98ADE8Y / 1782107057.023599`でSearch PM / DEVへ検討依頼完了
- 該当threadの依頼対象は`Phase 2方向性の認識整合`、`適用ソリューション範囲の確認`、`API下位バージョン一元化`、`UTM Parameter所有範囲変更`、`MINI Tab Search Entry Page推薦MINI App表示feasibility`
- `2026-06-23`確認基準では具体的な回答はまだなく、Tanaka-san `let-me-check`、DEV / PM確認reaction状態
- 回答受信前まではこの項目はdaily / wrap-upで`Universal Search Phase2` Action Queue候補として維持

## 先週の実施業務 / 今週やるべきこと

- 基準週: `2026-06-22 ~ 2026-06-26`
- 更新時刻: `2026-06-29 16:56 KST`

### 先週の実施業務

- `2026-06-22`: v42基準 Phase 2方向、適用ソリューション範囲、開発検討ポイントを検索担当者に共有
- `2026-06-22`: Universal SearchとMINI Tab検索の同時適用方向を整理
- `2026-06-22`: 検索語ハイライトとCategory Sub-tabの除外、MINI API転換と推薦MINI App表示の検討ポイントを維持
- `2026-06-23`: 新規Slack threadでSearch PM / DEVの意見を依頼
- `2026-06-23`: API下位バージョン一元化、UTM Parameter提供主体変更、Entry Page推薦MINI App表示feasibilityの確認項目を追加

### 今週やるべきこと

- Search PM / DEV回答の確認
- Phase 2 scope異見の有無確認
- API下位バージョン一元化の可否確認
- UTM Parameter提供主体変更の合意有無確認
- Entry Page推薦MINI App表示の開発可否確認
- 回答結果に応じてWiki scope、API wiki、UTS / UTM DDレビュー対象を更新

### 週次根拠ファイル

- [daily-wrap-up-2026-06-22-1918-kst_wrap_up.md](/Users/user/aiwork/md/daily/26-06-22/daily-wrap-up-2026-06-22-1918-kst_wrap_up.md)
- [daily-wrap-up-2026-06-23-1851-kst_wrap_up.md](/Users/user/aiwork/md/daily/26-06-23/daily-wrap-up-2026-06-23-1851-kst_wrap_up.md)

## 参考リンク

- Primary Wiki: https://wiki.workers-hub.com/pages/viewpage.action?pageId=4062650936
- Related Wiki: https://wiki.workers-hub.com/display/DataI/%5B2025-12%5D%5BApp+Update%5D+MINI+%7C+Universal+Search+Phase1
- Related Note: `MINI x Universal Search (Phase 2)_Sync_Up_Meeting Note_260608`
- Related Note: `MINI Cross-functional - FY26 1H MINI Tab Action Item Progress`
- Jira: https://jira.workers-hub.com/browse/LINEPLAN-82463
- MINI PF Jira: https://jira.workers-hub.com/browse/MINIPF-103
- OPERA: https://opera.linecorp.com/projects/E0002115400

## メモ

- 以降このプロジェクトの仕様に関する質問は`仕様`、`サポート範囲 / ロールアウト条件`、`現在基準で把握しておくべき未確定事項`を優先参照
- 以降このプロジェクトの状態に関する質問は`状態現況`、`仕様変更事項`を優先参照
- 原文にない値は推測せず`TBD`または`確認必要`として維持
- 原文とローカル補強情報が衝突する場合は`Primary Wiki`、`ongoing.md`、Slack thread順で再確認
