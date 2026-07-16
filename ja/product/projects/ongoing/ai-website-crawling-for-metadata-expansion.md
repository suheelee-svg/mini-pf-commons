<!-- auto-translated: 2026-07-16 -->
---
title: AI Website Crawling for Metadata Expansion
owner: Jean.sjkim
last_updated: 2026-07-16
status: CANDIDATE
domain: PLATFORM
target: TBD
startDate: 2026-06-24
---

# AI Website Crawling for Metadata Expansion Spec & Status

- Local alias: `AI Website Crawling for Metadata Expansion`
- Year: `2026`
- PIC: `김소정`
- Document Category: `新規案件 / 企画初案 / 状態追跡`
- Target Reader: `企画 / データプラットフォーム / CBD / DPP / DevCenter`
- Primary Source: [AI website crawling Slack thread](https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1782271785042749)
- Related Project: [Metadata Enrichment](/Users/user/aiwork/md/2026/Metadata%20Enrichment/spec_status.md)
- Source Updated At: `2026-07-15 Slack thread の最新 reply まで再確認`

## 一目でわかる

| 項目 | 内容 |
| --- | --- |
| 状態 | `CANDIDATE` |
| ターゲットバージョン | `TBD` |
| 現在のステージ | AI crawling 要件初案を受領済み、Metadata Enrichment migration を優先進行、後続検討候補 |
| 関連プロジェクト | `Metadata Enrichment` |
| 背景 | 既存の LINE 保有データだけでは description がないか情報が不足している CP を完全にカバーしにくい可能性がある |
| 目的 | 公開 MINI App URL と外部 Web 情報を活用して category / tag 候補を追加生成 |
| 期待効果 | MINI Tab 推薦、広告学習、CBD 事業活用に使えるメタデータの拡張 |
| 主要依存性 | CBD / DevCenter / DPP / MINI PF R&R、crawling 可能範囲、保存場所、governance 検討 |

## 現在の要約

- 現在 SPM の `Metadata Enrichment` は website crawling ではなく、LINE がすでに保有するデータを使って description / category を補完するプロジェクトだ。
- `AI Website Crawling` はこのプロジェクトを代替する案ではなく、公開 MINI App URL を活用して category / tag を追加確保するための後続検討候補として管理する。
- Slack thread の最新の結論は `要件初案は把握した。現在は Metadata Enrichment migration を優先進行し、その後 SPM 内部の優先度とあわせて検討する` だ。

## 1. 問題定義

既存の LINE 保有データだけでは description が不足している CP と外部 Web 情報ベースの category / tag を十分に補完しにくい。これにより、推薦と広告活用に必要なメタデータの完全性確保に限界が生じる可能性がある。

## 2. 背景

| 項目 | 内容 |
| --- | --- |
| 現在のアプローチ | Metadata Enrichment は既存サービスデータと定義済みの prompt / rule を活用する migration 方式 |
| 追加提案の背景 | description がないか情報が不足している CP は既存 metadata だけでは category の推定が難しい場合がある |
| 組織の文脈 | CBD は OA とは別の solution まで考慮した Connect One / データプラットフォーム構想を検討中 |
| なぜ今整理するか | MINI PF、CBD、DevCenter、DPP が別々に開発するとデータポリシーと実行責任が分離する可能性がある |

## 3. 目的

| 目的 | 説明 |
| --- | --- |
| メタデータ完全性の補完 | 既存データで補完しにくい CP について公開 Web 情報を活用して category / tag 候補を追加確保 |
| 推薦活用データの拡大 | MINI Tab 推薦と探索品質を高めるための category / keyword データを確保 |
| 広告 / 事業活用の可能性確認 | 広告学習や CBD 事業活用につなぎやすい metadata の保存構造を検討 |
| R&R の整理 | 必須 metadata の収集・crawling・保管場所・事業活用の主体を分けて実行責任を明確化 |

## 4. 観察事実

| 区分 | 観察事実 | 出典 |
| --- | --- | --- |
| 既存プロジェクトの範囲 | 現在の SPM プロジェクトは website crawling ではなく、既存 LINE 保有データをベースにした metadata 生成 / 補完方式 | Slack thread 内の김소정 reply |
| coverage の懸念 | description がない CP があり、既存 metadata ベースの category 推定だけでは coverage に限界が生じる可能性がある | Slack thread 内の Okamoto 提案 |
| crawling 構想 | 公開 MINI App URL リストをベースに crawler を実行して website source を raw data として収集 | Slack thread 内の Takahashi draft |
| 抽出方式 | raw data に AI または machine learning を適用して category と tag などの keyword 情報を抽出 | Slack thread 内の Takahashi draft |
| 保存 / 活用方向 | category / tag を MINI App に付与し、MINI Tab 推薦または広告学習に使いやすい場所に保存 | Slack thread 内の Takahashi draft |
| 限界 | 会員制サービスは入口で名前程度しか収集できない場合があり、AI 検索ベースの補完可能性の検討が必要 | Slack thread 内の Takahashi draft |

## 5. 提案ソリューション

| 区分 | 説明 | 優先度 |
| --- | --- | --- |
| 公開 URL ベースの raw data 収集 | 公開されている MINI App URL リストを基準に crawler を実行して website source を収集 | `P0` |
| category / tag 候補の生成 | 収集した raw data に AI または machine learning を適用して category と keyword tag の候補を生成 | `P0` |
| metadata 保存構造の検討 | 生成した category / tag を MINI Tab 推薦と広告学習に使いやすい場所に保存 | `P0` |
| 情報不足 site の補完 | 会員制サービスなど収集情報が少ない site は AI 検索ベースの補完可能性を検討 | `P1` |
| R&R の整理 | 必須 metadata の収集・crawling・storage・business usage の owner を CBD / DevCenter / DPP / MINI PF 基準で整理 | `P0` |

## 6. R&R 初案

| 領域 | 現在の議論基準 |
| --- | --- |
| 必須 metadata 収集体制 / 収集構造 | `CBD & DevCenter` 中心で検討 |
| 新規サービスの初期露出の自動化 | `CBD & DevCenter` 中心で検討、現在の SPM Metadata Enrichment の scope 外 |
| AI Website Crawling | `MINI PF または DPP` が候補、DPP governance の観点から検討が必要 |
| metadata の保管場所 | 短期的には `MINI PF` を維持できる可能性があり、長期的には CBD BM 連携の可能性を review する必要がある |
| metadata 連携 / 事業活用 | `CBD` 中心で検討 |

## 7. KPI / 期待効果

| 区分 | 指標 | 定義 | 成功の方向性 |
| --- | --- | --- | --- |
| Primary | Crawling ベースの category / tag 生成率 | 公開 URL ベースで category / tag 候補を生成できる MINI App の比率 | 生成可能率が増加 |
| Primary | metadata coverage 改善率 | 既存 migration 方式で補完されていないアプリのうち crawling で追加補完できる比率 | 漏れアプリが減少 |
| Supporting | 推薦活用可能な metadata 数 | MINI Tab 推薦または広告学習に接続可能な category / tag の件数 | 活用可能なデータが増加 |
| Guardrail | 誤分類 / 不正確な tag の比率 | AI 抽出 category / tag のうち手動検収で修正が必要な比率 | 低いほど良い |
| Guardrail | governance / privacy 問題の件数 | crawling と外部検索ベースの情報補完プロセスで発生するポリシー確認項目の数 | blocking issue なし |

## 8. 範囲

| In Scope | Out of Scope |
| --- | --- |
| 公開 MINI App URL ベースの crawling 可能性の検討 | 現在の Metadata Enrichment migration 方式の代替 |
| AI / ML ベースの category および tag 候補抽出の検討 | 即時 production 反映の確定 |
| metadata の保存場所と活用先の初案整理 | 広告推薦モデルの実際の学習実装 |
| CBD / DevCenter / DPP / MINI PF R&R の整理 | Connect One データプラットフォーム全体設計の確定 |
| 情報不足 site に対する AI 検索補完可能性の検討 | 非公開 / ログイン後情報の強制収集 |

## 9. Open Points

| 項目 | 現在の状態 | 確認主体 / 次のアクション |
| --- | --- | --- |
| AI crawling 要件 | Takahashi-san の draft 受領済み、詳細要件は未定 | Friday weekly または後続 sync で詳細化 |
| 対象 URL リスト | 公開されている MINI App URL 基準で言及済み、実際の source list は未定 | MINI PF / CBD / DevCenter の確認が必要 |
| 収集可能範囲 | 会員制サービスは情報収集に制限がある可能性がある | DPP / privacy / technical feasibility の確認が必要 |
| 保存場所 | MINI PF の維持または今後 CBD BM 連携の可能性あり | CBD / Nakamura-san の review が必要 |
| metadata schema | category / tag 候補は言及されたが schema は未定 | MINI PF / CBD / data platform との協議が必要 |
| 優先順位 | 現在は Metadata Enrichment migration を優先 | SPM 内部のプロジェクト優先順位とあわせて検討 |

## 意思決定履歴

| 日付 | 内容 | 反映箇所 |
| --- | --- | --- |
| `2026-06-24` | Okamoto-san が AI website crawling を metadata 拡張手段として提案し、R&R 整理の必要性を共有 | 背景 / R&R 初案 |
| `2026-06-24` | 김소정の reply で現在の Metadata Enrichment は crawling ではなく既存 LINE データベースの migration であることを明確化 | 現在の要約 / 範囲 |
| `2026-06-25` | Takahashi-san が公開 URL crawling、AI category/tag 抽出、保存構造の初案を共有 | 提案ソリューション / 観察事実 |
| `2026-06-25` | 김소정の reply で現在は Metadata Enrichment migration を優先、crawling は内部の優先度検討後に判断すると整理 | 一目でわかる / 次のアクション |
| `2026-07-15` | Slack thread の最新 reply まで再確認し、`CANDIDATE` 状態を維持 | Source Updated At / Communication Channels |

## 次のアクション

| 優先度 | アクション | 目的 |
| --- | --- | --- |
| `P0` | Metadata Enrichment migration の適用議論を優先進行 | 現在の優先順位を維持 |
| `P0` | AI crawling 要件を 1 枚の scope に再整理 | 候補案件の範囲と対象外を明確化 |
| `P0` | CBD / DevCenter / DPP / MINI PF R&R の初案作成 | 実行責任の重複を防止 |
| `P1` | 公開 MINI App URL リストと収集可能範囲の確認 | crawling の feasibility 判断 |
| `P1` | category / tag の保存場所と活用先の候補整理 | 推薦 / 広告 / 事業活用への接続基準を策定 |
| `P1` | governance / privacy / GenAI review の要否確認 | ポリシーリスクの事前確認 |

## Source of Truth / Sync Basis

| 区分 | リンク | この文書に反映した内容 |
| --- | --- | --- |
| Slack source | [AI website crawling Slack thread](https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1782271785042749) | 提案背景、R&R 初案、crawling 要件、最新の結論 |
| Related local project | [Metadata Enrichment spec_status.md](/Users/user/aiwork/md/2026/Metadata%20Enrichment/spec_status.md) | 現在優先進行中の metadata migration の基準 |
| Related wiki | [Metadata Enrichment wiki](https://wiki.workers-hub.com/display/CommunicationCompany/LINE+MINI+PF+-+Data+Platform+-+Metadata+Enrichment) | 既存 LINE 保有データベースの metadata 補完プロジェクト |

## Related Documents

| 文書 | 核心内容 | 反映箇所 |
| --- | --- | --- |
| [Metadata Enrichment spec_status.md](/Users/user/aiwork/md/2026/Metadata%20Enrichment/spec_status.md) | AI crawling と区別すべき現在進行中のプロジェクト | 現在の要約 / 範囲 |
| [Metadata Enrichment wiki](https://wiki.workers-hub.com/display/CommunicationCompany/LINE+MINI+PF+-+Data+Platform+-+Metadata+Enrichment) | migration 方式、prompt/rule、既存データベースの補完フロー | 背景 / Open Points |
| [CBD Connect One related wiki](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4155676221) | CBD データプラットフォーム構想と事業活用の文脈 | 背景 / R&R 初案 |

## Communication Channels

| チャンネル / リンク | 核心内容 | 結論 / 未定 | 反映箇所 |
| --- | --- | --- | --- |
| [AI website crawling Slack thread](https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1782271785042749) | AI crawling を metadata 拡張手段とするか、CBD / DevCenter / DPP / MINI PF の R&R をどう分けるかの議論 | 要件初案は受領済み。現在は Metadata Enrichment migration を優先、crawling は後続検討 | 一目でわかる / R&R / 次のアクション |

## メモ

- この文書は `Metadata Enrichment` の範囲変更文書ではなく、後続候補案件を分離して管理するための文書だ。
- crawling は技術的に可能であっても、公開 URL、会員制サービス、外部検索補完、保存場所によって governance の確認が必要だ。
- Slack リンクを追加する際はリンクだけ残さず、`どのような議論だったか`、`結論または未定事項`、`文書のどのセクションに反映したか` をあわせて記載する。
