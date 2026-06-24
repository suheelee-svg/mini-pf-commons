<!-- auto-translated: 2026-06-24 -->

---

title: "'HISTORY_PAGE_ON' フィーチャーフラグ統一"
owner: Jean.sjkim
last_updated: 2026-06-17
name: "'HISTORY_PAGE_ON' フィーチャーフラグ統一"
status: "リリース"
category: "mini-pf-api"
wikiurl: "https://wiki.workers-hub.com/display/CommunicationCompany/4.+FY26+Completed+Projects"

# 'HISTORY_PAGE_ON' フィーチャーフラグ統一

## 0. クイックリファレンス

| 項目 | 内容 |
| --- | --- |
| ソースプロジェクトファイル | [history-page-on-feature-flag-unification.md](/Users/user/mini-pm-docs/チーム共通/projects/done/history-page-on-feature-flag-unification.md) |
| カテゴリーハブ | [README.md](README.md) |
| カテゴリー | `mini-pf-api` |
| 関連コアスペック | [05-history-redirection.md](05-history-redirection.md) |
| ターゲット / リリース | `26.5.0` |
| 日付範囲 | `2026-04-21 ~ 2026-04-23` |
| プライマリリンク | `https://wiki.workers-hub.com/display/CommunicationCompany/4.+FY26+Completed+Projects` |
| リリース分析 | `https://wiki.workers-hub.com/display/CommunicationCompany/4.+FY26+Completed+Projects` |
| 期待される影響 | 運用効率化および機能ごとの MINI/LIFF 個別 ON/OFF 制御 |
| キーワード | `feature flag`, `history page`, `My MINI`, `on/off control` |

## 1. シナリオスコープ

| 項目 | 内容 |
| --- | --- |
| シナリオ / 機能 | My MINI history フィーチャーフラグ統一 |
| 目的 | MINI/LIFF 表示制御を HISTORY_PAGE_ON 中心に統一し、機能別運用制御を効率化 |
| 関連ページ / サーフェス | My MINI / History / Favorite / Recommendation / Feature Flag |
| 関連範囲 | - |
| 状態 | `リリース` / ターゲット `26.5.0` / バックフィルノート完了 |

## 2. スペックインデックス

| パス | ページ / サーフェス | スペック番号 | 項目 | 備考 |
| --- | --- | --- | --- | --- |
| ソースセクション | My MINI / History / Favorite / Recommendation / Feature Flag | `001` | 目的 | MINI/LIFF 表示制御を HISTORY_PAGE_ON 中心に統一し、機能別運用制御を効率化 |
| ソースセクション | My MINI / History / Favorite / Recommendation / Feature Flag | `002` | 問題点 | MINI タブ内で表示する MINI/LIFF に関する On/Off 制御を機能別に行えない |
| ソースセクション | My MINI / History / Favorite / Recommendation / Feature Flag | `003` | 解決策 | 各機能別フィーチャーフラグを形成し、目的に応じた MINI/LIFF 表示を On/Off 制御 |
| ソースセクション | My MINI / History / Favorite / Recommendation / Feature Flag | `004` | 期待効果 | ヒストリー、ブックマーク、推薦それぞれの機能別に表示を望まない MINI/LIFF を個別 ON/OFF 処理可能 |
| ソースセクション | My MINI / History / Favorite / Recommendation / Feature Flag | `005` | リリース | HISTORY_PAGE_ON フィーチャーフラグ統一リリース: 2026-04-22 |

## 3. 詳細スペック

### スペック 001. 目的

| 区分 | 内容 |
| --- | --- |
| 関連ページ / サーフェス | My MINI / History / Favorite / Recommendation / Feature Flag |
| ユーザーアクション / トリガー | My MINI history フィーチャーフラグ統一範囲機能を整理または確認する時 |
| 基本動作 | MINI/LIFF 表示制御を HISTORY_PAGE_ON 中心に統一し、機能別運用制御を効率化 |
| ポリシー | ソースセクション参照 |
| 例外 / エラー | なし |
| XLT / メッセージ | なし |
| 備考 / History | ターゲット `26.5.0` / MHP 中心統一でヒストリー/ブックマーク/推薦機能別 MINI/LIFF 制御効率化、4/23 LIFF 5件追加完了 |

#### ソースハイライト

MINI/LIFF 表示制御を `HISTORY_PAGE_ON` 中心に統一し、機能別運用制御を効率化

### スペック 002. 問題点

| 区分 | 内容 |
| --- | --- |
| 関連ページ / サーフェス | My MINI / History / Favorite / Recommendation / Feature Flag |
| ユーザーアクション / トリガー | 既存動作の痛点や制約を検討する時 |
| 基本動作 | MINI タブ内で表示する MINI/LIFF に関する On/Off 制御を機能別に行えない |
| ポリシー | 一つのフィーチャーフラグが複数の機能を同時にサポートしており、運用目的別制御が困難 |
| 例外 / エラー | なし |
| XLT / メッセージ | なし |
| 備考 / History | ターゲット `26.5.0` / MHP 中心統一でヒストリー/ブックマーク/推薦機能別 MINI/LIFF 制御効率化、4/23 LIFF 5件追加完了 |

#### ソースハイライト

- MINI タブ内で表示する MINI/LIFF に関する On/Off 制御を機能別に行えない
- 一つのフィーチャーフラグが複数の機能を同時にサポートしており、運用目的別制御が困難

### スペック 003. 解決策

| 区分 | 内容 |
| --- | --- |
| 関連ページ / サーフェス | My MINI / History / Favorite / Recommendation / Feature Flag |
| ユーザーアクション / トリガー | その機能の動作規則や運用ポリシーを設計・検討する時 |
| 基本動作 | 各機能別フィーチャーフラグを形成し、目的に応じて MINI/LIFF 表示を On/Off 制御 |
| ポリシー | 運用方向を MINI_HISTORY_PAGE 中心に統一 |
| 例外 / エラー | なし |
| XLT / メッセージ | なし |
| 備考 / History | ターゲット `26.5.0` / MHP 中心統一でヒストリー/ブックマーク/推薦機能別 MINI/LIFF 制御効率化、4/23 LIFF 5件追加完了 |

#### ソースハイライト

- 各機能別フィーチャーフラグを形成し、目的に応じた MINI/LIFF 表示を On/Off 制御
- 運用方向を `MINI_HISTORY_PAGE` 中心に統一

### スペック 004. 期待効果

| 区分 | 内容 |
| --- | --- |
| 関連ページ / サーフェス | My MINI / History / Favorite / Recommendation / Feature Flag |
| ユーザーアクション / トリガー | リリース後に成果と影響度を確認する時 |
| 基本動作 | ヒストリー、ブックマーク、推薦それぞれの機能別に非表示にしたい MINI/LIFF を個別 ON/OFF 処理可能 |
| ポリシー | 各機能別フィーチャーフラグで運用環境変化に応じて即時制御可能/ My MINI 内 LIFF 追加表示のための運用環境構築 |
| 例外 / エラー | なし |
| XLT / メッセージ | なし |
| 備考 / History | ターゲット `26.5.0` / MHP 中心統一でヒストリー/ブックマーク/推薦機能別 MINI/LIFF 制御効率化、4/23 LIFF 5件追加完了 |

#### ソースハイライト

- ヒストリー、ブックマーク、推薦それぞれの機能別に非表示にしたい MINI/LIFF を個別 ON/OFF 処理可能
- 各機能別フィーチャーフラグで運用環境変化に応じて即時制御可能
- My MINI 内 LIFF 追加表示のための運用環境構築

### スペック 005. リリース

| 区分 | 内容 |
| --- | --- |
| 関連ページ / サーフェス | My MINI / History / Favorite / Recommendation / Feature Flag |
| ユーザーアクション / トリガー | 配布時点、ロールアウト条件、フォローアップ運用履歴を確認する時 |
| 基本動作 | HISTORY_PAGE_ON フィーチャーフラグ統一リリース: 2026-04-22 |
| ポリシー | LIFF 5件追加完了: 2026-04-23 / _最終確認: 2026-05-11_ |
| 例外 / エラー | なし |
| XLT / メッセージ | なし |
| 備考 / History | ターゲット `26.5.0` / MHP 中心統一でヒストリー/ブックマーク/推薦機能別 MINI/LIFF 制御効率化、4/23 LIFF 5件追加完了 |

#### ソースハイライト

- `HISTORY_PAGE_ON` フィーチャーフラグ統一リリース: 2026-04-22
- LIFF 5件追加完了: 2026-04-23

_最終確認: 2026-05-11_

## 4. 関連ノート

- カテゴリーハブ: [README.md](README.md)
- ソースプロジェクト: [history-page-on-feature-flag-unification.md](/Users/user/mini-pm-docs/チーム共通/projects/done/history-page-on-feature-flag-unification.md)
- 関連コアスペック: [05-history-redirection.md](05-history-redirection.md)
- プライマリウィキ: `https://wiki.workers-hub.com/display/CommunicationCompany/4.+FY26+Completed+Projects`
- リリース分析: `https://wiki.workers-hub.com/display/CommunicationCompany/4.+FY26+Completed+Projects`
- リリースサマリー: MHP 中心統一でヒストリー/ブックマーク/推薦機能別 MINI/LIFF 制御効率化、4/23 LIFF 5件追加完了
- ジラ: -
---

## 日本語訳

> 多国籍チームで参照しやすいように追加した日本語要約です。仕様判断では、上部の原文と最新の担当チーム確認を優先してください。

### 概要

My MINI の History/Favorite/Recommendation における MINI/LIFF 表示制御を、機能別 feature flag と `MINI_HISTORY_PAGE` 中心の運用に整理するためのメモです。

### 確認ポイント

- 対象 Surface は My MINI、History、Favorite、Recommendation、Feature Flag です。
- 課題は、MINI Tab 内で表示する MINI/LIFF を機能別に ON/OFF 制御できなかったことです。
- 方針は各機能別 feature flag を用意し、目的に応じて MINI/LIFF 表示を制御することです。
- 期待効果は、History/Favorite/Recommendation ごとに非表示にしたい MINI/LIFF を個別制御できることです。
- release は `2026-04-22`、LIFF 5件追加は `2026-04-23` 完了として記録されています。