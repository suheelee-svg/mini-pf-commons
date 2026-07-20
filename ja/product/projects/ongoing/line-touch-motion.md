<!-- auto-translated: 2026-07-20 -->
---
title: LINE Touch Motion
owner: kyungmin-chune
last_updated: 2026-07-20
status: IN PROGRESS
domain: PLATFORM
target: "26.15.0"
---

> 担当 PM: チャン・ソラ (MINI Tabチーム) — 企画全般リード、PRD 作成
> MINI PF PM: チョン・ギョンミン — MINI PF 開発リソースフォローアップ
> Slack チャンネル: pj-minipf_minitab (C08P8RNNJLE)

LINE Touch（NFC タグ）経由で MINI App を起動後、アプリを閉じた際に Mini Tab My MINI セクションへ遷移し、該当アプリにハイライトアニメーションを再生して再訪を誘導する機能。

## Scheme URL

```
https://line.me/nv/minitab/mymini2?[highlight=<UNIQUE_ID>]&[focus=<TYPE>]
```

| パラメータ | 説明 |
|---------|------|
| `highlight` | My MINI 内アプリの unique ID（`v1_{liff_id}_{basicSearchId}` 形式）。ハイライトアニメーションを再生 |
| `focus` | フォーカスするカード種別（`history` / `favorite` / `recommendation`）|

## MINI PF 作業範囲

**LIFF Server** — `MINI_HISTORY_PAGE` thrift マッピング追加（工数小）
- `LiffFeature` enum に `MINI_HISTORY_PAGE` の値を追加
- `LiffNativeFeature.kt` に thriftValue のマッピングを追加

Touch 流入検知は LIFF ブラウザ（FE）レイヤーで処理 — MINI PF Server の関与なし。

## 現況・課題 (2026-07-20)

- Go 確定（2026-07-08）、開発詳細スケジュール TBD
- **param 仕様未確定**: MINI 側が Touch server から受け取る param 名/値の定義が必要（中村さんリクエスト）
- **Touch チームとの説明 MTG 未実施**: LINE Touch PdM が全体仕様の説明の場を要請中

## 参考リンク

- Wiki: https://wiki.workers-hub.com/pages/viewpage.action?pageId=4156460554
- Sequence Wiki: https://wiki.workers-hub.com/pages/viewpage.action?pageId=4256501513
- Jira (WALLETPLAN-857): https://jira.workers-hub.com/browse/WALLETPLAN-857
