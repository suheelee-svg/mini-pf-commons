<!-- auto-translated: 2026-07-16 -->
---
title: LINE MINI PF - インクリメンタルコンセントにおける OA 友だち追加改善
owner: Jean.sjkim
last_updated: 2026-07-16
status: DESIGN
domain: UX
target: TBD
startDate: 2026-06-05
---

# LINE MINI PF - インクリメンタルコンセントにおける OA 友だち追加改善 Spec & Status

- Local alias: `LINE MINI PF - インクリメンタルコンセントにおける OA 友だち追加改善`
- Year: `2026`
- PIC: `김소정`
- Document Category: `企画仕様 / 状態追跡 / 意思決定背景保管文書`
- Target Reader: `企画 / UX / 開発 / PIA / CBD / 意思決定者`
- Primary Source: [LINE MINI PF - OA Friend Add Improvement for Incremental Consent](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4275667493) (`pageId=4275667493`, `v27`)
- Source Updated At: `2026-07-16 基準 Project Wiki v27、ユーザーリサーチ結果、2026-07-15 Confluence 会議録とともに反映`
- スキル実行日: `260716`

## スキル実行時更新1行要約

- Incremental Consent の問題を `友だち追加自体の拒否` よりも `必須ステップとして認識されない構造` として再確認し、2026-07-15 ユーザーリサーチと会議インサイトまで反映して問題・ソリューションマッチングの根拠を補強した状態

## 一目でわかる

| 項目 | 内容 |
| --- | --- |
| 企画書状態 | `BluePLAN` |
| プロジェクト状態 | `DESIGN` |
| ターゲットバージョン | `TBD` |
| 現在の確認ポイント | Simple Consent 自体の効果は確認されたが、Incremental Consent 区間の OA 友だち追加率低下は引き続き別途改善が必要 |
| 核心問題 | Half modal がサービス利用前の必須権限ステップよりも、閉じてよい案内ポップアップとして認識される問題 |
| 核心解決方向 | 呼び出し速度補正、呼び出しタイミング整理、情報構造再配置、友だち追加 Benefit 伝達方式整理、拒否後共通 UX 定義 |
| 今回の更新ポイント | ユーザーリサーチ結果要約追加、企画の問題・ソリューションとのマッチング表追加、2026-07-15 会議意思決定反映、`spec_status` 参照型構造にリタッチ |

## 文書の目的

- Incremental Consent 改善案の最新問題定義、仮説、仕様、未確定事項を一つの文書で再確認するための基準文書
- Wiki、リサーチ、会議録、Slack データメモが食い違う際に何を現在の解釈基準とすべきかを残す文書

## この文書で直接答えられる質問

- 現在このプロジェクトが解決しようとしている核心問題が `友だち追加拒否` なのか `必須ステップの認識失敗` なのかについての質問
- ユーザーリサーチ結果が現在の企画の問題定義と実際にどれほど合致しているかについての質問
- 現在のソリューション3軸がどういう根拠で維持されているかについての質問
- まだ確定していないバージョン、ポリシー、A/B テスト条件が何かについての質問

## 適用範囲 / 非対象

| 区分 | 内容 |
| --- | --- |
| 適用範囲 | Simple Consent 後に追加権限同意が必要な `Incremental Consent` 画面 UX |
| 適用範囲 | 呼び出し速度、呼び出しタイミング、終了フロー、情報構造、OA 友だち追加 Benefit 伝達方式 |
| 適用範囲 | JP 基準優先検討、その後他国への拡張可能性検討 |
| 非対象 | Simple Consent 全体構造自体をこの文書で新たに再設計する作業 |
| 非対象 | 実際の MINI App 別特典 DB 構築と運用体系の構築 |
| 後続範囲 | 無料特典情報表示、国別拡張、プラットフォーム強制標準化範囲確定 |

## 状態現況

- Project Wiki `v27` 基準 Problem、Goal、KPI、Proposed Solution は整理完了状態
- 2026-07-15 会議でユーザーリサーチ結果と現在の企画方向が概ね合致しているという内部整合完了状態
- ただし `ターゲットバージョン`、`Platform 共通制御可能範囲`、`PIA / UXLT / アクセシビリティ`、`A/B テスト詳細条件` は引き続き未確定状態
- `無料特典情報表示` は今回範囲では開発負担が大きいため優先除外し T2 候補としてのみ管理する状態

## Project Overview

| 項目 | 内容 |
| --- | --- |
| Overview | 包括同意後 half modal で表示される Incremental Consent 画面がマーケティング性ポップアップとして認識され、ユーザーが最終同意と OA 友だち追加まで至らない問題を減らすための UX 改善案 |
| Background | 包括同意は個別同意手続き削減の効果が確認されたが、Incremental Consent 区間では OA 友だち追加転換損失が残っている状態 |
| Problem | ユーザーがこの画面を `サービス利用のために進行すべきステップ` よりも `閉じてもよい中間ポップアップ` として受け取る構造 |
| Goal | 追加権限同意画面をサービス利用前の必須ステップとして認識させ、権限リクエスト目的と OA 友だち追加 Benefit を分離してより明確に伝達すること |
| Proposed Solution | `呼び出し速度改善`、`呼び出しタイミングおよび終了 Flow 整理`、`情報構造と UI hierarchy 改善` の 3 軸を維持 |
| Expected Result | OA 友だち追加率回復、追加権限同意率の維持または改善、Simple Consent ON 拡大の説得力確保 |

## 背景

### Problem: KPI

Simple Consent は全体権限同意表示負担を減らしたが、Incremental Consent が実際に表示される区間では OA 友だち追加転換損失が残っている。

| 問題 | 核心文 | Description |
| --- | --- | --- |
| **Simple Consent 拡散障壁発見** | 包括同意は個別同意手続きを減らしたが、Incremental Consent 区間の転換品質は別途改善が必要 | 包括同意完了ユーザーの `83%` は初回表示で、`92%` は 2 回目以内に同意を完了。包括同意ユーザーの `15~25%` は 30 日以内に個別同意なしに新規チャンネルを利用し、ユーザー 1 人あたり平均 `0.2~0.6` 個の個別同意手続きが省略された |
| **OA 友だち追加率低下** | 簡略化権限同意適用後に友だち追加率が Full Screen 対比約 `15%p` 低下 | PermissionConsent Full Screen 約 `40%`、IncrementalConsent Half Modal 約 `24~25%`。主要 CP Garden Match 基準 現在 `14%`、目標 `19%` |

#### Data Reference: 友だち追加率

| 基準 | 友だち追加率 |
| --- | --- |
| PermissionConsent (Full Screen) | View -> Add Friend 約 `40%` |
| IncrementalConsent (Half Modal) | View -> Add Friend 約 `24~25%` |

### Problem: UX

Incremental Consent 画面は権限確認ステップとして設計されたが、現在の構造ではユーザーがサービス利用ステップよりイベント・プロモーション性情報伝達画面と誤認する可能性がある。

| 問題軸 | Description |
| --- | --- |
| **呼び出しタイミング分散** | CP 実装によって追加権限同意画面の表示タイミングが異なり、ユーザーがいつなぜ権限リクエストが表示されるか学習しにくい構造 |
| **コンテンツ読み込み遅延** | 画面目的を読む前に half modal UI と閉じる Path が先に認識され、マーケティング性ポップアップとして閉じられやすい構造 |
| **Half modal 形式自体の誤認可能性** | Full Screen 権限同意と異なり half modal は LINE 内で軽く閉じる案内性ポップアップ体験が累積された形式 |
| **権限同意と友だち追加メッセージ混在** | 権限リクエスト目的よりも OA 友だち追加が先に読まれると、サービス利用のためのステップよりも選択型マーケティング画面として見える可能性がある構造 |

### ユーザーリサーチ結果要約

2026-07-07 から 2026-07-10 まで 127 名を対象に実施した `Research Results - MINI App Consent Flow` 基準の核心は `文言の理解度不足` よりも `目的と必要性の納得不足` だ。

| 項目 | 結果 | 解釈 |
| --- | --- | --- |
| 全般満足度 | Top2 `87.4%` | プロトタイプ基準 全般反応は肯定的 |
| 実際の利用意向 | Top2 `86.6%` | MINI App 使用意向自体が低い状態ではない |
| 情報理解度 | Top2 `90.6%` | 文言が難しすぎて失敗した画面ではない |
| 負担ポイント 1 | `友だち追加が必須のように感じられて負担` `28.3%` | 友だち追加の位置と表現方式が心理的プレッシャーとして読まれる可能性がある状態 |
| 負担ポイント 2 | `友だち追加の特典や理由が理解しにくい` `25.0%` | 特典伝達方式と目的説明の不足状態 |
| 負担ポイント 3 | `望まない権限まで要求されているように感じて不快` `20.0%` | リクエスト権限と利用目的説明の不足状態 |
| 負担ポイント 4 | `必ずすべきステップなのか不明確` `20.0%` | 必須ステップ認識失敗仮説と直接連結した状態 |
| 離脱衝動タイミング | `権限同意画面が初めて表示されたとき` `17.3%` | 最初の画面認識と初期表示構造が核心の状態 |
| View 選好 | Full view `63.8%`、Half modal `23.6%` | Half modal より Full view が `信頼感` と `明確性` で優勢な状態 |
| 改善要求 | `権限・個人情報利用目的の明確化` `40.7%`、`一目でわかる簡潔な画面・文言` `39.0%`、`安心感を与える保護・安定性告知` `25.4%` | 情報量よりも情報構造と伝達方式がより重要な状態 |

### ユーザーリサーチと企画のマッチング

| リサーチ / 会議インサイト | 現在の企画反映ポイント | 意味 |
| --- | --- | --- |
| `このプロセスが必ずすべきステップなのか不明確` | `Problem 1`、`Goal`、`Solution 1`、`Solution 2` | 核心問題を `必須ステップ認識失敗` として捉えた方向と直接一致 |
| `権限同意画面が初めて表示されたとき` 離脱衝動最大 | `Problem: UX`、`Solution 1` | 初回表示の瞬間に目的を先に見せる必要があるという仮説を支持 |
| `友だち追加が必須のように感じる`、`特典・理由の理解が難しい` | `Problem 3`、`Solution 3` | 友だち追加自体よりもメッセージ構造と Benefit 説明不足の問題を支持 |
| Full view の方がより `信頼できる`、`理由が明確` | `Problem 1`、`Problem 3`、`Solution 3` | Half modal の信頼感の限界を補完する UI hierarchy 調整の必要性を支持 |
| QR 進入中の突然のポップアップ表示への拒否感 | `Problem 2`、`Solution 2` | サービス利用文脈に合った呼び出しタイミング整理の必要性を支持 |
| プロトタイプ満足度は高いが実際の同意率との差異可能性が存在 | `Solution 1`、`ABT`、`意思決定履歴` | 実際の環境での読み込み遅延と文脈の差異を別途検証すべきという意味 |
| 無料特典情報表示はアイデアとして有効だが開発負担が大きい | `Solution 3-7`、`未確定事項`、`意思決定履歴` | 今回の MVP 範囲より後続実験候補として扱う解釈が適切な状態 |

### 開発構造 / 現在確認した内容

権限同意フローは一つの共通レイヤーですべて制御される構造ではない。このためコンテンツ呼び出し、表示タイミング、拒否後の処理方式がそれぞれ異なるレイヤーに分かれている。

| 項目 | 現在確認した内容 | 意味 |
| --- | --- | --- |
| 権限同意必要性判断 | `LIFF JS SDK` が管理 | どのユーザーに追加権限同意が必要かは SDK の判断に近い構造 |
| 権限同意画面の表示タイミング | `CP web app contents` が制御 | サービス利用前ではなく CP の実装フローによって異なる可能性がある構造 |
| 同意結果の伝達 | `SubWindow` を通じて `LIFF JS SDK` が管理 | 結果伝達は共通構造だが、ユーザーが接する文脈は分離された構造 |
| 同意拒否後の処理 | 現在共通ポリシーなし | 終了、エラー案内、再試行案内が CP 別に異なる可能性がある構造 |
| コンテンツ表示速度 | WebView / SubWindow / spinner / FE-Server form POST 構造の影響 | ユーザーが権限説明よりも閉じられる UI を先に認識する可能性がある構造 |

## 問題点

### 1. 必須ステップとして認識されない最初の画面構造

- Half modal 形式と初期読み込み構造のため、ユーザーがこの画面を `サービス利用に必要なステップ` よりも `中間案内ポップアップ` として受け取る問題
- 実際のリサーチでも `必ずすべきステップなのか不明確` 回答と `最初の画面表示時の離脱衝動` が同時に確認された状態

### 2. サービス利用文脈に合わない呼び出しタイミング

- 権限リクエストのタイミングがサービスによって異なり、ユーザーがいつなぜ権限をリクエストされるか予測しにくい問題
- 会議でも QR ベースの進入中に突然表示されるポップアップが拒否感を生むという現場インサイトが確認された状態

### 3. 権限同意目的と友だち追加 Benefit が混在して読まれる情報構造

- ユーザーが `なぜこの権限が必要か` よりも `なぜ友だち追加をすべきか` を先に考えることになる問題
- リサーチ上、友だち追加の負担は高かったが、核心は `友だち追加の目的と特典が理解しにくい` に近い状態

## 目標

- 追加権限同意画面を `サービス利用前に進行すべきステップ` としてより明確に認識させること
- 権限リクエストの理由と個人情報利用目的を先に理解させ、OA 友だち追加 Benefit は別途の選択価値として読ませること
- 実際の環境での遅延と文脈の問題を反映して、プロトタイプ満足度と実サービス転換の差を縮めること

## KPI / Expected Impact

| 指標 | 仮説 / 目標 | 基準値 / 備考 |
| --- | --- | --- |
| `Primary KPI` OA 友だち追加率 | 呼び出しタイミング、UI 構造、Benefit 伝達方式改善時に OA 友だち追加率上昇仮説 | Full Screen 約 `40%`、Half Modal 約 `24~25%` |
| `Secondary KPI` 権限同意率 | 初期離脱減少と目的伝達強化時に追加権限同意率上昇仮説 | IncrementalConsent 約 `49.41%` |
| `Secondary KPI` 同意率 x 友だち追加率 | 同意率を維持または改善しながら友だち追加率上昇時に全体転換改善仮説 | 基準データ追加確認が必要 |
| `Business KPI` Simple Consent ON 拡大 | 転換品質改善時に CP 説得力上昇仮説 | 2026-06-21 基準 ON 比率約 `19%` |
| `Business KPI` 主要 CP OA 友だち追加率 | Garden Match 基準 `14% -> 19%` 回復仮説 | `+5%p` 目標 |

## 仕様

### Solution 1: コンテンツ呼び出し速度向上

#### Spec Summary

追加権限同意画面はコンテンツが完成される前に half modal UI と閉じる Path が先に認識されると、ユーザーが画面の目的を確認する前に離脱する可能性がある。

したがってコンテンツ表示速度自体を減らすと同時に、遅延が発生してもまず権限同意目的を先に伝える構造が必要だ。

| Feature | As-Is | To-Be |
| --- | --- | --- |
| **追加権限同意コンテンツ表示遅延の最小化** | WebView ベースのレンダリング、spinner 経由、権限情報照会、ネットワークおよびサーバー応答、初期データ未確定など複合要因により体感遅延が発生 | 制御可能な領域中心に遅延を緩和し、初期データ確定前でも `権限確認ステップ` であることを先に伝える First View を提供 |

#### Detailed Spec

| No | Spec | Description | 確認が必要 |
| --- | --- | --- | --- |
| **1-1** | **初期読み込み区間での画面目的の先行表示** | 権限同意目的を title または loading 文言で先に伝達 | 初期レンダリング時に表示可能な共通文言の範囲、PIA 文言 |
| **1-2** | **Spinner 基本表示の最小化** | 常時表示する方式ではなく一定時間以上の遅延時に限定的に表示 | 遅延基準時間、FE 実装可否 |
| **1-3** | **Spinner 区間での権限同意文脈の維持** | spinner 状態でもイベントポップアップと誤認しないよう title または案内文言を維持 | title 表示可否、アクセシビリティ |
| **1-4** | **FE-Server 情報照会プロセスの最適化検討** | form POST、API 呼び出し、ページ遷移構造を再検討 | FE 単一ページレンダリング可否、API 統合可否 |
| **1-5** | **初期データ未確定状態の処理** | 目的案内エリアと実際の権限情報エリアを分離 | データ確定前に表示可能な UI の範囲 |
| **1-6** | **閉じる Path の先行認識の緩和** | コンテンツ表示前に閉じるボタンだけが先に見えないよう構造を検討 | 26.11.0 以降の close button ポリシー、UXLT |
| **1-7** | **測定基準の定義** | `SubWindow View`、`Display`、`Display 未到達`、`time to Display`、`Close` 系イベントを分離 | ログ定義、ダッシュボード反映 |

### Solution 2: 追加権限同意呼び出しタイミング & 終了 Flow

#### Spec Summary

追加権限同意画面の表示タイミングが CP 実装によって異なると、ユーザーはこの画面がいつなぜ表示されるか学習しにくい。

したがって Platform 観点で呼び出し時点を整理し、閉じるまたは拒否後の処理フローも共通 UX で整理する。

| Feature | As-Is | To-Be |
| --- | --- | --- |
| **権限取得呼び出し時点のポリシー** | MINI App 実行直後、メイン画面、コンテンツ利用中など サービスごとに時点が異なる | MINI App 進入後のサービス利用前に共通的に表示する方向を優先検討 |
| **権限取得再確認後の共通終了 UX** | 拒否後の共通ポリシーなし | 閉じる -> 再確認 -> 最終拒否 -> 終了または制限 -> 再進入時再表示 Flow を検討 |

#### Detailed Spec

| No | Spec | Description | 確認が必要 |
| --- | --- | --- | --- |
| **2-1** | **Platform 共通呼び出し時点の定義** | 追加権限同意が必要なユーザーは MINI App 進入後のサービス利用前に Incremental Consent と出会うよう誘導 | Platform 共通制御可能範囲、SDK / FE / Native の役割 |
| **2-2** | **包括同意完了ユーザー Flow** | 包括同意完了ユーザーはサービス利用前に Incremental Consent 表示後に利用を進行 | 追加権限必要有無の判断時点 |
| **2-3** | **包括同意未完了ユーザー Flow** | 包括同意後に Incremental Consent を続けて表示 | 連続同意 UX の疲労度、文言の区別 |
| **2-4** | **CP 任意呼び出しタイミングの縮小** | CP 任意呼び出し構造を減らし、推奨時点と例外条件のガイドを提供 | 既存 CP への影響範囲 |
| **2-5** | **閉じる時の再確認ポップアップの提供** | サービス利用に必要なステップであることを伝え、続行または終了を再確認 | 再確認ポップアップ文言、アクセシビリティ |
| **2-6** | **最終拒否後の終了 Flow** | 最終拒否時に終了または利用制限状態に移行 | 終了方式、CP 例外処理 |
| **2-7** | **再進入時の再表示ポリシー** | 同意なしに終了後の再進入時に再表示 | 再表示回数、session 基準 |
| **2-8** | **拒否 / 閉じる / 離脱イベントの区別** | 明示的拒否と初期離脱を区別して測定 | ログ分離基準 |

### Solution 3: 追加権限同意 UI 画面改善

#### Spec Summary

現在の Incremental Consent 画面は権限同意と OA 友だち追加 Benefit が一画面に混在しており、ユーザーが画面の目的をマーケティング性選択画面として理解する可能性がある。

したがって権限同意目的を先に伝え、OA 友だち追加 Benefit は選択理由を説明する情報として分離する。

| Feature | Description | 確認が必要 |
| --- | --- | --- |
| **Half Modal 高さの拡大** | イベント・プロモーションポップアップではなく、サービス利用用の 2-depth 画面として見えるよう情報エリアを確保 | デザイン / UXLT / Accessibility |
| **権限同意目的の優先表示** | title と最初の description で `サービス利用に必要な権限確認` であることを先に伝達 | PIA 文言、翻訳、アクセシビリティ |
| **権限同意と OA 友だち追加 Benefit の分離** | 必須手続きと選択価値のメッセージ目的を分離 | UI hierarchy、XLT |
| **友だち追加文言の変更** | 友だち追加行為よりもユーザーが受ける特典と理由を先に説明 | 実際の特典運用可否 |
| **友だち追加ボタン UI の最小化** | アクション自体の過剰な注目度を減らし Benefit 中心に再配置 | default on ポリシー、PIA |
| **友だち追加解除時の特典案内ポップアップ** | 特典を知らずに解除しないよう 1 回の補足説明を提供 | 過度な誘導表現の防止 |
| **無料特典情報表示** | T2 候補としてのみ維持、MVP 範囲では優先除外 | 特典 DB、運用体系、Abuse / PIA |

#### UI Information Priority

| 優先順位 | 情報 | 目的 |
| --- | --- | --- |
| **1** | 権限同意目的 | この画面を必須権限確認ステップとして認識 |
| **2** | リクエスト権限と必要な理由 | なぜこの権限が必要かを理解 |
| **3** | OA 友だち追加 Benefit | 友だち追加選択時にどのような価値があるかを理解 |
| **4** | 同意 / 続行 CTA | 次のアクションを明確化 |
| **5** | 閉じる / 拒否関連の案内 | 離脱時に制限または特典未受信の可能性を理解 |

## 影響範囲 / 依存関係

| 項目 | 内容 |
| --- | --- |
| Client Surface | MINI App 実行後の Incremental Consent SubWindow / half modal |
| 実装レイヤー | LIFF JS SDK、CP web app、SubWindow、Login Web FE、Native |
| Server / API | 権限情報照会、初期データ確定、応答速度 |
| Review Dependency | PIA、UXLT、Accessibility、翻訳、デザイン |
| 運用 Dependency | CP 別実装の差異、特典運用可否、ログ定義、A/B テスト運用 |

## サポート範囲 / ロールアウト条件

| 区分 | 項目 | 現在の基準 |
| --- | --- | --- |
| Region | JP | 優先検討対象 |
| Region | TW / TH | 今後の包括同意拡張時に同一 UX の適用を希望、現在確定前 |
| Device | Android SP / iOS SP | 詳細サポート範囲の確認が必要 |
| Device | iPad / Secondary login / DT | 確認が必要 |
| Service Type | Verified MINI App (3rd party) | 優先検討対象 |
| Service Type | Unverified MINI App / Family Service / Other 3rd Party LIFF | DEV CHECK |
| LIFF Type | Full-Flex / Full / Tall / Compact | 確認が必要 |
| UI Mode | Dark mode / Landscape / Liquid Glass / Theme / Accessibility | 確認が必要 |
| Rollout | Control / T1 / T2 A/B テスト | ESC、期間、対象、サンプル、success criteria 未定 |

## 現在の確認ポイント

| 項目 | 現在の解釈 | 意味 |
| --- | --- | --- |
| ユーザーリサーチの結論 | `文言が難しいから` よりも `目的と必要性の納得不足` がより大きな問題 | メッセージ構造と最初の画面認識が核心 |
| プロトタイプ満足度 | 高く出たが実際の環境との差異の可能性が存在 | 読み込み遅延と実際の使用文脈の検証が必要 |
| View 選好 | Full view の信頼度が優勢 | Half modal 維持時に信頼感の補完が必要 |
| 呼び出しタイミング | サービス利用直前または途中の表示が拒否感の要因 | 共通時点ガイドまたは Platform 制御の検討が必要 |
| 特典情報 | アイデアは有効だが MVP 範囲ではない | 後続実験項目として管理が必要 |

## 現在の基準で把握すべき未確定事項

| 項目 | 現在の状態 | 確認主体 / 次のアクション |
| --- | --- | --- |
| target version | `TBD` | 開発 feasibility と優先順位確認後に確定 |
| Platform 共通呼び出し可能範囲 | 未確定 | SDK / FE / Native の役割を再確認 |
| Spinner ポリシー | 維持するが限定的表示の方向 | 遅延基準時間、title 文言の確定 |
| close / 拒否後のポリシー | 方向のみ存在 | 終了方式、再表示条件、CP 例外を確定 |
| Half modal の高さと hierarchy | 方向のみ存在 | MUX デザイン、UXLT、Accessibility の確認 |
| Benefit 文言 / ボタン構造 | 方向のみ存在 | PIA、翻訳、誇張表現の有無を確認 |
| 無料特典情報表示 | T2 候補 | 特典 DB と運用構造の確認後に別途判断 |
| ABT 設計 | C / T1 / T2 初案のみ存在 | ESC、対象、期間、sample、success criteria を確定 |

## 意思決定履歴

| 日付 | 根拠 | 決定内容 | 除外 / 限界 | 後続アクション |
| --- | --- | --- | --- | --- |
| 2026-07-15 | [LINE MINI PF - Incremental Consent_260715](https://wiki.workers-hub.com/display/CommunicationCompany/LINE+MINI+PF+-+Incremental+Consent_260715) | ユーザーリサーチと現在の企画方向が概ね合致しているという認識整合 | プロトタイプ満足度だけでは実サービス転換問題を説明しにくい限界 | 実際の環境基準 A/B テストの検討 |
| 2026-07-15 | 同じ会議録 | Full screen への原状回復よりも half modal 維持 + 情報構造補完の方向を優先 | Full view 選好が高いが既存構造と実装負担を考慮する必要がある | trust / clarity 補完型 UI の検討 |
| 2026-07-15 | 同じ会議録 | `無料特典情報表示` は今回のプロジェクト範囲では優先除外 | 特典 DB と運用体系の不在、開発負担が存在 | T2 候補または後続課題として管理 |
| 2026-07-15 | 同じ会議録 | 呼び出しタイミングの標準化は `完全強制` よりも `共通基準 + 推奨ポリシー` の可能性まで開いて検討 | すでに実装された CP 別構造の差異が存在 | 開発 feasibility 基準でスコープを再調整 |
| 2026-07-03 | [Project Wiki](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4275667493) `v27` | 問題を `OA 友だち追加 UI 問題` から `Incremental Consent の必須ステップ認識失敗` 中心に再整理 | ターゲットバージョンと詳細ポリシーは引き続き未定 | ローカル基準文書と下位企画メモの同期 |

## 仕様変更事項

| 日付 | 内容 | 反映範囲 |
| --- | --- | --- |
| 2026-07-16 | ユーザーリサーチ結果要約、企画とのマッチング表、2026-07-15 会議インサイトを反映 | `背景`、`問題点`、`意思決定履歴`、`未確定事項` |
| 2026-07-16 | 最新 `spec_status` 参照型構造にリタッチ | `文書の目的`、`質問`、`適用範囲`、`Source of Truth`、`Related Documents`、`Communication Channels` |
| 2026-07-03 | Project Wiki `v27` 基準 Problem / Goal / KPI / Solution の同期 | ローカル `spec_status` |
| 2026-06-29 | PLAN Jira Epic 生成の反映 | 状態追跡情報 |

## 次のアクション

| 優先順位 | アクション | 目的 | 備考 |
| --- | --- | --- | --- |
| `P1` | Platform 共通呼び出し可能範囲の確認 | 呼び出しタイミング標準化の実現可能範囲の確認 | SDK / FE / Native の役割確認が必要 |
| `P1` | UI hierarchy と文言案のデザイン検討 | 必須ステップ認識強化と信頼感補完 | Half modal 維持を前提に検討 |
| `P1` | Spinner / 読み込み区間の表示ポリシーを確定 | 初期離脱減少と目的の先行表示 | 遅延基準時間の定義が必要 |
| `P1` | A/B テスト詳細案を確定 | 実際の環境基準の効果検証 | C / T1 / T2 条件の具体化が必要 |
| `P2` | PIA / UXLT / アクセシビリティの検討 | 文言と構造のポリシー適合性の確認 | Benefit 文言、再確認ポップアップを含む |
| `P2` | 無料特典情報表示の feasibility を分離検討 | 後続実験候補の有無を確認 | MVP 範囲外で管理 |

## Source of Truth / Sync Basis

| 項目 | 優先基準 | 補助基準 |
| --- | --- | --- |
| 問題定義 / Goal / Solution 基本仕様 | [Project Wiki `v27`](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4275667493) | ローカル planning メモ |
| ユーザー認識と画面解釈の根拠 | [Research Results - MINI App Consent Flow](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4448683162) | [LINE MINI PF - Incremental Consent_260715](https://wiki.workers-hub.com/display/CommunicationCompany/LINE+MINI+PF+-+Incremental+Consent_260715) |
| 会議後のスコープ調整と優先順位判断 | [LINE MINI PF - Incremental Consent_260715](https://wiki.workers-hub.com/display/CommunicationCompany/LINE+MINI+PF+-+Incremental+Consent_260715) | ローカル `spec_status.md` |
| 現在のローカル解釈基準 | この `spec_status.md` | 関連 planning 文書 |
| 状態 / 代表 status 追跡 | この文書の冒頭 YAML | [ongoing.md](/Users/user/aiwork/md/me/ongoing.md) |

## Related Documents

| Type | Document | Role | Latest Basis |
| --- | --- | --- | --- |
| Primary Wiki | [LINE MINI PF - OA Friend Add Improvement for Incremental Consent](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4275667493) | 問題定義、Goal、KPI、Solution の基準文書 | `v27` |
| Research | [Research Results - MINI App Consent Flow](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4448683162) | ユーザー認識、負担ポイント、View 選好の根拠 | `v38` |
| Meeting Note | [LINE MINI PF - Incremental Consent_260715](https://wiki.workers-hub.com/display/CommunicationCompany/LINE+MINI+PF+-+Incremental+Consent_260715) | リサーチ共有後の内部整合、スコープ調整、後続アクションの根拠 | 2026-07-15 |
| Raw Note | [2026-07-15 Google Docs 会議メモ](https://docs.google.com/document/d/1jp_fdulET4tf6R6_WOE5ggwHAZfJzGpkZiy93NB1V8M/edit?tab=t.71073ils9dv6) | Confluence 会議録作成に使用した元メモ | 2026-07-15 |
| Related Wiki | [アクセス許可画面の改修](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4211309448) | 追加権限同意に関する先行仕様 | `v5` |

## Communication Channels

| Channel / Thread | Discussion Summary | Current Conclusion | Reflected Section |
| --- | --- | --- | --- |
| [Slack thread 1](https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1781771439423059?thread_ts=1780991833.486529&cid=C08G6L1FFUJ) | PermissionConsent Full Screen と IncrementalConsent Half Modal の友だち追加率比較データの共有 | Full Screen 約 `40%`、Half Modal 約 `24~25%` を基準値として活用 | `背景 > Problem: KPI`、`KPI / Expected Impact` |
| [Slack thread 2](https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1781771316037329?thread_ts=1780991833.486529&cid=C08G6L1FFUJ) | 主要 CP 基準の友だち追加率低下事例と転換問題の文脈を共有 | 主要 CP の目標対比不足状態を Business Context と KPI の根拠として活用 | `背景 > Problem: KPI`、`一目でわかる` |

## メモ

- 以降 `問題定義の質問` 優先参照セクション: `背景`、`問題点`、`ユーザーリサーチと企画のマッチング`
- 以降 `仕様の質問` 優先参照セクション: `仕様`、`影響範囲 / 依存関係`、`現在の基準で把握すべき未確定事項`
- 以降 `なぜこの方向で整理されたか` の質問 優先参照セクション: `意思決定履歴`
- 元の Wiki とローカルメモにないターゲットバージョン、詳細スケジュール、確定ポリシーは推測しない原則
