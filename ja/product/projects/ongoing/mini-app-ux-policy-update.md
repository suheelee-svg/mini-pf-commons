<!-- auto-translated: 2026-07-16 -->
---
title: MINI UX Policy & Roadmap
owner: Jean.sjkim
last_updated: 2026-07-16
status: IN PROGRESS
domain: UX
target: TBD
startDate: 2026-05-20
---

# MINI UX Policy & Roadmap Spec & Status

- Local alias: `MINI UX Policy & Roadmap`
- Year: `2026`
- PIC: `김소정`
- Document Category: `ポリシー企画 / 状態追跡 / ヒストリー基準文書`
- Target Reader: `企画 / MUX / 開発 / CBD 運営 / Dev Doc Writers`
- Primary Source: [LINE MINI PF - MINI PF Usability Improvement PRD](https://wiki.workers-hub.com/pages/viewpage.action?pageId=3575455329) (`pageId=3575455329`, `v27`)
- Execution Source: [MINI PF_MINI Common UX Policy - Project Task](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4250409480) (`pageId=4250409480`, `v5`)
- Checklist Source: [MINI PF_MINI App UX Policy_Header Guideline Content Checklist (TBD)](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4164182847) (`pageId=4164182847`, `v18`)
- Direction Source: [[Request Review] Publishing UX Policy & Guideline](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4161509972) (`pageId=4161509972`, `v52`)
- Jira: [MINIPF-190 MINI Common UX Policy & Guideline](https://jira.workers-hub.com/browse/MINIPF-190) (`In Progress`)
- Source Updated At: `2026-07-15 Project Task / Header Checklist / Direction wiki / Jira 再確認`
- 작성 일자: `260520`

## 一目でわかる

| 項目 | 内容 |
| --- | --- |
| 状態 | `IN PROGRESS` |
| ターゲットバージョン | `TBD` |
| 企画書状態 | `PRD v27 維持`、`Project Task v5 反映`、`Header Checklist v18 反映`、`Direction wiki v52 反映` |
| 関連チケット | `MINIPF-190`、`In Progress`、Assignee `Lee Seul Ah` |
| 現在のステージ | `MINI Common UX Policy & Guideline` 構造で再整理、Header Guideline を 1 次公開範囲として実行準備 |
| 核心変化 | Project Task のタイトルが `MINI App UX Policy` から `MINI Common UX Policy` に拡張された |
| 先行確認 | LIFF PM Tech Review、Developer Console 検証項目、LDS 掲載位置、Developer Site 作成範囲 |
| 次のアクション | Tech Review 範囲確定、Developer Site / Console / LDS 反映範囲の分離、掲載前レビュー構造の整理 |

## 現在の要約

- このプロジェクトは `Header` 単一ガイドではなく、`MINI Common UX Policy & Guideline` 全体構造を作るための案件だ。
- 1 次実行範囲は `Header Guideline` だ。`Entry Point`、`Common UI`、`Service Behavior` は後続ステップに分ける。
- 最新の Project Task は実行単位を `Scope`、`Tech Review`、`Content`、`Review`、`Publish`、`Follow-up` で整理している。
- Header Checklist v18 基準で `Developer Site`、`Developer Console`、`Family Service(LDS)` を分離して管理する。
- Jira 基準の公式チケットは `MINIPF-190` であり、状態は `In Progress` だ。

## 文書の目的

- 古い上位 PRD と最新の実行 wiki、checklist、Slack 議論を一つの基準文書につなぐ。
- ポリシー作成、技術検討、掲載チャンネル、残っている未定事項を一目で見られるように整理する。
- daily、wrap-up、scrum、企画書ヒストリー更新時に参照する状態基準を残す。

## 適用範囲 / 非対象

| 区分 | 内容 |
| --- | --- |
| In Scope | MINI App と Family Service に共通して適用できる UX policy / guideline 構造の整理 |
| In Scope | Header、Entry Point、Common UI、Service Behavior の段階的公開構造の整理 |
| In Scope | Developer Site、Developer Console、LDS にそれぞれどんな内容を置くかの分離 |
| Out of Scope | 個別機能の詳細実装スケジュールの確定 |
| Out of Scope | すべての UX policy 項目の即時外部公開 |
| Out of Scope | 各プロジェクト別の画面詳細仕様の作成 |

## 核心ポリシー構造

| Layer | 範囲 | 現在のつながり |
| --- | --- | --- |
| `L1. Platform Surface UX Policy` | 進入、再進入、推薦・露出、信頼情報パターン | Header 以降の Entry Point、推薦・露出、metadata とのつながり |
| `L2. MINI App Design Guidelines` | Header、共通コンポーネント、共通インタラクション | 今回の 1 次範囲である Header Guideline と直接つながる |
| `L3. Service Behavior UX Policy` | 同一ブランド内の複数 MINI App 許可基準、業種別動作基準 | MINI App 運営ポリシーのリサーチ結果とつなぐことができる |

## 進行状況

| 日付 | 状態 | 意味 |
| --- | --- | --- |
| `2026-05-20` | UX/UI sync で共通ポリシープロジェクトの再推進を決定 | Full-Flex View ポリシーの混乱が直接のきっかけ |
| `2026-05-20` | `Header` を 1 次範囲として優先進行することを決定 | Entry Point / Common UI は後続に分離 |
| `2026-06-04` | UX 実務担当者と Developer Console / Developer Site の分離表記を協議 | 文書チャンネルと機能設定チャンネルを分離 |
| `2026-06-04` | Header Guideline Content Checklist のレビュー完了 | 提案方向に大きな異論なし |
| `2026-06-17` | プロジェクト方向性 wiki を確認 | `MINI Common UX Policy & Guideline` L1 / L2 / L3 構造を反映 |
| `2026-06-24` | `MINIPF-190` 生成 | Jira 基準の状態 `In Progress` |
| `2026-07-15` | Project Task v5、Header Checklist v18、Direction wiki v52 確認 | 最新バージョン基準でローカル文書を整理 |

## 実行構造

| Phase | 現在の基準 | 確認が必要なこと |
| --- | --- | --- |
| Scope | MUX が UX/UI ガイドラインポリシーの範囲を定義 | 社内外公開範囲、開発チェック項目の確定 |
| Tech Review | LIFF PM が技術影響度の検討を主導 | Full-Flex View default、Dark Translucent logic、Left Button Area |
| Content - LDS | LDS 内ポリシー反映位置の協議 | LDS IA 構造、コンテンツ作成 owner |
| Content - Developer Site | Dev Doc Writers / CBD と掲載位置・作成範囲を協議 | Developer Site 目次、初案作成、MUX フィードバック |
| Review | 社内用 / 外部公開用レビューの分離 | PR Reviewer、外部公開文言、リンク確認 |
| Publish | LDS、Developer Site、Developer Console への反映 | 掲載スケジュール、Console 更新の要否 |
| Follow-up | 掲載後の反映状態確認 | LDS / Developer Site / Console の反映状態共有 |

## Header Checklist 最新基準

| 対象 | 含めるべき内容 | 減らすまたは除外する内容 | 現在の確認ポイント |
| --- | --- | --- | --- |
| Developer Site | Header type、Anatomy、エリア別許可タイプ、強制・禁止ルール、More メニュー、Shrink Header | Family Service の内部コンテキスト、内部運営メモ、内部リンク | 外部開発者がすぐに適用できるルール中心に再構成が必要 |
| Developer Console | Header Type 検証基準、Left / Right Button Area、Module_Mode Feature Flag、View Type 許可範囲の検証 | ガイド説明、デザイン詳細ルール、Do/Don't 例示 | CP の設定値が policy 違反かどうか判断できる基準が必要 |
| Family Service(LDS) | 共通 Header ルール、Family Service 転換チェックリスト、内部例外と運営コンテキスト、Do/Don't 例示 | 外部公開用の説明トーン、不要な開発リンク | 内部サービスが MINI App ルールに移行するときに変わる点を中心に |

## 現在の確認ポイント

| 項目 | 現在の状態 | 次の判断 |
| --- | --- | --- |
| 上位概念 | `Header` より広い `MINI Common UX Policy & Guideline` として説明 | 文書タイトルと stakeholder への説明もこの基準に合わせる |
| 1 次公開範囲 | Header 優先 | Entry Point / Common UI は後続ステップとして管理 |
| Developer Site / Console の区分 | Checklist v18 に分離基準を反映 | 文書チャンネルとシステム検証項目を引き続き分離 |
| Tech Review | LIFF PM 主導、MUX / PM supporter | Full-Flex View、Dark Translucent、Left Button Area の確認 |
| LDS | Family Service 用の内部基準管理が必要 | LDS 掲載位置と IA 構造の協議 |
| Developer Site | CBD / Dev Doc Writers の整合が必要 | 目次、初案作成、MUX レビューの流れを確定 |
| 運営ポリシーのリサーチ | 同一ブランド内の複数 MINI App 許可基準とつながる可能性 | L3 Service Behavior UX Policy 候補として管理 |

## 未確定事項

| 項目 | 状態 | 必要な確認 |
| --- | --- | --- |
| Target Version | `TBD` | 掲載スケジュールと開発影響範囲の確定後に更新 |
| Header 以降の範囲 | `TBD` | Entry Point / Common UI / Service Behavior の順序を決定 |
| Developer Site 目次 | 未定 | CBD / Dev Doc Writers と作成範囲を協議 |
| Developer Console の更新 | 一部未定 | Left Button Area、Feature Flag、View Type 検証ロジックの確認 |
| LDS 掲載位置 | 未定 | LDS PM と IA 構造を協議 |
| 外部公開レビュー手順 | 未定 | PR Reviewer と外部公開文言の確認方式を整理 |

## KPI / Expected Impact

| 指標 | 仮説 / 目標 | 基準 |
| --- | --- | --- |
| `Close 関連 CS` | ボタンの役割と終了ルールをより明確に整理すれば混乱が減少できる | 現在の参考値 `年 4~8 回`、以降の減少を追跡 |
| `Verified MINI App 転換数` | 共通 UX ポリシーと Verified 基準をより明確に見せれば転換の説得力が上がる | `TBD` |
| `ポリシー適用範囲` | 共通の原本と対象別ガイドを分けることで運営・開発の問い合わせ対応を簡素化できる | `Header 優先`、以降 `Entry Point / Common UI` へ拡張 |

## 意思決定履歴

| 日付 | 内容 | 反映位置 |
| --- | --- | --- |
| `2026-05-20` | UX/UI sync で共通ポリシープロジェクトの再推進を決定 | 進行状況 |
| `2026-05-20` | Header を 1 次範囲として優先進行することに整理 | 適用範囲 / 現在の確認ポイント |
| `2026-06-04` | UX 実務担当者と Developer Console / Developer Site の分離表記の協議完了 | Header Checklist 最新基準 |
| `2026-06-04` | Header Checklist のレビュー完了、提案方向に大きな異論なし | 進行状況 |
| `2026-06-17` | Direction wiki で L1 / L2 / L3 ポリシー構造を確認 | 核心ポリシー構造 |
| `2026-06-24` | Jira `MINIPF-190` 生成、状態 `In Progress` | 一目でわかる |
| `2026-07-15` | Project Task v5、Header Checklist v18、Direction wiki v52 の最新化 | Source Updated At / Source of Truth |

## 次のアクション

| 優先度 | アクション | 目的 |
| --- | --- | --- |
| `P0` | LIFF PM と Tech Review 範囲の確定 | Full-Flex View、Dark Translucent、Left Button Area の影響度確認 |
| `P0` | Developer Site / Developer Console / LDS の反映範囲表の確定 | 文書チャンネルとシステム設定項目の分離 |
| `P0` | CBD / Dev Doc Writers と Developer Site の目次・作成方式の協議 | 外部公開用コンテンツ作成の開始 |
| `P1` | LDS PM と LDS 掲載位置・IA 構造の協議 | Family Service 内部基準の掲載準備 |
| `P1` | MINI App 運営ポリシーのリサーチ結果確認 | L3 Service Behavior UX Policy 候補の整理 |
| `P1` | 掲載前のレビュー手順の整理 | 社内用 / 外部公開用レビュー基準の分離 |

## Source of Truth / Sync Basis

| 区分 | リンク | この文書に反映した内容 |
| --- | --- | --- |
| 上位 PRD | [LINE MINI PF - MINI PF Usability Improvement PRD](https://wiki.workers-hub.com/pages/viewpage.action?pageId=3575455329) | 既存の UX policy の問題意識と上位目標 |
| 実行 wiki | [MINI PF_MINI Common UX Policy - Project Task](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4250409480) | 実行 phase、R&R、Tech Review / Content / Publish 構造 |
| Header Checklist | [MINI PF_MINI App UX Policy_Header Guideline Content Checklist (TBD)](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4164182847) | Developer Site / Console / LDS の分離基準 |
| Direction wiki | [[Request Review] Publishing UX Policy & Guideline](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4161509972) | MINI Common UX Policy & Guideline 構造、roadmap、process |
| Jira | [MINIPF-190 MINI Common UX Policy & Guideline](https://jira.workers-hub.com/browse/MINIPF-190) | 公式チケットの状態、assignee、wiki との連携 |
| Local supplement | [ongoing.md](/Users/user/aiwork/md/me/ongoing.md) | daily / wrap-up / scrum で参照する local active 状態 |

## Related Documents

| 文書 | 核心内容 | 反映位置 |
| --- | --- | --- |
| [UX/UI sync meeting note](/Users/user/aiwork/md/2026/UX_UI%20Bi-Weekly/LINE%20MINI%20PF%20-%20UX_UI%20Bi%20Weekly_Meeting%20Note_260520.md) | 2026-05-20 共通ポリシープロジェクト再推進の背景 | 進行状況 |
| [meeting note wiki](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4152328039) | UX/UI sync 議論の Confluence 基準文書 | 進行状況 |
| [MINI App 운영 유저 리서치 설문 문항](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4243908582) | 同一ブランド内の複数 MINI App 運営基準の検討 | 現在の確認ポイント |

## Communication Channels

| チャンネル / リンク | 核心内容 | 結論 / 未定 | 反映位置 |
| --- | --- | --- | --- |
| [Slack coordination thread](https://group-workers-hub.slack.com/archives/C08DKSGGEES/p1779184424435819) | Header 単一案件より上位の UX policy/guideline として説明すべきという議論 | プロジェクトの framing を `MINI Common UX Policy & Guideline` に整理 | 現在の要約 |
| [UX practitioner alignment thread](https://group-workers-hub.slack.com/archives/C08DKSGGEES/p1780388531446959) | UX 実務担当者と Developer Site / Console の分離と推進方向の協議 | 1 次 alignment 完了、Tech Review が必要 | 進行状況 / 実行構造 |
| [Checklist review thread](https://group-workers-hub.slack.com/archives/C08DKSGGEES/p1780550989086619?thread_ts=1780276640.565509&cid=C08DKSGGEES) | Header Checklist のレビューと Developer Site / Console の分離補完 | 提案方向に大きな異論なし、一部 LIFF PM の確認が必要 | Header Checklist 最新基準 |
| [MINI App Operating Policy research thread](https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1781658404809679) | 同一ブランド内の複数 MINI App 運営基準に関するユーザーリサーチ議論 | リサーチ結果を L3 Service Behavior UX Policy 候補につなぐ | 現在の確認ポイント |

## メモ

- この文書の最新基準は `MINI App UX Policy` ではなく `MINI Common UX Policy & Guideline` だ。
- `Developer Site` は外部開発者が読むガイド文書であり、`Developer Console` は CP の設定値と検証結果を確認する画面だ。この 2 つを混同しない。
- Slack リンクを追加するときはリンクだけ残さず、`どんな議論だったか`、`結論または未定`、`文書のどのセクションに反映したか` を一緒に記載する。
