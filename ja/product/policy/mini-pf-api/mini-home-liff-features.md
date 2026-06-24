<!-- auto-translated: 2026-06-24 -->

---

title: "MINI Home - LIFF Features"
owner: Jean.sjkim
last_updated: 2026-06-17
name: "MINI Home - LIFF Features"
status: "release"
category: "mini-pf-api"
wikiurl: "https://wiki.workers-hub.com/pages/viewpage.action?pageId=3903843089"

---

# MINI Home - LIFF Features

## 0. Quick Reference

| 項目 | 内容 |
| --- | --- |
| Source Wiki | `pageId=3903843089` / `MINI Home - LIFF Features` |
| Category Hub | [README.md](README.md) |
| Category | `mini-pf-api` |
| Related Core Spec | [01-phase1-module-baseline.md](01-phase1-module-baseline.md), [05-history-redirection.md](05-history-redirection.md) |
| Related Notes | [history-page-on-feature-flag-unification.md](history-page-on-feature-flag-unification.md), [ranking-tab-expanding-mini-apps.md](ranking-tab-expanding-mini-apps.md) |
| Target / Release | `2026-04-07` feature release, `2026-04-23` service flag setting, `5F` legacy flag sunset |
| Keywords | `MINI Home`, `MINI Tab`, `MINI_HISTORY_PAGE`, `MINI_FAVORITE`, `MINI_RANKING`, `DISABLE_MULTI_TAB`, `FORCED_MINI_ACTIVITY_SUPPORT` |

## 1. シナリオスコープ

| 項目 | 内容 |
| --- | --- |
| シナリオ / 機能 | MINI Home / MINI Tab 関連 LIFF feature flag 運用基準 |
| 目的 | 表示制御と機能制御を一つの例外フラグに依存せず、機能別フラグに分離 |
| 関連ページ / Surface | MINI Home / MINI Tab / History / Favorite / Ranking / Multi-tab |
| 関連範囲 | Family service / certified MINI / legacy MINI / 3rd LIFF |
| 状態 | `RELEASE` / Confluence direct spec backfill |

## 2. Spec Index

| パス | ページ / Surface | Spec No | 項目 | 備考 |
| --- | --- | --- | --- | --- |
| Basic Rule | MINI Home / MINI Tab listing | `001` | 例外 flag 基盤表示制御から機能別 flag 基盤制御に転換 | `FORCED_MINI_ACTIVITY_SUPPORT` sunset |
| Feature List | History | `002` | `MINI_HISTORY_PAGE`の役割と基本値 | Kafka + History タブ |
| Feature List | Favorite / Ranking | `003` | `MINI_FAVORITE`, `MINI_RANKING`の独立制御 | History と分離 |
| Feature List | Multi-tab | `004` | `DISABLE_MULTI_TAB`は multi-tab 制御用別途 flag | 詳細ルールは browser spec 参照 |
| BTS / Update History | Release / rollout | `005` | 4月リリースとサービス flag 反映履歴 | 4/7, 4/21, 4/23 |

## 3. Detailed Specs

### Spec 001. 表示制御モデル転換

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | MINI Home / MINI Tab listing |
| ユーザーアクション / トリガー | MINI Home / MINI Tab が特定 LIFF/MINI を表示するか判断する時 |
| 基本動作 | 既存 `serviceType + FORCED_MINI_ACTIVITY_SUPPORT` 基盤例外処理から、機能別 LIFF flag を基準に表示と機能適用を制御 |
| 政策 | `MINI_HISTORY_PAGE`, `MINI_FAVORITE`, `MINI_RANKING` を分離して運用し、特定機能のみ個別に ON/OFF できるよう維持 |
| 例外 / エラー | 既存 legacy MINI は初期リリース前に手動作業で例外サポートしたが、長期的には `FORCED_MINI_ACTIVITY_SUPPORT` を sunset |
| XLT / メッセージ | なし |
| 備考 / 履歴 | 2026-04 時点文書で `FORCED_MINI_ACTIVITY_SUPPORT` は deprecated 処理された |

#### Source Highlights

- As-is: MINI Tab / MINI Home 表示と機能制御を `serviceType` と `FORCED_MINI_ACTIVITY_SUPPORT` flag で共に判断
- To-be: 機能別独立 flag を基準に表示および機能制御を遂行
- 目的は「History は見えるが Favorite はブロック」、「History は見えるが Ranking は除外」のような個別運用を可能にすることにある

### Spec 002. `MINI_HISTORY_PAGE` は History 資格 + データ生成フラグ

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | History data production / History tab visibility |
| ユーザーアクション / トリガー | サービスが My MINI / History に含まれるか判断する時 |
| 基本動作 | `MINI_HISTORY_PAGE`がHistory データ生成(Kafka)とHistory タブ表示資格を共に制御 |
| 政策 | 基本値は `Family service=OFF`, `certified MINI=ON`, `other 3rd party=OFF` で、手動変更は LINE のみ可能で CP は変更不可 |
| 例外 / エラー | 必要時 Family service も個別対応可能 |
| XLT / メッセージ | なし |
| 備考 / 履歴 | 文書上 `Historyに出る資格 + データ生成 ON` と定義されている |

#### Source Highlights

- Usage: History data production(Kafka), History visibility in MINI tab
- Default: certified MINIは基本ON, Family/Otherは基本OFF
- Manual change: LINE on LIFF Admin のみ

### Spec 003. `MINI_FAVORITE` と `MINI_RANKING` は History と独立運用

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | Favorite / Ranking tab |
| ユーザーアクション / トリガー | 特定 MINI を Favorite または Ranking 対象に含めるか検討する時 |
| 基本動作 | `MINI_FAVORITE` はお気に入り登録/バッジ表示を, `MINI_RANKING` はRanking タブ表示とランキング計算含有をそれぞれ独立制御 |
| 政策 | 両方の flag は基本値は `Family service=OFF`, `certified MINI=ON`, `other 3rd party=OFF` で, History flag とも独立運用 |
| 例外 / エラー | Favorite なしで History だけ, Ranking なしで History だけなどの組み合わせが許容 |
| XLT / メッセージ | なし |
| 備考 / 履歴 | `MINI_RANKING` 項目には `v26.5.0` から Ranking 表示数が `20 -> 50` に拡張された履歴も含まれている |

#### Source Highlights

- `MINI_FAVORITE`: Favorite 機能適用有無とバッジ表示を個別制御
- `MINI_RANKING`: Ranking タブ表示有無と計算対象含有有無を個別制御
- 両方とも `MINI_HISTORY_PAGE` と完全に独立して運用可能

### Spec 004. `DISABLE_MULTI_TAB` は別途 browser 制御 flag

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | Multi-tab |
| ユーザーアクション / トリガー | サービスが multi-tab 対象か確認する時 |
| 基本動作 | この文書は `DISABLE_MULTI_TAB` を feature list に含めて multi-tab 機能制御 flag に分類 |
| 政策 | MINI Home / MINI Tab 表示制御とは別に browser 権能を制御する flag と見るべき |
| 例外 / エラー | 詳細な eligibility と runtime behavior はこの文書より browser category 文書が正本に近い |
| XLT / メッセージ | なし |
| 備考 / 履歴 | 具体的規則は [mini-app-browser/01-multi-tab-v1.md](../mini-app-browser/01-multi-tab-v1.md) 参照 |

#### Source Highlights

- Feature list に `DISABLE_MULTI_TAB` が含まれており、multi-tab 機能制御として分類される
- この文書の中心は Home/Tab 表示 flag なので、multi-tab 詳細動作は別途 browser spec を参照すべき

### Spec 005. リリース / 運用履歴

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | Release / rollout |
| ユーザーアクション / トリガー | 実際反映時点と運用変更履歴を確認する時 |
| 基本動作 | 2026-04-07 に feature release, 2026-04-21から2026-04-23 の間でサービス別 flag 設定, その後 `FORCED_MINI_ACTIVITY_SUPPORT` は `5F` で sunset |
| 政策 | 関連 BTS には新規 feature 追加と real env display logic 反映件が分離されて記録されている |
| 例外 / エラー | 日付が空いている update row があり、実際運用判断は BTS と共に交差確認が必要 |
| XLT / メッセージ | なし |
| 備考 / 履歴 | page version `16` 基準整理 |

#### Source Highlights

- Add new LIFF features to control whether a LIFF is shown in MINI Home / MINI Tab
- Update usage of `MINI_HISTORY_PAGE` and reflect display logic to real env
- Feature release: `2026-04-07`, set feature to services: `2026-04-21 -> 2026-04-23`

## 4. Related Notes

- category hub: [README.md](README.md)
- related core spec: [01-phase1-module-baseline.md](01-phase1-module-baseline.md)
- related core spec: [05-history-redirection.md](05-history-redirection.md)
- related release note: [history-page-on-feature-flag-unification.md](history-page-on-feature-flag-unification.md)
- related release note: [ranking-tab-expanding-mini-apps.md](ranking-tab-expanding-mini-apps.md)
- primary wiki: `https://wiki.workers-hub.com/pages/viewpage.action?pageId=3903843089`

---

## 日本語訳

> 多国籍チームで参照しやすいように追加した日本語要約です。仕様判断では、上部の原文と最新の担当チーム確認を優先してください。

### 概要

MINI Home / MINI Tab に関係する LIFF feature flag の運用基準をまとめた reference note です。

### 確認ポイント

- 主な flag は `MINI_HISTORY_PAGE`、`MINI_FAVORITE`、`MINI_RANKING`、`FORCED_MINI_ACTIVITY_SUPPORT`、`DISABLE_MULTI_TAB` です。
- History、Favorite、Ranking、Multi-tab の表示・保存・復帰条件を LIFF 単位で確認するための入口文書です。
- My MINI history や recommendation への表示は、flag 状態とサービス種別の組み合わせで判定します。
- 仕様判断時は、この note と同じ category の core specs/release notes を合わせて確認します。