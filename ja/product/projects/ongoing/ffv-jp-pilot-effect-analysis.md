<!-- auto-translated: 2026-07-15 -->
---
name: "FFV JP パイロット拡大"
status: "IN PROGRESS"
target: "26.13.0"
startDate: "2026-06-24"
endDate: "2026-08-14"
pic: "김소정"
domain: "UX"
expectedImpact: "JP ゲームカテゴリ対象の FFV 効果をより大きなサンプルで再検証"
wikiUrl: "https://wiki.workers-hub.com/display/CommunicationCompany/LINE+MINI+PF+-+Full-Flex+View+in+MINI+App"
milestones:
  devStart: "2026-07-20"
  devEnd: "2026-08-14"
  qaStart: "2026-07-13"
  qaEnd: "2026-07-17"
owner: Jean.sjkim
last_updated: 2026-07-15
---

# FFV JP パイロット拡大

## Project Information

| 項目 | 内容 |
| --- | --- |
| Status | `IN PROGRESS` |
| Target Version | `26.13.0` |
| PIC | `김소정` |
| Analysis Mode | `stage4_effect_analysis` |
| Source Project | `Full-Flex View (Pilot)` |
| Source Project Status | `RELEASE` |
| Target Region | `JP` |
| Target Category | `Game` |
| Pilot Target CP | `TBD` |
| P FFV パイロットテスト QA 期間 | `2026-07-13 ~ 2026-07-17 (1週)` |
| JP FFV パイロットテスト | `2026-07-20 ~ 2026-08-07 (3週)` |
| JP FFV パイロットテスト効果分析 | `2026-08-03 ~ 2026-08-14 (2週)` |
| Created At | `2026-06-24 15:18 KST` |

## 1行問題定義

TW パイロットでは FFV に対する UX 評価は肯定的だったが、サンプル数が少なく実際の指標改善の有無を判断するのが困難だった。そのため JP ゲームカテゴリでより大きなサンプルを確保して、FFV がゲーム MINI App の滞在と再訪問に影響を与えるかを再検証する必要がある。

## Background

FFV はゲーム MINI App でネイティブヘッダーがコンテンツへの没入を妨げる問題を軽減するために適用した UI 形式である。

TW パイロットでは UX 観点から肯定的な評価を受け、CS や主要利用指標でも明確な否定的シグナルは確認されなかった。ただし分析可能なサンプル数が少なく、平均セッション時間・ユーザーあたり利用時間・7日離脱率の変化が FFV 適用効果なのか自然変動なのかを区別するのが困難だった。

これにより現在の TW 結果のみでは FFV 拡大の可否をデータで説得するのが困難である。JP はゲームカテゴリの利用規模と候補 CP の確保可能性がより大きいため、JP パイロットを通じてサンプル数を増やして効果分析を再実施する目的がある。

## Problem

### 1. TW パイロット結果のみでは効果を判断しにくい

- TW パイロットは UX 評価と運用安定性の観点では肯定的なシグナルがあった
- しかし分析可能なユーザーとセッション数が少なく統計的に意味のある前後比較が困難だった
- 平均セッション時間、ユーザーあたり利用時間、7日離脱率のいずれも一貫した改善傾向の確認が困難だった

### 2. 定量的根拠が不足すると FFV 拡大の意思決定が弱くなる

- FFV は Developer Site の公式許可と CP 拡大案内まで連動できる政策性変更である
- 単に UX 評価が良いという理由だけで全 CP 拡大を決定するには根拠が不十分である
- 拡大判断にはより大きなサンプルと明確な分析期間が必要である

### 3. JP パイロット条件を先に固定しないと分析品質が揺れる

- 対象 CP、Real/BETA LIFF 情報、適用日、QA 期間が確定してから分析基準を固定できる
- campaign、機能 release、外部流入の変化が重なると FFV 効果と外部要因を分離しにくい
- 適用前後の比較期間と除外条件を事前に整理する必要がある

## Goal

- JP ゲームカテゴリパイロットを通じて TW より大きなサンプルを確保
- FFV 適用前後の利用指標の変化を確認
- 肯定的な UX 評価が実際の行動指標でも確認されるかを検証
- FFV を Developer Site で公式許可できるかを判断する根拠の確保
- ゲームカテゴリ以降の動画カテゴリへの拡大可否の判断

## Solution

JP ゲームカテゴリでパイロット対象 CP を選定し、Real/BETA 環境を分離して事前 QA 後に Real 環境に FFV を適用する。

分析は適用前後の比較で進める。ただし単純な前後比較のみで効果を断定せず、campaign、機能 release、流入変化のような外部要因も合わせて確認する。

| 区分 | 内容 |
| --- | --- |
| Pilot Scope | JP ゲームカテゴリ対象 CP |
| 事前準備 | Real/BETA `LIFF ID`、`LIFF Name`、`LIFF URL` の受信 |
| QA | P FFV パイロットテスト QA 期間 `2026-07-13 ~ 2026-07-17 (1週)` |
| Real 適用 | `2026-07-20` Real 環境 FFV パイロットテスト開始 |
| 観察期間 | JP FFV パイロットテスト `2026-07-20 ~ 2026-08-07 (3週)` |
| 効果分析期間 | JP FFV パイロットテスト効果分析 `2026-08-03 ~ 2026-08-14 (2週)` |
| Rollback | 技術的問題が発生した場合は Feature Flag で既存 UI に即時切り替え |
| 後続判断 | 結果が肯定的であれば Developer Site の公式許可アップデートを要請 |

## Analysis Design

| 項目 | 内容 |
| --- | --- |
| 分析の問い | FFV 適用後に JP ゲーム MINI App の滞在・反復利用・離脱指標が改善されるか |
| 比較基準 | 適用前3週 vs 適用後3週 |
| 分析単位 | App / CP / 日付 / ユーザー / セッション |
| 分析対象 | JP ゲームカテゴリ pilot 対象 CP |
| 除外条件 | campaign、大規模機能 release、障害、異常流入が重なった期間は別途表示 |
| 解釈基準 | サンプル数が十分かを先に確認してから KPI 変化を解釈 |

## KPI

| KPI | 仮説 / 確認目的 | 比較方法 | 優先順位 |
| --- | --- | --- | --- |
| Average Session Time | FFV 適用後にコンテンツへの没入度が高まるかを確認 | 適用前後の平均セッション時間の比較 | P0 |
| Session Time per User | ユーザー1人あたりの利用時間が増えるかを確認 | 適用前後のユーザーあたり累計セッション時間の比較 | P0 |
| Sessions per User | 同じユーザーがより頻繁に再進入するかを確認 | 適用前後のユーザーあたりセッション数の比較 | P0 |
| 7-Day Churn | 短期離脱率が低くなるかを確認 | 適用前後の7日離脱率の比較 | P1 |
| Action Menu Click | FFV 内の探索行動が増えるかを確認 | Action Menu click count / exposed user の比較 | P1 |
| Close / Cancel Click | UI 変更で終了行動が増えないかを確認 | Close または Cancel click count の比較 | Guardrail |
| CS / VOC | パイロット UI 関連の否定的問い合わせが増えないかを確認 | パイロット期間中の問い合わせ有無の確認 | Guardrail |

## Data Conditions

| 項目 | 現在の状態 | 確認が必要なこと |
| --- | --- | --- |
| Target CP | `TBD` | Nakamura-san 側の対象 CP 確定が必要 |
| Real LIFF 情報 | `TBD` | `LIFF ID`、`LIFF Name`、`LIFF URL` の受信が必要 |
| BETA LIFF 情報 | `TBD` | BETA 環境構築のための情報受信が必要 |
| 適用日 | `2026-07-20` | JP FFV パイロットテスト開始日基準 |
| 分析期間 | `2026-08-03 ~ 2026-08-14 (2週)` | 固定スケジュール基準で効果分析を実施 |
| ログテーブル | `TBD` | セッション、ユーザー、Action Menu、Close/Cancel ログの場所の確認が必要 |
| 外部要因 | `TBD` | campaign、機能 release、障害の有無の確認が必要 |

## Expected Output

| 成果物 | 内容 | 時点 |
| --- | --- | --- |
| Analysis Setup Note | 対象 CP、適用日、比較期間、KPI 定義の固定 | `2026-07-13` 以前 |
| 1-week QA / Early Check | BETA QA 結果と Real 適用直後の guardrail 確認 | `2026-07-13 ~ 2026-07-17` |
| 2-week Effect Analysis | 主要 KPI の前後比較と解釈の整理 | `2026-08-03 ~ 2026-08-14` |
| Developer Site Update Recommendation | FFV 公式許可の可否と条件の整理 | 効果分析完了後 |

## Open Questions

| # | 質問 | Owner / Next Action |
| --- | --- | --- |
| 1 | JP pilot 対象 CP はどのサービスか | Nakamura-san 側の候補確定を待機 |
| 2 | 対象 CP の Real/BETA LIFF 情報は何か | CP 情報受信後に소정님が BETA 環境を構築 |
| 3 | 適用前後の比較期間を正確にどう設定するか | Real 反映日確定後に分析期間を更新 |
| 4 | campaign や機能 release のような外部要因はあるか | CP / JP business 側の確認が必要 |
| 5 | Action Menu、Close/Cancel、セッションログをどのテーブルで確認するか | DA またはデータ担当者との確認が必要 |

## Next Action

1. JP ゲームカテゴリ pilot 対象 CP の確定有無の確認
2. 対象 CP の Real/BETA `LIFF ID`、`LIFF Name`、`LIFF URL` の受信
3. BETA 環境構築後 `2026-07-13 ~ 2026-07-17` に QA を実施
4. `2026-07-20 ~ 2026-08-07` JP FFV パイロットテストを実施
5. 分析可能なログとテーブルの確認
6. `2026-08-03 ~ 2026-08-14` 期間の効果分析を実施

## Related References

- Source Project: [spec_status.md](</Users/user/aiwork/md/2026/DONE/Support for Full-Flex View in Game Category/spec_status.md>)
- TW Pilot KPI Analysis Wiki: `https://wiki.workers-hub.com/pages/viewpage.action?pageId=4306331710`
- JP Pilot Slack: `C08G6L1FFUJ / 1782109064.089829`
- Family Service FFV Guidance Slack: `C0761H8T62J / 1782100516.328609`
