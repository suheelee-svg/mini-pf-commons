<!-- auto-translated: 2026-07-16 -->
---
title: Universal Search (Phase 2)
owner: Jean.sjkim
last_updated: 2026-07-16
status: DESIGN
domain: PLATFORM
target: 26.19.0 (TBD)
startDate: 2026-04-28
---

# Universal Search (Phase 2) Spec & Status

- Local alias: `Universal Search (Phase 2)`
- Year: `2026`
- PIC: `김소정`
- Document Category: `企画仕様 / 状態追跡 / ヒストリー基準文書`
- Target Reader: `企画 / 開発 / QA / 検索運営 / MINI PF Server / Universal Search`
- Primary Source: [MINI PF - Universal Search (Phase2)_MINI Search Enhancement](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4062650936) (`pageId=4062650936`, `v46`)
- Source Updated At: `2026-07-16 KST 確認基準: primary wiki v46 / 7月会議・Slack 根拠反映`
- スキル実行日: `260716`

## スキル実行時更新1行要約

- `v46基準 Phase 2 は MINI と Universal Search を分離せず共通構造で進めるが、7/15 変更で Entry Page 推薦 MINI 表示と新規 UTS は Spec Out、target version は 26.19.0 候補だが未だ TBD 状態`

## 一目でわかる

| 項目 | 内容 |
| --- | --- |
| 企画書状態 | `DESIGN` |
| プロジェクト状態 | `DESIGN`、デザインガイド準備中 |
| ターゲットバージョン | `26.19.0 (TBD)` |
| ターゲット日程メモ | `2026-07-31 デザイン初案共有目標`、`2026年8月第2週デザインガイド提供目標`、開発 target version は `26.19.0` 候補として協議 |
| 関連チケット | `LINEPLAN-82463`、`MINIPF-103`、`CONSULTINGDD-339` |
| 核心変化軸 | `MINI API 転換`、`検索結果ソート変更`、`メタデータ表示`、`推薦 MINI 検索結果 API 変更`、`UTM は MINI PF API 提供`、`Entry Page 推薦 MINI / 新規 UTS Spec Out` |
| 現在の記憶ポイント | `6/8 に MINI と Universal Search の分離方向を検討`、`6/16 開発会議後、現在の構造を維持しながら両方の検索に一緒に反映する方向に転換`、`7/15 Red 更新で MVP scope 縮小` |

## 文書の目的

- Universal Search Phase 2 の最新仕様・状態・変更背景を 1 文書で再確認するための基準文書
- Wiki 本文・History・会議録・Slack 決定が異なって見えるときにどの基準を優先するかを残すための文書

## この文書で直接答えられる質問

- Phase 2 で実際に残っている仕様と除外された仕様が何か
- MINI と Universal Search を分離しようとした方向がなぜ共通反映方向に変わったか
- 7/15 仕様変更の背景と後続アクションが何か
- `26.19.0` target 確定前に API とデザインで何を準備すべきか

## 適用範囲 / 非対象

| 区分 | 内容 |
| --- | --- |
| 適用範囲 | MINI 検索結果提供構造を `SLM` 中心から `MINI API` ベースに転換 |
| 適用範囲 | Universal Search と MINI Tab 検索に同じ検索結果構造とメタデータ表示方向を適用 |
| 適用範囲 | 検索結果ソートを最新順中心からアクティブユーザー数ベースのソートに変更 |
| 適用範囲 | 推薦 MINI 検索結果を SLM keyword ベースから MINI Tab Daily Top Trends ranking ベースに変更 |
| 適用範囲 | Category / Description / Text Badge を検索結果に表示 |
| 適用範囲 | Universal Search / MINI Tab Search 流入計測用 UTM を MINI PF API から提供 |
| 非対象 | Search Query Highlighting |
| 非対象 | Category Sub-tab |
| 非対象 | MINI Tab Search Entry Page 内の推薦 MINI App 最大 10 件表示 |
| 非対象 | Entry Page 推薦 MINI App 用新規 Click / Impression UTS |
| 後続範囲 | Phase 3 の個人化検索、データ活用、検索構造分離再検討 |

## 状態現況

- Primary wiki は `v46` 基準で `Red0715 Updated` 履歴が追加された状態
- Wiki Status は `DESIGN` で管理
- `ongoing.md` の active project status は `DEV` のままだが、project-specific primary wiki と最新要求基準でこの文書では `DESIGN` で管理
- target version は `26.19.0 (TBD)` 状態
- 2026-07-14 会議で `17.x` または `18.0` の可能性を問い合わせたが、Universal Search 側は API インターフェースとデザインガイドが出てから日程検討が可能と回答
- API ドキュメントは 2026-07-13 Slack 基準で実装メモ wiki が共有された状態だが、整備された最終 API ドキュメントとは言いにくい状態
- デザインは 2026-07-31 初案共有、特段の問題がない場合は 2026 年 8 月第 2 週デザインガイド提供目標

## 背景

- Phase 1 分析結果、MINI をより前面に出すだけでは検索成果を大きく変えることが難しかった
- 既存の Search / SLM 中心構造では MINI が望むソート・推薦・メタデータ表示を柔軟に反映しにくかった
- 2026-06-08 の議論では API 転換と UI 変更を分離し、MINI Tab 検索中心に先行改善する方向が提案された
- 2026-06-16 開発会議で現在 MINI Tab 検索が Universal Search モジュールを使用しているため完全分離は開発・運用コストが大きいことが確認された
- その結果 Phase 2 は MINI と Universal Search を分離せず、現在の構造を維持しながら両方の検索体験に一緒に反映する方向に転換された
- 2026-07-14 会議では開発責任範囲と管理リスクを減らすため Entry Page 推薦 MINI 表示とそれに必要な新規 UTS を MVP から除外することが決定された

## 問題点

### 1. 既存検索結果運営構造の限界

- SLM 中心構造のため MINI 要件を反映する際に MINI PF と Universal Search 両方の作業が繰り返される状態
- 検索結果表示情報・推薦結果・ソート基準を MINI が直接管理しにくい構造
- SLM に保存された情報だけでは Description / Category / Text Badge のような拡張情報表示が制限される状態

### 2. 検索結果選択根拠の不足

- 検索結果に MINI App の性格を素早く判断できる情報が不足している状態
- ユーザーがどの MINI App を先に押すべきか判断するのに時間がかかる構造
- 最新順中心ソートにより実際によく使われる MINI App が下部に位置する可能性がある構造

### 3. 日程確定前の先行条件不足

- Universal Search 側の target version は API インターフェースとデザインガイド確認後に検討可能な状態
- API 共有スレッド基準で実装メモはあるが最終 schema とプロトコル整理が追加で必要な状態
- デザインガイドがまだ出ていないため client 開発工数と target version 協議が難しい状態

## 目標

- Search / SLM への依存度を減らし MINI API ベースの検索構造に転換
- よく使われる MINI App がより見えるよう検索結果ソート基準を変更
- Universal Search と MINI Tab 検索の両方で Category / Description / Text Badge を表示
- 推薦 MINI 検索結果を Daily Top Trends ranking ベースに変更して推薦結果の新鮮さと運用性を改善
- UTM を MINI PF API から提供して Universal Search と MINI Tab 検索の流入を区分計測

## KPI / Expected Impact

| 指標 | 仮説 / 目標 | 基準値 / 備考 |
| --- | --- | --- |
| `MINI Search Click UU` | MINI API 転換とソート変更で検索を通じた MINI 流入を拡大 | `Search MINI inflow ratio + N%`、目標値 `TBD` |
| `MINI 検索結果 CTR` | アクティブユーザー数ベースのソートとメタデータ表示で結果クリック率上昇 | `CTR +5%` 初案、追加検証が必要 |
| `CSM 領域推薦 MINI CTR` | 固定運用ではなく MINI Tab ranking ベースの推薦で推薦エリアの反応増加 | `CTR +10%` 初案、現在の scope では Result Page 推薦検索結果中心 |
| `MINI App Session` | 検索品質と推薦探索改善で最終 MINI App session 増加 | `MINI App Session + N%`、目標値 `TBD` |

### 現在の企画書上のデータ根拠

| 根拠 | 現在の数値 / 状態 | 解釈 |
| --- | --- | --- |
| Phase 1 結果 | MINI / Service CTR は一部上昇したが全体的な検索改善は限定的 | 単純な表示順序変更だけでは不十分 |
| 最近の MINI 検索語クリック | `Chat tab 日平均 1,950 名`、`Home tab 日平均 982 名` | 固定推薦だけでは十分な選択行動を生み出しにくい |
| MINI 検索結果クリックユーザー | 日平均 `4,137 名` | 結果情報とソート変更の影響を確認できる規模が存在 |
| MINI 検索結果 CTR | `Chat tab 10.8%`、`Home tab 7.9%` | 検索結果品質改善の基準値として活用可能 |
| MINI Tab Search クリック | `2026 年 5 月累計 1.3M` | 検索進入点自体の利用規模が大きい |
| Metadata Survey | クリック意向 `28.2% -> 60.4%`、`+32.2%p` | Description / Badge などの情報が選択判断に役立つ |

## 仕様

### 1. MINI API ベースの検索構造転換

| 項目 | As-Is | To-Be |
| --- | --- | --- |
| 検索結果ソース | `SLM` | `MINI API` |
| backend 構造 | SLM データベースの検索結果提供 | LIFF / MINI PF Server が Universal Search リクエストを受けて OpenSearch ベースの検索結果を返す |
| 検索対象 | MINI App と一部 Family Service | MINI App と Family Service を維持 |
| データ同期 | SLM 基準管理 | SLM data を LIFF server DB に daily batch 同期して MINI data と一緒に使用 |
| SLM 実装 | Universal Search 用 search engine 維持 | SLM は Universal Search 用 search engine 維持負担を縮小 |

#### MINI API で必要なデータ

- `Status`: SLM の `searchable` 基準で検索結果表示可否を判断
- `MINI App Name`: Channel Name ベースの多言語表示
- `MINI App Icon`: Channel Icon を使用、値がない場合は default 画像を使用
- `MINI App URL`: MINI App 選択時に移動する URL
- `Search Country`: LINE アカウント国基準
- `Search Keyword`: SLM search keyword 値のマイグレーション
- `Description`: LIFF Admin 登録値を活用、Metadata Migration プロジェクトと連結
- `Category`: LIFF Admin 登録値を活用、Metadata Migration プロジェクトと連結
- `Text Badge`: LIFF Admin 登録値を活用、Metadata Migration プロジェクトと連結

#### 下位バージョン対応

| 項目 | 現在の基準 |
| --- | --- |
| 基本認識 | 現在の構造では下位バージョンまで一括変更することに大きな問題はなさそうな状態 |
| 確定条件 | 実際の API スキーマと開発過程で client への影響確認が必要 |
| 問題発生時 | client update version 別に既存 API と MINI API を分岐管理 |
| 現在の結論 | target version と下位バージョン統一可否のいずれも `TBD` |

### 2. 検索結果ソート変更

| 項目 | As-Is | To-Be |
| --- | --- | --- |
| ソート基準 | 最新順、SLM serviceID 昇順 | アクティブユーザー数が多い MINI App 順 |
| 計算方式 | 確認が必要 | `(similarity score) + {(DAU) + (MAU / 30)} / (constant value)` |
| データ更新 | 確認が必要 | 1 日 1 回更新初案 |
| 表示基準 | Universal Search サーバー結果の順序表示 | MINI API から返された順序通りに表示 |

### 3. Result Page メタデータ表示

| 項目 | Server | Client 表示 |
| --- | --- | --- |
| `Category` | 保有データを伝達 | API 値があれば表示、なければ非表示 |
| `Description` | 保有データを伝達 | API 値があれば 1 行表示、なければ非表示 |
| `Text Badge` | MINI App あたり 0~2 件を伝達 | API 提供順序通りに 0~2 件表示 |

#### 表示ルール

- Category は XLT ではなく API に含まれた値を使用
- Description の省略基準は `TBD`
- Description は最大 1 行表示
- Text Badge の順序は API 提供順序を遵守
- Metadata Migration が完了していない MINI App は一部の値がない可能性がある
- 値がない項目は空エリアを作らず非表示

### 4. 推薦 MINI 検索結果変更: Result Page

| 項目 | As-Is | To-Be |
| --- | --- | --- |
| 推薦結果ソース | SLM に特定検索語 `おすすめミニアプリ` を設定して結果を提供 | MINI API から MINI Tab Daily Top Trends の Ranking 情報を提供 |
| 表示件数 | SLM 結果基準 | Ranking category 基準で合計 50 件表示 |
| client 作業 | 検索語ベースの既存結果表示 | 大きな新規 UI 作業なしに API 結果表示中心で整理 |
| 呼び出し成功時 | 既存 SLM 結果表示 | 推薦 MINI 検索結果データ表示 |
| 呼び出し失敗時 | Universal Search 既存仕様 | Universal Search 既存仕様に準拠 |
| GreenDot | なし または既存基準 | 更新完了時に最初の 1 回 ON、推薦 MINI エリア選択時 OFF |

### 5. UTM Parameter

| パラメータ | 値 | 用途 | 提供主体 |
| --- | --- | --- | --- |
| `liff.utm_source` | `line` | LINE 流入 source 識別 | MINI PF API |
| `liff.utm_medium` | `universal_search` | Universal Search から MINI App / LIFF へ流入した経路計測 | MINI PF API |
| `liff.utm_medium` | `mini_tab_search` | MINI Tab 検索から MINI App / LIFF へ流入した経路計測 | MINI PF API |
| `liff.utm_team` | `mini` | MINI team 流入識別 | MINI PF API |

### 6. Spec Out: Entry Page 推薦 MINI App 表示

| 項目 | 以前の検討案 | 最新基準 |
| --- | --- | --- |
| 機能 | MINI Tab Search Entry Page に推薦 MINI App 最大 10 件を表示 | 今回の MVP scope から除外 |
| 除外背景 | Universal Search 画面で MINI API ベースの推薦 UI を直接管理する構造 | Universal Search と MINI PF 両方で運用・責任境界への懸念が存在 |
| Universal Search の懸念 | MINI PF API を Universal Search で直接保存・管理する構造の負担 | Search module の責任範囲を超える可能性 |
| MINI PF の懸念 | LIFF ベースではなく他 product のコードに依存する開発構造 | MINI PF 保守責任が不明確になる可能性 |
| 後続処理 | Phase 3 または別途構造検討の候補 | MVP では 1~4 番ソリューション中心で進行 |

### 7. Spec Out: 新規 UTS

| 項目 | 以前の検討案 | 最新基準 |
| --- | --- | --- |
| 推薦 MINI App Click Event | Entry Page 推薦 MINI 表示クリック計測 | Entry Page 機能除外により新規 UTS 不要 |
| 推薦 MINI App Impression Event | Entry Page 推薦 MINI 表示規模計測 | Entry Page 機能除外により新規 UTS 不要 |
| 除外背景 | #5 Entry Page 推薦 MINI 表示の除外 | #5 除外に伴い #7 も一緒に除外 |

## 影響範囲 / 依存関係

| 領域 | 依存内容 |
| --- | --- |
| MINI PF Server / LIFF Server | MINI API 提供、OpenSearch クエリ、SLM data daily batch 同期、UTM 提供 |
| Universal Search Server | 既存検索リクエスト構造と MINI API 結果の連携 |
| Universal Search Client | メタデータ表示、ソート結果表示、推薦 MINI 結果表示、GreenDot 表示 |
| MINI Tab | Daily Top Trends ranking 情報と検索進入 / 結果 UX への影響 |
| Metadata Migration | Description / Category / Text Badge データ品質とカバレッジ |
| Design | 2026-07-31 初案、2026 年 8 月第 2 週 guide 目標 |
| QA | Server / UI / QA assignee が 7/15 History 基準で追加された状態 |
| PIA / DD | API、IU External Use、Solution review は wiki 基準 Done、追加データ活用は後続検討 |

## 現在の確認ポイント

| 領域 | 現在確認された内容 | 残っている確認 / アクション | 根拠 |
| --- | --- | --- | --- |
| target version | `26.19.0 (TBD)` | API インターフェースとデザインガイド確認後に Universal Search と最終確定 | [2026-07-14 会議録](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4390089637) |
| API ドキュメント | 実装メモ wiki 共有完了 | 最終 API schema / protocol 整理が必要 | [API 共有 Slack](https://group-workers-hub.slack.com/archives/C08P98ADE8Y/p1783989741850399) |
| デザイン日程 | 2026-07-31 デザイン初案、2026 年 8 月第 2 週 guide 目標 | デザイン guide 共有後に client 工数を算定する必要がある | [デザイン日程 Slack](https://group-workers-hub.slack.com/archives/C08DKSGGEES/p1784022782970799?thread_ts=1777423744.546399&cid=C08DKSGGEES) |
| 下位バージョン対応 | 一括変更の可能性はあるが未確定 | API 開発中の issue 確認後に version 分岐可否を決定 | [2026-07-14 会議録](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4390089637) |
| ソート計算式 | `DAU + MAU / 30` 反映初案 | `constant value`、バッチ source、更新周期の確定が必要 | Primary wiki `Specification` |
| Description / Text Badge | API 値があれば表示、なければ非表示 | 省略基準とデザイン詳細の確定が必要 | Primary wiki `Result Page: メタデータ情報表示` |
| GreenDot | 更新完了後に最初の 1 回 ON の初案 | 既存 Universal Search green dot ルールとの衝突有無の確認が必要 | Primary wiki `推薦 MINI APP 検索結果変更` |
| Release Checklist | まだ未記載 | 配布前の checklist 作成が必要 | Primary wiki `Project Information` |

## サポート範囲 / ロールアウト条件

| 項目 | 現在の基準 |
| --- | --- |
| Region | JP 中心、`Others` は現在の wiki 基準で SLM 維持 |
| App Version | `26.19.0` 候補、下位バージョン対応は `TBD` |
| Search Service | Universal Search と MINI Tab 検索に同じ方向で反映 |
| Search Collection | MINI 結果と推薦 MINI 結果中心 |
| Supported Service Type | MINI App、Family Service 維持 |
| Metadata 表示 | API に値がある項目のみ表示 |
| Entry Page 推薦 MINI | 今回の MVP の非対象 |
| 新規 UTS | 今回の MVP の非対象 |

## 現在の基準で知っておくべき未確定事項

| 優先度 | 未確定項目 | なぜ重要か | 必要な決定 / 確認 |
| --- | --- | --- | --- |
| P0 | target version | Universal Search は target 確定後に変更基準が高い方なので先行確定リスクがある | `26.19.0` 候補基準で API / デザイン準備後に最終確定 |
| P0 | API schema / protocol | client と server の工数算定の先行条件 | MINI PF Server / Universal Search Server インターフェースの確定 |
| P0 | デザイン guide | client 開発検討と target version 協議の先行条件 | 2026-07-31 初案、2026 年 8 月第 2 週 guide 日程追跡 |
| P1 | 下位バージョン統一 | 既存 API と新規 API の分岐管理可否に影響 | 開発中の issue 確認後に確定 |
| P1 | ソート計算式詳細 | 検索結果の順序とデータ freshness に影響 | constant value / バッチ source / 更新周期の確定 |
| P1 | 省略 / XLT | iOS / Android 表示品質と QA 項目に影響 | デザイン guide と client 基準の確定 |
| P1 | GreenDot 詳細 | 既存 Search UI 通知ルールと衝突の可能性がある | 表示条件、OFF 条件、QA 基準の確定 |

## 意思決定履歴

| 日付 | 根拠 | 意思決定 / 仕様反映 | ヒストリーメモ |
| --- | --- | --- | --- |
| 2026-06-08 | [MINI x Universal Search (Phase 2) Sync Up Meeting Note](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4275667236) | API 転換と UI 変更を分離し、MINI Tab 検索中心に先行検討する方向を提案 | 検索データ / PII 制約と Universal Search UI 影響範囲を減らす意図 |
| 2026-06-12 | [Slack: 初期分離方向補助議論](https://group-workers-hub.slack.com/archives/C08P98ADE8Y/p1781248760653239?thread_ts=1779770757.653439&cid=C08P98ADE8Y) | MINI 検索データと Universal Search データ活用制約を分離観点で整理 | 後続 6/16 開発会議で実際の構造基準に再検討 |
| 2026-06-16 | [2026-06-16 MINI PF Detailed Discussion meeting](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4265510031) | 現在の構造を維持し Universal Search と MINI Tab 検索に一緒に反映する方向に転換 | 完全分離は Universal Search をもう一つ作るレベルの大きな作業という開発意見を反映 |
| 2026-06-22 | [Slack: Search Phase 2 Proposal thread](https://group-workers-hub.slack.com/archives/C08P98ADE8Y/p1782107244742379?thread_ts=1782107057.023599&cid=C08P98ADE8Y) | Phase 2 方向を `現在 MINI x Universal Search 関係維持`、`両方の検索体験を同時改善` として再共有 | ハイライティングと Category Sub-tab 除外、メタデータ / 推薦結果 API / ソート改善を維持 |
| 2026-07-14 | [2026-07-14 MINI PF Detailed Discussion meeting](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4390089637) | Entry Page 推薦 MINI 表示を MVP から除外し 1~4 番ソリューション中心で進行 | Universal Search と MINI PF 両方の責任境界と保守への懸念を反映 |
| 2026-07-15 | Primary wiki `Red0715 Updated` | Solution #5 Spec Out、Solution #7 新規 UTS も一緒に Spec Out | 7/14 会議結果を wiki History と本文に反映 |
| 2026-07-13 | [Slack: API ドキュメント共有 thread](https://group-workers-hub.slack.com/archives/C08P98ADE8Y/p1783989741850399) | MINI API 関連の実装メモ wiki を共有 | 整備された API ドキュメントではなく実装検討メモのため schema 確定が必要 |
| 2026-07-14 | [Slack: デザイン日程確認 thread](https://group-workers-hub.slack.com/archives/C08DKSGGEES/p1784022782970799?thread_ts=1777423744.546399&cid=C08DKSGGEES) | 2026-07-31 デザイン初案共有、2026 年 8 月第 2 週 guide 提供目標を確認 | target version はデザイン guide 日程ベースで暫定協議予定 |

## 仕様変更事項

### Wiki に明記された変更履歴

| 日付 | 内容 | 備考 |
| --- | --- | --- |
| 2026-04-29 | Wiki 生成 | 初期生成 |
| 2026-06-02 | 漏れた仕様の更新 | `UTS`、`API Response` 追加 |
| 2026-06-05 | kick-off 議論ポイントを反映 | `0605 Updated` |
| 2026-06-11 | Search PM 議論ベースで Phase 2 を API update と UI update に分離 | 現在は過去の履歴 |
| 2026-06-22 | 6/16 開発会議以降、Universal Search と MINI Tab 検索を一緒に適用する方向で再整理 | `Blue0622 Updated` |
| 2026-07-15 | 7/14 kick-off 結果を反映して仕様変更 | `Red0715 Updated` |

### 2026-07-15 変更詳細

| 変更項目 | 最新反映 |
| --- | --- |
| Mockup #4 / 推薦 MINI 検索結果 | ユーザーリサーチ結果を反映、client-side 新規実装不要として整理 |
| Solution #5 | MINI Tab Search Entry Page 推薦 MINI 表示 Spec Out |
| Solution #7 | Solution #5 除外に伴い新規 UTS も Spec Out |
| 担当者 | Server、UI、QA assignee を追加 |
| 下位バージョン | 一括変更の可能性はあるが API 開発中の issue 確認後に確定 |

## 次のアクション

| 優先度 | Action | 確認対象 | 根拠 |
| --- | --- | --- | --- |
| P0 | MINI API schema / protocol の整理版を入手 | MINI PF Server / Universal Search Server | API 共有 Slack |
| P0 | 2026-07-31 デザイン初案受領後に client 開発検討依頼 | UI / Universal Search Client | デザイン日程 Slack |
| P0 | target version 候補を再協議 | Universal Search PM / DEV / QA | 7/14 会議録 |
| P1 | 下位バージョン一括適用可否を確認 | Universal Search Client / Server | 7/14 会議録 |
| P1 | GreenDot、省略、XLT の詳細を確定 | UI / Client | Primary wiki |
| P1 | Release Checklist を作成 | PM / QA | Primary wiki |

## Source of Truth / Sync Basis

| Source | Current Basis | When It Wins | Last Checked |
| --- | --- | --- | --- |
| Primary Wiki | [pageId=4062650936](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4062650936)、`v46` | 最新仕様の本文と History 基準 | 2026-07-16 |
| Meeting Notes | 2026-06-08、2026-06-16、2026-07-14 会議録 | 方向変更の背景と会議決定の基準 | 2026-07-16 |
| Slack | API 共有、デザイン日程、Search proposal thread | wiki にまだ反映されていない schedule / owner / follow-up の基準 | 2026-07-16 |
| Jira | [LINEPLAN-82463](https://jira.workers-hub.com/browse/LINEPLAN-82463)、[MINIPF-103](https://jira.workers-hub.com/browse/MINIPF-103)、[CONSULTINGDD-339](https://jira.workers-hub.com/browse/CONSULTINGDD-339) | チケット状態、担当、review tracking の基準 | 2026-07-16 |
| Roadmap / ongoing | [ongoing.md](/Users/user/aiwork/md/me/ongoing.md) | active project list と補助状態の基準 | 2026-07-16 |
| 衝突処理原則 | Primary wiki v46 と 7/14 会議録を優先 | 過去の 6/8 分離案、既存 Entry Page 推薦 MINI TBD メモ、過去の UTS 検討メモと衝突するとき | 現在適用中 |

## Related Documents

| Type | Document | Role | Latest Basis |
| --- | --- | --- | --- |
| Project Wiki | [MINI PF - Universal Search (Phase2)_MINI Search Enhancement](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4062650936) | 企画 / 仕様基準 | `v46` |
| Meeting Note | [2026-07-14 MINI PF Detailed Discussion meeting](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4390089637) | 7/15 仕様変更の背景 | `v8` |
| Meeting Note | [2026-06-16 MINI PF Detailed Discussion meeting](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4265510031) | MINI と Universal Search の共通反映決定の根拠 | `v14` |
| Meeting Note | [MINI x Universal Search (Phase 2)_Sync Up Meeting Note_260608](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4275667236) | API / UI 分離検討の過去の方向根拠 | `v7` |
| API Memo | [LIFF-890: Setup MINI search](https://wiki.workers-hub.com/pages/viewpage.action?pageId=2824579408) | MINI search backend 実装メモ | `v17` |
| API Memo | [LIFF-890: SLM -> MINI API migration](https://wiki.workers-hub.com/pages/viewpage.action?pageId=3634728985) | SLM data sync とマイグレーション実装メモ | `v17` |
| Analysis Wiki | [Universal Search Phase1 analysis](https://wiki.workers-hub.com/display/DataI/%5B2025-12%5D%5BApp+Update%5D+MINI+%7C+Universal+Search+Phase1) | Phase 1 分析根拠 | Primary wiki リンク基準 |
| Local Policy | [Universal Search Roadmap and Constraints](/Users/user/mini-pm-docs/팀공통/projects/policy/mini-universal-search/04-roadmap-and-constraints.md) | 過去の roadmap / 構造制約の補助根拠 | 2026-06-17 |
| Local Done | [Universal Search MINI API Migration](/Users/user/mini-pm-docs/팀공통/projects/done/universal-search-mini-api-migration.md) | Phase 2 前の API migration 完了履歴 | DONE 文書基準 |
| Jira | [LINEPLAN-82463](https://jira.workers-hub.com/browse/LINEPLAN-82463) | plan ticket / 全体追跡 | 確認が必要 |
| Jira | [MINIPF-103](https://jira.workers-hub.com/browse/MINIPF-103) | MINI PF 開発追跡 | 確認が必要 |
| Jira | [CONSULTINGDD-339](https://jira.workers-hub.com/browse/CONSULTINGDD-339) | Solution review 記録 | Wiki 基準 Done |
| Figma / Design | 確認が必要 | 最新画面 / デザイン guide 基準 | 2026-07-31 初案予定 |

## Communication Channels

| Thread | Topic | 核心要約 | 現在の結論 / 反映位置 |
| --- | --- | --- | --- |
| [Slack: 初期分離方向補助議論](https://group-workers-hub.slack.com/archives/C08P98ADE8Y/p1781248760653239?thread_ts=1779770757.653439&cid=C08P98ADE8Y) | MINI と Universal Search の分離検討 | データ活用制約と Universal Search 構造分離可能性を整理した thread | 6/16 会議以降、共通構造維持方向に更新、`意思決定履歴` |
| [Slack: Search Phase 2 Proposal thread](https://group-workers-hub.slack.com/archives/C08P98ADE8Y/p1782107244742379?thread_ts=1782107057.023599&cid=C08P98ADE8Y) | 6/16 会議後の方向再共有 | 現在の MINI x Universal Search 関係を維持し両方の検索体験を一緒に改善する方向を共有 | ハイライティング / Category Sub-tab 除外、メタデータ / 推薦結果 API / ソート改善を維持 |
| [Slack: API ドキュメント共有 thread](https://group-workers-hub.slack.com/archives/C08P98ADE8Y/p1783989741850399) | MINI API 資料共有 | 実装メモ wiki と SLM -> MINI API migration wiki を共有 | 最終 API schema 整理が必要、`現在の確認ポイント` |
| [Slack: デザイン日程確認 thread](https://group-workers-hub.slack.com/archives/C08DKSGGEES/p1784022782970799?thread_ts=1777423744.546399&cid=C08DKSGGEES) | デザイン guide 日程 | 2026-07-31 デザイン初案共有、2026 年 8 月第 2 週 guide 提供可能性を確認 | target version 協議の先行条件、`状態現況`、`次のアクション` |

## メモ

- この文書は Search wiki 原文をそのままコピーする文書ではなく、次回に状態と仕様変更理由を素早く再確認するためのローカル基準文書
- 2026-06-08 の API / UI 分離案は過去の意思決定履歴として保管し、現在の実行基準は 2026-06-16 会議と 2026-07-15 wiki update 基準
- Entry Page 推薦 MINI と新規 UTS は過去の `TBD` ではなく現在の `Spec Out` 基準
- 原文にない target version、API schema、デザイン詳細値は推測せず `TBD` または `確認が必要` を維持
