<!-- auto-translated: 2026-06-24 -->

---
title: "MINI限定の検索サーフェス"
owner: Jean.sjkim
last_updated: 2026-06-17
name: "ユニバーサル検索2025"
status: "リリース"
category: "mini-universal-search"
wikiurl: "https://wiki.workers-hub.com/pages/viewpage.action?pageId=2462724657"
---

# MINI限定の検索サーフェス

## 0. クイックリファレンス

| 項目 | 内容 |
| --- | --- |
| 親フォルダー | `mini-universal-search` |
| プライマリーソース | `pageId=2462724657`, `pageId=2418518201` |
| 関連サポート | `2551735358` |
| キーワード | `Wallet tab search`, `MINI Home search`, `entry collection off`, `local DB`, `recent search sync`, `sub-tab off` |
| 目的 | MINIだけを表示する検索サーフェスの違いを特に調査 |

## 1. シナリオ範囲

| 項目 | 内容 |
| --- | --- |
| シナリオ / 機能 | MINI Home / Wallet tabでのMINI限定検索 |
| 目的 | ユニバーサルサーチエンジンを再利用しつつ結果をMINI専用に制限 |
| 関連機能 | MINI Home search / Wallet tab MINI Search / recent search sync |
| 関連パス / ページ | MINI Home / Wallet tab |
| 関連プラットフォーム / サーフェス | MINI Home / Wallet tab |
| 優先順位 | `P0` |

## 2. スペックインデックス

| パス | ページ / サーフェス | スペックNo | 項目 | 備考 |
| --- | --- | --- | --- | --- |
| MINI Home | 計画中のサーフェス | `001` | PRD基準MINI専用検索 | 予定方向 |
| Wallet Tab | 実装済みサーフェス | `002` | Wallet tab MINI Search実装 | `15.18.0` |
| Recent Search Sync | ローカルDB | `003` | Home/Chat/Wallet同期ルール | MINI typeのみ表示 |

## 3. 詳細スペック

### Spec 001. MINI Home検索方向

| 区分 | 内容 |
| --- | --- |
| 関連ページ / サーフェス | MINI Home検索バー |
| ユーザーアクション / トリガー | ユーザーがMINI Homeで検索 |
| 基本動作 | ユニバーサルサーチを使用しつつMINI HomeエントリーではMINIデータのみを表示 |
| ポリシー | entry collection OFF、recent searchもMINI typeのみ、result sub-tab OFF |
| 例外 / エラー | なし |
| XLT / メッセージ | なし |
| 備考 / 履歴 | PRDの計画機能、ネイティブ階層レビューが別のサポート文書として存在 |

### Spec 002. Wallet tab MINI Search

| 区分 | 内容 |
| --- | --- |
| 関連ページ / サーフェス | Wallet tab検索 |
| ユーザーアクション / トリガー | ユーザーがWallet tabで検索に入る |
| 基本動作 | ユニバーサルサーチUIを再利用しつつ結果は`MINI`データのみを表示し、sub-tabは隠す |
| ポリシー | 戻る/閉じるはWalletページに戻る、entry collectionは表示しない、recent searchはMINI typeのみをフィルタリング |
| 例外 / エラー | 長い検索語は従来のsearchトランケーションルールをそのまま適用 |
| XLT / メッセージ | なし |
| 備考 / 履歴 | `v15.18.0`のインテグレーションでリリース |

### Spec 003. Recent Search同期ルール

| 区分 | 内容 |
| --- | --- |
| 関連ページ / サーフェス | ローカルDB / recent search |
| ユーザーアクション / トリガー | Home/ChatまたはWallet/MINI検索で履歴削除 / 自動保存の変更 |
| 基本動作 | Home/Chatはすべてのタイプrecent searchを表示し、Wallet/MINIは`MINI type`のみを表示するが、DBは共有 |
| ポリシー | `MINI type`最大`20`、自動保存ON/OFFもHome/ChatとWalletが相互に同期 |
| 例外 / エラー | Walletでdelete allしても一般的なキーワード/友達/メッセージ履歴は保持され、MINI typeのみ削除 |
| XLT / メッセージ | なし |
| 備考 / 履歴 | ローカルDBベースなのでクロスデバイス同期はなし |

##### 状態表

| 区分 | Home/Chat検索 | Wallet/MINI検索 |
| --- | --- | --- |
| 表示タイプ | すべてのタイプrecent search | MINI typeのみ |
| 最大カウント | 全体20 | MINI 20 |
| 1つ削除 | 他のタイプ履歴が再度埋まる可能性 | MINIカウントのみ減少 |
| すべて削除 | 全体recent search削除 | MINI typeのみ削除 |
| データソース | ローカルDB共有 | 同じローカルDB共有 |
---

## 日本語訳

> 多国籍チームで参照しやすいように追加した日本語要約です。仕様判断では、上部の原文と最新の担当チーム確認を優先してください。

### 概要

MINI Home / Wallet tab のように MINI だけを表示すべき search surface の spec です。

### 確認ポイント

- Universal Search engine を再利用しつつ、result は MINI data のみに限定します。
- MINI Home search では entry collection OFF、recent search は MINI type のみ、result sub-tab も OFF です。
- Wallet tab MINI Search は Universal Search UI を使いますが、result は `MINI` data のみ表示し sub-tab を隠します。
- back/close は Wallet page に戻り、recent search は MINI type だけを filter します。
- Home/Chat と Wallet/MINI search は local DB を共有しますが、Wallet の delete all は MINI type だけを削除します。