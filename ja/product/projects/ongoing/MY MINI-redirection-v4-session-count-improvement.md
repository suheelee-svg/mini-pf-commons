<!-- auto-translated: 2026-07-21 -->
---
title: MY MINI Redirection Ver.4 — セッション数カウントロジック改善
owner: bokyung-park
last_updated: 2026-07-21
status: IN PROGRESS
domain: PLATFORM
target: "TBD"
startDate: "2026-07-02"
endDate: ""
---

## 関連ドキュメント

- 関連 Slack: https://group-workers-hub.slack.com/archives/C08EQC9QZRD/p1782880054896589

---

## 1. 背景と目的

MY MINI Redirection (26.9.0~) 以降の効果分析において、セッション数集計構造上キャッシュ復元ケースが未集計となる問題を確認。KPI に Redirection 貢献度を正式反映するためのロジック改善を検討。

## 2. 集計構造の課題

- `mini_session_from_minitab`（主要指標）: `issueLiffView` ベース → キャッシュ復元時に未呼び出し → 未集計
- Redirection が多く発生するほどセッション数が減って見える構造

## 3. 短期対応 (2026-07-15)

26.11.0 から `recordHistory` API 呼び出し時に `liff.liff_web_log` にログ出力 → 7/15 ロールアウトでキャッシュ復元発生件数の確認が可能に。データチーム（유진様）がセッション単位の分析を予定。

## 4. 長期対応

UTS ベースのログ集約方向（onoue-san 提案）。追加議論予定。

## 進行ログ

- **7/2** 集計構造の課題発見（キャッシュ復元時のセッション未集計）。유진様と間接推定方法の議論開始
- **7/3** 유진様の最終回答 — クリック数 ≒ セッション数を確認。KPI 正式反映は保留
- **7/10** MTG 結論 — ユーザー視点での重大な課題なし。トップページランディング UI 改善のタイミングに合わせて進行可否を検討
- **7/15** 短期対応確定: `liff_web_log` 活用（26.11.0 ロールアウト）。長期対応: UTS ベースのログ集約追加議論予定
