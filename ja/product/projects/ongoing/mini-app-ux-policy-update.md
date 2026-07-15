<!-- auto-translated: 2026-07-15 -->
---
name: "MINI UX Policy & Roadmap"
status: "IN PROGRESS"
target: "TBD"
startDate: "2026-05-20"
endDate: ""
pic: "김소정"
domain: "UX"
expectedImpact: "MINI App 共通ポリシー配布によるMINI App標準化基準の策定"
wikiUrl: "https://wiki.workers-hub.com/pages/viewpage.action?pageId=4161509972&focusedCommentId=4330058160#comment-4330058160"
milestones:
  devStart: ""
  devEnd: "TBD"
  qaStart: ""
  qaEnd: "TBD"
owner: Jean.sjkim
last_updated: 2026-07-15
---

# MINI UX Policy & Roadmap Spec & Status

- Local alias: `MINI UX Policy & Roadmap`
- Year: `2026`
- PIC: `김소정`
- Document Category: `ポリシー企画 / ステータス追跡 / 履歴基準文書`
- Target Reader: `企画 / MUX / 開発 / CBD 運営`
- Primary Source: `LINE MINI PF - MINI PF Usability Improvement PRD` (`pageId=3575455329`, `v27`)
- Execution Source: `MINI PF_MINI App UX Policy - Project Task` (`pageId=4250409480`, `v4`)
- Related Docs: [UX/UI sync meeting note](/Users/user/aiwork/md/2026/UX_UI%20Bi-Weekly/LINE%20MINI%20PF%20-%20UX_UI%20Bi%20Weekly_Meeting%20Note_260520.md), [Slack coordination thread](https://group-workers-hub.slack.com/archives/C08DKSGGEES/p1779184424435819), [UX practitioner alignment thread](https://group-workers-hub.slack.com/archives/C08DKSGGEES/p1780388531446959), [Checklist review thread](https://group-workers-hub.slack.com/archives/C08DKSGGEES/p1780550989086619?thread_ts=1780276640.565509&cid=C08DKSGGEES), [MINI App Operating Policy research thread](https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1781658404809679), [meeting note wiki](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4152328039), [Project Task wiki](https://wiki.workers-hub.com/display/CommunicationCompany/MINI+PF_MINI+App+UX+Policy+-+Project+Task), [Header Guideline Content Checklist](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4164182847), [Project Direction wiki](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4161509972)
- Status Supplements: [ongoing.md](/Users/user/aiwork/md/me/ongoing.md)
- Source Updated At: `2026-06-24 Project Direction wiki Key Milestone tracking comment 反映`
- 作成日: `260520`

## 作成時点の1行サマリー

- `Project Task v4と2026-06-17 Slack / 方向性ウィキ基準でHeader Guideline実行構造を整理しながら、同一ブランド内複数MINI App運営基準をユーザーリサーチ後にポリシー提案へつなぐ段階`

## 一目でわかる概要

| 項目 | 内容 |
| --- | --- |
| 企画書ステータス | `PRD v27維持`, `Project Task v4反映` |
| 状態概況 | `IN PROGRESS`, `UX担当者協議完了`, `Tech Review準備`, `MINI App運営ポリシー ユーザーリサーチ進行中` |
| ターゲットバージョン | `TBD` |
| ターゲットスケジュールメモ | `2026-06-16週次会議でR&R / 背景 / 目標再共有・協議予定`, `公開スケジュールTBD` |
| 関連チケット | `MINIPF-190` |
| 関連承認/チェック | `UX担当者alignment完了`, `Header checklist レビュー完了`, `LIFF PM Tech Review必要`, `LDS/CBD公開構造協議必要`, `運営ポリシー ユーザーリサーチ結果確認必要` |
| 主要変化軸 | `Headerポリシー`, `Checklist review`, `Tech Review`, `Developer Site / Console区分`, `LDS / Developer Site公開構造`, `同一ブランド内複数MINI App運営基準` |

## 文書の目的

- MINI App UX policyプロジェクトの現在の範囲と次のアクションを一目で確認できる基準文書
- 以前に作成された上位PRDと最近の会議/Slackで再調整した方向を一つの文書でつなぐためのローカル参照文書

## この文書で直接答えられる質問

- なぜ今`MINI UX Policy & Roadmap`を再び取り上げたのか
- 今ラウンドで何から先に着手すべきか
- 誰とどのチャネルを合わせれば実際の公開が可能か
- まだ何が未確定なのか

## 適用範囲 / 非対象

- `MINI App`と`Family Service`に共通して適用できるUX policy/guideline整理範囲
- `Header`、`Entry Point`、`Common UI`のポリシー定義と公開構造整理範囲
- `Developer Site`、`LDS`、`Leaf guide`等の文書配布チャネル整理範囲
- 個別機能の詳細実装、各プロジェクトの開発スケジュール確定、全UI要素の即時外部公開は直接範囲外

## ステータス概況

- 上位PRDはすでに`v27`まで存在するが、最近まで個別プロジェクト中心でのみ動いており、共通ポリシープロジェクトとしては再まとめができていない状態
- `2026-05-20` UX/UI syncで`Full-Flex View`パイロット中に発生したポリシー混乱を契機に共通ポリシープロジェクトを再推進することに整理した状態
- 同日Slack threadで`Header`単独案件よりも上位概念である`UX policy/guideline`として説明する方が適切という共感帯が確認された状態
- 現在1次範囲は`Header`ガイドライン優先進行に整理され、`Entry Point`と`Common UI`は後続ステップとして分離した状態
- ターゲットバージョンはまだ決まっておらず、現在は文書公開構造と検討主体の整理が先に必要な状態
- `2026-06-04` Project Task wikiが`v4`に更新され、実行単位が`Scope / Tech Review / Content / Review / Publish / Follow-up`に整理された状態
- `2026-06-04` Slack threadでUX担当者とDeveloper Console / Developer Site分離表記および推進方向の協議が完了した状態
- `2026-06-04 14:29 KST` Slack threadで`Header Guideline Content Checklist`レビュー完了および提案方向に大きな異議なしが確認された状態
- 同threadで`Developer Site / Developer Console`分離内容をchecklistに追加補完し、更新項目はウィキで青字フォントで表記した状態
- `Full-Flex Translucent`のようにConsole更新が必要な項目はTech Reviewに含め、LIFF PMが主導しMUXとPMがSupporterとして対応する方向に異議なし
- `Left Button Area`はConsole更新の要否とFeature Flag制御の可能性をLIFF PMと追加確認することになった状態
- `2026-06-17` Slack基準、同一ブランド内の注文 / クーポン / メンバーシップ等複数MINI Appが分離運営される構造についてユーザーリサーチを進めている。
- リサーチ結果をもとに同一ブランド内複数MINI App許容基準と運営方式のポリシー更新を提案する予定。
- 関連リサーチ設問ウィキは`pageId=4243908582`であり、今週からユーザーリサーチが進行中。
- プロジェクト方向性ウィキは`MINI Common UX Policy & Guideline`を`L1. Platform Surface UX Policy`、`L2. MINI App Design Guidelines`、`L3. Service Behavior UX Policy`に分けて段階的に発行する構造を提案している。
- `2026-06-24`基準、方向性ウィキの`Key Milestone` tracking commentに現在の状態と次のアクションを記録した。本文はイメージとConfluenceマクロが多くレイアウト保存のため直接上書きせずcommentで更新した。

## 背景

- 現在MINI App全般には外部に公開可能な共通UX/UIガイドラインが十分整理されていない
- その結果、サービスごとに`Close`、`Minimize`、`Swipe Action`、`Back`、`Title`のような主要動作が異なって見えている
- 特に`Full-Flex View`パイロットでは例外許容ポリシーが公式ガイドにないため、開発とQAが判断しにくい状況が露わになった状態
- MINI AppとFamily Serviceを一つの`MINI`サービス群のように感じさせる共通UX基準もまだ弱い状態
- したがって個別施策を増やし続ける前に、上位ポリシーと公開基準を先に整理する必要が高まった状態

## 問題点

### 1. 共通ポリシーはあったが公式ガイドとして公開できていない状態

- `Header`、`Entry Point`関連の草案はあったが外部公開用公式文書には繋がれていない状態
- その結果、開発チーム、QA、運営担当者が同じ基準で判断しにくい状態
- ユーザー視点でもサービスごとに異なるボタン動作と画面構造で混乱が続く可能性あり

### 2. 公開対象別にどの内容を見せるかまだ分かれていない状態

- MINI開発チーム、Family Service、3rd party CPが同じ情報をそのまま見る必要はない状態
- しかし現在は共通原本と対象別抜粋構造が整理されておらず実際の配布段階に進みにくい状態
- 公開前にどの内容がどのチャネルに入るべきかも一緒に整理しなければならない状態

### 3. ポリシー作成と公開実行の担当軸が分かれている状態

- UX/UIチームはポリシーとデザイン基準を整理できるが、開発ガイドと実際の公開構造は他の担当軸の確認が必要な状態
- `Leaf`開発ガイド側は`Maro-San`のような開発担当者の整合が必要で、`Developer Site`は`CBD`の整合が必要な状態
- つまり文書があればすぐ配布できる構造ではなく、検討フロー自体を先に作らなければならない状態

## 目標

- MINI App全般に共通して適用できるUX policyの上位基準を再整理
- 開発チーム、QA、運営チームが同じ基準で判断できるよう公式ガイド構造を整備
- `Header`を最初の範囲として実際に配布可能なポリシー単位を先に定着させる
- その後`Entry Point`、`Common UI`、外部公開文書まで順番に拡張できる基準点を確保
- 同一ブランド内複数MINI App運営基準のようにユーザー混乱の可能性があるサービス運営ルールをリサーチ結果と結びつけてポリシー提案として整理

## KPI / Expected Impact

| 指標 | 仮説 / 目標 | 目標値 / 基準値 |
| --- | --- | --- |
| `Close関連CS` | ボタンの役割と終了ルールをより明確に整理すれば混乱が減る可能性 | 現在参考値`年4〜8回`、以降減少追跡 |
| `Verified MINI App 転換数` | 共通UXポリシーとVerified基準をより明確に見せれば転換説得力が高まる可能性 | `TBD` |
| `ポリシー適用範囲` | 共通原本と対象別ガイドが分かれれば運営/開発問い合わせ対応が容易になる可能性 | `Header優先`、その後`Entry Point / Common UI`順次拡張 |

### Expected Impact

- サービスごとに異なる主要インタラクションルールによる混乱を減らせる基盤確保
- MINI AppとFamily Serviceを一つのサービス群のように感じさせる共通UX基準確保
- 開発問い合わせ、運営判断、公開文書更新をより一貫して行える基準策定

## 仕様

### 1. 文書構造と公開方式

| 項目 | As-Is | To-Be |
| --- | --- | --- |
| 上位文書 | 古いPRDはあるが最近の実行フローとすぐには繋がりにくい | 共通原本としての役割を担う上位ポリシー文書 + 最近の実行メモを一緒に管理 |
| 公開方式 | 文書草案があっても対象別抜粋基準が欠如 | 共通原本を作り対象別に必要な範囲のみ抜粋 |
| 公開チャネル | どこにどの内容を載せるか不明確 | `Developer Site`、`LDS`、`Leaf guide`別に適切な範囲のみ配布 |
| 検討主体 | UX/UIチーム中心の議論 | `MUX + 開発担当 + CBD`が一緒に確認する構造へ転換 |

#### 運営メモ

- 同じ内容を全対象にそのまま公開する方式はこのプロジェクトに合わない状態
- 共通原本一本と対象別抜粋版に分ける方式が現在の会議結論と最も合致する状態

### 2. 1次範囲はHeader ポリシー優先

| 項目 | 現在の状態 | 今ラウンドの結論 |
| --- | --- | --- |
| Header | 草案あり、比較的先に開けられる状態 | 1次公開範囲として優先進行 |
| Entry Point | `Favorite Nudge`、`Redirect to MINI`、metadata等影響要因多数 | 後続ステップとして分離 |
| Common UI | `Loading`、`Bottom Sheet`、`Bridge Screen`等追加整理必要 | 別途ポリシーまとめとして後続整理 |
| Full-Flex拡張 | 認証MINI全体拡大意見あり | 今回のポリシー配布範囲にはひとまず含めない |

#### 範囲判断メモ

- このプロジェクトは全ポリシーを一度に開く方式よりも、先に公開可能な単位から定着させる方式が安全な状態
- そのため`Header`を最初のステップとし、残りは同じ上位ポリシーの下で順番に続ける構造が現在の基準に合っている状態

### 3. 推進順序と協業方式

| ステップ | 実施内容 | 目的 |
| --- | --- | --- |
| Step 1 | UX/UIガイドラインポリシー更新範囲の定義 | 方向性、要求事項、社内/外範囲、開発チェック項目整理 |
| Step 2 | LIFF PM中心のTech Review実施 | Developer Console / Feature Flag / 開発ガイド影響度確認 |
| Step 3 | LDSとDeveloper Site公開位置の協議 | 社内用 / 外部公開用コンテンツ構造決定 |
| Step 4 | コンテンツ作成・レビュー | LDS用 / Developer Site用文書草案作成後MUXレビュー |
| Step 5 | LDS / Developer Site / Developer Console反映 | 公開完了後反映状態の共有 |

#### 協業メモ

- `Developer Site`はガイドラインをアップロードする公開文書チャネルとして分離
- `Developer Console`は実際の機能やシステム設定が変わる項目として分離
- `Full-Flex Translucent`のようにConsole更新が必要な項目はTech ReviewでLIFF PMと確認必要
- `Left Button Area`はFeature Flag制御の可能性とConsole改善の要否を一緒に確認必要

## 後続業務R&R協議資料

- Source: [MINI PF_MINI App UX Policy - Project Task](https://wiki.workers-hub.com/display/CommunicationCompany/MINI+PF_MINI+App+UX+Policy+-+Project+Task) (`pageId=4250409480`, `v4`)
- Checklist Source: [MINI PF_MINI App UX Policy_Header Guideline Content Checklist (TBD)](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4164182847) (`pageId=4164182847`, `v12`)
- Slack: [MINI App UX/UI Policy: Guideline プロジェクト推進方向および業務協議](https://group-workers-hub.slack.com/archives/C08DKSGGEES/p1780388531446959)
- Checklist Review Slack: [2026-06-04 checklist review thread](https://group-workers-hub.slack.com/archives/C08DKSGGEES/p1780550989086619?thread_ts=1780276640.565509&cid=C08DKSGGEES)
- 目的: UX/UIガイドラインポリシー更新を実行段階に移す前に、各担当者が担う範囲と完了基準を先に合わせるための協議資料
- 現在の基準: `MUX`がポリシー範囲を定義し、`LIFF PM / LIFF Dev / Native Dev / LDS PM / CBD / Dev Doc Writers`が実行範囲別OwnerまたはSupporterとして付く構造
- 協議状態: UX担当者とは`Developer Console / Developer Site分離`、`Tech Review推進方向`、`LIFF PMとの追加議論必要項目`について1次協議完了
- Checklist レビュー状態: UX担当者インラインコメント確認完了、提案方向に大きな異議なし。`Developer Site / Developer Console`分離内容はchecklistに追加補完完了

## プロジェクト方向性ウィキ要約

- Source: [[Request Review] Publishing UX Policy & Guideline](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4161509972) (`pageId=4161509972`, `v51`, comment `4330058160`)
- このウィキは`Header`単独ガイドではなく`MINI Common UX Policy & Guideline`全体構造を提案する文書である。
- 核心目標はMINI Platform / Tab成長に必要な共通UX構造を作り、ポリシー作成 → 実装 → 検証 → 更新のフローで継続改善することである。

| 区分 | 要約 |
| --- | --- |
| 背景 | HeaderおよびEntry Point UXポリシー / ガイドライン草案は昨年あったが、実際の改善課題が先行したため公式公開が遅れた状態 |
| 目標 | ユーザー基盤、利用種類、利用頻度の拡大のために共通ユーザー体験構造を構築 |
| 期待効果 | 実験速度向上、チーム間の再議論削減、MINI App品質とUX一貫性確保、KPI責任明確化、CPオンボーディング速度向上 |
| 今必要な理由 | MINIエコシステムが拡大する状況で外部公開ガイドがないと、オンボーディング、レビュー、コミュニケーションが人依存で繰り返される可能性 |
| ポリシー構造 | `L1. Platform Surface UX Policy`、`L2. MINI App Design Guidelines`、`L3. Service Behavior UX Policy`に分けて管理 |
| 運営方式 | 一度発行して終わりにせず、ポリシー定義 → サービス適用 → ユーザー指標 / リサーチ検証 → ポリシー更新の順で運営 |
| ロードマップ | P0原則合意、P1 Platform Surface UX Policy / Header Guideline、P1.5 MINI App Design Guideline作成、P2 Service Behavior UX Policy作成、P3 Service Behavior UX Policy発行 |

### 方向性ウィキで現在のプロジェクトと繋がる部分

- 現在ローカル文書の`Header`優先進行は方向性ウィキの`P1`段階と繋がる。
- Developer Siteのイメージ変更とIA改善も`P1`段階で一緒に検討すべき項目として整理されている。
- 同一ブランド内複数MINI App許容基準と運営方式は`L3. Service Behavior UX Policy`の`3-A 共通動作基準`に入れられるポリシー主題である。
- したがって今週のユーザーリサーチ結果はHeader Guidelineとは別に、後続Service Behavior UX Policy作成の根拠として活用できる。

## MINI App運営ポリシーリサーチ更新

| 項目 | 現在の状態 |
| --- | --- |
| 関連Slack | [MINI App Operating Policy research thread](https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1781658404809679) |
| 関連設問ウィキ | [MINI App運営ユーザーリサーチ設問文項](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4243908582) |
| 確認主題 | 同一ブランド内で注文、クーポン、メンバーシップ等がそれぞれ別のMINI Appとして運営される構造をユーザーが自然に理解するかを確認 |
| 現在の状態 | 今週からユーザーリサーチ進行中 |
| ポリシー提案方向 | リサーチ結果をもとに同一ブランド内複数MINI App許容基準と運営方式の更新を提案 |
| ポリシー接続位置 | `L3. Service Behavior UX Policy`の`共通動作基準`候補 |

### 協議で先に合わせる項目

| 協議項目 | 確認内容 | 決定成果物 |
| --- | --- | --- |
| UX/UIガイドラインポリシー更新方向性協議 | 今回の更新でどのポリシーを優先修正するか確認 | UX/UIガイドラインポリシー更新項目 |
| UX/UIガイドライン更新要求事項反映 | 既存の会議、Slack、開発質疑から出た要求事項をポリシー項目として反映するか確認 | 反映対象要求事項リスト |
| 社内/外範囲区分 | LDSとDeveloper Siteにそれぞれどこまで公開するか区分 | 社内用 / 外部公開用範囲基準 |
| Developer Site / Console区分 | 文書公開項目と実際のConsole機能変更項目を分離 | Developer Site反映項目 / Console更新項目 |
| 開発ガイド更新項目チェック | Feature Flag On/Off、Value値変更、UIコンポーネントデフォルト値変更可否確認 | Dev Guide更新必要事項 |
| Left Button Area検討 | Feature Flag制御のみで可能か、Console改善が必要かを確認 | LIFF PM議論結果 |

### R&R最新基準

| Role | 主要責任 | 協議必要事項 |
| --- | --- | --- |
| MUX | UX/UIガイドラインポリシー範囲定義、コンテンツ構造決定、ポリシー方向管理 | LDS / Developer Siteに反映するポリシー範囲確定 |
| PM | 全体スケジュール管理、意思決定整理、stakeholder sync、wiki / Slack管理 | 各Taskの Owner / Supporter / 完了基準整理 |
| LIFF PM | Tech Reviewリーディング、Developer ConsolおよびFeature Flag影響度確認 | `Full-Flex Translucent`、`Left Button Area`等開発影響範囲確定 |
| LIFF Dev / Native Dev | UIコンポーネントデフォルト値変更可否、Feature Flag / Value値変更影響度確認 | 実際の開発対応可能範囲とリスク共有 |
| LDS PM | LDS内公開位置、IA構造、コンテンツ構成協議 | LDSに入るポリシー範囲と公開方式確定 |
| CBD | Developer Site公開位置および公開プロセス調整、Console更新が必要な場合の対応 | 外部公開用文書目次、作成範囲、公開スケジュール確認 |
| Dev Doc Writers | Developer Site用コンテンツ草案作成・レビュー対応 | 作成担当者、草案スケジュール、CC範囲確認 |
| PR Reviewer | 社内 / 外部公開前コンテンツレビュー | 社内用レビューと外部公開用レビュー基準の分離 |

### Task別実行基準

| Phase | Task | Owner | Supporter / Reviewer | Output | 完了基準 |
| --- | --- | --- | --- | --- | --- |
| Scope | UX/UIガイドラインポリシー更新範囲定義 | MUX | PM | UX/UIガイドラインポリシー項目 | 方向性、要求事項、社内/外範囲、開発チェック項目整理完了 |
| Tech Review | UX/UIポリシー変更に伴う技術影響度検討 | LIFF PM | MUX, LIFF Dev, Native Dev, PM | 技術影響度検討結果 / Developer ConsoleおよびFeature Flag更新項目 | UIコンポーネントデフォルト値変更、Feature Flag、Console更新必要範囲整理完了 |
| Tech Review | Dev開発ガイド更新必要範囲確認 | LIFF Dev / Native Dev | PM | Dev Guide更新必要事項 | Developer SiteおよびLUIガイド反映項目整理完了 |
| Content - LDS | LDS内ポリシー反映位置協議 | MUX / LDS PM | LDS PM | LDS反映位置候補・最終位置 | LDS IA構造とコンテンツ構成決定 |
| Content - LDS | LDS用コンテンツ作成 | LDS PM | MUX | LDS用コンテンツ | LDS Writer依頼またはMUX主導作成完了 |
| Content - Developer Site | Developer Site内ポリシー反映位置協議 | Dev Doc Writers | CBD | Developer Site反映位置候補・最終位置 | 外部公開用目次と作成範囲確定 |
| Content - Developer Site | Developer Site用コンテンツ作成 | CBD / MUX | Dev Doc Writers | Developer Site用コンテンツ | Dev Doc Writers草案作成後MUXレビュー完了 |
| Review | コンテンツ公開前社内レビュー | MUX | PR Reviewer | 社内内部用コンテンツ PRレビューコメント | ポリシー範囲、開発影響度、公開位置確認完了 |
| Review | コンテンツ公開前外部公開用レビュー | MUX | PR Reviewer | 外部公開用コンテンツレビューコメント | 外部公開文言、表現、リンク、ポリシー範囲確認完了 |
| Publish | LDSコンテンツ公開 | LDS PM | MUX | LDS更新完了 | 確定した位置にLDSコンテンツ公開完了 |
| Publish | Developer Siteコンテンツ公開 | CBD | MUX | Developer Site更新完了 | 公開依頼日に合わせてコンテンツ更新完了 |
| Publish | Developer Console更新 | CBD | LIFF PM, PM | Developer Console更新完了 | UX/UIポリシーガイドラインに従ったConsole更新完了 |
| Follow-up | 公開後反映状態確認・共有 | MUX | - | 後続課題リスト | LDS / Developer Site / Developer Console反映状態共有完了 |

## 影響範囲 / 依存関係

- `MUX`が管理するUX原則と既存`Header Guideline`草案の影響範囲
- `LIFF PM / LIFF Dev / Native Dev`の技術影響度検討結果への依存
- `Feature Flag`と`Developer Console`で実際に制御可能な項目確認への依存
- `CBD`の`Developer Site`公開構造、レイアウト、イメージ反映方向への依存
- `LDS PM`のLDS内公開位置とIA構造決定への依存
- `Full-Flex View`、`Redirect to MINI`、metadata、common UI関連後続プロジェクトとの整合性への依存

## 現在の確認ポイント

- 上位概念は`Headerポリシー`だけでなくより広い`UX policy/guideline`として説明する方が適切という合意がすでにある状態
- 今ラウンドの実質的な最初の公開範囲は`Header`に整理された状態
- UX担当者とはProject Task wiki更新方向と推進方式について1次協議完了
- `Header Guideline Content Checklist`はUX担当者レビュー完了状態であり、提案方向に大きな異議なし
- `Developer Site / Developer Console / Family Service(LDS)`別の含める範囲を分ける基準表は`Checklist v12`に反映された状態
- `Developer Site`はガイドラインを載せる文書チャネルであり、`Developer Console`は実際の機能変更が必要な項目として分離済み
- `Full-Flex Translucent`のようにConsole更新が必要な項目はTech Reviewに含め、LIFF PMが主導しMUXとPMがSupporterとして対応する方向に異議なし
- `Left Button Area`はConsole改善が必要か、Feature Flag制御のみで十分かをLIFF PMと追加議論必要
- `MINI App運営ポリシー`はユーザーリサーチ結果をもとに同一ブランド内複数MINI App許容基準と運営方式の更新を提案するフローに整理
- この運営ポリシーは方向性ウィキ基準`L3. Service Behavior UX Policy`の後続ポリシー項目として接続可能
- `Entry Point`は進行中タスクの影響が多く今すぐ一緒に開くには重い状態
- `Common UI`は別のまとめとして分ける必要があるほど残り項目が多い状態
- `Developer Site`反映は文書品質だけでは解決されず`CBD / Dev Doc Writers`の整合が必要な状態
- LDS反映は`LDS PM`と公開位置およびIA構造を先に合わせなければならない状態

## 公開対象 / ロールアウト条件

- `MINI開発チーム`: ポリシー + 開発時に参考にすべき範囲中心の公開
- `Family Service`: 適用可能なUXルールと例外基準中心の公開
- `3rd party CP`: 外部公開可能な最小ポリシーと使用ルール中心の公開
- 外部公開前には対象別抜粋基準、検討主体、公開チャネルが先に整理される必要がある状態

## 現在の基準で把握すべき未確定事項

- `Target Version` `TBD`
- `Header`以降`Entry Point / Common UI`をいつ続けて開くか`TBD`
- 対象別公開範囲checklistはレビュー完了。実際の公開用目次と文書フォーマットは後続整理必要
- `Developer Site`反映レイアウトとイメージポリシー`CBD`整合必要
- `Developer Console`更新対象の`Left Button Area`含める否か`TBD`
- `Feature Flag`で制御可能な範囲`LIFF PM`確認必要
- 公開前の追加レビュー手順の要否確認必要

## 仕様変更事項

### 現在の追跡メモ

| 日付 | 内容 | 備考 |
| --- | --- | --- |
| `2026-05-20` | UX/UI syncで共通ポリシープロジェクト再推進決定 | `Full-Flex View`ポリシー混乱が直接のきっかけ |
| `2026-05-20` | `Header`を1次範囲として優先進行決定 | `Entry Point / Common UI`は後続分離 |
| `2026-05-20` | Slack threadで`Header`より上位概念である`UX policy/guideline` framingが必要との意見整理 | プロジェクト説明軸の修正 |
| `2026-05-20` | `2026-05-22` weekly mtg、`2026-05-26` detailed discussion agenda slotの確保 | kick-off準備段階 |
| `2026-06-04` | Project Task wiki `v4`反映 | `Scope / Tech Review / Content / Review / Publish / Follow-up`実行ステップ整理 |
| `2026-06-04` | UX担当者とDeveloper Console / Developer Site分離表記協議完了 | [Slack](https://group-workers-hub.slack.com/archives/C08DKSGGEES/p1780388531446959) |
| `2026-06-04` | `Header Guideline Content Checklist`レビュー完了 | UX担当者提案方向に大きな異議なし。Developer Site / Console分離内容補完完了 |
| `2026-06-04` | Tech ReviewはLIFF PM主導、MUXとPM Supporter方向に整理 | `Full-Flex Translucent`等Console更新項目含む |
| `2026-06-04` | `Left Button Area`はLIFF PMとの追加議論必要項目として維持 | Feature Flag制御可否確認必要 |
| `2026-06-17` | プロジェクト方向性ウィキ確認・要約反映 | `MINI Common UX Policy & Guideline`をL1 / L2 / L3構造で管理 |
| `2026-06-17` | MINI App運営ポリシー ユーザーリサーチ進行・ポリシー提案フロー反映 | 同一ブランド内複数MINI App許容基準 / 運営方式更新候補 |
| `2026-06-24` | Project Direction wiki `Key Milestone` tracking comment更新 | `IN PROGRESS`、target `TBD`、Tech Review / LDS / CBD next action記録 |

## 次のステップ

- `2026-06-16`週次会議でプロジェクト推進のためのR&R、背景、目標の再共有・協議
- MINI App運営ポリシー ユーザーリサーチの進行状況と結果の確認
- 同一ブランド内複数MINI App許容基準と運営方式ポリシー提案草案の準備
- `LIFF PM`とTech Review範囲の確認
- `Full-Flex Translucent` Console更新必要範囲の確認
- `Left Button Area`のConsole改善要否とFeature Flag制御可能範囲の確認
- `LDS PM`とLDS公開位置およびIA構造の協議
- `CBD / Dev Doc Writers`とDeveloper Site目次、作成範囲、公開スケジュールの協議
- チェックリスト基準でUX/UIガイドライン更新要求事項をポリシー項目、社内用範囲、外部公開用範囲に分離
