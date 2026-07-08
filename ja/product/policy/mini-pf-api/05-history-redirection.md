---
title: "MINIアプリの履歴リダイレクションロジック"
owner: Jean.sjkim
last_updated: 2026-06-17
name: "MINIタブ - 仕様書"
status: "リリース"
category: "mini-pf-api"
wikiurl: "https://wiki.workers-hub.com/pages/viewpage.action?pageId=3365002101"
---
<!-- auto-translated: 2026-06-24 -->


# MINIアプリの履歴リダイレクションロジック

## 0. クイックリファレンス

| アイテム | コンテンツ |
| --- | --- |
| Parent Folder | `mini-pf-api` |
| Primary Source | `pageId=3365002101` |
| Related Support | `4105833219` |
| キーワード | `history redirection`, `liff.preferCachedInstance`, `12時間`, `OA LIFF`, `PIA`, `preferCachedInstance` |
| 目的 | My MINI Historyで最後に閲覧されたアクションとガードレールを単独ドキュメントとして検索 |

## 1. シナリオスコープ

| アイテム | コンテンツ |
| --- | --- |
| シナリオ / 機能 | My MINI Historyから最後に見たページに戻る |
| 目的 | トップページのリセットを減らし、タスクの継続性を維持 |
| 関連機能 | last viewed restore / server parameter injection / client guardrail |
| 関連パス / ページ | MINIタブ `Your MINI Apps` 履歴 |
| 関連プラットフォーム / Surface | MINIタブ / LIFFブラウザ |
| 優先順位 | `P0` |

## 2. 仕様インデックス

| パス | ページ / Surface | Spec No | アイテム | 備考 |
| --- | --- | --- | --- | --- |
| リダイレクトスコープ | My MINI History | `001` | 12時間以内に戻る | no cacheならトップページ |
| サーバーインジェクション | MINI PF BE | `002` | `liff.preferCachedInstance=true` | client URL変更なし |
| ガードレール | OA LIFF / LIFFコンテキスト | `003` | OA除外 + クライアントブロック | PIA駆動 |
| 制限 | コンテキスト依存MINI | `004` | テーブル注文 / オフライン例外 | CP対応が必要 |

## 3. 詳細仕様

### Spec 001. 12時間以内にlast viewed restore

| 区分 | コンテンツ |
| --- | --- |
| 関連ページ / Surface | My MINI History |
| ユーザーアクション / トリガー | ユーザーが履歴で特定のMINIを再度開く |
| 基本動作 | アクティブな `WebView instance` が存在すれば最後に見たページに戻り、そうでなければトップページにフォールバック |
| ポリシー | 基準は `12時間以内にアクティブなインスタンス` |
| 例外 / エラー | 12時間経過またはキャッシュの早期消失時にトップページに戻る |
| XLT / メッセージ | なし |
| 備考 / 履歴 | テーブルオーダーのようなコンテキスト依存MINIは別のUX制限が残る |

### Spec 002. サーバー主導のパラメータインジェクション

| 区分 | コンテンツ |
| --- | --- |
| 関連ページ / Surface | MINI PF BE / History API |
| ユーザーアクション / トリガー | MINIタブが履歴リストを要求 |
| 基本動作 | クライアントは標準URLを呼び出し、MINI PF BEが応答URLに `liff.preferCachedInstance=true` を注入 |
| ポリシー | 古いバージョンにもパラメータが付くことがありますが、 `liff.` プレフィックスはCPコンテンツには影響を与えないと考えられる |
| 例外 / エラー | パラメータの存在だけでリダイレクトを許可しない |
| XLT / メッセージ | なし |
| 備考 / 履歴 | クライアント改造案よりサーバーサイドのインジェクション案が最終採用 |

### Spec 003. PIA駆動ガードレール

| 区分 | コンテンツ |
| --- | --- |
| 関連ページ / Surface | OA LIFF / 一般LIFF / クライアントリダイレクト |
| ユーザーアクション / トリガー | リダイレクト/セッション再開条件が整っているように見えても |
| 基本動作 | OA LIFFはBEフィルタリングで除外し、クライアントがLIFFコンテキストを検出すればセッション再開パラメータを無視 |
| ポリシー | `Backend parameter presence` はトリガー候補に過ぎず、十分条件ではない |
| 例外 / エラー | クーポン / ショップカード / メンバーシップなどOA LIFFは共用LIFF IDのためリストア禁止 |
| XLT / メッセージ | なし |
| 備考 / 履歴 | `parameter O + LIFF = block`, `parameter O + non-LIFF = allow` |

### Spec 004. 範囲外ケース

| 区分 | コンテンツ |
| --- | --- |
| 関連ページ / Surface | テーブルオーダー / その他のオフラインMINI |
| ユーザーアクション / トリガー | コンテキスト依存MINIを履歴で再度開く |
| 基本動作 | アクティブなインスタンスがなければトップページにフォールバック |
| ポリシー | CPは別の代替ランディングページを提供する必要があり、完全なUXが達成される |
| 例外 / エラー | 既知のカテゴリー基準で約6％程度であり、全体の改善効果には制約的な影響があると判断 |
| XLT / メッセージ | なし |
| 備考 / 履歴 | 詳細なPIA背景は `pageId=4105833219` を参照 |