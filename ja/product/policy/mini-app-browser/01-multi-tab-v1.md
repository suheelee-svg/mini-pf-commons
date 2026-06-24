<!-- auto-translated: 2026-06-24 -->

```yaml
title: "Multi-tab v1 基準仕様"
owner: Jean.sjkim
last_updated: 2026-06-17
name: "2025 MINI App browser"
status: "release"
category: "mini-app-browser"
wikiurl: "https://wiki.workers-hub.com/pages/viewpage.action?pageId=1975822010"
```

# Multi-tab v1 基準仕様

## 0. Quick Reference

| アイテム | コンテンツ |
| --- | --- |
| Parent Folder | `mini-app-browser` |
| Primary Source | `pageId=1975822010` |
| Related Support | `2123003480`, `2221623884`, `2123003393`, `2123003433` |
| キーワード | `multi-tab`, `action sheet`, `snapshot`, `webview instance`, `clear all`, `empty state`, `DISABLE_MULTI_TAB` |
| 目的 | Multi-tab一次導入時点の基本的な行動と保存/復元ポリシーをすばやく見つける |

## 1. Scenario Scope

| アイテム | コンテンツ |
| --- | --- |
| シナリオ/機能 | Multi-tabの導入とAction SheetのMINI専用オーバーライド |
| 目的 | 最近使用するMINIの再進入性を高め、Action SheetをMINI browsingに合わせて整理 |
| 関連ページ | ヘッダー / アクションシート / マルチタブページ |
| 関連プラットフォーム / Surface | iOS / Android / MINI LIFF Browser |
| 優先順位 | `P0` |

## 2. Spec Index

| Path | Page / Surface | Spec No | アイテム | 備考 |
| --- | --- | --- | --- | --- |
| Action Sheet Entry | ヘッダー / アクションシート | `001` | ヘッダーアイコンとバッジポリシー | 最大 `99` |
| Eligibility | ブラウザランタイム | `002` | マルチタブサポート対象/除外対象 | configベース |
| Resume Model | マルチタブリスト | `003` | snapshot / instance復帰方式 | 12時間基準 |
| Delete / Empty | マルチタブページ | `004` | 個々の削除/ clear all / error | current tabを除く |

## 3. Detailed Specs

### Spec 001. Header entry と badge

| 区分 | コンテンツ |
| --- | --- |
| 関連ページ / Surface | ヘッダー / アクションシート |
| ユーザーアクション / トリガー | ユーザーがヘッダー右アクションシートアイコンをタップ |
| 基本動作 | 既存の `Share` 性格アイコンの代わりにマルチタブ metaphorアイコンを公開し、現在のタブ数を数字で表示 |
| ポリシー | 数字のバッジは最大 `99`、action sheet headerはtitleなしでcloseのみを保持 |
| 例外 / エラー | metadataやいくつかのfeature loading問題があってもメニュー全体はできるだけ維持 |
| XLT / メッセージ | title専用XLTなし |
| 備考 / 歴史 | マルチタブエントリポイント自体をヘッダーで学習する役割 |

### Spec 002. サポート対象と除外対象

| 区分 | コンテンツ |
| --- | --- |
| 関連ページ / Surface | LIFF config / browser eligibility |
| ユーザーアクション / トリガー | 対象MINI / LIFFが実行 |
| 基本動作 | `Full/Full-Flex + module mode OFF + DISABLE_MULTI_TAB=OFF`のときのみマルチタブで動作 |
| ポリシー | non-LIFF、`DISABLE_MULTI_TAB=ON`、Tall/Compact、一部send-message系は除いてシングルタブで処理 |
| 例外 / エラー | unsupported serviceは機能エラーの代わりにシングルタブフォールバックに降格 |
| XLT / メッセージ | empty/disabled説明性フレーズのみ存在 |
| 備考 / 歴史 | product policy上「無条件サポート」ではなく条件付きサポート |

### Spec 003. 保存/復帰モデル

| 区分 | コンテンツ |
| --- | --- |
| 関連ページ / Surface | マルチタブカード / reopen |
| ユーザーアクション / トリガー | 最近のタブリストから特定のMINIを選択 |
| 基本動作 | snapshotの場合、最後のページに戻りますが、バックスタックは限られており、active `WebView instance`はより広い状態を維持 |
| ポリシー | snapshot最大 `50`、instance最大 `10`、両方LIFF ID単位で管理 |
| 例外 / エラー | multiple LIFF sandwich、Pay LIFF、subwindowなどは未サポートまたはOS固有の例外が残る |
| XLT / メッセージ | なし |
| 備考 / 歴史 | その後、Running MINI/History restoreと関連付けられる基盤ポリシー |

### Spec 004. 削除 / empty / error

| 区分 | コンテンツ |
| --- | --- |
| 関連ページ / Surface | マルチタブページ |
| ユーザーアクション / トリガー | 個々の削除、`Clear all`、empty listエントリー |
| 基本動作 | 個々の削除はポップアップなしで即時処理され、`Clear all`はconfirm後current tabを除いた残りを削除 |
| ポリシー | empty stateではlabelと`Clear all`を隠し、reorderはサポートしない |
| 例外 / エラー | metadata DB更新失敗時、未知のエラーポップアップが表示 |
| XLT / メッセージ | `line.miniapptabscreen.popupdesc.clearrecentlyusedhistory`、`...norecentlyusedservices`、`...unknownerror` |
| 備考 / 歴史 | current tabは削除対象から除外 |

## 4. Related Notes

- `pageId=2123003480`: 問題の定義と解決の根拠
- `pageId=2221623884`: KPI 基準
- `pageId=2123003393`: スケジュール / release checklist
- `pageId=2123003433`: known issue list