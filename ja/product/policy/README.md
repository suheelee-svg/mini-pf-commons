---
title: "MINI PF policy"
owner: Jean.sjkim
last_updated: 2026-06-17
---
<!-- auto-translated: 2026-07-06 -->


# MINI PF policy
このフォルダは、MINI 関連仕様を `category` 基準で再検索しやすくまとめたローカル knowledge index です。

- 正本は各担当者の `projects/` フォルダと `チーム共通/projects/done/` のプロジェクト `.md` です。
- このフォルダはダッシュボードのソースではなく、機能仕様を素早く再検索するための派生アーカイブです。
- Parent page 自体が空であったり index 役割のみの場合が多いため、実際の仕様は `direct child spec page` と今回整理した機能単位基準で再構成しています。
- 各 category フォルダ内には機能別の `.md` を直接配置し、`README.md` はハブ役割のみを担うよう整理しています。
- キーワード検索で探す場合は [KEYWORD-INDEX.md](KEYWORD-INDEX.md) を先に参照してください。

## 運営原則

- 元のプロジェクト文書に `category` がある場合は policy の接続キーとして使用します。
- `domain` は MINI 文書の候補を判断するシグナルであり、実際の接続基準は `category` です。
- 現在 MINI 関連の推奨 `category` 値は `mini-app-browser`、`mini-pf-api`、`mini-universal-search`、`channel_verification_screen` です。
- `mini-pf-api` は名前は API ですが、実際には `MINI Tab`、`Internal API`、`Featured MINI`、`History`、`Sally` 系列をまとめて束ねる category です。
- 完了文書は先に `done/` に残し、同じ `category` を通じて policy と連結します。

## Category Map

| Parent テーマ | category / folder | Parent Source | 管理ファイル数 | 主要仕様軸 |
| --- | --- | --- | --- | --- |
| 2025 MINI App browser | `mini-app-browser` | `pageId=3652544018` | 12 | `Multi-tab`, `Action Sheet`, `Favorite`, `Navigation Bar`, `Minimize`, `Full-Flex/Floating` |
| MINI Tab - Specification | `mini-pf-api` | `pageId=3172045214` | 18 | `MINI Tab Phase1`, `Internal API`, `Featured MINI`, `Sally`, `History Redirect` |
| Universal search 2025 | `mini-universal-search` | `pageId=3670527038` | 5 | `Universal Search Phase1`, `PRD`, `Search Entry/Result`, `MINI Home Search` |
| Channel Verification Screen | `channel_verification_screen` | `pageId=192550064` / `pageId=4281703616` | 2 | `Channel consent simplification`, `Comprehensive agreement`, `Splash`, `Incremental agreement`, `Close button UI` |

## 参照順序

- category を把握している場合は該当フォルダの `README.md` から参照します。
- 機能単位で直接確認したい場合は各フォルダの `Feature Files` セクション、または同フォルダ内の個別 `.md` ファイルを開きます。
- `mini-app-browser` には Running MINI 関連の `minimize` 詳細文書 `05〜07` と、legacy minimize の運営履歴をまとめた `minimize-browser-reopen.md` があります。
- `mini-app-browser` のリリースノートには Game カテゴリの `Full-Flex/Floating View` パイロットとカテゴリ別セッション baseline も含みます。
- `mini-pf-api` は名前と異なり MINI Tab 全般の仕様をまとめたものなので、tab/featured/history/sally 系列はここで検索します。
- `mini-pf-api` の Feature Flag 基準を確認したい場合は `mini-home-liff-features.md` の `MINI_HISTORY_PAGE / MINI_FAVORITE / MINI_RANKING / DISABLE_MULTI_TAB` を先に参照します。
- `channel_verification_screen` は権限同意画面、チャンネル同意の簡素化、包括同意、追加同意、閉じるボタン UI 変更をまとめて検索する category です。
- `channel_verification_screen` で既存の同意構造は `01-skip-channel-verification-screen.md`、`26.11.0` 閉じる UI 変更は `02-close-button-ui-improvement.md` を先に参照します。
- done から backfill された完了プロジェクトの note は通常 source basename 基準のファイル名で追加されます。
- ポリシー、例外、XLT、運営条件を確認したい場合は各ファイルの `詳細仕様要約` セクションを参照します。
- 会議、分析、QA、リリース履歴などの補助ページは各ファイル下部の `Descendant Index` に残しています。
- キーワードが先に浮かんだ場合は [KEYWORD-INDEX.md](KEYWORD-INDEX.md) で検索語からファイルを検索します。
