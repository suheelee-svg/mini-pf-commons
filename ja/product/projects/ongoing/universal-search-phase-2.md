<!-- auto-translated: 2026-07-20 -->
---
name: "Universal Search (Phase 2)"
status: "DESIGN"
target: "TBD"
startDate: "2026-04-28"
endDate: ""
pic: "김소정"
domain: "PLATFORM"
expectedImpact: "SLM依存の縮小とMINI APIベースの検索・推薦運用の一元化、ソート・メタデータ改善によるMINI探索効率・流入強化"
wikiUrl: "https://wiki.workers-hub.com/pages/viewpage.action?pageId=4062650936"
last_updated: 2026-07-20
milestones:
  devStart: ""
  devEnd: ""
  qaStart: ""
  qaEnd: ""
---

# Universal Search (Phase 2) Spec & Status

- Local alias: `Universal Search (Phase 2)`
- Year: `2026`
- PIC: `김소정`
- Document Category: `企画仕様 / 状態追跡 / 履歴基準文書`
- Target Reader: `企画 / 開発 / QA / 検索運用 / MINI PF Server / Universal Search`
- Primary Source: [MINI PF - Universal Search (Phase2)_MINI Search Enhancement](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4062650936) (`pageId=4062650936`, `v47`)
- Source Updated At: `2026-07-20 KST確認基準: primary wiki v47 維持 / 先週 wrap-up セクション反映`
- スキル実行日: `260720`

## スキル実行時の更新1行要約

- `v47基準でPhase 2はMINIとUniversal Searchを分離せず共通構造で進め、今回の更新は先週のAPI文書受領 / kick-off共有 / UTM follow-upを週次セクションに反映`

## 一目で確認

| 項目 | 内容 |
| --- | --- |
| 企画書状態 | `DESIGN` |
| プロジェクト状態 | `DESIGN`、デザインガイド準備中 |
| 日程メモ | `2026-07-31 デザイン初案共有目標`、`2026年8月第2週デザインガイド提供目標` |
| 関連チケット | `LINEPLAN-82463`、`MINIPF-103`、`CONSULTINGDD-339` |
| 主な変更軸 | `MINI APIへの切替`、`検索結果ソート変更`、`メタデータ表示`、`推薦MINI検索結果API変更`、`UTMはMINI PF APIが提供`、`Entry Page推薦MINI / 新規UTS Spec Out` |
| 現在覚えておくポイント | `6/8時点ではMINIとUniversal Searchの分離方向を検討`、`6/16開発会議後、現在構造を維持して両方の検索に同時反映する方向へ転換`、`7/15 Red updateでMVP scopeを縮小` |

## 文書目的

- Universal Search Phase 2の最新仕様、状態、変更背景を1つの文書で再確認するための基準文書
- Wiki本文、History、会議録、Slack決定が異なって見える場合に、どの基準を優先するかを残すための文書

## この文書で直接答えられる質問

- Phase 2で実際に残っている仕様と除外された仕様は何か
- MINIとUniversal Searchを分離しようとしていた方向が、なぜ共通反映方向に変わったのか
- 7/15仕様変更の背景と後続アクションは何か
- APIとデザインで何を準備する必要があるか

## 適用範囲 / 非対象

| 区分 | 内容 |
| --- | --- |
| 適用範囲 | MINI検索結果提供構造を`SLM`中心から`MINI API`ベースへ切り替え |
| 適用範囲 | Universal SearchとMINI Tab検索に同じ検索結果構造とメタデータ表示方針を適用 |
| 適用範囲 | 検索結果ソートを最新順中心から利用ユーザー数ベースのソートへ変更 |
| 適用範囲 | 推薦MINI検索結果をSLM keywordベースからMINI Tab Daily Top Trends rankingベースへ変更 |
| 適用範囲 | Category / Description / Text Badgeを検索結果に表示 |
| 適用範囲 | Universal Search / MINI Tab Search流入計測用UTMをMINI PF APIから提供 |
| 非対象 | Search Query Highlighting |
| 非対象 | Category Sub-tab |
| 非対象 | MINI Tab Search Entry Page内の推薦MINI App最大10件表示 |
| 非対象 | Entry Page推薦MINI App用の新規Click / Impression UTS |
| 後続範囲 | Phase 3でのパーソナライズ検索、データ活用、検索構造分離の再検討 |

## 状態現況

- Primary wikiは`v47`基準で`Red0715 Updated`履歴と`OA-LIFF inclusion`明確化履歴が追加された状態
- Wiki Statusは`DESIGN`で管理
- `ongoing.md`のactive project statusはまだ`DEV`だが、project-specific primary wikiと最新依頼基準では本書は`DESIGN`として管理
- 2026-07-14会議でUniversal Search側は、APIインターフェースとデザインガイドが出た後に日程検討が可能と回答
- API文書は2026-07-13 Slack基準で実装メモwikiが共有されているが、整理済みの最終API文書とは見なしにくい状態
- デザインは2026-07-31初案共有、特別な問題がなければ2026年8月第2週にデザインガイド提供目標

## 背景

- Phase 1分析の結果、MINIをより前に表示するだけでは検索成果を大きく変えにくいことが確認された
- 既存Search / SLM中心構造では、MINIが望むソート、推薦、メタデータ表示を柔軟に反映しにくかった
- 2026-06-08の議論ではAPI切替とUI変更を分離し、MINI Tab検索中心に先に改善する方向が提案された
- 2026-06-16開発会議で、現在MINI Tab検索がUniversal Searchモジュールを使用しているため、完全分離は開発・運用コストが大きいことが確認された
- その結果、Phase 2はMINIとUniversal Searchを分離せず、現在構造を維持したまま両方の検索体験へ同時に反映する方向へ転換された
- 2026-07-14会議では、開発責任範囲と管理リスクを減らすため、Entry Page推薦MINI表示とそれに必要な新規UTSをMVPから除外することが決定された

## 課題

### 1. 既存検索結果運用構造の限界

- SLM中心構造のため、MINI要件を反映するたびにMINI PFとUniversal Search双方の作業が繰り返される状態
- 検索結果の表示情報、推薦結果、ソート基準をMINIが直接管理しにくい構造
- SLMに保存された情報だけではDescription / Category / Text Badgeのような拡張情報表示が制限される状態

### 2. 検索結果を選択する根拠の不足

- 検索結果にMINI Appの性質を素早く判断できる情報が不足している状態
- ユーザーがどのMINI Appを先にタップすべきか判断するのに時間がかかる構造
- 最新順中心のソートにより、実際によく使われるMINI Appが下部に位置する可能性がある構造

### 3. 日程確定前の先行条件不足

- Universal Search側の日程はAPIインターフェースとデザインガイド確認後に検討可能な状態
- API共有スレッド基準の実装メモはあるが、最終スキーマとプロトコル整理が追加で必要な状態
- デザインガイドがまだ出ていないため、client開発工数の協議が難しい状態

## 目標

- Search / SLM依存を減らし、MINI APIベースの検索構造へ切り替える
- よく使われるMINI Appがより見つかりやすくなるよう、検索結果ソート基準を変更する
- Universal SearchとMINI Tab検索の両方でCategory / Description / Text Badgeを表示する
- 推薦MINI検索結果をDaily Top Trends rankingベースへ変更し、推薦結果の鮮度と運用性を改善する
- UTMをMINI PF APIから提供し、Universal SearchとMINI Tab検索の流入を区分して計測する

## KPI / Expected Impact

| 指標 | 仮説 / 目標 | 基準値 / 備考 |
| --- | --- | --- |
| `MINI Search Click UU` | MINI API切替とソート変更により検索経由のMINI流入を拡大 | `Search MINI inflow ratio + N%`、目標値`TBD` |
| `MINI検索結果CTR` | 利用ユーザー数ベースのソートとメタデータ表示により結果クリック率が上昇 | `CTR +5%`初案、追加検証が必要 |
| `CSM領域推薦MINI CTR` | 固定運用ではなくMINI Tab rankingベースの推薦により推薦領域の反応が増加 | `CTR +10%`初案、現在scopeではResult Page推薦検索結果中心 |
| `MINI App Session` | 検索品質と推薦探索改善により、最終的なMINI App sessionが増加 | `MINI App Session + N%`、目標値`TBD` |

### 現在の企画書上のデータ根拠

| 根拠 | 現在数値 / 状態 | 解釈 |
| --- | --- | --- |
| Phase 1結果 | MINI / Service CTRは一部上昇したが、全体検索改善は限定的 | 単純な表示位置変更だけでは不十分 |
| 最近のMINI検索語クリック | `Chat tab 日平均1,950名`、`Home tab 日平均982名` | 固定推薦だけでは十分な選択行動を作りにくい |
| MINI検索結果クリックユーザー | 日平均`4,137名` | 結果情報とソート変更の影響を確認できる規模がある |
| MINI検索結果CTR | `Chat tab 10.8%`、`Home tab 7.9%` | 検索結果品質改善の基準値として活用可能 |
| MINI Tab Searchクリック | `2026年5月累計1.3M` | 検索入口自体の利用規模が大きい |
| Metadata Survey | クリック意向`28.2% -> 60.4%`、`+32.2%p` | Description / Badgeなどの情報が選択判断に役立つ |

## 仕様

このセクションはprimary wiki `Specification`の`Scope`と`Detail`をStage 2詳細要件の観点で再整理した基準である。原文に番号がある項目は`Spec No`を維持する。

### Specification Scope

| Scope軸 | 原文基準 | 現在反映 / 確認状態 |
| --- | --- | --- |
| Supported Region | `JP`、`TW/TH/Others` | `JP`はMINI API切替対象、`Others`は原文基準でSLM維持 |
| Supported Device | `Android SP`、`Android Secondary login`、`iOS SP`、`iPad Primary login`、`iPad Secondary login`、`DT` | 原文Scopeに項目はあるがsupport値は空欄。QA / Client検討が必要 |
| Supported Mode | `Dark mode`、`Landscape mode / Large Screen`、`Liquid Glass`、`Theme`、`Accessibility` | 原文Scopeに項目はあるがsupport値は空欄。デザインガイドとQA基準が必要 |
| Supported MINI LIFF Service Type | `MINI App (3rd party) - Verified`、`MINI App (3rd party) - Unverified`、`Legacy MINI App`、`Family Service (1&2nd party)`、`Other 3rd Party LIFF`、`OA-LIFF` | `MINI App`、`Family Service`、`OA-LIFF`の包含可否確認が必要。v47でOA-LIFF inclusion明確化履歴あり |
| Supported LIFF / non-LIFF | `LIFF`、`non-LIFF (IAB)` | 原文Scopeに項目はあるがsupport値は空欄。遷移URL / 実行方式の確認が必要 |
| Supported Search Service | `MINI Tab Search Entry Page`、`MINI Tab Search Result Page`、`Universal Search Entry Page`、`Universal Search Result Page` | 現在MVPはResult Page中心。Entry Page推薦MINIはSpec Out |
| Supported Search Collection | `All`、`MINI`、`Others` | 原文Scopeに項目はあるがsupport値は空欄。MINI結果 / 推薦MINI結果中心に確認が必要 |

### Spec Index

| Path | Page / Surface | Spec No | 項目 | 状態 |
| --- | --- | --- | --- | --- |
| Path 1 | MINI API / Search backend | `1-001` | MINI検索結果提供方式変更 | In scope |
| Path 1 | MINI API / Search backend | `1-002` | MINI API DATA | In scope |
| Path 1 | Country / App version | `1-003` | Country & App Version | TBD / 開発中確認 |
| Path 2 | Result Page | `2-001` | 検索結果ソート変更 | In scope |
| Path 3 | Result Page metadata | `3-001` | Category表示 | In scope |
| Path 3 | Result Page metadata | `3-002` | Description表示 | In scope |
| Path 3 | Result Page metadata | `3-003` | Text Badge表示 | In scope |
| Path 4 | Result Page recommended MINI | `4-001` | 推薦MINI選択時の検索結果呼び出しAPI変更 | In scope |
| Path 5 | Entry Page recommended MINI | `5-001` | 推薦MINI App表示 | Spec Out |
| Path 5 | Entry Page recommended MINI | `5-002` | 推薦MINI選択時の遷移 | Spec Out |
| Path 6 | UTM Parameter | `6-001` | Universal Search流入UTM | In scope |
| Path 6 | UTM Parameter | `6-002` | MINI Tab Search流入UTM | In scope |
| Path 7 | UTS | `7-001` | 推薦MINI App Click Event | Spec Out |
| Path 7 | UTS | `7-002` | 推薦MINI App Impression Event | Spec Out |

### Path 1. MINI API切替

#### Spec 1-001. MINI検索結果提供方式変更

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | Universal Search / MINI Tab検索結果提供構造 |
| ユーザーアクション / トリガー | ユーザーがUniversal SearchまたはMINI Tab SearchでMINI関連検索語を入力 |
| 基本動作 | MINI検索結果データを既存`SLM`ではなく`MINI API`から取得 |
| As-Is | `SLM`でMINI / Family Service検索結果を提供 |
| To-Be | `MINI API`でMINI / Family Service検索結果を提供 |
| ポリシー | Family ServiceはMINI APIに含める。既存SLMでサポートしていたJP Family Service検索listをAPI切替時に維持するか確認が必要 |
| 例外 / エラー | 原文に別途明記なし。API失敗時に既存Universal Search fallbackを適用する範囲の確認が必要 |
| 備考 / History | `Blue0622 Updated`: APIとUIを分離せず、Universal Searchと共通適用する方向で再整理 |

##### 開発確認依頼事項

- 既存SLMでサポートしていたJP Family Service listをMINI APIで同一に返す必要があるか確認
- API失敗時にSLM fallbackを適用するか、またはUniversal Search既存エラー仕様に従うか確認

#### Spec 1-002. MINI API DATA

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | MINI API response / Universal Search Client表示データ |
| ユーザーアクション / トリガー | 検索結果または推薦MINI結果を表示するためにMINI API responseを受信 |
| 基本動作 | MINI APIは検索結果表示、遷移、メタデータ表示、検索対象判定に必要なデータを提供 |
| ポリシー | 下記データは原文上「仕様側で必要なデータ中心に任意記載した内容」であり、最終API WIKI整理版の確認が必要 |
| 例外 / エラー | Metadata Migrationが完了していないMINI Appは`Description`、`Category`、`Text Badge`値がない場合がある |
| 備考 / History | `Red0715 Updated`: 現在MINI PFで開発中のMINI PF API仕様整理版を追加予定 |

| Data | 原文基準要件 |
| --- | --- |
| `Status` | SLMの`searchable`フィールドを基準に検索結果表示可否を判断。`(PUBLISHED)` |
| `MINI App Name` | Channel Name情報で表示。LINE設定言語に応じて多言語表示。例: EN / JP名の分岐 |
| `MINI App Icon` | Channel icon情報で表示。値がない場合は基本default値を適用 |
| `MINI App URL` | 特定MINI App選択時に遷移するURL |
| `Search Country` | LINEアカウント国基準。日本アカウントユーザーは`search country = JP`の検索結果のみ照会可能。SLM `category > country`情報としてmigration |
| `Search Keyword` | ユーザー入力検索語と設定検索語が一致する場合に検索結果として返却。SLM `Search keyword`値としてmigration |
| `Description` | MINI Appの1行紹介。LIFF Admin登録値を活用。Metadata Migration projectと連携 |
| `Category` | MINI Appカテゴリ。LIFF Admin登録値を活用。Metadata Migration projectと連携 |
| `Text Badge` | MINI Appを説明するタグ。LIFF Admin登録値を活用。Metadata Migration projectと連携 |

##### 開発確認依頼事項

- `Status`判定はchannel statusではなくSLM `searchable`基準であるという原文Back-End Dev CommentをAPI仕様に明記するか確認
- `Search Keyword` migration対象と多言語 / 表記ゆれ処理範囲の確認
- `Description`、`Category`、`Text Badge`のnull / empty response表現方式の確認

#### Spec 1-003. Country & App Version

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | API routing / rollout condition |
| ユーザーアクション / トリガー | ユーザーが検索を実行するとき、アカウント国とclient version条件により検索結果APIを決定 |
| 基本動作 | 原文基準で`JP`とversion条件により`MINI API`または`SLM`を使用 |
| ポリシー | `JP`はtarget version以上でMINI API、target version未満はSLM。`Others`はall versionでSLM |
| 例外 / エラー | 実際のAPI開発過程でissueがある場合、client update version別に既存APIとMINI APIを分岐管理 |
| 備考 / History | 原文target versionはProject Informationで`TBD`。Spec表には`JP >= 15.16.0 (TBD)`として残っているが、最新targetは別途確定が必要 |

| Country | App version | API |
| --- | --- | --- |
| `JP` | `>= target version` | `MINI API` |
| `JP` | `< target version` | `SLM` |
| `Others` | All version | `SLM` |

##### 開発確認依頼事項

- Project Informationの`Target Version = TBD`とSpec表の過去version表記の間で最新基準整理が必要
- 下位バージョンまで一貫変更可能か、API開発中のissue確認後に確定が必要

### Path 2. Result Page: 検索結果ソート

#### Spec 2-001. 利用ユーザー数が多い順への検索結果ソート変更

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | Universal Search Result Page / MINI Tab Search Result Page |
| ユーザーアクション / トリガー | ユーザーが検索語入力後にMINI検索結果一覧を確認 |
| 基本動作 | 検索結果を最新順ではなく、利用ユーザー数が多いMINI App順にソート |
| As-Is | 最新順。SLM `serviceID`増加基準。Old -> New serviceID increased |
| To-Be | DAU + MAUが高いMINI App順。利用ユーザー数が多い順 |
| ポリシー | 1日1回データ更新。ソート式初案は`(similarity score) + {(DAU) + (MAU / 30)} / (constant value)` |
| 例外 / エラー | `constant value`、batch source、更新失敗時fallbackは原文では未確定 |
| 備考 / History | 下位検索結果CTRが低く、検索結果ordering自体がCTRに影響するという分析根拠に基づく |

##### 開発確認依頼事項

- `similarity score`、`DAU`、`MAU`、`constant value`の計算主体とsource table確認
- 1日1回更新失敗時に既存rankingを維持するのか、SLM order fallbackか確認
- 同点処理、新規MINI AppのDAU/MAU不足時のソートポリシー確認

### Path 3. Result Page: メタデータ情報表示

新規情報表示以外のPaging、Error、検索結果呼び出しなどは既存Universal Search仕様に従う。

#### Spec 3-001. Category

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | Result Page検索結果item |
| ユーザーアクション / トリガー | ユーザーが検索結果一覧でMINI App itemを確認 |
| 基本動作 | MINI APIから取得した`Category`情報を表示 |
| ポリシー | XLTではなくAPIに内在する情報を使用 |
| 例外 / エラー | MINI App別Category情報がない場合は情報を非表示 |
| XLT / Message | XLT未使用 |
| 備考 / History | Metadata Migration projectと連携 |

#### Spec 3-002. Description

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | Result Page検索結果item |
| ユーザーアクション / トリガー | ユーザーが検索結果一覧でMINI App itemを確認 |
| 基本動作 | APIで提供されるDescription情報を表示 |
| ポリシー | 最大1行表示。2行表示は許容しない |
| 例外 / エラー | MINI App別Description情報がない場合は情報を非表示 |
| XLT / Message | XLT未使用。API提供値を表示 |
| 備考 / History | 省略表示基準は`N文字 (TBD)`を超過した場合に省略処理 |

##### 開発確認依頼事項

- iOS / Androidの1行基準、省略表示基準の文字数またはwidth基準の確定が必要
- Descriptionが空文字 / nullの場合の非表示処理方式確認

#### Spec 3-003. Text Badge

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | Result Page検索結果item |
| ユーザーアクション / トリガー | ユーザーが検索結果一覧でMINI App itemを確認 |
| 基本動作 | APIで提供されるText Badge情報を表示 |
| ポリシー | API内でMINI Appごとに最小0個から最大2個まで保持可能。保持情報数に応じて0〜2個表示 |
| 例外 / エラー | データがない場合は非表示 |
| XLT / Message | XLT未使用。API提供値を表示 |
| 備考 / History | データ提供順はText Badge登録順であり、MINI Tab表示順を遵守 |

##### 開発確認依頼事項

- API提供順と登録順が常に同一か確認
- 2個超過データが返る場合、clientで切るべきか、serverが最大2個のみ保証するか確認

### Path 4. 推薦MINI APP検索結果変更: Result Page

#### Spec 4-001. 推薦MINI選択時の検索結果呼び出しAPI変更

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | Result Page / 推薦MINI APP検索結果 |
| ユーザーアクション / トリガー | ユーザーが推薦MINI領域を選択 |
| 基本動作 | 推薦MINI選択時、SLMではなくMINI APIを呼び出して推薦MINI検索結果を表示 |
| As-Is | SLMで特定検索語`おすすめミニアプリ`を設定した場合に表示 |
| To-Be | MINI APIでMINI Tab Admin情報ベースの推薦結果を提供。`MINI Tab Daily Top Trends`のRanking情報only |
| ポリシー | 推薦MINI App情報は合計50件表示。検索結果メタデータ表示仕様はPath 3と同様に適用 |
| 例外 / エラー | 呼び出し失敗時はUniversal Search既存仕様に従う |
| 備考 / History | GreenDot開発によりClient check維持。Wallet Tab MINI Category Configuration Manual参照 |

##### GreenDot状態表

| 条件 | 結果 |
| --- | --- |
| 本アップデート完了時 | GreenDotを初回1回ON |
| 推薦MINI領域選択時 | GreenDot OFF |
| 推薦MINI領域をまだ選択していない場合 | GreenDotを継続維持 |
| その他条件 | OFF条件なし |

##### 開発確認依頼事項

- 推薦MINI 50件基準がranking category基準か、API response limit基準か確認
- 推薦MINI結果のpaging有無と50件超過 / 未満処理確認
- GreenDot ON/OFF状態の保存場所とreinstall / login状態変化時の維持ポリシー確認

### Path 5. 推薦MINI APP情報表示: Entry Page - MINI Tabからの検索Only

`Red0715 Updated`基準で、Kick-Off MTGにおいてUniversal SearchとMINI PFそれぞれの懸念事項を確認後、Spec Outとして決定された。

#### Spec 5-001. 推薦MINI App表示

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | MINI Tab Search Entry Page |
| 状態 | Spec Out |
| 以前の検討案 | MINI TabのDaily Top TrendsでのRanking情報提供。1位〜10位限定 |
| Client表示案 | MINI APIから取得した推薦MINI App情報を最大10件表示 |
| 表示要素 | Title、MINI App Icon、MINI App Name |
| ポリシー | Iconがない場合は基本default画像を表示。App NameはAPI内在情報を表示し、多言語対応を含む。最大2行表示、3行表示不可 |
| XLT / Message | Title XLT: iOS `TBD`、Android `TBD` |
| 除外背景 | Universal SearchはMINI PF APIを直接保存/管理する構造に運用・責任範囲の懸念。MINI PFはLIFFベースではない他プロダクトコード依存構造に保守責任の懸念 |

#### Spec 5-002. 推薦MINI選択時

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | MINI Tab Search Entry Page -> MINI App Browser |
| 状態 | Spec Out |
| ユーザーアクション / トリガー | ユーザーがEntry Page推薦MINI Appを選択 |
| 基本動作 | 該当MINI Appへ遷移 |
| ポリシー | 該当MINI AppのBrowserで`閉じる`を選択した場合、既存Entry Pageへ遷移 |
| 備考 / History | #5全体がMVP scopeから除外 |

### Path 6. UTM Parameter

`Yellow0611 Updated`基準で、MINI PF Serverと協議した結果、MINI APIでUTM Parameterを提供する。

#### Spec 6-001. Universal Search流入UTM

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | Universal Search -> MINI App / LIFF遷移 |
| ユーザーアクション / トリガー | ユーザーがUniversal Search検索結果からMINI App / LIFFへ流入 |
| 基本動作 | MINI APIがUniversal Search流入識別用UTM Parameterを提供 |
| ポリシー | `liff.utm_source=line`、`liff.utm_medium=universal_search`、`liff.utm_team=mini` |
| 目的 | Universal Searchベースの流入規模と現況確認 |
| 備考 / History | LIFF UTM Parameters基準との整合性確認が必要 |

#### Spec 6-002. MINI Tab Search流入UTM

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | MINI Tab Search -> MINI App / LIFF遷移 |
| ユーザーアクション / トリガー | ユーザーがMINI Tab検索結果からMINI App / LIFFへ流入 |
| 基本動作 | MINI APIがMINI Tab Search流入識別用UTM Parameterを提供 |
| ポリシー | `liff.utm_source=line`、`liff.utm_medium=mini_tab_search`、`liff.utm_team=mini` |
| 目的 | MINI Tab検索を通じた流入規模と現況確認 |
| 備考 / History | LIFF UTM Parameters基準との整合性確認が必要 |

### Path 7. UTS

`Red0715 Updated`基準で、#5 Entry Page推薦MINI App情報表示が除外されたため、追加UTSログも不要である。

#### Spec 7-001. 推薦MINI App Click Event

| 区分 | 内容 |
| --- | --- |
| 状態 | Spec Out |
| 以前の目的 | 推薦MINI Appに対するユーザー関心度とクリック誘導効果確認、実際のサービス流入現況確認、露出対比クリック転換率確認 |
| Source | `TBD` |
| 除外背景 | #5ソリューション除外により新規Click UTS不要 |

#### Spec 7-002. 推薦MINI App Impression Event

| 区分 | 内容 |
| --- | --- |
| 状態 | Spec Out |
| 以前の目的 | 推薦MINI App露出規模とユーザー到達現況確認、探索対比実際のサービス進入比率確認 |
| Source | `TBD` |
| 除外背景 | #5ソリューション除外により新規Impression UTS不要 |

## 影響範囲 / 依存関係

| 領域 | 依存内容 |
| --- | --- |
| MINI PF Server / LIFF Server | MINI API提供、OpenSearch query、SLM data daily batch同期、UTM提供 |
| Universal Search Server | 既存検索リクエスト構造とMINI API結果連携 |
| Universal Search Client | メタデータ表示、ソート結果表示、推薦MINI結果表示、GreenDot表示 |
| MINI Tab | Daily Top Trends ranking情報と検索入口 / 結果UX影響 |
| Metadata Migration | Description / Category / Text Badgeデータ品質とカバレッジ |
| Design | 2026-07-31初案、2026年8月第2週guide目標 |
| QA | Server / UI / QA assigneeが7/15 History基準で追加された状態 |
| PIA / DD | API、IU External Use、Solution reviewはwiki基準Done、追加データ活用は後続検討 |

## 現在確認ポイント

| 領域 | 現在確認済み内容 | 残り確認 / アクション | 根拠 |
| --- | --- | --- | --- |
| API文書 | 実装メモwiki共有済み | 最終API schema / protocol整理が必要 | [API共有Slack](https://group-workers-hub.slack.com/archives/C08P98ADE8Y/p1783989741850399) |
| デザイン日程 | 2026-07-31デザイン初案、2026年8月第2週guide目標 | デザインguide共有後にclient工数算定が必要 | [デザイン日程Slack](https://group-workers-hub.slack.com/archives/C08DKSGGEES/p1784022782970799?thread_ts=1777423744.546399&cid=C08DKSGGEES) |
| 下位バージョン対応 | 一括変更可能性はあるが未確定 | API開発中issue確認後にversion分岐有無を決定 | [2026-07-14会議録](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4390089637) |
| ソート計算式 | `DAU + MAU / 30`反映初案 | `constant value`、batch source、更新周期確定が必要 | Primary wiki `Specification` |
| Description / Text Badge | API値があれば表示、なければ非表示 | 省略表示基準とデザイン詳細確定が必要 | Primary wiki `Result Page: メタデータ情報表示` |
| GreenDot | アップデート完了後に初回1回ON初案 | 既存Universal Search green dotルールとの衝突有無確認が必要 | Primary wiki `推薦MINI APP検索結果変更` |
| Release Checklist | まだ未記入 | リリース前checklist作成が必要 | Primary wiki `Project Information` |

## サポート範囲 / ロールアウト条件

今回のPhase 2のサポート範囲は`JP`、`MINI検索結果`、`MINI APIで返却されるMINI App / Family Service`を中心に見る。
Entry Pageに新規推薦MINI UIを追加する案は除外されたが、既存推薦MINI進入後のResult Pageを構成するAPI変更は維持する。

### Supported Region

| Region | Support | 現在基準 | 確認必要 |
| --- | --- | --- | --- |
| JP | Supported | target version以上でMINI APIベース検索結果切替対象 | target version最終確定 |
| TW / TH / Others | Not supported in MVP | 既存SLMベース検索結果を維持 | 後続rollout有無 |

### Supported App Version

| App Version | API | 現在基準 | 確認必要 |
| --- | --- | --- | --- |
| JP `>= target version` | MINI API | target version以上でMINI API適用候補 | API開発中client影響確認後に確定 |
| JP `< target version` | SLMまたは分岐候補 | 現在構造上、一括変更可能性はあるが確定前 | issue発生時のversion別API分岐有無 |
| Others / all version | SLM | MVPでは既存検索構造維持 | グローバル拡張有無 |

### Supported Search Service

| Search Service | Support | 反映範囲 | 備考 |
| --- | --- | --- | --- |
| Universal Search Entry Page | Partial | 既存Entry構造維持、推薦MINI選択後のResult Page呼び出しsource変更 | 新規推薦MINI App UI追加は非対象 |
| Universal Search Result Page | Supported | MINI API結果、ソート、Category / Description / Text Badge表示を適用 | MINI結果領域基準 |
| MINI Tab Search Entry Page | Partial | 既存Entry構造維持 | 推薦MINI App最大10件の新規露出はSpec Out |
| MINI Tab Search Result Page | Supported | Universal Search Result Pageと同じMINI結果構造を適用 | MINI Tab検索結果基準 |

### Supported Search Collection

| Search Collection | Support | 反映範囲 | 備考 |
| --- | --- | --- | --- |
| All | Partial | All結果内のMINI結果にMINI API結果とメタデータ表示を適用 | MINI以外の結果は既存Universal Search仕様を維持 |
| MINI | Supported | MINI検索結果にMINI API、ソート、メタデータ表示を適用 | 中核適用collection |
| Recommended MINI result | Supported | MINI Tab Daily Top Trends rankingベースの推薦MINI 50件結果を表示 | 既存SLM keywordベース推薦結果を代替 |
| Others | Not changed | 既存Universal Search結果を維持 | 今回MVP変更対象外 |

### Supported MINI LIFF Service Type

| Service Type | Support | 現在基準 | 確認必要 |
| --- | --- | --- | --- |
| MINI App (3rd party) - Verified | Supported | MINI API検索結果対象 | API schema最終確認 |
| MINI App (3rd party) - Unverified | Supported | MINI API検索結果対象 | SLM `searchable` migration基準確認 |
| Legacy MINI App | Supported | 既存SLM検索対象維持およびmigration対象 | Legacyデータマッピング確認 |
| Family Service (1st / 2nd party) | Supported | 既存Universal Search Service tabに含まれるfamily serviceを維持するため、SLM dataをLIFF server DBへdaily batch同期 | family service listと表示ポリシー確認 |
| OA-LIFF | Conditional / 確認必要 | Family ServiceまたはSLM searchable migration範囲に含まれる場合のみサポート候補 | 単独OA-LIFFをMINI検索対象と見るか別途確認が必要 |
| Other 3rd Party LIFF | Not supported | MINI App / Family Service範囲外の一般LIFFはMVP対象外 | 後続拡張有無 |
| non-LIFF (IAB) | Not supported | LIFFベース検索結果切替範囲外 | 後続拡張有無 |

### Metadata / Excluded Scope

| 項目 | 現在基準 |
| --- | --- |
| Metadata表示 | APIに値がある`Category`、`Description`、`Text Badge`のみ表示 |
| Metadata未保有アプリ | 値がない項目は空領域を作らず非表示 |
| Entry Page推薦MINI | 今回MVP非対象 |
| 新規UTS | 今回MVP非対象 |

## 現在基準で把握すべき未確定事項

| 優先順位 | 未確定項目 | なぜ重要か | 必要な決定 / 確認 |
| --- | --- | --- | --- |
| P0 | target version | Universal Searchはtarget確定後の変更基準が高く、先行確定リスクがある | API / デザイン準備後に最終確定 |
| P0 | API schema / protocol | clientとserver工数算定の先行条件 | MINI PF Server / Universal Search Serverインターフェース確定 |
| P0 | デザインguide | client開発検討とtarget version協議の先行条件 | 2026-07-31初案、2026年8月第2週guide日程追跡 |
| P0 | Supported Service Type | OA-LIFF / Family Service / Legacy MINI App包含基準が検索結果とQA範囲に直接影響 | service type別検索対象有無の最終確認 |
| P1 | Supported Search Service / Collection | Entry Page非対象とResult Page適用範囲を区分しないと開発範囲が揺れる可能性 | Search Service / Collection別適用範囲を開発チーム確認 |
| P1 | 下位バージョン一元化 | 既存APIと新規APIの分岐管理有無に影響 | 開発中issue確認後に確定 |
| P1 | ソート計算式詳細 | 検索結果順序とdata freshnessに影響 | constant value / batch source / 更新周期確定 |
| P1 | 省略表示 / XLT | iOS / Android表示品質とQA項目に影響 | デザインguideとclient基準確定 |
| P1 | GreenDot詳細 | 既存Search UI通知ルールと衝突する可能性あり | 表示条件、OFF条件、QA基準確定 |

## 意思決定履歴

| 日付 | 根拠 | 意思決定 / 仕様反映 | 履歴メモ |
| --- | --- | --- | --- |
| 2026-06-08 | [MINI x Universal Search (Phase 2) Sync Up Meeting Note](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4275667236) | API切替とUI変更を分離し、MINI Tab検索中心に先に検討する方向を提案 | 検索データ/PII制約とUniversal Search UI影響範囲を減らす意図 |
| 2026-06-12 | [Slack: 初期分離方向補助議論](https://group-workers-hub.slack.com/archives/C08P98ADE8Y/p1781248760653239?thread_ts=1779770757.653439&cid=C08P98ADE8Y) | MINI検索データとUniversal Searchデータ活用制約を分離観点で整理 | 後続6/16開発会議で実構造基準に再検討 |
| 2026-06-16 | [2026-06-16 MINI PF Detailed Discussion meeting](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4265510031) | 現在構造を維持し、Universal SearchとMINI Tab検索に同時反映する方向へ転換 | 完全分離はUniversal Searchをもう1つ作るレベルの大きな作業という開発意見を反映 |
| 2026-06-22 | [Slack: Search Phase 2 Proposal thread](https://group-workers-hub.slack.com/archives/C08P98ADE8Y/p1782107244742379?thread_ts=1782107057.023599&cid=C08P98ADE8Y) | Phase 2方向を`現在のMINI x Universal Search関係維持`、`両方の検索体験を同時改善`として再共有 | HighlightingとCategory Sub-tab除外、メタデータ/推薦結果API/ソート改善を維持 |
| 2026-07-14 | [2026-07-14 MINI PF Detailed Discussion meeting](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4390089637) | Entry Page推薦MINI表示をMVPから除外し、1〜4番ソリューション中心に進行 | Universal SearchとMINI PF双方の責任境界と保守懸念を反映 |
| 2026-07-15 | Primary wiki `Red0715 Updated` | Solution #5 Spec Out、Solution #7新規UTSも同時にSpec Out | 7/14会議結果をwiki Historyと本文へ反映 |
| 2026-07-13 | [Slack: API文書共有thread](https://group-workers-hub.slack.com/archives/C08P98ADE8Y/p1783989741850399) | MINI API関連実装メモwikiを共有 | 整理済みAPI文書ではなく実装検討メモのためschema確定が必要 |
| 2026-07-14 | [Slack: デザイン日程確認thread](https://group-workers-hub.slack.com/archives/C08DKSGGEES/p1784022782970799?thread_ts=1777423744.546399&cid=C08DKSGGEES) | 2026-07-31デザイン初案共有、2026年8月第2週guide提供目標を確認 | デザインguide日程ベースで開発日程協議予定 |

## 仕様変更事項

### Wikiに明示された変更履歴

| 日付 | 内容 | 備考 |
| --- | --- | --- |
| 2026-04-29 | Wiki作成 | 初期作成 |
| 2026-06-02 | 不足仕様更新 | `UTS`、`API Response`追加 |
| 2026-06-05 | kick-off議論ポイント反映 | `0605 Updated` |
| 2026-06-11 | Search PM議論に基づきPhase 2をAPI updateとUI updateに分離 | 現在は過去履歴 |
| 2026-06-22 | 6/16開発会議以降、Universal SearchとMINI Tab検索を同時適用する方向に再整理 | `Blue0622 Updated` |
| 2026-07-15 | 7/14 kick-off結果を反映して仕様変更 | `Red0715 Updated` |

### 2026-07-15変更詳細

| 変更項目 | 最新反映 |
| --- | --- |
| Mockup #4 / 推薦MINI検索結果 | ユーザーリサーチ結果反映、client-side新規実装不要として整理 |
| Solution #5 | MINI Tab Search Entry Page推薦MINI表示Spec Out |
| Solution #7 | Solution #5除外に伴い新規UTSもSpec Out |
| 担当者 | Server、UI、QA assignee追加 |
| 下位バージョン | 一括変更可能性はあるがAPI開発中issue確認後に確定 |

## 次のアクション

| 優先順位 | Action | 確認対象 | 根拠 |
| --- | --- | --- | --- |
| P0 | MINI API schema / protocol整理版確保 | MINI PF Server / Universal Search Server | API共有Slack |
| P0 | 2026-07-31デザイン初案受領後、client開発検討を依頼 | UI / Universal Search Client | デザイン日程Slack |
| P1 | 下位バージョン一括適用可否確認 | Universal Search Client / Server | 7/14会議録 |
| P1 | GreenDot、省略表示、XLT詳細確定 | UI / Client | Primary wiki |
| P1 | Release Checklist作成 | PM / QA | Primary wiki |

## Source of Truth / Sync Basis

| Source | Current Basis | When It Wins | Last Checked |
| --- | --- | --- | --- |
| Primary Wiki | [pageId=4062650936](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4062650936), `v47` | 最新仕様本文とHistory基準 | 2026-07-16 |
| Meeting Notes | 2026-06-08、2026-06-16、2026-07-14会議録 | 方向変更背景と会議決定基準 | 2026-07-16 |
| Slack | API共有、デザイン日程、Search proposal thread | wikiにまだ反映されていないschedule / owner / follow-up基準 | 2026-07-16 |
| Jira | [LINEPLAN-82463](https://jira.workers-hub.com/browse/LINEPLAN-82463), [MINIPF-103](https://jira.workers-hub.com/browse/MINIPF-103), [CONSULTINGDD-339](https://jira.workers-hub.com/browse/CONSULTINGDD-339) | チケット状態、担当、review tracking基準 | 2026-07-16 |
| Roadmap / ongoing | [ongoing.md](/Users/user/aiwork/md/me/ongoing.md) | active project listと補助状態基準 | 2026-07-16 |
| 衝突処理原則 | Primary wiki v47と7/14会議録を優先 | 過去6/8分離案、既存Entry Page推薦MINI TBDメモ、過去UTS検討メモと衝突する場合 | 現在適用中 |

## Related Documents

| Type | Document | Role | Latest Basis |
| --- | --- | --- | --- |
| Project Wiki | [MINI PF - Universal Search (Phase2)_MINI Search Enhancement](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4062650936) | 企画 / 仕様基準 | `v47` |
| Meeting Note | [2026-07-14 MINI PF Detailed Discussion meeting](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4390089637) | 7/15仕様変更背景 | `v8` |
| Meeting Note | [2026-06-16 MINI PF Detailed Discussion meeting](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4265510031) | MINIとUniversal Search共通反映決定根拠 | `v14` |
| Meeting Note | [MINI x Universal Search (Phase 2)_Sync Up Meeting Note_260608](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4275667236) | API / UI分離検討の過去方向根拠 | `v7` |
| API Memo | [LIFF-890: Setup MINI search](https://wiki.workers-hub.com/pages/viewpage.action?pageId=2824579408) | MINI search backend実装メモ | `v17` |
| API Memo | [LIFF-890: SLM -> MINI API migration](https://wiki.workers-hub.com/pages/viewpage.action?pageId=3634728985) | SLM data syncとmigration実装メモ | `v17` |
| Analysis Wiki | [Universal Search Phase1 analysis](https://wiki.workers-hub.com/display/DataI/%5B2025-12%5D%5BApp+Update%5D+MINI+%7C+Universal+Search+Phase1) | Phase 1分析根拠 | Primary wiki link基準 |
| Local Policy | [Universal Search Roadmap and Constraints](/Users/user/mini-pm-docs/팀공통/projects/policy/mini-universal-search/04-roadmap-and-constraints.md) | 過去roadmap / 構造制約の補助根拠 | 2026-06-17 |
| Local Done | [Universal Search MINI API Migration](/Users/user/mini-pm-docs/팀공통/projects/done/universal-search-mini-api-migration.md) | Phase 2前API migration完了履歴 | DONE文書基準 |
| Jira | [LINEPLAN-82463](https://jira.workers-hub.com/browse/LINEPLAN-82463) | plan ticket / 全体追跡 | 確認必要 |
| Jira | [MINIPF-103](https://jira.workers-hub.com/browse/MINIPF-103) | MINI PF開発追跡 | 確認必要 |
| Jira | [CONSULTINGDD-339](https://jira.workers-hub.com/browse/CONSULTINGDD-339) | Solution review記録 | Wiki基準Done |
| Figma / Design | 確認必要 | 最新画面 / デザインguide基準 | 2026-07-31初案予定 |

## Communication Channels

| Thread | Topic | 主な要約 | 現在結論 / 反映位置 |
| --- | --- | --- | --- |
| [Slack: 初期分離方向補助議論](https://group-workers-hub.slack.com/archives/C08P98ADE8Y/p1781248760653239?thread_ts=1779770757.653439&cid=C08P98ADE8Y) | MINIとUniversal Search分離検討 | データ活用制約とUniversal Search構造分離可能性を整理したthread | 6/16会議以降、共通構造維持方向へ更新、`意思決定履歴` |
| [Slack: Search Phase 2 Proposal thread](https://group-workers-hub.slack.com/archives/C08P98ADE8Y/p1782107244742379?thread_ts=1782107057.023599&cid=C08P98ADE8Y) | 6/16会議後の方向再共有 | 現在のMINI x Universal Search関係を維持し、両方の検索体験を同時改善する方向を共有 | Highlighting / Category Sub-tab除外、メタデータ / 推薦結果API / ソート改善維持 |
| [Slack: API文書共有thread](https://group-workers-hub.slack.com/archives/C08P98ADE8Y/p1783989741850399) | MINI API資料共有 | 実装メモwikiとSLM -> MINI API migration wiki共有 | 最終API schema整理が必要、`現在確認ポイント` |
| [Slack: デザイン日程確認thread](https://group-workers-hub.slack.com/archives/C08DKSGGEES/p1784022782970799?thread_ts=1777423744.546399&cid=C08DKSGGEES) | デザインguide日程 | 2026-07-31デザイン初案共有、2026年8月第2週guide提供可能性確認 | 開発日程協議の先行条件、`状態現況`、`次のアクション` |

## 先週の業務 / 今週やること

- 基準週: `2026-07-13 〜 2026-07-17`
- 更新時刻: `2026-07-20 09:04 KST`

### 先週の業務
- `2026-07-14`: Phase 2参考用`MINI API`関連文書の場所を確認
- `2026-07-15`: `LIFF-890: Setup MINI search`、`SLM -> MINI API migration`文書受領
- `2026-07-16`: kick-off反映版をSearch / QA / デザイン / サーバー担当者に共有
- `2026-07-16`: デザイン初案7月末、デザインガイド8月第2週目標とserver sync-upフローを整理

### 今週やること
- 受領したMINI API文書とPhase 2要件の紐付け確認
- UTM Parameterの範囲をBokyungさんと整理後、Universal Search側の後続対応の要否を回答
- API spec受領後にserver日程とtarget versionを算定

### 週次根拠ファイル
- [daily-wrap-up-2026-07-14-1800-kst_wrap_up.md](/Users/user/aiwork/md/daily/26-07-14/daily-wrap-up-2026-07-14-1800-kst_wrap_up.md)
- [daily-wrap-up-2026-07-15-1006-kst_wrap_up.md](/Users/user/aiwork/md/daily/26-07-15/daily-wrap-up-2026-07-15-1006-kst_wrap_up.md)
- [daily-wrap-up-2026-07-16-1826-kst_wrap_up.md](/Users/user/aiwork/md/daily/26-07-16/daily-wrap-up-2026-07-16-1826-kst_wrap_up.md)

## メモ

- 本書はSearch wiki原文をそのままコピーする文書ではなく、次に状態と仕様変更理由を素早く再確認するためのローカル基準文書
- 2026-06-08のAPI / UI分離案は過去意思決定履歴として保管し、現在の実行基準は2026-06-16会議と2026-07-15 wiki update基準
- Entry Page推薦MINIと新規UTSは過去の`TBD`ではなく、現在は`Spec Out`基準
- 原文にないAPI schema、デザイン詳細値は推測せず`TBD`または`確認必要`として維持
