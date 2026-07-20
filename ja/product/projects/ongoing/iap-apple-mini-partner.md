<!-- auto-translated: 2026-07-20 -->
---
title: IAP Apple Mini Partner
owner: yongmin-kim
last_updated: 2026-07-20
status: DEV
domain: IAP
target: "26.14.0"
startDate: "2026-06-01"
endDate: "2026-08-28"
---

> 担当 PM: キム・ヨンミン (MINI PF)
> Slack チャンネル: pj-line-iap-platform (C07S5RLGXLL)

Apple Mini App Partner Program 資格条件対応およびアプリ内購入手数料削減 (30% → 15%)。

## 目的・インパクト

- IAP 手数料 30% → **15%** (開発者収益 85%)
- 既存 IAP 売上 (26.01 基準 70M JPY) 対比 15% 追加確保
- 新規 IAP 導入サービス増加予定 (18 アプリ)

## 現況 (2026-07-20 基準)

- **スコープ**: ACA のみ (Refund 除外、MINI 事業側合意完了)
- **ターゲット**: 26.14.0 確定 (ACA+DAR 統合リリース)
- **IAP ACA PIA 完了** (2026-07-20): セルフ PIA 承認完了。第三者提供申請不要
- **Apple Q&A 終結**: Q7(Option B Dynamic DisplayName)、Q8(現行維持)、Q9(CP 社単位 provider)、Q10(IAP ToS 7.6 条) 確定
- **Reserve API 仕様確定** (2026-07-03): `aca.partnerId` / `aca.partnerName` / `aca.displayProductName` 新規追加。Callback pgId ACA=`40A0B`、Sandbox ACA=`40A0C`

## リリース日程フレーム

| 環境 | QA 期間 | サーバーデプロイ期限 |
|------|--------|-----------------|
| BETA | 8/6〜8/13 | ~8/5 |
| RC | 8/14〜8/24 | ~8/13 |
| REAL | 8/25〜8/28 | 8/25 以前 |
| Release | Apple 提出 8/31 | — |

## 未決事項

- BETA サーバーデプロイ日程のパート間インターロック協議が必要
- Apple QA MINI 準備方針 — Kudo-san↔Hayaishi-san 再確認待ち
- RC deploy 日程確定待ち (민태홍님)

## 参考リンク

- Kickoff Wiki: https://wiki.workers-hub.com/display/CommunicationCompany/Kickoff%3A+IAP+for+Apple+MINI+partner+Program
- Jira: https://jira.workers-hub.com/browse/LINEPLAN-82557
- リリースプラン Wiki: https://wiki.workers-hub.com/pages/viewpage.action?pageId=4394818007
