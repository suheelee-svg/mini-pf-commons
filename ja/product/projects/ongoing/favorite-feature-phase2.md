<!-- auto-translated: 2026-07-20 -->
---
title: My MINI Favorite Feature Phase 2 (Rearrange)
owner: kyungmin-chune
last_updated: 2026-07-20
status: IN PROGRESS
domain: PLATFORM
target: "26.15.0"
---

> 担当 PM: ユ・ジヒョン (MINI Tabチーム) — 企画全般リード、スペック Wiki 作成
> MINI PF PM: チョン・ギョンミン — MINI PF 開発リソースフォローアップ
> MINI PF 開発担当: 中野周平 (shuhei.nakano)
> Slack チャンネル: pj-minipf_minitab (C08P8RNNJLE)

MyMINI 2nd depth page の Favorites タブでお気に入りの順序を変更する機能。My MINI Phase 3 = Favorite feature Phase 2（名称整理完了）。

## 機能要件

- お気に入りが 2 個以上の場合に edit ボタンを表示
- edit ボタンタップで編集ページへ遷移
- 編集結果を save 後、API に送信 → 変更された順序でリストを更新
- 対象: JP (v26.15.0)

## MINI PF 作業範囲

- **お気に入り順序編集 API** 開発
- MINI Tab server 経由の既存方式を適用
- API spec は MINI Tab native ↔ MINI Tab server 間の UI 仕様検討後、MINI Tab 側から MINI PF に提案予定

## 現況・課題 (2026-07-20)

- Kickoff MTG を yamamichi が今週中に招待予定
- **API spec 未確定**: Kickoff MTG 後に確定予定
- MINI PF 開発担当者を中野周平に確定（初期の吉田さんから変更）

## 参考リンク

- Wiki: https://wiki.workers-hub.com/display/walletdiv/2026_JP_Mini+Tab_MyMINI+-+Favorite+feature+Phase+2+%28Rearrange%29_v26.15.0
- Jira (MINIPF-195): https://jira.workers-hub.com/browse/MINIPF-195
- Jira (LIFF-1547): https://jira.workers-hub.com/browse/LIFF-1547
