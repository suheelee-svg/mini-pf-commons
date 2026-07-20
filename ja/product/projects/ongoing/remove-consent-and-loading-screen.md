<!-- auto-translated: 2026-07-20 -->
---
title: Remove Consent and Loading Screen for Verified MINI Apps
owner: bokyung-park
last_updated: 2026-07-20
status: IN PROGRESS
domain: PLATFORM
target: TBD
startDate: 2026-07-10
---


## 関連ドキュメント

- PRD Wiki: https://wiki.workers-hub.com/pages/viewpage.action?pageId=4321420687
- Spec Wiki: https://wiki.workers-hub.com/pages/viewpage.action?pageId=4343112030
- MINI PF 内部整理 Wiki: https://wiki.workers-hub.com/display/CommunicationCompany/LINE+MINI+PF+-+Deleting+Persistent+Consent+Screen
- LINE Developers 参考ドキュメント: https://developers.line-beta.biz/ja/docs/line-mini-app/develop/channel-consent-simplification/#authorization-flow-enabled
- Slackスレッド: https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1782435863415139


## 1. 背景と目的

認証済み MINI アプリ起動時に包括同意画面とローディング画面が毎回表示され、ユーザー離脱およびセッション数低下が発生。MINI PF のコア KPI がセッション数（Tab＋全体）である以上、起動フローの摩擦要素の除去が直接的な指標改善につながる。

- PIA 承認完了：認証 MINI に限り UID 取得までは個人情報処理方針の包括同意で十分との解釈（JP only）
- 流入経路に関わらず廃止を適用（トーク内リンク、Tab 等も同様）
- 開発規模：1 sprint 予定（onoue-san 確認済み）

## 2. 機能要件

認証 MINI アプリ（JP）を対象に包括同意画面とローディング画面を廃止。

### 2.1 トリガー

| トリガー | 条件 | 備考 |
|--------|------|------|
| MINI App 起動 | Simplification ON ＋ 認証 MINI ＋ JP | 流入経路問わず（トークリンク、Tab 等も同様適用） |

### 画面構成

| # | Screen Name | JP | Target | Role | This Initiative |
|---|---|---|---|---|---|
| 1 | Consent Simplification Screen | 簡略化同意画面 / 包括同意画面 | Simplification ON | `openid` スコープ（UID）の初回起動時に一度だけ表示されるフルスクリーン同意画面。同意済み後は以降の起動でスキップ。 | **削除** |
| 2 | Loading Screen | 読み込み画面 | Simplification ON | 同意後、アプリ起動前に表示されるトランジション画面。 | **削除** |
| 3 | Access Permission Request Screen | アクセス許可要求画面 | Simplification ON | アプリが `openid` を超えるスコープ（例: profile、OA 友だち追加）を要求する場合に表示されるハーフモーダル。必要な時点で表示。 | **継続** |
| 4 | Channel Consent Screen | チャネル同意画面 | Simplification OFF / Unverified | 毎回の起動時に全スコープを一括でフルスクリーン同意。 | 変更なし |

### AS-IS / TO-BE フロー

| 条件 | | AS-IS | TO-BE |
|---|---|---|---|
| 認証 MINI | Simplification ON | エントリー → 同意 → ローディング → 起動 | エントリー → 起動 |
| 認証 MINI | Simplification ON（UID 以外の scope あり） | エントリー → 同意 → ローディング → アクセス許可 → 起動 | エントリー → アクセス許可 → 起動 |
| 認証 MINI | Simplification OFF | エントリー → チャネル同意 → 起動 | 変更なし |
| 非認証 MINI | - | エントリー → チャネル同意 → 起動 | 変更なし |

### 2.4 ポリシー

| ケース | 動作 / ポリシー | 例外 |
|--------|------------|------|
| 認証 MINI ＋ Simplification ON | 包括同意画面およびローディング画面を非表示 → 直接起動 | - |
| 認証 MINI ＋ Simplification ON ＋ 追加 scope | 包括同意 / ローディングを省略、アクセス許可要求画面のみ表示 | - |
| 認証 MINI ＋ Simplification OFF | 変更なし（チャネル同意画面を維持） | - |
| 非認証 MINI | 変更なし | - |
| JP 以外の国 | 変更なし（JP only 適用） | - |

## 3. 非機能要件

| 項目 | 要件 | 備考 |
|------|------|------|
| LINE Login 連携 | 包括同意 / ローディング画面削除の実装は LINE Login チームの参加が必要 | Mitsuya-san 確認中 |
| messaging PF 連携 | 同意状態が talk-server に保存されている — 処理方式の決定が必要 | 担当者確認中、当時の企画者の招集が必要 |
| 簡略化同意済みフラグ処理 | 画面削除後の既存 / 新規ユーザーフラグ処理方式の決定が必要 | Display AD オーディエンスカテゴリへの影響あり |
| Display AD オーディエンスカテゴリ | 「LINEミニアプリ簡略化同意ユーザー」カテゴリの維持要否を確認 | muroi-san に確認依頼（2026/6/17 新設） |

## Deferred

| 項目 | 状態 | 担当 |
|------|------|------|
| 開発担当者アサイン | 確認中 — LINE Login（Mitsuya-san）、messaging PF 担当者未定 | 보경님 |
| 簡略化同意済みフラグ処理方式 | 未解決 — 担当者アサイン後に確認が必要 | TBD |
| Display AD オーディエンス影響 | 未解決 — muroi-san への確認依頼中 | TBD |
| Target Version | TBD（来週中に確定目標） | 보경님 |

## 6. KPI / 成果測定

- 認証 MINI アプリのセッション数増加（CBD 分析値基準で 83% 流入率に関するデータあり — muroi-san にセッション予測値の追加依頼中）
- Tab および広告流入時のコンバージョン率改善

## 7. スケジュール

- リリースバージョン：TBD（担当者アサイン後に確定）


## 進行ログ

- **7/2** okamoto-san Go 決定 — 優先度高め設定の要請
- **7/10** 보경님 担当アサイン確定
- **7/15** MINI BE/FE 影響範囲確認依頼の Slack スレッド開始
- **7/15** 内部開発チーム / TPM 向け担当開発者問い合わせスレッド開始（aCI 領域含む確認）
- **7/15** muroi-san 確認：包括同意画面とアクセス許可要求画面は別画面、OA 友だち追加はアクセス許可要求画面で引き続き処理される
- **7/15** MINI PF 内部 Wiki 作成開始
- **7/16** LINE Login チーム（Mitsuya-san）を含む Feasibility Check 進行方向を決定 — 包括同意 / ローディング画面はともに LINE Login 側で実装
- **7/16** messaging PF（talk-server）に同意状態が保存されていることを確認 — 担当者不明、当時の包括同意企画者の招集が必要（onoue-san 回答）
- **7/16** muroi-san に追加確認依頼：簡略化同意済みフラグ処理および Display AD オーディエンスカテゴリ（「LINEミニアプリ簡略化同意ユーザー」）への影響
- **7/16** messaging PF（talk-server）チームに背景共有および影響確認依頼 Slack スレッド開始（yuka.sudo-san、Maya Fujiwara-san cc）

## 関連 Slack 議論

- https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1782435863415139
- https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1784085711166429（内部開発チーム / TPM — 担当開発者および aCI 影響範囲確認）
- https://group-workers-hub.slack.com/archives/C08P8RNNJLE/p1784078886183169?thread_ts=1784078882.764379&cid=C08P8RNNJLE（MINI BE/FE 影響範囲確認 — キックオフ準備）
- https://group-workers-hub.slack.com/archives/C08P8RNNJLE/p1784094794763679?thread_ts=1784078882.764379&cid=C08P8RNNJLE（画面構成確認 — muroi-san 回答：包括同意 vs アクセス許可要求画面の区別、OA 友だち追加処理方式）
- https://group-workers-hub.slack.com/archives/C08P8RNNJLE/p1784181214040239?thread_ts=1784078882.764379&cid=C08P8RNNJLE（muroi-san：簡略化同意済みフラグ処理および Display AD オーディエンスカテゴリ影響確認依頼）
- https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1784195554200029?thread_ts=1784085711.166429&cid=C08G6L1FFUJ（onoue-san：messaging PF 担当者不明、当時の包括同意企画者の招集が必要）
- https://group-workers-hub.slack.com/archives/C05UWBKEX0A/p1784196748515789（messaging PF チーム — 背景共有および talk-server 影響確認依頼）
