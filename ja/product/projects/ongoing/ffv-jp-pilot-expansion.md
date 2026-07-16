<!-- auto-translated: 2026-07-16 -->
---
title: FFV JP パイロット拡大
owner: Jean.sjkim
last_updated: 2026-07-16
status: IN PROGRESS
domain: UX
target: 26.13.0
startDate: 2026-06-24
endDate: 2026-08-14
---

# FFV JP パイロット拡大

## Project Information

| 項目 | 内容 |
| ---- | ---- |
| Status | `IN PROGRESS` |
| Target Version | `26.13.0` |
| PIC | `김소정` |
| Analysis Mode | `stage4_effect_analysis` |
| Source Project | `Full-Flex View (Pilot)` |
| Source Project Status | `RELEASE` |
| Target Region | `JP` |
| Target Category | `Game` |
| Pilot Target CP | `1 CP / 30 Game MINI App` |
| Pilot Candidate Source | [20260714 Full-Flex View Pilot Test (JP)](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4452949035) |
| Current Stage | `BETA QA 進行中` |
| JP FFV パイロットテスト QA 期間 | `2026-07-13 〜 2026-07-17 (1週間)` |
| JP FFV パイロットテスト | `2026-07-20 〜 2026-08-07 (3週間)` |
| JP FFV パイロットテスト効果分析 | `2026-08-03 〜 2026-08-14 (2週間)` |
| Created At | `2026-06-24 15:18 KST` |
| Last Updated | `2026-07-15 10:17 KST` |

## 一行課題定義

TW パイロットでの FFV に対する UX 評価は肯定的だったが、サンプル数が少なく実際の指標改善を判断するのが難しかった。そのため JP ゲームカテゴリでより多くのサンプルを確保して、FFV がゲーム MINI App の滞在と再訪問に影響するかどうかを再検証する必要がある。

## Background

FFV は、ゲーム MINI App でネイティブヘッダーがコンテンツへの没入を妨げる問題を軽減するために適用した UI 形式だ。

TW パイロットでは UX 観点で肯定的な評価を受け、CS や主要利用指標で明確なネガティブシグナルも確認されなかった。ただし分析可能なサンプル数が少なく、平均セッション時間・ユーザーあたり利用時間・7日離脱率の変化が FFV 適用効果なのか自然変動なのかを区別することが難しかった。

そのため、TW の結果だけでは FFV 拡大の可否をデータで説得することが困難だ。JP はゲームカテゴリの利用規模と候補 CP 確保可能性がより大きいため、JP パイロットを通じてサンプル数を増やし、効果分析を再実施する目的がある。

## Problem

### 1. TW パイロット結果だけでは効果を判断しにくい

- TW パイロットは UX 評価と運用安定性の面でポジティブなシグナルがあった
- ただし分析可能なユーザー数とセッション数が少なく、統計的に意味のある前後比較が難しかった
- 平均セッション時間・ユーザーあたり利用時間・7日離脱率のいずれも一貫した改善傾向を確認しにくかった

### 2. 定量根拠が不足すると FFV 拡大の意思決定が弱くなる

- FFV は Developer Site 公式許可と CP 拡大案内につながりうる政策的な変更だ
- UX 評価が良いというだけで全 CP への拡大を決定するには根拠が不足している
- 拡大判断にはより多くのサンプルと明確な分析期間が必要だ

### 3. JP パイロット条件を先に固定しないと分析品質がぶれる

- 対象 CP、Real/BETA LIFF 情報、適用日、QA 期間が確定して初めて分析基準を固定できる
- campaign、機能リリース、外部流入変化が重なると FFV 効果と外部要因を分離しにくい
- 適用前後の比較期間と除外条件を事前に整理しておく必要がある

## Goal

- JP ゲームカテゴリパイロットを通じて TW より多いサンプルを確保する
- FFV 適用前後の利用指標の変化を確認する
- 肯定的な UX 評価が実際の行動指標でも確認されるかを検証する
- FFV を Developer Site で公式許可できるかを判断する根拠を確保する
- ゲームカテゴリ以降の動画カテゴリへの拡大有無を判断する

## Solution

JP ゲームカテゴリで共有された 1 CP / 30 Game MINI App を基準に、Real/BETA 環境を分離して事前 QA 後、Real 環境に FFV を適用する。

分析は適用前後比較で進める。ただし単純な前後比較だけで効果を断定せず、campaign・機能リリース・流入変化といった外部要因も一緒に確認する。

| 区分 | 内容 |
| ---- | ---- |
| Pilot Scope | JP ゲームカテゴリ 1 CP / 30 Game MINI App |
| 事前準備 | 候補群 Wiki v2 に Developing / Published Channel の `LIFF ID`・`LIFF Name`・`URL` を記載 |
| QA | `2026-07-14` 基準 BETA QA 環境設定完了、CP QA 進行中 |
| Real 適用 | `2026-07-20` 週初め Published Channel 反映予定、CP QA 問題なし確認条件 |
| 観察期間 | JP FFV パイロットテスト `2026-07-20 〜 2026-08-07 (3週間)` |
| 効果分析期間 | JP FFV パイロットテスト効果分析 `2026-08-03 〜 2026-08-14 (2週間)` |
| Rollback | 技術的な問題発生時は Feature Flag で旧 UI に即時切り替え |
| 後続判断 | 結果が肯定的であれば Developer Site 公式許可アップデートを要請 |

## Analysis Design

| 項目 | 内容 |
| ---- | ---- |
| 分析質問 | FFV 適用後 JP ゲーム MINI App の滞在・繰り返し利用・離脱指標が改善するか |
| 比較基準 | 適用前 3週間 vs 適用後 3週間 |
| 分析単位 | App / CP / 日付 / ユーザー / セッション |
| 分析対象 | JP ゲームカテゴリ pilot 対象 CP |
| 除外条件 | campaign・大規模機能リリース・障害・異常流入が重なった期間は別途表示 |
| 解釈基準 | サンプル数が十分かを先に確認してから KPI 変化を解釈する |

## KPI

| KPI | 仮説 / 確認目的 | 比較方法 | 優先度 |
| --- | --- | --- | --- |
| Average Session Time | FFV 適用後にコンテンツ没入度が高まるか確認 | 適用前後の平均セッション時間比較 | P0 |
| Session Time per User | ユーザー 1 人あたりの利用時間が増えるか確認 | 適用前後のユーザーあたり累計セッション時間比較 | P0 |
| Sessions per User | 同じユーザーがより頻繁に再進入するか確認 | 適用前後のユーザーあたりセッション数比較 | P0 |
| 7-Day Churn | 短期離脱率が下がるか確認 | 適用前後の 7 日離脱率比較 | P1 |
| Action Menu Click | FFV 内の探索行動が増えるか確認 | Action Menu click count / exposed user 比較 | P1 |
| Close / Cancel Click | UI 変更により終了行動が増えないか確認 | Close または Cancel click count 比較 | Guardrail |
| CS / VOC | パイロット UI 関連のネガティブな問い合わせが増えないか確認 | パイロット期間中の問い合わせ有無確認 | Guardrail |

## Data Conditions

| 項目 | 現在の状態 | 確認必要 |
| ---- | ---------- | -------- |
| Target CP | `1 CP / 30 Game MINI App` | 追加 1 CP 候補の回答待ち |
| Real LIFF 情報 | 候補群 Wiki に Published Channel 30 件記載 | `2026-07-20` Real 反映前に最終確認必要 |
| BETA LIFF 情報 | 候補群 Wiki に Developing Channel 30 件記載、BETA QA 環境設定完了 | CP QA 結果確認必要 |
| 適用日 | BETA `2026-07-14` 設定完了 / Real `2026-07-20` 予定 | Real 反映は CP QA 問題なし確認条件 |
| 分析期間 | `2026-08-03 〜 2026-08-14 (2週間)` | 固定日程基準で効果分析を進行 |
| ログテーブル | `TBD` | セッション・ユーザー・Action Menu・Close/Cancel ログの場所確認必要 |
| 外部要因 | `TBD` | campaign・機能リリース・障害有無確認必要 |

## Expected Output

| 成果物 | 内容 | 時期 |
| ------ | ---- | ---- |
| Analysis Setup Note | 対象 CP / 30 App・適用日・比較期間・KPI 定義固定 | `2026-07-14` 基準候補群受領 |
| 1-week QA / Early Check | BETA QA 結果と Real 適用直前の guardrail 確認 | `2026-07-13 〜 2026-07-17` |
| 2-week Effect Analysis | 主要 KPI 前後比較と解釈整理 | `2026-08-03 〜 2026-08-14` |
| Developer Site Update Recommendation | FFV 公式許可の可否と条件整理 | 効果分析完了後 |

## Open Questions

| # | 質問 | Owner / Next Action |
| - | ---- | ------------------- |
| 1 | 追加 1 CP 候補が来るか | Nakamura-san 側から追加候補共有待ち |
| 2 | 30 App BETA QA で問題はないか | CP QA 結果を `2026-07-17` までに確認 |
| 3 | Real 反映日と最終反映対象は同じか | BETA QA 問題なし確認後 `2026-07-20` 週初め反映 |
| 4 | campaign や機能リリースなどの外部要因はあるか | CP / JP business 側で確認必要 |
| 5 | Action Menu・Close/Cancel・セッションログはどのテーブルで見るか | DA またはデータ担当者と確認必要 |

## 意思決定履歴

| 日付 | Source | 決定 / 確認内容 | 反映箇所 |
| ---- | ------ | -------------- | -------- |
| `2026-06-22` | [JP pilot 議論 Slack](https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1782109064089829) | TW パイロットデータが不十分なため JP で FFV パイロット候補を探すことにした。JP business 側でゲーム/動画領域に関心のある CP がいる可能性があると確認し、まずゲームカテゴリから進めることになった | `Background`、`Goal`、`Solution` |
| `2026-07-14` | [JP 候補群 Wiki v2](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4452949035) / [JP pilot 議論 Slack](https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1782109064089829) | 1 CP から 30 Game MINI App 候補群を共有。Developing / Published Channel 別の LIFF ID・LIFF Name・URL が整理された。追加 1 CP は回答待ち | `Project Information`、`Data Conditions`、`Open Questions` |
| `2026-07-14` | [BETA 環境設定支援 Slack](https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1783996257040459) | JP パイロット前 BETA QA のために FFV 環境設定支援を要請。担当者が当日対応を受け入れて処理完了 | `Data Conditions`、`Source of Truth / Sync Basis` |
| `2026-07-14` | [JP pilot 議論 Slack](https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1782109064089829) | 30 MINI App の BETA QA 環境設定完了。Developing URL に FFV 適用完了。CP QA で金曜日までに問題なければ翌週初め Real 環境反映予定 | `Solution`、`Next Action`、`Communication Channels` |

## Next Action

| 優先度 | Action | 確認対象 | 基準日程 |
| ------ | ------ | -------- | -------- |
| P0 | 30 Game MINI App BETA QA 結果確認 | Nakamura-san / CP | `2026-07-17` まで |
| P0 | CP QA 問題なし確認後 Real 環境 Published Channel 反映 | LCLC / 担当開発者 | `2026-07-20` 週初め |
| P1 | 追加 1 CP 候補受領有無確認 | Nakamura-san | 候補共有待ち |
| P1 | 分析可能ログとテーブル確認 | DA / データ担当者 | Real 反映前後 |
| P1 | `2026-08-03 〜 2026-08-14` 効果分析実施 | 김소정 | パイロット観察期間中 |

## Source of Truth / Sync Basis

| Source | Current Basis | When It Wins | Last Checked |
| ------ | ------------- | ------------ | ------------ |
| JP 候補群 Wiki | [20260714 Full-Flex View Pilot Test (JP) v2](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4452949035) | パイロット対象 App、Developing / Published Channel LIFF 情報基準 | `2026-07-15` |
| JP pilot 議論 Slack | [C08G6L1FFUJ / 1782109064.089829](https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1782109064089829) | JP business 議論、CP 候補共有、BETA QA 進行状態基準 | `2026-07-15` |
| BETA 環境設定 Slack / Jira | [Slack thread](https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1783996257040459)、[LCLC-3771](https://jira.workers-hub.com/browse/LCLC-3771) | BETA 環境設定要請と処理完了有無基準 | `2026-07-15` |
| Source Project | [Full-Flex View pilot spec_status.md](</Users/user/aiwork/md/2026/DONE/Support for Full-Flex View in Game Category/spec_status.md>) | TW パイロット結果、既存 FFV 政策、rollback 可能性基準 | `2026-07-15` |

## Related Documents

| Type | Document | Role | Latest Basis |
| ---- | -------- | ---- | ------------ |
| Source Project | [Full-Flex View pilot spec_status.md](</Users/user/aiwork/md/2026/DONE/Support for Full-Flex View in Game Category/spec_status.md>) | TW pilot リリース基準と既存 FFV 仕様の根拠 | `RELEASE / 2026-05-28` |
| Candidate Wiki | [20260714 Full-Flex View Pilot Test (JP)](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4452949035) | JP パイロット候補 30 App および LIFF 情報基準 | `v2 / 2026-07-14` |
| KPI Analysis Wiki | [20260615 - KPI Analysis for Game Mini App (TW) Impact Analysis](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4306331710) | TW パイロット効果分析と JP 再検証の必要性根拠 | `確認必要` |
| Jira | [LCLC-3771](https://jira.workers-hub.com/browse/LCLC-3771) | BETA 環境設定支援要請と処理追跡 | `2026-07-14 処理完了 Slack 確認` |

## Communication Channels

| Thread | Topic | 要旨 | 現在の結論 / 反映箇所 |
| ------ | ----- | ---- | ------------------- |
| [JP pilot 議論 Slack](https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1782109064089829) | JP FFV パイロット候補発掘と CP QA 進行 | JP business 側でゲーム/動画領域の需要可能性を確認し、1 CP / 30 Game MINI App 候補群を共有後 BETA QA 進行中 | CP QA 問題なしの場合 `2026-07-20` 週初め Real 反映予定 / `Project Information`、`Data Conditions`、`Next Action` 反映 |
| [BETA 環境設定支援 Slack](https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1783996257040459) | LCLC-3771 ベース BETA 環境設定支援要請 | JP パイロット前 Developing(BETA) 環境で FFV を利用できるよう当日支援を要請し、担当者が処理完了を回答 | BETA 環境設定完了 / `Data Conditions`、`意思決定履歴` 反映 |

## メモ

- この文書は TW FFV パイロット完了後、JP でより多くのサンプルで効果を再検証するための active project tracker として管理
- 候補群 Wiki には 30 App の LIFF ID と URL が含まれているため、daily / wrap-up では全リストを繰り返さず候補群数と QA 状態のみ要約
