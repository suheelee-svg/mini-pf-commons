<!-- auto-translated: 2026-07-16 -->
---
title: ポイントユーザー向け特典 MINI App 推薦
owner: Jean.sjkim
last_updated: 2026-07-16
status: PLAN
domain: PLATFORM
target: TBD
startDate: 2026-06-05
---

# ポイントユーザー向け特典 MINI App 推薦 Spec & Status

- Local alias: `Surface Reward-Based MINI Apps for Points Users`
- Year: `2026`
- PIC: `김소정`
- Document Category: `バックログ転換 / 企画初案 / 状態追跡`
- Target Reader: `企画 / UX / 開発 / データ分析 / CBD`
- Primary Source: [SoJeong mirror project doc](/Users/user/mini-pm-docs/sojeong/projects/surface-reward-based-mini-apps-for-points-users.md)
- Supplemental Source: [Surface Reward-Based MINI Apps (AI ポイ活 Agent)](/Users/user/mini-pm-docs/bokyung/projects/tbd-surface-reward-based-mini-apps.md)
- Source Updated At: `2026-07-15 ローカル文書 / チーム scrum / 補完 concept 再確認`

## 一目でわかる

| 項目 | 内容 |
| --- | --- |
| 状態 | `PLAN` |
| ターゲットバージョン | `TBD` |
| 現在のステージ | `企画中`、`対象ユーザー / 露出位置 / データソース確定必要` |
| 期待効果 | `+25K~50K DAU` |
| 核心仮説 | 特典を探しているポイントユーザーに報酬型 MINI App を明確に推薦すると、MINI App の再訪問と実行を増やせる |
| 最新補完点 | 単純な推薦エリアだけでなく `AI ポイ活 Agent / 今日のプラン / LIFF アプリ` 方式も検討候補として追加 |
| 次のアクション | ポイントユーザー定義、特典アプリ候補群、露出位置、データソース、KPI 算出基準の確定 |

## 現在の要約

- この企画は、ポイントや特典に関心がある JP ユーザーが特典型 MINI App をより簡単に見つけられるようにするための案件だ。
- 現在の scrum 基準では `企画中` であり、最近の週には大きな更新はなかった。
- 残っている核心判断は `誰に`、`どこに`、`どんな特典情報を`、`どんなデータで` 見せるかを確定することだ。
- 補完 concept として、MINI Tab 推薦エリアのほか、LIFF アプリで今日実行する特典アプリを順番に案内する `今日のプラン` 方式が確認された。

## 背景

- プロモーション、ポイ活、ミッション型ゲームのように特典を探しているユーザーがいるが、現在の MINI App 探索構造では関連アプリをすぐに見つけにくい。
- 特典に敏感な JP ユーザーは約 50 万人と推定されるが、ポイントユーザーと MINI App ユーザーの交差は約 18% と低い水準で言及されている。
- CBD は ポイ活ゲーム特集を Featured MINI で手動キュレーションしている。このフローは特典型アプリの需要がある根拠であり、自動化や個人化の余地があるシグナルだ。

## 問題

### 1. 特典型 MINI App を見つけにくい

- ユーザーがポイント、ミッション、クーポン、キャンペーン特典を探していても、MINI Tab 内で関連 MINI App をすぐに見つけにくい。
- 一般の推薦リストでは、特典型アプリのクリック理由が他のアプリと十分に区別されない。

### 2. 行動を始める理由が弱い

- `N 個の報酬待ち`、`今日もらえるポイント` のようにすぐに押してみる理由を与える情報が不足している。
- 特典を確認したり完了したりしたいユーザーに、明確なクリックトリガーを作れていない。

### 3. ポイントユーザーと MINI App の利用フローが弱くつながっている

- ポイント・特典に関心があるユーザープールは大きいが、このユーザーが MINI App の利用に移行する構造が弱い。
- 特典型 MINI App を別の推薦単位やプラン単位にまとめないと、DAU と Session を引き上げる可能性が低い。

## 目標

- ポイント・特典に関心があるユーザーに報酬型 MINI App をより明確に露出
- 特典ベースのクリック理由を作り、MINI App の実行と再訪問を増加
- 特典型 MINI App 候補を運営または自動推薦単位にまとめ、探索フローを短縮
- できれば 1 回の進入で複数のアプリを順番に実行する session chaining 構造まで検討

## 提案方向

### 1. MINI Tab 内ポイ活推薦エリア

| 項目 | 方向 |
| --- | --- |
| 露出対象 | ポイント・特典を探す傾向があるユーザー |
| 露出コンテンツ | ポイ活、ミッション型、活動報酬型 MINI App |
| 画面コンテキスト | MINI Tab 推薦または探索面の候補 |
| 目的 | 特典目的のユーザーを関連 MINI App に素早くつなぐ |

### 2. 報酬状態ベースのバッジ・文言

| 候補表現 | 目的 |
| --- | --- |
| `N 個の報酬待ち` | 即座に確認する理由を提供 |
| `今日もらえるポイント` | 日単位の行動誘導 |
| `ミッション進行中` | 再訪問と完了行動の誘導 |
| `特典アプリ推薦` | エリアの性格を明確化 |

### 3. AI ポイ活 Agent / 今日のプラン

| 項目 | 方向 |
| --- | --- |
| Concept | AI が今日実行する特典アプリ 3 個を順番に提案 |
| Entry | MINI Tab の AI Agent カードまたは特典推薦進入点 |
| Experience | LIFF アプリでプランを確認後、各 Step を押して MINI App を実行 |
| MVP | AI なしでルールベースに特典アプリ 3 個をキュレーション可能 |
| 拡張 | 訪問履歴、完了率、LINE Point 連携後に個人化と re-engagement を検討 |

## 実装方式の検討

| 方式 | 長所 | 限界 | 現在の判断 |
| --- | --- | --- | --- |
| MINI Tab モジュール | 開発範囲が相対的に小さく、探索面にすぐ付けられる | 複数アプリを順番に実行するフローと進行率管理が弱い | 1 次露出エリア候補 |
| 別途 LIFF アプリ | 今日のプラン、進行率、個人化文言、session chaining を作りやすい | 新規 LIFF と軽量 API、復帰検知方式の検討が必要 | KPI 貢献を大きく見るなら検討価値が高い |

## KPI 候補

| 区分 | 指標 | 目的 |
| --- | --- | --- |
| Primary | 特典推薦エリア CTR | 推薦エリアが実際のクリックトリガーとして機能しているか確認 |
| Primary | 特典型 MINI App 実行数 / Session | クリック後に MINI App の利用につながっているか確認 |
| Primary | プラン内 Step 完了数 | LIFF 方式適用時に複数アプリの連続実行が生まれているか確認 |
| Secondary | ポイントユーザー中の MINI App 実行転換率 | ポイントユーザーと MINI App ユーザーの交差拡大を確認 |
| Secondary | 推薦露出後の再訪問率 | 特典型アプリが繰り返し利用を生むか確認 |
| Guardrail | 一般推薦エリア CTR の変化 | 新規エリアが既存の推薦エリアを過度に侵食していないか確認 |

## 現在の確認ポイント

| 項目 | 現在の状態 | 確認が必要なこと |
| --- | --- | --- |
| 対象ユーザー | ポイント・特典を探す傾向があるユーザーと仮定 | セグメント定義、規模、最新データの確認 |
| 数値根拠 | 約 50 万人、交差 18% 言及 | 算出基準と最新性の確認 |
| 候補アプリ | ジョルジア、de懸賞シリーズ、ソリティア/ナンプレ等が言及 | 運営候補群と除外基準の整理 |
| データソース | 特典アプリリスト、報酬状態、訪問履歴候補 | LandPress、CBD 運営データ、MINI BE API の可否確認 |
| 露出位置 | MINI Tab 推薦・探索面の候補 | 既存の推薦エリアとの優先順位確定 |
| 実装方式 | モジュールまたは LIFF アプリ候補 | 復帰検知、進行状態の保存、API 範囲の検討 |
| 日程 | `TBD` | 26 年内のターゲットバージョンと開発・QA 日程確認 |

## 意思決定履歴

| 日付 | 内容 | 反映位置 |
| --- | --- | --- |
| `2026-06-05` | バックログから김소정担当プロジェクトへ転換 | 初期 `spec_status.md` 生成 |
| `2026-W24` | 対象ユーザー定義、推薦エリア露出位置、報酬バッジ・文言ポリシー、KPI 測定方式が必要項目として整理 | 確認ポイント / 次のアクション |
| `2026-W26~W27` | scrum 基準で更新なし。対象ユーザー、露出位置、データソースの確定が必要な状態を維持 | 一目でわかる / 現在の確認ポイント |
| `2026-07-15` | AI ポイ活 Agent / 今日のプラン / LIFF アプリ方式の補完 concept を確認 | 提案方向 / 実装方式の検討 |

## 次のアクション

| 優先度 | アクション | 目的 |
| --- | --- | --- |
| `P0` | ポイント・特典ユーザーのセグメントと規模の再確認 | ターゲット定義と期待効果の検証 |
| `P0` | 特典型 MINI App 候補群と運営基準の整理 | 推薦候補の管理方式の確定 |
| `P0` | MINI Tab 露出位置と既存推薦エリアの優先順位確認 | 実際の露出面の決定 |
| `P0` | 報酬状態、ミッション状態、訪問履歴のデータソース確認 | バッジ・文言と個人化の可能範囲の判断 |
| `P1` | LIFF アプリ方式の feasibility 確認 | 今日のプラン、進行率、session chaining の可能性を検討 |
| `P1` | KPI 測定方式とログ定義 | DAU / Session 貢献を測定する基準を整備 |

## Source of Truth / Sync Basis

| 区分 | リンク | この文書に反映した内容 |
| --- | --- | --- |
| Local spec | [現在の spec_status.md](/Users/user/aiwork/md/2026/Surface%20Reward-Based%20MINI%20Apps%20for%20Points%20Users/spec_status.md) | 김소정担当の状態追跡基準 |
| SoJeong mirror | [surface-reward-based-mini-apps-for-points-users.md](/Users/user/mini-pm-docs/sojeong/projects/surface-reward-based-mini-apps-for-points-users.md) | 初期の問題・仮説・期待効果の基準 |
| Supplemental concept | [tbd-surface-reward-based-mini-apps.md](/Users/user/mini-pm-docs/bokyung/projects/tbd-surface-reward-based-mini-apps.md) | AI ポイ活 Agent、今日のプラン、LIFF 方式 |
| Team scrum | [2026-W24](/Users/user/mini-pm-docs/팀공통/scrum/2026-W24.md), [2026-W26](/Users/user/mini-pm-docs/팀공통/scrum/2026-W26.md), [2026-W27](/Users/user/mini-pm-docs/팀공통/scrum/2026-W27.md) | 企画中の状態と未確定項目 |
| Legacy backlog | `mini-pm-docs/팀공통/backlog/platform/surface-reward-based-mini-apps-for-points-users.md` | 現在ローカルでファイル未確認。過去の原本としてのみ記録 |

## Related Documents

| 文書 | 核心内容 | 反映位置 |
| --- | --- | --- |
| [FY26 MINI App - CBD Project (WIP)](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4172955661) | CBD FY26 戦略、MINI Tab 推薦・コンテンツのコンテキスト | 背景 / 提案方向 |
| [FY2026 1H MINI PF × CBD Sync MTG](https://wiki.workers-hub.com/pages/viewpage.action?pageId=3970196290) | MINI PF と CBD の session 目標、ポイント・ゲームカテゴリの可能性 | 背景 / KPI 候補 |
| [5/28公開 Featured MINI 企画 / ポイ活ゲーム特集](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4022257971) | ポイ活ゲーム特集と候補アプリリスト | 候補アプリ / Related context |

## Communication Channels

| チャンネル / リンク | 核心内容 | 結論 / 未定 | 反映位置 |
| --- | --- | --- | --- |
| 専用 Slack thread 未確認 | 現在確認している基準ではこのプロジェクト専用の Slack thread が別途まとめられていない | Slack thread ができたらリンクだけ残さず、どんな議論だったか 1 行要約が必要 | メモ |
| Team scrum notes | W24~W27 scrum でプロジェクトの状態と未確定項目を管理 | 対象ユーザー、露出位置、データソースの確定が必要 | 一目でわかる / 次のアクション |

## メモ

- この文書はまだ正式な PRD ではなく、`企画初案 + 状態追跡` 基準文書だ。
- 現在は `推薦エリア` と `今日のプラン LIFF` をどちらも候補として置く。どちらかを確定するには KPI 貢献構造と開発範囲を一緒に比較する必要がある。
- 報酬・ポイント表現は実際の LINE Point ポリシーと連携する可能性があるため、CBD ポリシーの確認前は確定文言として使わない。
