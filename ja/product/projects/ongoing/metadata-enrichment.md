<!-- auto-translated: 2026-07-16 -->
---
title: Metadata Enrichment
owner: Jean.sjkim
last_updated: 2026-07-16
status: DEV REVIEW
domain: PLATFORM
target: 26.15.0 (TBD)
startDate: 2026-07-15
endDate: 2026-08-26
---

# Metadata Enrichment Spec & Status

- Local alias: `Metadata Enrichment`
- Year: `2026`
- PIC: `김소정`
- Document Category: `企画仕様 / 状態追跡 / ヒストリー基準文書`
- Target Reader: `企画 / 開発 / QA / CBD 運営`
- Primary Source: [LINE MINI PF - Data Platform - Metadata Enrichment](https://wiki.workers-hub.com/pages/viewpage.action?pageId=3854116559) (`pageId=3854116559`, `v41`)
- Source Updated At: `2026-07-16 Slack 基準 開発 2026-07-15 開始、2026-08-26 LIFF server release 目標を反映`
- スキル実行日: `260716`

## スキル実行時更新1行要約

- 現在の状態は `DEV REVIEW` であり、開発は `2026-07-15` 開始、配布は `2026-08-26` 目標で管理
- 今回の更新は開発日程 Slack 根拠と既存 Metadata 生成 / 推薦ロジック分離議論を一緒に反映
- 残っている判断ポイントは段階的 rollout 基準、実際の AI model、新規 MINI App の定期補完方式、batch_id ベースの復旧基準

## 一目でわかる

| 項目 | 内容 |
| --- | --- |
| 現在の状態 | `DEV REVIEW` |
| ターゲット | `26.15.0 (TBD)` |
| 開発日程 | `2026-07-15 開始`、`2026-08-26 配布目標` |
| 今回の範囲 | `Description / Category migration`、`既存 Active MINI App backfill`、`推薦 pool 拡大` |
| 除外 / 分離 | `Text Badge migration 除外`、`Trending Now 推薦ロジック / 自動ソートは別プロジェクトに分離` |
| レビュー状態 | `DD Closed`、`LY PIA Done`、`GenAI PoC Approved / 実サービス後続レビュー必要` |
| 最新決定 | `AI Category は既存 Trending Now Category 値にマッピングし、表示方式は LIFF Admin 手動ソートを維持` |
| 残っている確認 | `rollout 基準`、`実際の AI model`、`定期補完 batch`、`復旧 / 履歴管理基準` |

## 文書の目的

- メタデータ migration、Developer Console 収集体系、PIA 争点を一度に追跡するための基準文書
- 推薦高度化前に必要なデータ基盤と運営ポリシーを開発 / 運営観点で再確認するための参照文書

## この文書で直接答えられる質問

- `Description / Category` migration ポリシーと Text Badge 除外基準
- `Developer Console` 必須入力と `NEW` 自動付与ポリシー
- `PIA / DD / AI review` で何が完了していて何が後続課題か
- `DD / LY PIA / GenAI Contact` のどの Jira 経路でどんな結論が出たか

## 適用範囲 / 非対象

- 既存 `Active MINI App` 対象の `Description / Category` migration と段階的 backfill の範囲
- JP / TW / TH で共通して使える `Description / Category` データフィールド構成の範囲
- Developer Console 正式メタデータ管理機能のリリース前までの追加バッチ更新の運用範囲
- Text Badge migration は `260624 Updated` 基準で今回の scope から除外
- 今回のプロジェクトの推薦関連の直接範囲は `推薦対象 pool 拡大` までに限定
- Trending Now 推薦ロジック、自動ソート、順位決定方式は別プロジェクトに分離
- `Phase 2` の新規メタデータ拡張は直接実装外の後続範囲
- `Target Version` は `26.15.0 (TBD)` に更新されており、段階別反映基準と一部 `DEV CHECK / TBD` 値は未確定状態

## 状態現況

- Wiki 文書状態とローカル追跡状態のいずれも `DEV REVIEW`
- 最終確認基準は `2026-07-15`、primary wiki は `v41`
- `2026-07-14` Slack 基準で開発は `2026-07-15` 開始、`2026-08-26` LIFF server release 目標で進行
- `260702 Updated` 基準で新規データフィールド、AI/User 運営ワークフロー、ロールバックポリシー、Category migration verification completed が反映完了
- `260703 Updated` 基準で Migration Targets 明確化が反映完了
- Data Migration scope は `Description / Category` 中心であり、`Text Badge` は今回の migration scope から除外
- Category は新規 Category 値を作らず既存 Trending Now Category 値にマッピング
- Category 生成で推薦 pool は拡大するが、表示方式は既存 `LIFF Admin` 手動ソートを維持
- Trending Now 推薦ロジックと自動ソートは別プロジェクトに分離
- DD / LY PIA / GenAI review は direct Jira 基準で終了状態
- 実際のサービス反映前には AI model と MINI PF 連携方式確定後に GenAI 後続レビューが必要

## 2026-07-10〜2026-07-13 Category / 推薦ロジック意思決定

| 区分 | 内容 |
| --- | --- |
| 確認された原則 | AI Category は新規 Category 値を作らず、現在 Trending Now に表示されている既存 Category 値にマッピング |
| 期待効果 | 既存 Trending Now Category 値がデータとして生成されると、その Category に表示可能な MINI App 数が増加 |
| 新たに確認された制約 | 現在 LIFF Admin は人が MINI App の表示順序を指定する仕様 |
| 1 次議論ポイント | Category 内に表示可能な MINI App 数が増えたときにどんな順序で見せるか検討が必要 |
| 検討された候補案 | `MAU / DAU` ベースの利用量が高いサービス優先ソート、MINI x Universal Search Phase 2 ソートロジック再利用、別途制御なしで内部処理順序維持 |
| 追加制約 | Universal Search ロジック再利用時には AI 生成データを Search DB に入れる必要があり、Universal Search 検索品質に影響を与える可能性があるため別途方式の検討とコスト試算が必要 |
| 最終整理 | Category 生成は今回の範囲で進めるが、Trending Now 推薦ロジックと自動ソートは別プロジェクトに分離 |
| 現在の表示方式 | AI で Category データを生成して pool は拡大するが、表示方式は既存と同じく LIFF Admin 手動ソートおよび表示方式を維持 |
| 後続方向 | 推薦ロジックはメタデータ migration 完了後に別プロジェクトとして推進し、事前準備のみ並行 |

## Jira 協業現況要約

| Ticket | 役割 | 状態 | 担当 | 現在の確認ポイント | 現在のアクション |
| --- | --- | --- | --- | --- | --- |
| `CONSULTINGDD-248` | DD レビュー | `Closed` | `Kang Hyelim` | `Migration Targets 明確化後の direct Jira 基準 close 確認`、`既存 Self-PIA 承認履歴を維持` | `追加 scope 変更時に再確認` |
| `PRIVACY-3666` | LY PIA レビュー | `Done` | `Seko Shuhei` | `取り扱い情報の変更なし`、`LYPIA 再実行不要` の再確認完了 | `Slack 内容をチケット履歴として残す` |
| `GENAICONTACT-2306` | GenAI 活用適正性レビュー | `Closed` | `Lee Addison（이정아）` | `PoC 進行承認`、`実サービス反映時に sub-task ベースの新規相談が必要`、`Gemini for Workspace と API ベース活用経路の区分` 整理完了 | `使用 AI モデルと MINI PF 連携方式の具体化後にレビュー進行` |

- `Metadata Enrichment` の Jira 協業は `DD + LY PIA + GenAI Contact` のいずれも direct Jira 基準で終了状態
- Jira comment の詳細タイムラインと解釈基準は [jira-tracking.md](/Users/user/aiwork/md/2026/Metadata%20Enrichment/jira-tracking.md) を優先参照する原則
- チケット状態または comment の変化が発生した場合は `jira-tracking.md` と `spec_status.md` を同時更新する原則

## PIA / Legal Slack 履歴

| 区分 | 内容 |
| --- | --- |
| Root thread | `[사전 상담 문의] MINI PF에서의 메타 데이터 마이그레이션`、`2026-04-07 15:31 KST` |
| 初期問い合わせ | `Channel Description` と `LIFF Admin（CMS）` 運営データを活用した metadata migration が `Self-PIA / Expert PIA` のどちらのフローかを確認 |
| 初期回答 | `mini App メタデータ（3rd Party）` が `第三者 AI（OpenAI / Google）` に転送される構造かどうかが核心検討ポイント |
| 後続 Jira | `CONSULTINGDD-248`、`PRIVACY-3666`、`GENAICONTACT-2306` 生成後に direct Jira 基準でレビュー終了 |
| 最新結論 | 変更されたデータ活用位置は取り扱い情報の変更がないため LYPIA 再実行不要 |
| 詳細根拠 | [pia-legal-slack.md](/Users/user/aiwork/md/2026/Metadata%20Enrichment/pia-legal-slack.md)、`Communication Channels`、`Jira 協業現況要約` |

## 背景

- 必須メタデータが欠如している MINI App の推薦エリア露出困難と多数のサービス発見機会の制限
- メタデータ不足による推薦高度化と探索体験改善の両方の阻害要因として認識
- CBD 運営チームの CMS ベース手作業メタデータ管理構造と高い運営コスト、最新性維持の難しさ
- 長期的な Provider の直接入力・修正ベースの Self-Serve 構造の必要性

## 問題点

### 1. メタデータの欠如が推薦と探索露出を制限している

- 必須メタデータ欠如時の推薦エリア除外構造による実際の利用量に関係なく露出機会が縮小
- Active MINI App 約 16,000 個のうち上位 40 個が全体 DAU の 83% を占める構造とロングテールアプリに不利な構造
- 構造化されたメタデータ不足による推薦候補群の拡大と精緻化の困難

### 2. 運営方式が手作業中心で拡張性が低い

- CP の直接管理がないため CBD 運営チームが公式ホームページを確認して手作業で登録・修正する構造
- 新規 MINI App が継続的に生成される状況で既存運営方式のデータ品質・最新性維持コストが増加
- Category / Description / Text Badge の基準のシステム化不在による探索 / 推薦ポリシーの拡張遅延

### 3. マイグレーションと収集体系を同時に整合させる必要がある

- 既存アプリ対象の migration / backfill の必要性と新規アプリ生成時点の収集体系の必要性
- AOA Category、OA Category、Channel Description 間の解釈優先順位の不一致時の誤分類リスク
- 一部の詳細仕様の `DEV CHECK` または `TBD` の残存状態

## 目標

- メタデータ収集・管理構造を自動化して推薦および探索品質を向上
- 既存 Active MINI App 対象の migration / backfill ベースのデータプール拡大
- 新規サービスの生成・編集時点から必須メタデータを直接入力する構造を構築
- 運営チームの手動管理コストを削減し、Provider Self-Serve 方向に転換

## KPI / Expected Impact

| 指標 | 仮説 / 目標 | 目標値 / 基準値 |
| --- | --- | --- |
| `既存 Active MINI App Backfill 完了率` | マイグレーションで推薦 / 探索に活用可能なデータプールを拡張 | `80% 以上` |
| `Top 100 MINI App メタデータ収集率` | 上位アプリのメタデータ欠如を減らして推薦品質改善の基盤を確保 | `N% 以上` |
| `新規 MINI App メタデータ収集率` | 生成時の必須入力で新規サービスのデータ空白を解消 | `100%` |
| `定量詳細数値` | OASIS 権限確保後に補強予定 | `Wiki 上の追加数値 TBD` |

### Expected Impact

- 推薦および探索高度化用の基盤データの安定的な確保効果
- 上位アプリ以外のさまざまな MINI App の発見機会拡大効果
- 運営チームの手作業入力・修正リソースの削減とデータ最新性維持の負担軽減効果
- 今後 Universal Search の結果表示と MINI Tab 探索で共通活用可能な構造化データ基盤の確保

### ユーザーリサーチ結果要約

- Wiki リンク: [Research Result - Metadata Survey](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4194710994)
- 調査目的: 推薦 / 探索画面で `Description`、`Badge` などのメタデータがアプリ理解度とクリック意向に与える影響を確認
- 調査方式: `Online Survey（Formine）+ OpenChat アドバイザー`
- 回答者数: 合計 `149 名`
- 回答者構成: `Heavy User 30 名`、`Existing User 75 名`、`Non-User 44 名`

| 項目 | 結果 | 解釈 |
| --- | --- | --- |
| Metadata の有無 | クリック意向 `28.2% → 60.4%`、`+32.2%p` | アプリ名とアイコンのみ表示時よりメタデータを一緒に表示するとクリック意向が大幅に上昇 |
| 女性の反応 | `27.3% → 66.2%`、`+38.29%p` | 女性ユーザーが説明情報により大きく反応 |
| Existing / Non-User の反応 | Existing User `+33.3%p`、Non-User `+31.8%p` | MINI App の使用経験が少ないユーザーほど説明情報が進入障壁を下げる役割を果たす |
| 文言の長さの好み | 短い文言 `49%`、長い文言 `31.5%` | 長い説明文よりも短くすぐに理解できる文言の方がより効果的 |
| メッセージタイプの好み | ゲーム例 `特典型 53.7%`、レストラン例 `特典型 67.8%` | 価値説明や機能説明よりも `ポイント`、`割引`、`クーポン` のような即時特典文言の方がより強い |
| 初めて見るアプリの選択基準 | `サービス説明文言 36.3%`、`レビュー / 星評価 21.4%`、`利用者数 / 人気度 15.7%`、`利用コンテキスト 14.1%` | 説明情報が 1 位で、信頼シグナルと人気度情報も一緒に重要 |
| MINI Tab 探索時に必要な情報 | `特典情報 23.8%`、`アプリ説明 23.0%`、`レビュー / 評価 / 利用者数 / ランキング 13.7%` | 探索段階でも説明と特典情報が核心であり、信頼指標は後順位だが意味がある |

- `Description` は `Phase 1` の必須収集項目として維持する根拠が十分な状態
- `Text Badge` は一般タグよりも `割引`、`ポイント`、`クーポン`、`初回利用特典` のようにすぐに利得が見える文言方向の方がより適切な状態
- `レビュー / 星評価 / 利用者数 / 人気度` は `Phase 2` の追加メタデータ候補として優先検討する価値がある状態
- `Heavy User` は信頼シグナルと人気度を、`Existing User / Non-User` はアプリ説明をより重要視する差があり、今後の探索画面優先度設計にも参考可能

## 仕様

### 1. データマイグレーションと段階的 Backfill

| 項目 | As-Is | To-Be |
| --- | --- | --- |
| 既存サービスデータ | 手作業運営値中心、欠如が多い | 既存運営データ + AI / ルールベース migration で段階的に補強 |
| Description | 運営チームが直接作成 | `Channel Description` を活用、Gemini Gem バッチ生成で 21 文字以内の `description2` を補完 |
| Category | 一貫した構造が不足 | `OA Category + LIFF Description` を参考に LIFF Admin 推薦 Category に分類 |
| Text Badge | 運営基準依存 | `260624 Updated` 基準で今回の Data Migration scope から除外 |

#### マイグレーション方向

- `Phase 1` の既存推薦エリア必須メタデータのうち `Description / Category` の migration / backfill に集中する方向
- `Description` の正確性優先、空のアプリ中心の適用と不適切ケースの手動検収キューへの移管原則
- 既存 Wiki 基準の Category は `Description + AOA Category + OA Category` シグナルの組み合わせで推論する方向だったが、`2026-06-17` Slack 基準では LIFF Admin 推薦 Category 生成フローを別途優先追跡
- `2026-06-17` Slack follow-up 基準で Category マイグレーションは LIFF Admin 推薦エリアのカテゴリ値を生成する用途に分離
  - 画面基準の候補: `Restaurants`、`Games`、`Promotions`、`Entertainment`、`Shopping`、`Lifestyle`、`HealthCare`
  - 例 1: `oa_industry_category_name = 飲食店・レストラン` であれば `Restaurants` に 1:1 マッチング後に MINI App Category として登録
  - 例 2: `oa_industry_category_name = 美容・サロン` であれば直接マッチングが難しいので `Lifestyle` 候補に置き `LIFF Description` を参考にして確定
  - LIFF Admin で実際に管理している Category リストは別途確認後に Excel で受領が必要
- `2026-07-10` Slack 基準で AI Category は新規 Category 値を作らず、現在 Trending Now に表示されている既存 Category 値にマッピングする方式で確認
- Category 値が生成されると、その Category に表示可能な MINI App 数が増える構造として理解
- Category 内の MINI App 表示順序は今回のプロジェクトで新たに定義しない
  - 現在 LIFF Admin は人が表示順序を指定する仕様
  - AI Category 生成で pool は拡大するが、表示方式は既存 LIFF Admin 手動ソートおよび表示方式を維持
  - Trending Now 推薦ロジックと自動ソートは別プロジェクトに分離
- `Text Badge` はデータ整合性の検討結果と最新 scope 基準で今回のマイグレーション対象から除外

#### Channel Description 生成方法論確定基準

- 基準 Wiki: `202605 MINI - MINI Metadata Enrichment（Channel Description）`（`pageId=4134140714`、`v13`）
- 目的: 既存 `Channel Description` を推薦エリアですぐに読める 21 文字以内の短い説明に変換
- 入力データ: `chgw.channel` から抽出した `channel_id`、`name`、`description` テーブル
- ファイル形式: `csv` も可能だが、検証過程では `tsv` の方が中断が少なくより安定的だった状態
- 実行ツール: [生成専用 Gemini Gem](https://gemini.google.com/gem/85ad668b7723)
- 実行方式: テーブルファイルアップロード後に `description` を row 単位で要約生成
- 出力方式: `description` の隣に `description2` カラムを追加後にテーブルファイルとして出力
- 長さ基準: 各 `description2` は 21 文字以内
- ブランド名基準: 必要な場合はブランド名を使用可能、ただし `WANDA`、`SABON` のような原文ブランド表記は任意変換しない基準
- 入力検証: テーブル未アップロードまたは `channel_id`、`name`、`description` の 3 カラム未充足時は適切なテーブルファイルアップロードを要求
- 品質検収: `description2` の生成有無を確認、一般的で特徴のない説明文が大量に生成されれば失敗と判断
- プロンプト運用原則: ルールを多く入れた UX copywriter 型プロンプトよりも短くシンプルなプロンプトの方がアプリ別の特徴をよりよく反映した結果
- 再現性メモ: 生成結果は毎回完全に同一でない可能性があるため、最終使用前にファイル単位で検収が必要

#### プラットフォーム要件

| No | Description | History |
| --- | --- | --- |
| `001` | **Description / Category 共通フィールド構成**<br>JP / TW / TH で共通して使用できる Description および Category フィールド構成が必要<br>現在 TW / TH でこのデータを活用しない場合でも、今後の国別拡張時に同じフィールド構造を使用できる必要がある |  |
| `002` | **Description Migration**<br>事前に定義された Methodology に従って Description データを生成し、生成結果を Description フィールドに反映できる必要がある |  |
| `003-1` | **Category Migration**<br>事前に定義された Methodology に従って Category データを分類し、分類結果を Category フィールドに反映できる必要がある |  |
| `003-2` | **分類不可 Category の処理**<br>Category を判断できないデータは任意分類せずに null 値を維持する必要がある<br>null 値は推薦ロジックの対象から除外できる必要がある<br>CBD 担当者と協議された基準に従う | `ref. Slack` |
| `004-1` | **追加一括更新のサポート**<br>Developer Console のメタデータ管理機能がリリースされるまで、欠如または変更されたメタデータを追加バッチで更新できる必要がある<br>初期マイグレーション後も 1〜2 回レベルの追加バッチ更新を実施できる必要がある<br>追加バッチはリクエストベースで実施できる必要がある |  |
| `004-2` | **更新対象データの抽出**<br>Description または Category の値が空の MINI App を抽出できる必要がある<br>新規登録された MINI App を基準に更新対象を選別できる必要がある |  |
| `004-3` | **再生成 / Backfill のサポート**<br>既存の生成ロジックおよびプロンプトを活用して Description と Category を再生成できる必要がある<br>再生成結果を既存のデータフィールド値に反映できる必要がある |  |
| `005` | **既存値の保護ポリシー**<br>既存に Description または Category の値がすでに存在する場合、基本的に既存の運営値を維持する必要がある<br>初期マイグレーションと追加バッチ更新は空値の補完を基本原則とする必要がある |  |
| `006` | **ロールバック / 再処理基準**<br>誤ったバッチ結果が反映された場合に以前の値に復旧できる必要がある<br>このため更新前のバックアップテーブルまたは batch_id 基準の復旧方式を提供する必要がある |  |
| `007` | **更新履歴管理**<br>Description / Category バッチ更新の実行時点、対象範囲、生成方式、反映結果を履歴として保存する必要がある<br>データ問い合わせや再処理時にどのバッチで生成・反映された値かを確認できる必要がある<br>例: 実行日時、対象国、全対象件数、反映完了件数、未反映件数、batch_id など |  |
| `008` | **データ更新リクエスト権限および手順**<br>Developer Console リリース前の追加データ更新リクエストは PM が実施できる必要がある<br>バッチ実施前に PO および CBD 担当者と対象範囲と実行日程を協議できる必要がある |  |
| `009` | **段階的マイグレーション / ロールアウト基準の提案**<br>Description / Category マイグレーションは全データを一度に反映せず、段階的に反映できる必要がある<br>段階基準は DAU、推薦エリアの影響度、データ処理量、推薦ロジック反映時のサーバー負荷可能性を考慮して Server / Data 担当者が提案する必要がある<br>各段階別の反映後にデータ品質、推薦ロジックへの影響、システム負荷可能性を確認してから次の段階へ拡大 |  |

#### 段階的ロールアウト方向

- 全体一括反映よりも段階的ロールアウトを優先検討
- 初期対象は DAU または推薦エリアへの影響度が高い MINI App から選別する方向
- 段階基準は PM が固定せず Server / Data 担当者への提案依頼が必要
- 段階別反映後にデータ品質とシステム負荷可能性の確認が必要
- 推薦ロジックへの影響は今回のプロジェクトで直接解決せず、別途推薦ロジックプロジェクトの検討項目に分離
- 次の段階拡大前にバッチ履歴と反映結果の確認が必要

### 2. Developer Console 収集体系と新規サービスポリシー

| 項目 | As-Is | To-Be |
| --- | --- | --- |
| 生成時の入力 | メタデータの構造的収集なし | Create API で `Description`、`Category` の入力体系を優先検討 |
| 編集時の入力 | 既存サービスは値が空の可能性がある | Update API で直接編集可能、必須値未入力時は更新制限 |
| Category | 別途フィールド体系が不十分 | 単一選択値、CMS カテゴリリストベース |
| Text Badge | 運営定義中心 | 今回の Data Migration scope では除外、Developer Console 長期収集項目は別途検討 |
| New 状態 | 手動運営 | 新規生成サービスに `NEW` を自動付与後に N 日後に自動解除する方向 |

#### 主要ルール

- `Description` は最大 21 文字を推奨、特殊文字と入力ルールの制限
- `Description` 生成プロンプトは別途 Wiki（`pageId=4134140714`）基準で管理
- `Category` は単一選択のみ許可
- `Text Badge` は今回の Data Migration scope 除外、今後 Developer Console の入力項目として別途検討可能
- 既存サービスのメタデータ空欄を許可し、編集進入時に null 状態を返す構造
- CMS 同期時点、Patch 方式、Audit Log フィールドなどの一部 `DEV CHECK` が残存している状態

### 3. 今後の拡張方向

| 項目 | 現在 | 今後の方向 |
| --- | --- | --- |
| Self-Serve | 運営チームの介入割合が大きい | CP の直接入力・修正構造を拡大 |
| 収集項目 | Category / Description / Text Badge 中心 | ユーザーリサーチ結果に応じて新規メタデータ項目を追加 |
| 推薦活用 | Trending Now の表示対象 pool の拡大中心 | 推薦ロジックと自動ソートは別プロジェクトで検討 |

#### 運用メモ

- `Phase 2` のユーザーリサーチ結果ベースの追加メタデータ項目拡張の検討
- CP の直接入力が難しい情報についてのプラットフォームサポート構造の別途設計方向の提案状態

## 影響範囲 / 依存関係

- `CBD Developer Console`、`MINI PF Server`、`CMS`、`LIFF Admin`、`AOA / OA` data source の影響範囲
- AI ベースの Description 生成、Category 分類、`CBD` 手動検収プロセスの依存関係
- 追加バッチ更新、バックアップテーブル、batch_id ベースの履歴管理と復旧方式の依存関係
- 推薦 pool 拡大に伴う既存 LIFF Admin 手動ソート運用方式の確認の必要性
- Trending Now 推薦ロジックと自動ソートは別プロジェクトに分離されるため、本プロジェクトでは直接実装の依存関係から除外
- `CONSULTINGDD-248`、`PRIVACY-3666`、`GENAICONTACT-2306`、`Data Source for PIA Review` の後続合意の依存関係
- Gen AI review 進行のための AI モデル、MINI PF 連携方式、データ転送範囲の確認の依存関係

## 現在の確認ポイント

核心は `レビュー終了`、`Category 範囲整理`、`rollout / 運営方式の未確定` に分かれる

| 領域 | 現在確認された内容 | 残っている確認 / アクション | 根拠 |
| --- | --- | --- | --- |
| Target / 日程 | `26.15.0 (TBD)`、開発 `2026-07-15~2026-08-13`、QA `2026-08-14~2026-08-25`、リリース配布 `2026-08-26` | release checklist 作成、target version 確定 | `一目でわかる`、`Source of Truth / Sync Basis`、`意思決定履歴` |
| Review gate | `DD / LY PIA / GenAI Contact` direct Jira 基準終了 | scope 変更時に DD / PIA / GenAI を再確認 | `Jira 協業現況要約` |
| GenAI 後続 | 内部 PoC 進行可能、実サービス反映時に `GENAICONTACT-2306` sub-task 基準後続相談が必要 | 実際の AI model、MINI PF 連携方式、データ転送範囲の整理 | `Jira 協業現況要約`、[プラットフォーム実行方式 thread](https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1782279692279919?thread_ts=1775721596.760729&cid=C08G6L1FFUJ) |
| Description | [Channel Description Methodology](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4134140714) `v13` 基準 21 文字以内 `description2` 生成方式確定 | 実際の運用適用範囲、生成結果の検収主体、検収キュー連結方式の確認 | `仕様 > Channel Description 生成方法論確定基準` |
| Category | 新規 Category 値を作らず既存 Trending Now Category 値にマッピング | 実際の LIFF Admin Category リスト、7 個の Category 以外の拡張有無、Promotions 詳細分類ガイドの整理 | [Description / Category thread](https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1777510893737409)、[Category data review thread](https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1781744601153999) |
| Text Badge | `260624 Updated` 基準で今回の Data Migration scope から除外 | Developer Console 長期収集項目への含有有無は別途検討 | `適用範囲 / 非対象`、`仕様` |
| 推薦表示方式 | Category 生成で推薦 pool は増やすが、表示方式は既存 LIFF Admin 手動ソートを維持 | 推薦ロジック、自動ソート、MAU/DAU ベースのソートは別プロジェクト候補として整理 | [Trending Now 推薦アプリ運営方式 thread](https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1783904938775139)、`意思決定履歴` |
| 段階的 rollout | 全体一括反映よりも段階的 rollout を優先検討 | DAU、推薦エリア影響度、データ処理量、サーバー負荷基準を Server / Data 担当者への提案依頼 | `仕様 > 段階的ロールアウト方向` |
| Developer Console | Console 収集体系がまだ具体化されておらず新規 MINI App metadata の空白可能性が存在 | Console update 日程、マイグレーション前の先行反映可能有無、遅延時の定期補完方式の確認 | [Developer Console schedule thread](https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1782963960411519) |
| 追加 batch / 復旧 | 初期 migration 以降の追加 batch と batch_id ベース手動復旧方向 | 追加 batch 可能回数、リクエスト主体、承認手順、backup / log フィールド範囲の確定 | `仕様 > プラットフォーム要件` |
| Support matrix / UI detail | region / LIFF type / channel type support matrix と UI 詳細値の一部が空欄 | `Release Checklist`、`Error Code`、`CMS 同期時点`、`Patch 方式`、`Audit Log`、XLT 文言の補強 | `サポート範囲 / ロールアウト条件` |

## サポート範囲 / ロールアウト条件

- 生成時点の収集体系の `Login Channel` と `MINI App Channel` Create / Update API への含有方向
- プロジェクト導入以前の生成分を含み値の空欄を許可した後に編集で補完する構造の既存サービスポリシー
- 新規生成サービス適用の `NEW` 自動付与ポリシーと維持期間 `N 日` の `TBD` 状態
- region / LIFF type / channel type 別 support matrix の存在と実際の支援値の空欄状態

## 現在の基準で知っておくべき未確定事項

| 優先度 | 未確定項目 | なぜ重要か | 必要な決定 / 確認 |
| --- | --- | --- | --- |
| P0 | Target version / release checklist | release 判断基準 | `2026-08-26` リリース配布基準 checklist 作成、`26.15.0 (TBD)` 確定 |
| P0 | 段階的 rollout 基準 | 大量反映リスクとサーバー負荷の判断 | DAU、推薦影響度、処理量、次段階拡大条件 |
| P0 | 実際の AI model / MINI PF 連携方式 | GenAI 実サービス後続 review 必要条件 | 開発 framework 共有、GenAI sub-task 進行有無 |
| P0 | 追加 batch 運営方式 | 新規 MINI App metadata 空白防止 | 追加 batch 可能回数、リクエスト主体、承認手順 |
| P1 | Rollback / 再処理範囲 | 誤って反映された metadata の復旧が必要 | batch_id、backup table、log フィールド、手動復旧基準 |
| P1 | Developer Console 日程 | 長期収集体系と重複補完作業への影響 | 10 月以降の計画、マイグレーション前の先行反映可能有無 |
| P1 | Category 運営ガイド | 誤分類と運営 Category の不一致防止 | 7 個の Category 固定有無、Promotions / Lifestyle の詳細基準 |
| P1 | LIFF Admin Category 実際のリスト | migration 結果が運営リストと合致するかの確認が必要 | 運営/表示 Category の差異、revised file レビュー |
| P2 | `NEW` 自動解除期間 | 新規サービス表示ポリシーの完成が必要 | `N 日` 値の確定 |
| P2 | UI / API 詳細値 | QA と開発実装基準の完成が必要 | XLT、Placeholder、Tip、Error Code、CMS 同期時点、Patch 方式、Audit Log |
| P2 | Support matrix | 適用範囲文書の完成が必要 | region / service type / channel type の値を補完 |

## 意思決定履歴

### 2026-07-02~2026-07-03 Marked 仕様更新根拠

| 日付 | Slack 根拠 | 意思決定 / 仕様反映 | ヒストリーメモ |
| --- | --- | --- | --- |
| `2026-07-02` | `C08G6L1FFUJ / 1782963551.575789`、`C08G6L1FFUJ / 1783086780.615319` | `AI 生成データ` と `User 入力データ` を分けて管理し、ロールバック機能は別途提供せず、データ修正は LIFF Admin 運営方式で処理 | Wiki History の `260702 Updated` に反映された新規データフィールド、AI/User 運営ワークフロー、ロールバックポリシーの直接根拠。`1783086780.615319` は KST 基準 2026-07-03 follow-up だが 260702 更新の背景として一緒に保管 |
| `2026-07-02` | `C08G6L1FFUJ / 1782963551.575789` | Category マイグレーション最終案とデータ生成テスト完了内容を企画 Wiki に反映 | Wiki History の `Category migration verification completed` の根拠 |
| `2026-07-03` | `C08G6L1FFUJ / 1783038600.281419`、`C08G6L1FFUJ / 1783086780.615319` | メタデータ生成は非定期的に複数回実行できる必要があり、段階的ロールアウト、TW/TH 拡張、Developer Console 日程の不一致への対応を考慮 | Wiki History の `260703 Updated / Clearly Define Migration Targets` の根拠 |
| `2026-07-03` | `C08G6L1FFUJ / 1783038600.281419`、`C08G6L1FFUJ / 1783086780.615319` | 現在の生成対象は `Category` と `Description` であり、両方の値がない MINI App を 1 次対象とするが、今後各データがない場合にそのデータを生成できる前提が必要 | Migration Targets 明確化と追加 batch / backfill 前提の根拠 |
| `2026-07-07` | `C08G6L1FFUJ / 1783409177.664789` | `User Desc > AI Desc` の優先順位適用。User Desc がなく AI Desc があれば AI Desc を Description 値として使用。CP が直接修正した場合は User Desc として保存 | AI/User Description 運営ワークフロー詳細化の根拠 |
| `2026-07-07` | `C08G6L1FFUJ / 1783409177.664789` | AI Category は現在 Trending Now で使っている推薦 Category 値にマッピングし、既存 Category と同じ性格のデータとして活用して推薦 pool を拡大 | AI Category 運営ポリシーと推薦 pool 拡大目的の根拠 |
| `2026-07-07` | `C08G6L1FFUJ / 1783409177.664789` | AI Category を別の Category として追加したり既存 Category リストの末尾に新しい項目として作ったりする必要はなく、既存 Category 運営仕様に従う方向 | 新規 Category 値の未生成と既存 Category マッピング原則の根拠 |

### 2026-07-09~2026-07-13 推薦ロジック分離決定

| 日付 | Slack 根拠 | 意思決定 / 仕様反映 | ヒストリーメモ |
| --- | --- | --- | --- |
| `2026-07-09` | `C08G6L1FFUJ / 1783597592.996209` | AI で補完された Category が推薦エリアリストに表示されるか、別途制御が必要かの確認が必要 | Category pool 拡大が実際の表示リストと表示順序の議論につながった出発点 |
| `2026-07-10` | `C08G6L1FFUJ / 1783671990.003499`、`C08G6L1FFUJ / 1783672539.374909` | 現在 LIFF Admin は人が表示順序を指定する仕様であり、PM は表示順序ロジックが別途あると誤解していた状態だった | 既存運営仕様の確認と PM 内部判断の必要性が明らかになった地点 |
| `2026-07-10` | `C08G6L1FFUJ / 1783673558.041229` | Universal Search ソートロジックの再利用は Search DB への反映と検索品質への影響可能性があり、別途方式の検討とコスト算定が必要 | 推薦ロジックを今回のプロジェクトに入れにくい技術/運営制約の根拠 |
| `2026-07-13` | `C08G6L1FFUJ / 1783905532.780079` | 本プロジェクトはメタデータ確保で推薦対象 MINI App pool を拡大することに集中し、Trending Now 推薦ロジックは別プロジェクトとして分離 | 推薦ロジックの限界を踏まえ、今回のプロジェクトは pool 拡大まで進行するという最終方向 |
| `2026-07-13` | `C08G6L1FFUJ / 1783915728.561359` | Category 生成は今回の範囲で進めるが、表示方式は既存と同様に LIFF Admin 手動ソートおよび表示方式を維持 | Category データ生成と推薦ロジック開発を分離した最終仕様 |
| `2026-07-13` | `C08G6L1FFUJ / 1783915910.355989` | Onoue-san が上記の分離方向を確認 | 推薦ロジック分離決定の協業確認根拠 |
| `2026-07-14` | `C08G6L1FFUJ / 1784019450.359519` | 開発は `2026-07-15` から開始し、`2026-08-26` LIFF server release 日程に合わせて配布目標を設定 | 開発期間と配布目標をローカル追跡日程に反映した直接根拠 |
| `2026-07-16` | `ユーザー直接更新` | 開発終了日は `2026-08-13`、QA 期間は `2026-08-14~2026-08-25`、リリース配布日は `2026-08-26` で管理 | QA 開始前の開発終了基準とリリース配布日をローカル追跡日程に反映 |

- 今回のプロジェクトの推薦関連目的は `メタデータ確保 → 既存 Trending Now Category にマッピング可能な MINI App 数の増加 → 推薦 pool 拡大` までに整理
- `どのアプリをどの順序で自動推薦/ソートするか` は本プロジェクトの直接範囲ではなく別途推薦ロジックプロジェクトの検討範囲
- 短期の表示方式は既存 LIFF Admin 手動ソートおよび表示方式を維持
- Universal Search Phase 2 ロジックの再利用は候補として言及されたが、Search DB への反映と検索品質への影響可能性のため、本プロジェクトの即時適用範囲からは除外

## 仕様変更事項

### Wiki に明記された変更履歴

| 日付 | 内容 | 備考 |
| --- | --- | --- |
| `2026-03-12` | `Create a WIKI` | 初期生成 |
| `2026-04-06` | `UX research update`、`Data migration checklist update`、`CBD Developer Console requirements summary` | 一般更新 |
| `2026-04-09` | `Updated requirements for data migration`、`Updated requirements for the Category data field` | `260409 Updated` |
| `2026-04-30` | `Updated a Detailed Feasibility Check` | `260430 Updated` |
| `2026-05-07` | `Updated Data Source for PIA Review` | `260507 Updated` |
| `2026-06-24` | `Update the data migration approach and platform outcomes based on the data consistency validation results`、`Draft the release rollout strategy`、`Exclude the Text Badge item from the scope` | `260624 Updated` |
| `2026-07-02` | `Update the specifications based on the outcomes of the June 30 meeting`、`Add new data fields and define the operational workflow (AI/User) and rollback policy`、`Category migration verification completed` | `260702 Updated` |
| `2026-07-03` | `Clearly Define Migration Targets` | `260703 Updated` |

### 補助追跡基準

- 現在確認のページバージョンは `v43`、最新 marked history は `2026-07-03 / 260703 Updated` 基準
- `2026-07-16` WIKI v43 基準で `LIFF-1552` と QA 担当者追加を確認
- レビュー gate は `2026-07-15` direct Jira 基準で `CONSULTINGDD-248 Closed`、`PRIVACY-3666 Done`、`GENAICONTACT-2306 Closed` の状態
- Slack 基準の決定根拠は `Communication Channels` と `意思決定履歴` を優先確認
- リンク基準の文書は `Related Documents`、Slack 基準の thread は `Communication Channels` を優先確認

## 次のアクション

| 優先度 | Action | 確認対象 | 根拠 |
| --- | --- | --- | --- |
| P0 | Target version と release checklist の確定 | PM / Server / Data | `現在の基準で知っておくべき未確定事項` |
| P0 | 実際の AI model と MINI PF 連携方式の整理 | Server / Data / GenAI review 担当 | `Jira 協業現況要約`、`現在の確認ポイント` |
| P0 | 段階的 rollout 基準の提案を受領 | Server / Data | `仕様 > 段階的ロールアウト方向` |
| P1 | 追加 batch 運営基準の確定 | PM / PO / CBD / Server | `仕様 > プラットフォーム要件` |
| P1 | batch_id / backup / log ベースの復旧基準の確定 | Server / 運営担当 | `現在の確認ポイント` |
| P1 | Category 運営ガイドの補強 | PM / CBD / Data | `現在の基準で知っておくべき未確定事項` |
| P1 | 推薦ロジック別プロジェクトの事前検討項目の整理 | PM / Search または推薦担当 | `2026-07-10~2026-07-13 Category / 推薦ロジック意思決定` |

## Source of Truth / Sync Basis

| Source | Current Basis | When It Wins | Last Checked |
| --- | --- | --- | --- |
| Primary Wiki | [pageId=3854116559 / v43](https://wiki.workers-hub.com/pages/viewpage.action?pageId=3854116559) | `最新仕様の本文、History Marked、scope 基準` | `2026-07-16` |
| Direct Jira | [LINEPLAN-82441](https://jira.workers-hub.com/browse/LINEPLAN-82441)、[LIFF-1552](https://jira.workers-hub.com/browse/LIFF-1552)、[CONSULTINGDD-248](https://jira.workers-hub.com/browse/CONSULTINGDD-248)、[PRIVACY-3666](https://jira.workers-hub.com/browse/PRIVACY-3666)、[GENAICONTACT-2306](https://jira.workers-hub.com/browse/GENAICONTACT-2306) | `レビュー状態、担当、チケット終了有無の基準` | `2026-07-16` |
| Slack / Meeting | `Communication Channels` に整理された主要 thread | `Wiki にまだ反映されていない最新決定と協業コンテキストの基準` | `2026-07-15` |
| Roadmap / Scrum | [Roadmap](https://wiki.workers-hub.com/pages/viewpage.action?pageId=3699295481)、`pageId=3929819931`、[ongoing.md](/Users/user/aiwork/md/me/ongoing.md) | `active project 状態と週次進行状況の補助基準` | `2026-07-15` |
| Figma / Design | `確認が必要` | `画面 UI 基準が別途確定された場合の画面詳細基準` | `確認が必要` |
| Local Notes | `jira-tracking.md`、`pia-legal-slack.md`、`recommendation-logic-concept.md` | `Jira / Slack 詳細ヒストリーと解釈の補助基準` | `2026-07-15` |

## Related Documents

| Type | Document | Role | Latest Basis |
| --- | --- | --- | --- |
| Project Wiki | [Metadata Enrichment Wiki](https://wiki.workers-hub.com/pages/viewpage.action?pageId=3854116559) | `企画/仕様基準` | `v43 / LIFF-1552 および QA 担当者追加反映` |
| Roadmap | [1. On-going Projects & Roadmap](https://wiki.workers-hub.com/pages/viewpage.action?pageId=3699295481) | `PIC active project 状態の補助基準` | `v152 / Metadata DEV REVIEW、target TBD` |
| Figma / Design | `確認が必要` | `デザイン/画面基準の存在有無の確認` | `確認が必要` |
| Jira | [LINEPLAN-82441](https://jira.workers-hub.com/browse/LINEPLAN-82441) | `Plan ticket / プロジェクト追跡` | `In Progress / 2026-04-13 updated` |
| Jira | [LIFF-1552](https://jira.workers-hub.com/browse/LIFF-1552) | `LIFF Epic / Server 実装追跡` | `In Progress / 2026-07-16 created` |
| Jira | [CONSULTINGDD-248](https://jira.workers-hub.com/browse/CONSULTINGDD-248) | `DD レビュー` | `Closed / 2026-07-07 updated` |
| Jira | [PRIVACY-3666](https://jira.workers-hub.com/browse/PRIVACY-3666) | `LY PIA レビュー` | `Done / 2026-06-24 updated` |
| Jira | [GENAICONTACT-2306](https://jira.workers-hub.com/browse/GENAICONTACT-2306) | `GenAI 活用レビュー` | `Closed / 2026-05-18 updated` |
| Related Wiki | [メタ データ 管理 自動化 Reference Research](https://wiki.workers-hub.com/pages/viewpage.action?pageId=3965273073) | `Developer Console / 競合リサーチ根拠` | `Wiki リンク基準` |
| Related Wiki | [PIA Request Summary](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4099362335) | `PIA データソース説明基準` | `Jira comment での最新基準参照` |
| Related Wiki | [Channel Description Methodology](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4134140714) | `Description 生成方法論` | `v13 / 21 文字 description2 生成方式` |
| Related Wiki | [Research Result - Metadata Survey](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4194710994) | `ユーザーリサーチ根拠` | `v102 / metadata クリック意向根拠` |
| Local Note | [jira-tracking.md](/Users/user/aiwork/md/2026/Metadata%20Enrichment/jira-tracking.md) | `Jira 協業ヒストリー` | `direct Jira 再確認が必要` |
| Local Note | [pia-legal-slack.md](/Users/user/aiwork/md/2026/Metadata%20Enrichment/pia-legal-slack.md) | `PIA / Legal Slack ヒストリー` | `Slack thread 補助基準` |

## Communication Channels

| Thread | Topic | 核心要約 | 現在の結論 / 反映位置 |
| --- | --- | --- | --- |
| [C08G6L1FFUJ / 1777428290](https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1777428290572859) | `PIA / GenAI review 情報リクエスト` | `PIA 検討に必要なデータ取得方式、原泉システム、保存場所、連携方式、AI 処理方式の整理依頼` | `PIA と GenAI review を分離して進行 / PIA 履歴、Jira 要約、意思決定履歴に反映` |
| [C08G6L1FFUJ / 1777428894](https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1777428893954749) | `Text Badge with AOA Category` | `AOA Category とメッセージ履歴を Text Badge マッチングに使えるか確認` | `AOA メッセージだけでは安定したマッピングが難しい / 確認ポイントと履歴に反映` |
| [C08G6L1FFUJ / 1777510894](https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1777510893737409) | `Description / Category 生成方式` | `Channel Description ベースの Description 生成と OA Category ベースの再分類の議論` | `Description は 21 文字以内で生成、Category は 7 個の推薦 Category に rule-based マッピング / 仕様に反映` |
| [C08G6L1FFUJ / 1780275191](https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1780275191236329) | `Metadata project status inquiry` | `リサーチ以降の Category / Text Badge 進行状態と Description 連結状況の確認` | `Description 仮生成準備、OA bot_mid の連結性が低い / 状態と確認ポイントに反映` |
| [C08G6L1FFUJ / 1781669059](https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1781669058508069) | `Developer Console metadata collection` | `新規 MINI App メタデータ空白防止のための Console 日程と定期補完の必要性確認` | `Console 収集体系の具体化前まで定期追加プロセスの検討が必要 / 確認ポイントに反映` |
| [C08G6L1FFUJ / 1781744601](https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1781744601153999) | `Category data review` | `AI 生成 Category のレビュー、Other 除外、運営 Category 再分類基準の整理` | `Other 除外後に運営 Category へ再分類 / 仕様と履歴に反映` |
| [C08G6L1FFUJ / 1782963960](https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1782963960411519) | `Developer Console schedule alignment` | `Console update 日程、1MM 工数、8~9 月の可能性、ポリシー検討負担の確認` | `10 月着手の可能性、短期 LY-side 管理と定期補完の検討 / 確認ポイントに反映` |
| [C08G6L1FFUJ / 1783042018](https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1783042017777439) | `AI-generated data usage / CP notification` | `AI 生成データの活用、CP 事前通知、Developer Site News、契約リスクの議論` | `事前通知と UX/UI guideline の前提検討、事業判断が必要 / 履歴に反映` |
| [C08G6L1FFUJ / 1783904939](https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1783904938775139) | `Trending Now 推薦アプリ運営方式` | `LIFF Admin 推薦 MINI App の表示順序と自動化の可能性を確認` | `現在は手動選定、自動化は別途ソートロジックが必要 / 推薦ロジック分離決定に反映` |
| [C060CRYGM0V / 1782279510](https://group-workers-hub.slack.com/archives/C060CRYGM0V/p1782279510111309?thread_ts=1775543476.397369&cid=C060CRYGM0V) | `LY PIA 再実行必要有無` | `変更されたデータ活用位置が既存取り扱い情報の範囲内かを再確認` | `取り扱い情報の変更がないため LYPIA 再実行不要 / Jira 要約と履歴に反映` |
| [C08G6L1FFUJ / 1782279692](https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1782279692279919?thread_ts=1775721596.760729&cid=C08G6L1FFUJ) | `プラットフォーム実行方式 / AI モデル` | `AI 連携をプロダクション環境で実行できるかと同一 AI モデルの使用有無の確認` | `プロダクション実行の前提は可能、実際の AI モデルの確認が必要 / 確認ポイントと未確定事項に反映` |

## メモ

- 仕様の質問は `仕様`、`現在の確認ポイント`、`現在の基準で知っておくべき未確定事項` を優先参照
- 状態の質問は `スキル実行時更新1行要約`、`一目でわかる`、`状態現況`、`次のアクション` を優先参照
