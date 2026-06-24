<!-- auto-translated: 2026-06-24 -->

---

title: "Universal Search MINI APIマイグレーション"
owner: Jean.sjkim
last_updated: 2026-06-17
name: "Universal Search MINI APIマイグレーション"
status: "release"
category: "mini-universal-search"
wikiurl: "https://wiki.workers-hub.com/display/CommunicationCompany/MINI+PF+-+Universal+Search_+MINI+API+Migration_API_Specification"

---

# Universal Search MINI APIマイグレーション

## 0. クイックリファレンス

| 項目 | 内容 |
| --- | --- |
| ソースプロジェクトファイル | [universal-search-mini-api-migration.md](/Users/user/mini-pm-docs/팀공통/projects/done/universal-search-mini-api-migration.md) |
| カテゴリーハブ | [README.md](README.md) |
| カテゴリー | `mini-universal-search` |
| 関連コアスペック | [04-roadmap-and-constraints.md](04-roadmap-and-constraints.md) |
| ターゲット / リリース | `2026-04-30` |
| 日付範囲 | `2025-11-03 ~ 2026-04-30` |
| プライマリリンク | `https://wiki.workers-hub.com/display/CommunicationCompany/MINI+PF+-+Universal+Search_+MINI+API+Migration_API_Specification` |
| リリース分析 | - |
| 期待影響 | SLM 依存度の縮小と MINI API 基盤のUniversal Search検索/推薦運用基盤の確保 |
| キーワード | `universal search`, `MINI API`, `SLM migration`, `sync` |

## 1. シナリオ範囲

| 項目 | 内容 |
| --- | --- |
| シナリオ/機能 | Universal Search MINI APIマイグレーション |
| 目的 | ソリューション: Universal SearchのMINI結果/推薦表示のためのMINI API仕様と開発を完了し、SLMおよび一部LIFFデータをMINI PFリポジトリに同期する構造を定義する。 |
| 関連ページ / サーフェス | Universal Search / MINI API / Search Result / Recommendation / Data Sync |
| 関連範囲 | Universal SearchのMINI結果/推薦をSLM中心構造からMINI API中心構造に転換するAPI要求事項の定義 / 検索ON/OFF（SLM）および検索ON/OFF（Dev Center）が両方ONの時のみ検索結果を表示する… |
| 状態 | `RELEASE` / ターゲット `2026-04-30` / 完了バックフィルノート |

## 2. スペックインデックス

| パス | ページ / サーフェス | スペック番号 | 項目 | 備考 |
| --- | --- | --- | --- | --- |
| ソースセクション | Universal Search / MINI API / Search Result / Recommendation / Data Sync | `001` | 概要 | 問題点: Universal SearchをMINI Appの主要誘導チャネルに強化しようとしたが、検索結果と推薦運用がSLMに… |
| ソースセクション | Universal Search / MINI API / Search Result / Recommendation / Data Sync | `002` | 核心範囲 | Universal SearchのMINI結果/推薦をSLM中心構造からMINI API中心構造に転換するAPI要求事項の定義… |
| ソースセクション | Universal Search / MINI API / Search Result / Recommendation / Data Sync | `003` | 期待効果 | Universal SearchのMINI検索/推薦運用においてSLM依存度を低下させ、MINI側の制御権を拡大 |
| ソースセクション | Universal Search / MINI API / Search Result / Recommendation / Data Sync | `004` | 管理メモ | Service PM Jira: LINEPLAN-82463 |

## 3. 詳細スペック

### スペック001. 概要

| 区分 | 内容 |
| --- | --- |
| 関連ページ / サーフェス | Universal Search / MINI API / Search Result / Recommendation / Data Sync |
| ユーザーアクション / トリガー | Universal Search MINI APIマイグレーション範囲の機能を整理または確認する時 |
| 基本動作 | 問題点: Universal SearchをMINI Appの主要誘導チャネルに強化しようとしたが、検索結果と推薦運用がSLMに依存して構造的制約と運用柔軟性の限界があった。 |
| ポリシー | ソリューション: Universal SearchのMINI結果/推薦表示のためのMINI API仕様と開発を完了し、SLMおよび一部LIFFデータをMINI PFリポジトリに同期する構造を定義する。/ 完了管理基準: ウィキ状態… |
| 例外 / エラー | なし |
| XLT / メッセージ | なし |
| 備考 / 履歴 | ターゲット `2026-04-30` / Universal Search用MINI API仕様および開発完了、SLM依存度縮小基盤確保（API配布はPhase 2プロジェクトで進行予定） |

#### ソースハイライト

- **問題点**: Universal SearchをMINI Appの主要誘導チャネルに強化しようとしたが、検索結果と推薦運用がSLMに依存して構造的制約と運用柔軟性の限界があった。
- **ソリューション**: Universal SearchのMINI結果/推薦表示のためのMINI API仕様と開発を完了し、SLMおよび一部LIFFデータをMINI PFリポジトリに同期する構造を定義する。
- **完了管理基準**: ウィキ状態は`DONE`であり、チーム共通`done`バケットにはAPI開発完了基準で保管する。実際のAPI配布およびランタイムトラフィック転換は本プロジェクトの直接範囲に含まない。

### スペック002. 核心範囲

| 区分 | 内容 |
| --- | --- |
| 関連ページ / サーフェス | Universal Search / MINI API / Search Result / Recommendation / Data Sync |
| ユーザーアクション / トリガー | 該当機能の動作ルールや運用ポリシーを設計・検討する時 |
| 基本動作 | Universal SearchのMINI結果/推薦をSLM中心構造からMINI API中心構造に転換するAPI要求事項の定義 |
| ポリシー | 検索ON/OFF（SLM）と検索ON/OFF（Dev Center）が両方ONの時のみ検索結果を表示するポリシー定義 / 検索キーワード、検索ON/OFF設定、その他メタ情報をMINI APIリポジトリに同期するバッチ構造の定義 |
| 例外 / エラー | Family Serviceは日次バッチコピー、MINI App/LIFFは一部項目を除いて実時間同期する基準を整理 |
| XLT / メッセージ | なし |
| 備考 / 履歴 | ターゲット `2026-04-30` / Universal Search用MINI API仕様および開発完了、SLM依存度縮小基盤確保（API配布はPhase 2プロジェクトで進行予定） |

#### ソースハイライト

- Universal SearchのMINI結果/推薦を`SLM`中心構造から`MINI API`中心構造に転換するAPI要求事項の定義
- `検索ON/OFF（SLM）`と`検索ON/OFF（Dev Center）`が両方`ON`の時のみ検索結果を表示するポリシーの定義
- 検索キーワード、検索ON/OFF設定、その他メタ情報をMINI APIリポジトリに同期するバッチ構造の定義
- `Family Service`は日次バッチコピー、`MINI App`/`LIFF`は一部項目除いて大部分を実時間同期する基準を整理
- SLMとLIFFで重複所有するname/description等データは`LIFF`基準に一本化する処理原則整理
- `Family Service Description`のSLM → LIFF移行必要事項反映
- 推薦MINIは既存`WalletTab / MiniTab`推薦APIを活用する方向で整理

### スペック003. 期待効果

| 区分 | 内容 |
| --- | --- |
| 関連ページ / サーフェス | Universal Search / MINI API / Search Result / Recommendation / Data Sync |
| ユーザーアクション / トリガー | リリース後に成果と影響度を確認する時 |
| 基本動作 | Universal SearchのMINI検索/推薦運用においてSLM依存度を低下させ、MINI側の制御権を拡大 |
| ポリシー | 検索結果および推薦運用の変更時、他組織との協議負担を軽減し運用柔軟性を確保 / データソースを一本化し、name/descriptionの多言語整合性リスクを緩和 |
| 例外 / エラー | データソースを一本化することで、name/descriptionの多言語整合性リスクを緩和 |
| XLT / メッセージ | なし |
| 備考 / 履歴 | ターゲット `2026-04-30` / Universal Search用MINI API仕様および開発完了、SLM依存度縮小基盤確保（API配布はPhase 2プロジェクトで進行予定） |

#### ソースハイライト

- Universal SearchのMINI検索/推薦運用においてSLM依存度を低下させ、MINI側の制御権を拡大
- 検索結果および推薦運用の変更時、他組織との協議負担を軽減し運用柔軟性を確保
- データソースを一本化し、name/descriptionの多言語整合性リスクを緩和
- Universal Search Phase 2の検索結果高度化と推薦運用改編のためのAPI基盤を確保

### スペック004. 管理メモ

| 区分 | 内容 |
| --- | --- |
| 関連ページ / サーフェス | Universal Search / MINI API / Search Result / Recommendation / Data Sync |
| ユーザーアクション / トリガー | Universal Search MINI APIマイグレーション範囲の機能を整理または確認する時 |
| 基本動作 | Service PM Jira: LINEPLAN-82463 |
| ポリシー | MINI PF Jira: MINIPF-103 / Confluence原文Project Information基準状態はGreen DONE |
| 例外 / エラー | なし |
| XLT / メッセージ | なし |
| 備考 / 履歴 | ターゲット `2026-04-30` / Universal Search用MINI API仕様および開発完了、SLM依存度縮小基盤確保（API配布はPhase 2プロジェクトで進行予定） |

#### ソースハイライト

- Service PM Jira: `LINEPLAN-82463`
- MINI PF Jira: `MINIPF-103`
- Confluence 原文 `Project Information` 基準状態は `Green DONE`
- ターゲットバージョンはローカル管理基準 `2026-04-30`として整理
- PIA 項目には `SLM登録情報基盤ユーザー行動分析時 DD追加レビュー必要` メモが残っています

## 4. 関連ノート

- カテゴリーハブ: [README.md](README.md)
- ソースプロジェクト: [universal-search-mini-api-migration.md](/Users/user/mini-pm-docs/팀공통/projects/done/universal-search-mini-api-migration.md)
- 関連コアスペック: [04-roadmap-and-constraints.md](04-roadmap-and-constraints.md)
- プライマリウィキ: `https://wiki.workers-hub.com/display/CommunicationCompany/MINI+PF+-+Universal+Search_+MINI+API+Migration_API_Specification`
- リリース分析: -
- リリースサマリー: Universal Search用MINI API仕様および開発完了、SLM依存度縮小基盤確保（API配布はPhase 2プロジェクトで進行予定）
- ジラ: -

---