---
title: "MINI Internal API Integration"
owner: Jean.sjkim
last_updated: 2026-06-17
name: "MINI Tab - Specification"
status: "release"
category: "mini-pf-api"
wikiurl: "https://wiki.workers-hub.com/pages/viewpage.action?pageId=3472517338"
---
<!-- auto-translated: 2026-06-24 -->


# MINI Internal API Integration

## 0. Quick Reference

| アイ템 | コンテンツ |
| --- | --- |
| Parent Folder | `mini-pf-api` |
| Primary Source | `pageId=3472517338` |
| キーワード | `internal api`, `categories`, `Athenz`, `domain`, `group`, `analyticsTag` |
| 目的 | MINI Internal API連携条件と認証方式を探す |

## 1. Scenario Scope

| アイ템 | コンテンツ |
| --- | --- |
| シナリオ / 機能 | Walletなどの内部サービスのMINI API連携 |
| 目的 | カテゴリ/コンテンツデータをMINI PFでプログラマティックに提供 |
| 関連機能 | Categories API / Athenz auth |
| 関連パス / ページ | Internal API / Wallet |
| 関連プラットフォーム / Surface | Internal Service Developers |
| 優先順位 | `P0` |

## 2. Spec Index

| Path | Page / Surface | Spec No | アイ템 | 備考 |
| --- | --- | --- | --- | --- |
| エンドポイント | Internal API | `001` | categories API contract | query params |
| Auth | Athenz | `002` | ドメイン / グループ配信 | env区分 |
| 消費者 | Internal Service | `003` | 使用範囲 | internal only |

## 3. Detailed Specs

### Spec 001. Categories API

| 区分 | コンテンツ |
| --- | --- |
| 関連ページ / Surface | `GET /internal/mini/categories` |
| ユーザーアクション / トリガー | Walletのような内部サービスがカテゴリリストを要求 |
| 基本動作 | `lang`, `region`, `maxCategories`, `maxApps`, `appsLowerLimit`, `analyticsTag`を受け取り、カテゴリ/アプリを返します |
| ポリシー | public APIではなく、内部サービスのcontractとして使用 |
| 例外 / エラー | なし |
| XLT / メッセージ | なし |
| 備考 / 歴史 | 詳細仕様はAPIポータルに基づいています |

### Spec 002. Athenz認証

| 区分 | コンテンツ |
| --- | --- |
| 関連ページ / Surface | Athenz |
| ユーザーアクション / トリガー | consumerがdev / prod権限を要求する |
| 基本動作 | 呼び出しサービスはdev / prodのそれぞれの`domain`と`group`の値をMINI PFに渡します |
| ポリシー | local/betaとreal/stagingでdomain/group namingが違う |
| 例外 / エラー | env別release / beta groupが区別される |
| XLT / メッセージ | なし |
| 備考 / 歴史 | guideはdomain / group共有を前提条件として指定します |

### Spec 003. 使用範囲

| 区分 | コンテンツ |
| --- | --- |
| 関連ページ / Surface | 内部サービス統合 |
| ユーザーアクション / トリガー | Walletなどの内部サービスはMINIデータを使用します |
| 基本動作 | internal service developersがMINI categories / contentsをprogrammaticにインポートできるようにする |
| ポリシー | external/public useは範囲外です |
| 例外 / エラー | なし |
| XLT / メッセージ | なし |
| 備考 / 歴史 | ドキュメントstatusは `Draft / Active` |