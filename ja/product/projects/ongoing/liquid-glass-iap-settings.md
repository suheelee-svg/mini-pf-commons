<!-- auto-translated: 2026-07-15 -->
---
name: "Liquid Glass - IAP Settings Theme Support"
status: "DEV"
target: "26.12.0"
startDate: "2026-06-16"
endDate: "2026-07-29"
pic: 김용민
domain: IAP
category: "maintenance"
expectedImpact: "Liquid Glass環境でIAP Settings 2nd depth画面のtop navigationテーマ削除によるUI崩れ防止"
wikiUrl: "https://jira.workers-hub.com/browse/LINEPLAN-83197"
milestones:
  devStart: "2026-06-16"
  devEnd: "2026-07-13"
  qaStart: "2026-07-14"
  qaEnd: "2026-07-29"
owner: yongmin-kim
last_updated: 2026-07-15
---

# Liquid Glass - IAP Settings Theme Support

## 目的

v26.12.0でLINEアプリ全体にLiquid Glassが適用されます。Liquid Glass環境でコンテンツ領域が白背景の画面はtop navigationのテーマ適用を削除する必要があります。IAP 2nd depth画面が該当条件に当てはまるため対応します。

## 対応範囲

**画面**: IAP Settings 2nd depth (IAP history等)

**削除項目**:
- Header backgroundテーマ
- Title textテーマ
- Search buttonテーマ

**除外項目**: Back / Closeボタン (LG共通チーム処理)

**処理方式**: Liquid Glass適用時のみ分岐処理 (non-LG環境は既存テーマ維持)

## 現状

_最終確認: 2026-06-16_

- **Jira**: LINEPLAN-83197 (Open)
- **開発担当**: Mighty (Nguyễn Mạnh Hùng, U05UMRYK37B)、Kevin / Vinh Pham (U05SJRBJ8PR)
- **26.12.0対応可能** 確認完了 (Mighty返信、2026-06-16)
- PLANチケット開発チーム共有完了 (2026-06-16)

## スケジュール

| マイルストーン | スケジュール |
|---------|------|
| 開発開始 | 2026-06-16 |
| 開発完了 | 2026-07-13 |
| QA開始 | 2026-07-14 |
| QA完了 | 2026-07-29 |
| リリース | 26.12.0 |

## 参考

- [LG Dev Guideline](https://wiki.workers-hub.com/display/CommunicationCompany/Liquid+Glass+Development+Guideline)
- [テーマ適用方針](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4243482696)
- [LINE Settings LG検証状況 (180番項目)](https://wiki.workers-hub.com/display/CommunicationCompany/Liquid+Glass+-+LINE+Settings+%3E+Request+for+verification+of+each+service)
- [LINEPLAN-83197](https://jira.workers-hub.com/browse/LINEPLAN-83197)

## 関連Slack議論

| 日付 | 内容 | リンク |
|------|------|------|
| 2026-06-16 | Themeチーム ito sanのLG 2nd depthテーマ対応依頼確認。IAP担当として開発チーム(Mighty/Kevin)に確認依頼送付 | [スレッド](https://group-all-workers-hub.slack.com/archives/C07S5RLGXLL/p1781574003490489) |
| 2026-06-16 | Mighty返信 — 26.12.0対応可能、PLANチケット依頼 | [スレッド](https://group-all-workers-hub.slack.com/archives/C07S5RLGXLL/p1781574003490489) |
| 2026-06-16 | LINEPLAN-83197生成後開発チーム共有完了 | — |
