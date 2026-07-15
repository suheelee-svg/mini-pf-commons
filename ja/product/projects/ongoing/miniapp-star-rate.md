<!-- auto-translated: 2026-07-15 -->
---
name: "Rate Us"
status: "PLAN"
target: "26.17.0"
startDate: "2026-06-04"
endDate: ""
pic: "김소정"
domain: "UX"
expectedImpact: "推薦MINIの活性化のための信頼情報確保およびMINI App Session増加基盤の整備"
wikiUrl: "https://wiki.workers-hub.com/display/CommunicationCompany/LINE+MINI+PF+-+Rate+Us"
milestones:
  devStart: "2026-09-21"
  devEnd: "2026-10-02"
  qaStart: "2026-10-07"
  qaEnd: "2026-10-22"
owner: Jean.sjkim
last_updated: 2026-07-15
---

# Rate Us Spec & Status

- Local alias: `miniapp_star_rate`
- Year: `2026`
- PIC: `김소정`
- Document Category: `BluePLAN / 最終企画書 / 根拠整理 / 状態追跡`
- Target Reader: `企画 / UX / 開発 / データ分析`
- Published Wiki: [LINE MINI PF - Rate Us](https://wiki.workers-hub.com/display/CommunicationCompany/LINE+MINI+PF+-+Rate+Us)
- Related Jira: [LINEPLAN-83292](https://jira.workers-hub.com/browse/LINEPLAN-83292)
- Related Docs: `Research Result - Metadata Survey` (`pageId=4194710994`、`v102`)
- Related Meeting Note: [LINE MINI PF - Rate US_260710](https://wiki.workers-hub.com/display/CommunicationCompany/LINE+MINI+PF+-+Rate+US_260710)
- Source Updated At: `2026-07-10 KST確認`

## 一目でわかる

| 項目 | 内容 |
| --- | --- |
| 状態 | `BluePLAN` |
| ターゲットバージョン | `26.17.0` |
| 日程 | `Design ~ 2026-09-18`<br>`Dev 2026-09-21~2026-10-02`<br>`QA 2026-10-07~2026-10-22` |
| 関連チケット | [LINEPLAN-83292](https://jira.workers-hub.com/browse/LINEPLAN-83292) |
| 現在の段階 | `2026-07-10 UX/UIレビュー完了。MVPはAction Menu中心の星評価入力経路とデータ確保を優先し、強制popupは除外する方向で再整理中` |
| 核心根拠 | `MINI Tabユーザー利用行動`、`Metadata Survey`、`Action Menuクリック率`、`Favorite Nudge repeat_use条件`、`JP MINI App Session`、`JP Active verified MINI App規模`、`2026-07-09ワークショップフィードバック`、`2026-07-10 UX/UIレビュー` |
| 次のアクション | `MVP入力方式再整理`、`参加動機 / 軽い初回参加方式の検討`、`Action Menu grouping検討`、`Feature Flag運営ポリシー確認`、`XLT確定`、`PIA/Abuse/Accessibility/Release Checklist確認` |

## 最新Wiki記録

| 項目 | 内容 |
| --- | --- |
| Wiki Title | `LINE MINI PF - Rate Us` |
| Wiki URL | https://wiki.workers-hub.com/display/CommunicationCompany/LINE+MINI+PF+-+Rate+Us |
| Page ID | `4246657323` |
| Wiki Version | `v19` |
| PLAN JIRA Ticket | [LINEPLAN-83292](https://jira.workers-hub.com/browse/LINEPLAN-83292) |
| KPI方向 | `星評価収集段階`と`星評価露出段階`を分離。収集段階は`星評価入力実施率`と`星評価メタデータ確保率`、露出段階は`Trending Now CTR`、`検索結果CTR`、`Session`、`星評価露出カバレッジ`で管理 |

## 企画履歴

| 日付 | 内容 | リンク |
| --- | --- | --- |
| 2026-06-29 | PLAN Jira Epic生成および企画文書連携 | [LINEPLAN-83292](https://jira.workers-hub.com/browse/LINEPLAN-83292) |
| 2026-07-02 | `26.17.0`基準カレンダー日程反映 (`Design ~ 2026-09-18`、`Dev 2026-09-21~2026-10-02`、`QA 2026-10-07~2026-10-22`) | Dev/QA/Release Calendar確認 |
| 2026-07-02 | プロジェクト名`Rate Us`に変更および最終Wiki(v19)基準内容同期 | [LINE MINI PF - Rate Us](https://wiki.workers-hub.com/display/CommunicationCompany/LINE+MINI+PF+-+Rate+Us) |
| 2026-07-09 | バックログワークショップフィードバック反映。星評価参加動機、星評価活用、ユーザーフィードバック収集項目の拡張性検討が必要 | [Slack thread](https://group-workers-hub.slack.com/archives/C08DKSGGEES/p1782984656057449) |
| 2026-07-10 | UX/UIレビュー会議録共有。MVPは星評価入力経路とデータ確保を優先し、強制popupは除外。Action Menu構造と参加動機づけは後続検討 | [LINE MINI PF - Rate US_260710](https://wiki.workers-hub.com/display/CommunicationCompany/LINE+MINI+PF+-+Rate+US_260710) |

## 2026-07-10 UX/UIレビュー反映メモ

| 区分 | 反映内容 |
| --- | --- |
| ミーティング前フィードバック | バックログワークショップで`なぜ星評価をさせるのか`、`星評価をどこで活用するか`、`ユーザーフィードバック収集項目をどこまで見るか`が主要検討ポイントとして上がった。初期から星評価+コメントを一緒に開くと参加量が不足した時に画面が空に見える可能性があり、「いいね」のようなより軽い初回参加方式も候補として提案された。 |
| UX/UIレビュー結論 | Rate Us 1次範囲はMINI App単位の星評価収集を維持する。MVPは`1〜5点整数評価`、`User x MINI App最新評価値管理`、`Action Menu中心の入力経路`、`評価完了toast`、`既存評価の修正`を優先する。強制popupとUndoはMVPから除外する。 |
| MVP反映方向 | 星評価露出より入力経路と評価データ確保を先に作る。ユーザーが直接アクセスできるAction Menu経路を基本にし、星評価参加を増やすtrigger、インセンティブ、軽い反応方式はMVPの反応を見た後に拡張候補として管理する。 |
| 後続検討 | Action Menu項目が増える問題を減らすためにメニューgrouping、アイコン+テキスト併記、主要機能分離の可能性を検討する。iOS / Android Action Menu実装制約の履歴も一緒に確認する。 |
| データ / Trigger | サービス終了や特定イベント直後に評価を要請するにはCP別ログ収集可能性を先に確認する必要がある。現在は共通triggerをすぐに前提にせず、CP協議とログ収集可能性を後続確認事項とする。 |

## Project Overview

| 項目 | 内容 |
| --- | --- |
| Overview | 本プロジェクトはMINI App推薦/探索画面でユーザーがアプリを選ぶ前に参考できる星評価情報を提供することで、MINI App選択に必要な意思決定を支援することが目的だ。<br><br>- MVPでは星評価をすぐに露出せず、一定期間データ収集後に表示予定<br>- 星評価入力経路を作り、信頼できる評価データが積まれたアプリから星評価を露出する順序で進行 |
| Background | - ユーザー利用行動調査結果、MINI Tabはすでに大きな訪問規模(`約800万UU`)を保有しているが、History/Favorite中心の流入は停滞状態<br>- 一方推薦エリアは現在規模は小さいが新規ユーザー流入比率`7.84%`で他の主要流入より高く、今後の成長は既存アプリ再訪問だけでなく新規MINI App発見と選択経験を育てる必要があるというインサイトを導出<br>- 낯선MINI App選択を助ける判断情報の補強が必要 |
| Problem | **1. MINI App選択前、アプリを理解できる情報不足**<br>- ユーザーはMINI App選択時にアプリ名とアイコンだけではサービスを十分に理解または判断しにくい状況<br>- Metadata Survey結果、説明情報追加時MINI Appクリック意向が`28.2% -> 60.4%` (`+32.2%p`)に増加した結果を確認<br><br>**2. 初めてのMINI App選択時に信頼判断を支援する情報不足**<br>- 推薦エリアでユーザーが既存に使用しなかったMINI Appに接するため、アプリを信じて選択できる信頼情報が重要<br>- 初めて見るMINI App選択基準でサービス説明文言(`36.3%`)の次にレビュー・星評価(`21.4%`)が高い比重を占める |
| Goal | 推薦MINI改善方向は単純に推薦エリアの露出量を増やすことではなく、ユーザーが初めてのMINI Appを発見し、アプリの内容を素早く理解し、他のユーザーの評価を参考して選択できる構造に改善 |
| Proposed Solution | MINI App星評価評価システムの構築<br>- MINI App選択時に活用可能なユーザー評価データを収集する評価体系<br>- 蓄積された評価データをベースに初めてのMINI Appに対する信頼情報提供<br>- ユーザー評価シグナルを推薦・探索経験およびMINI App品質管理高度化に活用可能な基盤確保 |

## リーダーレビュー反映方向

> 2026-06-08レビュー基準では`データ収集前未表示 -> 1回性入力/案内でデータ収集 -> 十分なデータ確保後直接露出`の順序を検討した。2026-07-10 UX/UIレビュー以降MVPは強制popupよりAction Menu中心の入力経路を先に作り、データが積まれた後に露出と参加誘導方式を拡張する方向で再整理する。

### 1. 仮説整理

| 区分 | 仮説 | 整理 |
| --- | --- | --- |
| データ蓄積前 | 評価数が不足した状態で星評価を見せると信頼情報ではなく空値または不完全な情報に見える可能性がある | 星評価データが十分に積まれるまでアプリカードに星評価を表示しない |
| 初期収集 | ユーザーが星評価登録場所を知らないと自発的入力だけではデータが積まれにくい | MVPでは強制popupを除外し、Action Menuに星評価入力/修正経路を先に置く |
| Action Menu | 星評価登録は一時的なpromptだけに依存せず、ユーザーが再び見つけられる固定進入点が必要 | Action Menuボタンに星評価登録メニューを必須項目として入れる方向を検討 |
| データ蓄積後 | 十分な評価データができると星評価はアプリ選択前の信頼情報として直接機能できる | 最小評価数など露出基準を満たしたアプリから星評価を直接表示する |
| 再評価 | 一度残した星評価が継続して現在の経験を代表するとは言えない | データ蓄積後にはユーザー経験が変わった可能性がある条件で再評価機会を提供する |

### 2. 再評価観点

| 段階 | 評価/再評価方式 | 目的 | 注意点 |
| --- | --- | --- | --- |
| データ蓄積前 | Action Menuに星評価入力/修正経路を提供 | ユーザーが直接星評価を残せる固定進入点の確保 | 強制popupはMVP除外。trigger promptは後続候補として管理 |
| データ蓄積前常時進入 | Action Menuに星評価登録メニューを提供 | popupなしでもユーザーが直接星評価を残せるようにする | Action Menu内メニュー名と位置を明確にする必要がある |
| データ蓄積後最初評価 | 十分な使用経験が積まれたユーザーに星評価入力を要請 | 評価品質を高め、誤進入評価を減らす | 使用回数、滞在時間、再訪問などのeligible条件が必要 |
| データ蓄積後再評価 | 一定期間経過、追加使用積み重ね、サービス変更、完了経験以降に再評価機会を提供 | 星評価が最新経験を反映するようにする | cooldownと露出capを設けてprompt疲労度を防止 |

### 3. ソリューション方向

| 領域 | ポリシー | 詳細 |
| --- | --- | --- |
| 星評価表示 | データ蓄積前未表示、データ蓄積後直接露出 | 最小評価数と最新性基準を満たすまでアプリカードには星評価を表示しない |
| 初期収集prompt | MVP強制popup除外 | 初期にはAction Menuでユーザーが直接星評価を入力または修正できるようにし、trigger promptは反応とログ条件確認後に検討 |
| 固定進入点 | Action Menu内星評価登録メニューの必須化検討 | popupなしでもユーザーが再び訪れられる経路を保障 |
| データ蓄積後露出 | 推薦/探索カードに星評価を直接表示 | 星評価が十分なアプリに限って選択前の信頼情報として使用 |
| データ蓄積後prompt | ユーザー経験ベースの条件で制限露出 | 毎回要請せず、評価が変わりうる条件がある時だけ再評価を要請 |

## KPI

### 星評価収集段階

> `星評価データをうまく収集できるか`という観点でのKPIだ。

| 区分 | 指標 | Hypothesis & Goal | ref. baseline |
| --- | --- | --- | --- |
| Primary KPI | 星評価入力実施率 | **[H]** MINI App使用直後に適切なタイミングで簡単な星評価入力機会を提供すると、ユーザーは自分の使用経験を評価として残すだろう。<br>**[G1]** MINI App別ユーザー満足度の基盤整備<br>**[G2]** 星評価入力実施率約`3〜6%`水準達成目標 | Action Menu Popup内各機能クリック率 (`2026-06-23`、JP)<br>- refresh: `18.75%`<br>- multitab: `7.97%`<br>- favorite: `5.60%`<br>- add_to_home: `3.30%`<br>- share: `3.17%`<br>- permission: `2.20%`<br><br>ユーザーが明確な目的を持って押した機能のクリック率は約`3〜6%`水準で参考 |
| Secondary KPI | 星評価メタデータ確保率 | **[H]** MINI App使用経験を星評価の形で収集すると、今後他のユーザーの選択を支援できる信頼情報を確保できるだろう。<br>**[G]** 推薦・探索地面で活用可能なユーザー評価データを確保<br>星評価メタデータ確保率`44%`水準達成目標 | Favorite Nudgeの`repeat_use`条件と同一<br>- 最近7日以内に同一MINI App 2回以上訪問基準<br>- 全体`User x App`の約`44%` (`約119.6万`)に該当<br>- 評価品質とデータ確保規模の観点から適切な基準と判断 |

### 星評価露出段階

> `収集した星評価が推薦・探索で実際の選択を助けるか`という観点でのKPIだ。

| 区分 | 指標 | Hypothesis & Goal | ref. baseline |
| --- | --- | --- | --- |
| Primary KPI | MINI TabのTrending Now CTR<br>MINI検索結果のCTR | **[H]** ユーザーはMINI App選択時にサービス情報だけでなく星評価情報も一緒に参考にし、星評価露出は選択の不確実性を下げてクリックの可能性を高めるだろう。<br>**[G]** 推薦・探索地面でMINI App選択支援とCTR改善 | `2026-06-23`基準最新CTR確認が必要 |
| Secondary KPI | MINI App Session数の増加 | **[H]** 星評価は初めて接するMINI Appに対する信頼を形成して新規アプリ探索と実行を増加させるだろう。<br>**[G]** MINI App探索活性化とSession拡大 | `2026-06-23`基準<br>- Session数: `5,901,325` (`5.9M`)<br>- 月累積Session数: `8,499,426` (`8.5M`) |
| Secondary KPI | 星評価露出カバレッジ | **[H]** 星評価データが十分に蓄積されるほど推薦・探索地面で星評価を露出できるMINI Appの範囲が拡大されるだろう。<br>**[G]** 星評価露出カバレッジ`N%`拡大 | MINI App当たりの星評価保有現況確認が必要 |

## 次のアクション

- `26.17.0`日程共有
  - Design `~ 2026-09-18`
  - Dev `2026-09-21~2026-10-02`
  - QA `2026-10-07~2026-10-22`
- スコープ確定
  - region
  - OS / device
  - supported MINI LIFF service type
  - supported MINI LIFF type
  - native supported mode
- CP観点value message確定
- `MINI_Star_Rate` Feature Flag運営方式Dev確認
- XLT確定
  - Action Menuメニュー名
  - 星評価入力ポップアップ Title / Description / ボタン文言
  - 再確認ポップアップ文言
  - エラー案内文言
  - Tooltip文言
- PIA / Abuse RA / Accessibility / Release Checklist確認
- P1 星評価露出ポリシー別途定義
  - 平均星評価露出基準
  - 評価者数表示基準
  - 最小評価数基準
  - 低い星評価または異常評価の処理
  - 推薦/探索地面別露出ポリシー

## 参考リンク

- Wiki: https://wiki.workers-hub.com/display/CommunicationCompany/LINE+MINI+PF+-+Rate+Us
- JIRA: https://jira.workers-hub.com/browse/LINEPLAN-83292
- Meeting Note (2026-07-10): https://wiki.workers-hub.com/display/CommunicationCompany/LINE+MINI+PF+-+Rate+US_260710
