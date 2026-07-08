---
title: "ランキングタブ_MINIアプリ拡大"
owner: Jean.sjkim
last_updated: 2026-06-17
name: "ランキングタブ_MINIアプリ拡大"
status: "release"
category: "mini-pf-api"
wikiurl: "https://wiki.workers-hub.com/pages/viewpage.action?pageId=3973887924"
---
<!-- auto-translated: 2026-06-24 -->


# ランキングタブ_MINIアプリ拡大

## 0. クイックリファレンス

| 項目 | 内容 |
| --- | --- |
| ソースプロジェクトファイル | [ranking-tab-expanding-mini-apps.md](/Users/user/mini-pm-docs/팀공통/projects/done/ranking-tab-expanding-mini-apps.md) |
| カテゴリハブ | [README.md](README.md) |
| カテゴリ | `mini-pf-api` |
| 関連コアスペック | [01-phase1-module-baseline.md](01-phase1-module-baseline.md) |
| ターゲット / リリース | `26.5.0` |
| 日付範囲 | `2026-03-01 ~ 2026-04-07` |
| プライマリリンク | `https://wiki.workers-hub.com/pages/viewpage.action?pageId=3973887924` |
| リリース解析 | `https://wiki.workers-hub.com/display/CommunicationCompany/4.+FY26+Completed+Projects` |
| 期待される影響 | ランキングタブで表示されるMINIアプリ数が20から50に拡大 (データ観点で有意義な改善シグナル確認不可) |
| キーワード | `ranking tab`, `top 50`, `trending now`, `DAU exposure` |

## 1. シナリオスコープ

| 項目 | 内容 |
| --- | --- |
| シナリオ / 機能 | ランキングタブのトップアプリカウント拡張 |
| 目的 | ソリューション: 表示されるMINIアプリ数を最大50に拡張 |
| 関連ページ / サーフェイス | Trending Now / ランキングタブ / MINIタブ |
| 関連範囲 | 問題点: Trending Now Moduleのランキングタブに最大20までしか表示されず、DAUが高いMINIアプリの確認が制限的 / ソリューション: 表示されるMINIアプリ数を最大50に拡張 |
| ステータス | `RELEASE` / ターゲット `26.5.0` / バックフィルノート完了 |

## 2. スペックインデックス

| パス | ページ / サーフェイス | スペックNo | 項目 | 備考 |
| --- | --- | --- | --- | --- |
| ソースセクション | Trending Now / ランキングタブ / MINIタブ | `001` | 概要 | 問題点: Trending Now Moduleのランキングタブに最大20までしか表示されず、DAUが高いMINIアプリ… |
| ソースセクション | Trending Now / ランキングタブ / MINIタブ | `002` | 結果 | Trending Now CTR +7.67% (ビュー減少による数値的現象) |

## 3. 詳細スペック

### スペック 001. 概要

| 区分 | 内容 |
| --- | --- |
| 関連ページ / サーフェイス | Trending Now / ランキングタブ / MINIタブ |
| ユーザーアクション / トリガー | ランキングタブのトップアプリカウント拡張範囲機能を整理または確認する時 |
| 基本動作 | 問題点: Trending Now Moduleのランキングタブに最大20までしか表示されず、DAUが高いMINIアプリの確認が制限的 |
| ポリシー | ソリューション: 表示されるMINIアプリ数を最大50に拡張 |
| 例外 / エラー | 問題点: Trending Now Moduleのランキングタブに最大20までしか表示されず、DAUが高いMINIアプリの確認が制限的 |
| XLT / メッセージ | なし |
| 備考 / 履歴 | ターゲット `26.5.0` / Trending Now CTR +7.67% / 有意義なDAU改善シグナル確認不可、CLOSED |

#### ソースハイライト

- **問題点**: Trending Now Moduleのランキングタブに最大20までしか表示されず、DAUが高いMINIアプリの確認が制限的
- **ソリューション**: 表示されるMINIアプリ数を最大50に拡張

### スペック 002. 結果

| 区分 | 内容 |
| --- | --- |
| 関連ページ / サーフェイス | Trending Now / ランキングタブ / MINIタブ |
| ユーザーアクション / トリガー | リリース後、成果と影響度を確認する時 |
| 基本動作 | Trending Now CTR +7.67% (ビュー減少による数値的現象) |
| ポリシー | ランキングタブクリック -14% / データ観点での有意義な改善シグナル確認不可、CLOSED |
| 例外 / エラー | なし |
| XLT / メッセージ | なし |
| 備考 / 履歴 | ターゲット `26.5.0` / Trending Now CTR +7.67% / 有意義なDAU改善シグナル確認不可、CLOSED |

#### ソースハイライト

- Trending Now CTR +7.67% (ビュー減少による数値的現象)
- ランキングタブクリック -14%
- データ観点での有意義な改善シグナル確認不可、CLOSED

## 4. 関連ノート

- カテゴリハブ: [README.md](README.md)
- ソースプロジェクト: [ranking-tab-expanding-mini-apps.md](/Users/user/mini-pm-docs/팀공통/projects/done/ranking-tab-expanding-mini-apps.md)
- 関連コアスペック: [01-phase1-module-baseline.md](01-phase1-module-baseline.md)
- プライマリウィキ: `https://wiki.workers-hub.com/pages/viewpage.action?pageId=3973887924`
- リリース解析: `https://wiki.workers-hub.com/display/CommunicationCompany/4.+FY26+Completed+Projects`
- リリースサマリー: Trending Now CTR +7.67% / 有意義なDAU改善シグナル確認不可、CLOSED
- Jira: -
---

## 日本語訳

> 多国籍チームで参照しやすいように追加した日本語要約です。仕様判断では、上部の原文と最新の担当チーム確認を優先してください。

### 概要

ランキングタブで表示するMINIアプリ数を拡大したリリースノートです。Trending Now / ランキングでの露出量とDAUベースのランキング運用に関係します。

### 確認ポイント

- 対象サーフェイスはMINIタブ、ランキングタブ、Trending Nowです。
- 方針はランキングタブの表示数を従来より増やし、より多くのMINIアプリを発見できるようにすることです。
- ランキングは前日DAUを基準に運用され、タイトルやバッジの扱いはコアスペックと合わせて確認します。
- 露出拡大によるCTR/DAUへの影響はリリース解析と合わせて見る必要があります。