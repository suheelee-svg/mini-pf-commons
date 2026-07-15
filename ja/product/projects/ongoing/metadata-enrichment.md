<!-- auto-translated: 2026-07-15 -->
---
name: "Metadata Enrichment"
status: "DEV REVIEW"
target: "26.15.0 (TBD)"
startDate: "2026-05-01"
endDate: "2026-07-21"
pic: "김소정"
domain: "PLATFORM"
expectedImpact: "Active MINI App Backfill完了率80%以上"
wikiUrl: "https://wiki.workers-hub.com/display/CommunicationCompany/LINE+MINI+PF+-+Data+Platform+-+Metadata+Enrichment"
milestones:
  devStart: ""
  devEnd: ""
  qaStart: ""
  qaEnd: ""
owner: Jean.sjkim
last_updated: 2026-07-15
---

# Metadata Enrichment Spec & Status

- Local alias: `Metadata Enrichment`
- Year: `2026`
- PIC: `김소정`
- Document Category: `企画仕様 / 状態追跡 / 履歴基準文書`
- Target Reader: `企画 / 開発 / QA / CBD運営`
- Primary Source: `LINE MINI PF - Data Platform - Metadata Enrichment` (`pageId=3854116559`, `v40`)
- Source Updated At: `2026-07-10 Slack基準 Category表示順序議論反映、AI Category新規値未生成およびTrending Now既存Category マッピング原則確認`
- スキル実行日: `260710`

## スキル実行時更新1行要約

- `v40最終Wiki基準 DEV REVIEW状態維持`
- `260703 Updated基準 Migration Targets明確化項目反映`
- `260702 Updated基準 新規データフィールド追加、AI/User運営ワークフロー定義、ロールバックポリシー明示、Category migration verification completed項目維持`
- `今回のData Migrationスコープは Description / Category中心であり、Text Badgeはマイグレーション対象から除外`
- `Descriptionは pageId=4134140714 v13方法論基準で21字以内のdescription2生成`
- `Categoryは事前定義されたmethodologyに基づいて分類し、判断不可データは任意分類せずnull維持`
- `AI Categoryは新規Category値を作らず、Trending Now既存Category値にマッピング`
- `Category内MINI App表示順序は未定であり、現在LIFF Adminは人が順序を指定する仕様`
- `リリースは全体一括反映よりも段階的ロールアウト方向であり、段階基準はServer / Dataタスク担当者からの提案が必要`
- `変更されたデータ活用位置は取扱情報変更がないため LYPIA再実行不要と法務再検討完了`
- `プラットフォーム方式はプロダクション環境での実行前提であり、事前検証と同一AIモデル確認後 Gen AI review進行が必要`
- `ロールバックは別途UI / 自動復旧よりもbatch_id / バックアップ / ログ基準の手動復旧方向でPM内部検討予定`

## 一目でわかる

| 項目 | 内容 |
| --- | --- |
| 企画書状態 | `DEV REVIEW` |
| 状態現況 | `DEV REVIEW`、`DD Reopened`、`260703 Updated反映`、`Migration Targets明確化`、`260702 Updated反映`、`新規データフィールド追加`、`AI/User運営ワークフロー定義`、`Category migration verification completed`、`Category表示順序議論中`、`Text Badgeスコープ除外`、`LYPIA再実行不要確認`、`プロダクション実行前提` |
| ターゲットバージョン | `26.15.0 (TBD)` |
| ターゲット日程メモ | `Feasibility Check in Progress` |
| 関連チケット | `LINEPLAN-82441`、`CONSULTINGDD-248`、`PRIVACY-3666`、`GENAICONTACT-2306` |
| 関連承認/チェック | `DD: Reopened (CONSULTINGDD-248)`、`LY PIA: Done / 再実行不要`、`AI: Closed / PoC Approved / 実サービス方式確定後追加review`、`Release Checklist: TBD` |
| 核心変化軸 | `Description / Categoryマイグレーション`、`共通データフィールド`、`追加バッチ更新`、`既存値保護`、`Category表示順序`、`ロールバック / 履歴管理`、`段階的ロールアウト` |

## 文書の目的

- メタデータmigration、Developer Console収集体系、PIA論点を一度に追跡するための基準文書
- 推薦高度化以前に必要なデータ基盤と運営ポリシーを開発 / 運営観点で再確認するための参照文書

## この文書で直接答えられる質問

- `Description / Category` migrationポリシーとText Badge除外基準
- `Developer Console`必須入力と`NEW`自動付与ポリシー
- `PIA / DD / AI review`で何が完了し何が後続課題なのか
- `DD / LY PIA / GenAI Contact`のどのJiraルートでどういう結論が出たか

## 適用範囲 / 非対象

- 既存`Active MINI App`対象`Description / Category` migrationと段階的backfill範囲
- JP / TW / THで共通して使える`Description / Category`データフィールド構成範囲
- Developer Console正式メタデータ管理機能リリース前までの追加バッチ更新運営範囲
- Text Badge migrationは`260624 Updated`基準で今回スコープから除外
- 推薦アルゴリズム高度化自体と`Phase 2`新規メタデータ拡張は直接実装外の後続範囲
- `Target Version`は`26.15.0 (TBD)`に更新され、段階別反映基準と一部`DEV CHECK / TBD`値は未確定状態

## 状態現況

- Wiki文書自体の状態`DEV REVIEW`
- ローカル追跡基準での現在プロジェクト状態`DEV REVIEW`、ターゲットバージョン`26.15.0 (TBD)`
- `2026-07-03`基準最終Wikiバージョンは`v40`
- `260624 Updated` History基準`Data Migration approach`、`platform outcomes`、`release rollout strategy`草案が反映された状態
- `260702 Updated` History基準 新規データフィールド追加、`AI/User`運営ワークフロー定義、ロールバックポリシー明示、Category migration verification completed反映状態
- `260703 Updated` History基準 Migration Targets明確化項目反映状態
- `260624 Updated` History基準 Text Badgeアイテムは今回マイグレーションスコープから除外された状態
- direct Jira基準`CONSULTINGDD-248`は`Reopened`、`PRIVACY-3666`は`Done`、`GENAICONTACT-2306`は`Closed`状態
- `GENAICONTACT-2306`基準 内部PoCスコープの進行承認は完了し、実際のサービス反映時には既存チケットの`sub-task`形式で追加AI相談が必要な状態
- 変更されたデータ活用位置は取扱情報変更がないため LYPIA再実行不要と法務再検討完了
- AI使用モデルとMINI PF連動方式が具体化されたら Gen AI reviewを追加進行する必要がある状態
- `2026-06-24`基準 Channel Description方法論は別途Wiki (`pageId=4134140714`、`v13`)として確定された状態
- `2026-06-22`基準 Category分類はAI自動分類方式からOA Category値ベースのmapping rule方式に転換
- `2026-07-10` Slack基準 AI Categoryは新規Category値を作らず、現在Trending Nowに表示されている既存Category値にマッピングする方式を確認
- `2026-07-10` Slack基準 Category内MINI App表示順序は未定であり、現在LIFF Adminは人が表示順序を指定する仕様であることを確認

## 2026-07-10 Category表示順序議論

| 区分 | 内容 |
| --- | --- |
| 確認された原則 | AI Categoryは新規Category値を作らず、現在Trending Nowに表示されている既存Category値にマッピング |
| 期待効果 | 既存Trending Now Category値がデータとして生成されれば、該当Categoryに表示可能なMINI App数が増加 |
| 新たに確認された制約 | 現在LIFF Adminは人がMINI App表示順序を指定する仕様 |
| 議論ポイント | Category内に表示可能なMINI App数が増えた場合にどの順序で表示するか未定 |
| 候補案 | `MAU / DAU`基準使用量が高いサービス優先ソート、MINI x Universal Search Phase 2ソートロジック再利用、別途制御なしで内部処理順序を維持 |
| 判断基準 | First view以下リスト閲覧頻度、実装/運営コスト、よく使われるか品質が高いアプリを上位に表示する必要性 |
| 次のアクション | PM内部議論後`2026-07-13(月)`までOnoue-sanに回答 |

## Jira協業現況要約

| Ticket | 役割 | 状態 | 担当 | 現在確認ポイント | 現在アクション |
| --- | --- | --- | --- | --- | --- |
| `CONSULTINGDD-248` | DDレビュー | `Reopened (To Do)` | `Kang Hyelim` | `Migration Targets明確化以降 DD追加確認進行`、`既存Self-PIA承認履歴維持` | `変更されたターゲット範囲基準でDD確認後close条件再整理` |
| `PRIVACY-3666` | LY PIAレビュー | `Done` | `Seko Shuhei` | `取扱情報変更なし`、`LYPIA再実行不要`再確認完了 | `Slack内容をチケット履歴として残す` |
| `GENAICONTACT-2306` | GenAI活用適正性レビュー | `Closed` | `Lee Addison（이정아）` | `PoC進行承認`、`実サービス反映時 sub-task基準新規相談必要`、`Gemini for WorkspaceとAPI基準活用経路区分`整理完了 | `使用AIモデルとMINI PF連動方式具体化後review進行` |

## 背景

- 必須メタデータ未整備MINI Appの推薦エリア露出困難と多数サービスの発見機会制限
- メタデータ不足による推薦高度化と探索経験改善の同時阻害要因認識
- CBD運営チームのCMSベース手作業メタデータ管理構造と高い運営コスト、最新性維持困難
- 長期的なProvider直接入力・修正ベースのSelf-Serve構造が必要

## 問題点

### 1. メタデータ欠如が推薦と探索露出を制限する

- 必須メタデータ未整備時の推薦エリア除外構造による実際使用量に無関係な露出機会縮小
- Active MINI App約16,000個のうち上位40個が全体DAUの83%を占める構造とロングテールアプリの不利な状況
- 構造化されたメタデータ不足による推薦候補群拡大と精緻化の困難

### 2. 運営方式が手作業中心で拡張性が低い

- CP直接管理不在によるCBD運営チームの公式ホームページ確認ベース手動登録・修正構造
- 新規MINI App継続生成状況での既存運営方式によるデータ品質・最新性維持コスト増加
- Category / Description / Text Badge基準のシステム化不在による探索/推薦ポリシー拡張遅延

### 3. マイグレーションと収集体系が同時に整合される必要がある

- 既存アプリ対象migration/backfill必要と新規アプリ生成時点の収集体系の必要性
- AOA Category、OA Category、Channel Description間の解釈優先順位不一致時の誤分類リスク
- 一部詳細仕様の`DEV CHECK`または`TBD`残存状態

## 目標

- メタデータ収集・管理構造を自動化して推薦および探索品質を向上
- 既存Active MINI App対象migration/backfillベースのデータプール拡大
- 新規サービス生成・編集時点から必須メタデータ直接入力構造の構築
- 運営チームの手動管理コストを削減し、Provider Self-Serve方向に転換

## KPI / Expected Impact

| 指標 | 仮説 / 目標 | 目標値 / 基準値 |
| --- | --- | --- |
| `既存Active MINI App Backfill完了率` | マイグレーションで推薦/探索に活用可能なデータプールを拡張 | `80%以上` |
| `Top 100 MINI Appメタデータ収集率` | 上位アプリのメタデータ欠如を減らして推薦品質改善基盤確保 | `N%以上` |
| `新規MINI Appメタデータ収集率` | 生成時の必須入力で新規サービスデータ空白解消 | `100%` |
| `定量詳細数値` | OASIS権限確保後に補強予定 | `Wiki上追加数値TBD` |

### Expected Impact

- 推薦および探索高度化用基盤データの安定的確保効果
- 上位アプリ以外の多様なMINI App発見機会拡大効果
- 運営チームの手動入力・修正リソース削減とデータ最新性維持負担軽減効果
- 向後Universal Search結果露出とMINI Tab探索共通活用可能な構造化データ基盤確保

### ユーザーリサーチ結果要約

- Wikiリンク: [Research Result - Metadata Survey](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4194710994)
- 調査目的: 推薦/探索画面で`Description`、`Badge`などのmetadataがアプリ理解度とクリック意向に与える影響確認
- 調査方法: `Online Survey (Formine) + OpenChatアドバイザーグループ`
- 回答者数: 計`149名`
- 回答者構成: `Heavy User 30名`、`Existing User 75名`、`Non-User 44名`

| 項目 | 結果 | 解釈 |
| --- | --- | --- |
| Metadata有無 | クリック意向`28.2% → 60.4%`、`+32.2%p` | アプリ名とアイコンだけを見せる場合よりmetadataを一緒に見せる場合にクリック意向が大きく上昇 |
| 女性の反応 | `27.3% → 66.2%`、`+38.29%p` | 女性ユーザーが説明情報により大きく反応 |
| Existing / Non-User反応 | Existing User `+33.3%p`、Non-User `+31.8%p` | MINI App使用経験が少ないユーザーほど説明情報が入門障壁を下げる役割 |
| 文言長さの好み | 短い文言`49%`、長い文言`31.5%` | 長く説明する文章よりも短く即座に理解できる文言がより効果的 |
| メッセージタイプの好み | ゲーム例`恵み型53.7%`、レストラン例`恵み型67.8%` | 価値説明や機能説明よりも`ポイント`、`割引`、`クーポン`などの即時特典文言がより強い |
| 初めて見るアプリ選択基準 | `サービス説明文言36.3%`、`レビュー/星評価21.4%`、`ユーザー数/人気度15.7%`、`使用文脈14.1%` | 説明情報が1位、信頼シグナルと人気度情報も同様に重要 |
| MINI Tab探索時に必要な情報 | `特典情報23.8%`、`アプリ説明23.0%`、`レビュー/評価/利用者数/ランキング13.7%` | 探索段階でも説明と特典情報が核心で、信頼指標は後順位だが意味がある |

## 仕様

### 1. データマイグレーションと段階的Backfill

| 項目 | As-Is | To-Be |
| --- | --- | --- |
| 既存サービスデータ | 手作業運営値中心、欠如が多い | 既存運営データ + AI/ルールベースのmigrationで段階的補強 |
| Description | 運営チームが直接作成 | `Channel Description`活用、Gemini Gemバッチ生成で21字以内の`description2`補完 |
| Category | 一貫した構造不足 | `OA Category + LIFF Description`を参考にLIFF Admin推薦Categoryに分類 |
| Text Badge | 運営基準依存 | `260624 Updated`基準で今回Data Migrationスコープから除外 |

#### マイグレーション方向

- `Phase 1`の既存推薦エリア必須メタデータのうち`Description / Category` migration/backfill集中方向
- `Description`の精度優先、空のアプリ中心適用と不適切ケースの手動検収キュー委譲原則
- Category分類はAI自動分類方式からOA Category値ベースのmapping rule方式に転換（2026-06-22基準）
- `2026-07-10` Slack基準 AI Categoryは新規Category値を作らず、現在Trending Nowに表示されている既存Category値にマッピングする方式を確認
- Category値が生成されれば、該当Categoryに表示可能なMINI App数が増える構造で理解
- Category内MINI App表示順序はまだ未定
  - 現在LIFF Adminは人が表示順序を指定する仕様
  - 候補案は`MAU / DAU`基準ソート、Universal Search Phase 2ソートロジック再利用、別途制御なしで内部処理順序を維持
- `Text Badge`はデータ整合性検討結果と最新スコープ基準で今回マイグレーション対象から除外

#### Channel Description生成方法論確定基準

- 基準Wiki: `202605 MINI - MINI Metadata Enrichment (Channel Description)` (`pageId=4134140714`、`v13`)
- 目的: 既存`Channel Description`を推薦エリアでそのまま読める21字以内の短い説明に変換
- 入力データ: `chgw.channel`から抽出した`channel_id`、`name`、`description`テーブル
- ファイル形式: `csv`も可能だが、検証過程では`tsv`が中断が少なく安定的だった状態
- 実行ツール: 生成専用 Gemini Gem (`https://gemini.google.com/gem/85ad668b7723`)
- 実行方式: テーブルファイルアップロード後`description`をrow単位で要約生成
- 出力方式: `description`の隣に`description2`カラム追加後テーブルファイルで出力
- 長さ基準: 各`description2`は21字以内
- ブランド名基準: 必要な場合はブランド名使用可能、ただし`WANDA`、`SABON`のような元ブランド表記は任意変換しない基準
- 品質検収: `description2`生成有無確認、一般的で特徴のない説明文が大量生成されれば失敗と判断
- プロンプト運営原則: ルールを多く入れたUX copywriter型プロンプトよりも短くシンプルなプロンプトがアプリ別特徴をより良く反映した結果
- 再現性メモ: 生成結果は毎回完全に同一ではないため、最終使用前にファイル単位の検収が必要

#### プラットフォーム要件

| No | Description | History |
| --- | --- | --- |
| `001` | **Description / Category共通フィールド構成**<br>JP / TW / THで共通して使用できるDescriptionおよびCategoryフィールド構成が必要<br>現在TW / THでは該当データを活用しなくても、将来的な国別拡張時に同一フィールド構造を使用できる必要がある |  |
| `002` | **Description Migration**<br>事前に定義されたMethodologyに基づいてDescriptionデータを生成し、生成結果をDescriptionフィールドに反映できる必要がある |  |
| `003-1` | **Category Migration**<br>事前に定義されたMethodologyに基づいてCategoryデータを分類し、分類結果をCategoryフィールドに反映できる必要がある |  |
| `003-2` | **分類不可Category処理**<br>Categoryを判断できないデータは任意分類せずnull値を維持する必要がある<br>null値は推薦ロジック対象から除外できる必要がある<br>CBD担当者と協議された基準に従う | `ref. Slack` |
| `004-1` | **追加一括更新サポート**<br>Developer Consoleのメタデータ管理機能がリリースされるまで、欠如または変更されたメタデータを追加バッチで更新できる必要がある<br>初期マイグレーション以降も1〜2回レベルの追加バッチ更新を実施できる必要がある<br>追加バッチはリクエストベースで実施できる必要がある |  |
| `004-2` | **更新対象データ抽出**<br>DescriptionまたはCategory値が空のMINI Appを抽出できる必要がある<br>新規登録されたMINI Appを基準に更新対象を選別できる必要がある |  |
| `004-3` | **再生成 / Backfillサポート**<br>既存生成ロジックおよびプロンプトを活用してDescriptionとCategoryを再生成できる必要がある<br>再生成結果を既存データフィールド値に反映できる必要がある |  |
| `005` | **既存値保護ポリシー**<br>既存にDescriptionまたはCategory値がすでに存在する場合、基本的に既存運営値を維持する必要がある<br>初期マイグレーションおよび追加バッチ更新は空値補完を基本原則にする必要がある |  |
| `006` | **ロールバック / 再処理基準**<br>誤ったバッチ結果が反映された場合に以前の値に復旧できる必要がある<br>このためにアップデート前のバックアップテーブルまたはbatch_id基準の復旧方式を提供する必要がある |  |
| `007` | **更新履歴管理**<br>Description / Categoryバッチ更新の実行時点、対象範囲、生成方式、反映結果を履歴として保存する必要がある<br>データ問い合わせや再処理時にどのバッチで生成・反映された値か確認できる必要がある<br>例: 実行日時、対象国、全体対象件数、反映完了件数、未反映件数、batch_idなど |  |
| `008` | **データ更新リクエスト権限および手続き**<br>Developer Consoleリリース前の追加データ更新リクエストはPMが実施できる必要がある<br>バッチ実施前にPOおよびCBD担当者と対象範囲と実行日程を協議できる必要がある |  |
| `009` | **段階的マイグレーション / ロールアウト基準提案**<br>Description / Categoryマイグレーションは全体データを一度に反映せず、段階的に反映できる必要がある<br>段階基準はDAU、推薦エリア影響度、データ処理量、推薦ロジック反映時のサーバー負荷可能性を考慮してServer / Data担当者が提案する必要がある<br>各段階別反映後データ品質、推薦ロジック影響、システム負荷可能性を確認した後に次の段階に拡大 |  |

### 2. Developer Console収集体系と新規サービスポリシー

| 項目 | As-Is | To-Be |
| --- | --- | --- |
| 生成時入力 | メタデータ構造的収集不在 | Create APIで`Description`、`Category`入力体系を優先検討 |
| 編集時入力 | 既存サービスは値が空の場合がある | Update APIで直接編集可能、必須値未入力時アップデート制限 |
| Category | 別途フィールド体系不十分 | 単一選択値、CMSカテゴリリストベース |
| Text Badge | 運営定義中心 | 今回Data Migrationスコープからは除外、Developer Console長期収集項目は別途検討 |
| New状態 | 手動運営 | 新規生成サービスに`NEW`自動付与後N日後自動解除方向 |

#### 主要ルール

- `Description`最大21字推奨、特殊文字と入力ルール制限
- `Description`生成promptは別途Wiki (`pageId=4134140714`)基準で管理
- `Category`単一選択のみ許可
- `Text Badge`は今回Data Migrationスコープ除外、向後Developer Console入力項目として別途検討可能
- 既存サービスメタデータ空欄許可と編集進入時null状態返却可能構造
- CMS同期時点、Patch方式、Audit Logフィールドなど一部`DEV CHECK`残存状態

### 3. 今後の拡張方向

| 項目 | 現在 | 今後の方向 |
| --- | --- | --- |
| Self-Serve | 運営チーム介入比重が大きい | CP直接入力・修正構造拡大 |
| 収集項目 | Category / Description / Text Badge中心 | ユーザーリサーチ結果に基づいて新規メタデータ項目追加 |
| 推薦活用 | Trending Now中心 | 推薦 / 探索 / 検索結果露出品質に共通活用 |

## 現在の確認ポイント

- ターゲットバージョン`26.15.0 (TBD)`、`Feasibility Check in Progress`状態の後続検討進行中
- `LY PIA / GenAI Contact`は終了し、`DD`は`Reopened`状態で追加確認が必要な状態
- `GENAICONTACT-2306`基準 内部PoCは進行可能で、実際のサービス反映時には既存チケット`sub-task`でAI governance後続相談が必要
- Category表示順序ポリシーは`2026-07-10` Slack基準 未定
- Channel Description方法論は`pageId=4134140714 v13`基準確定完了
- 段階的ロールアウト基準はServer / Data担当者からの提案が必要
- 変更されたデータ活用位置によるPIA再検討は完了 — 取扱情報変更がないためLYPIA再実行不要
- プラットフォーム実行方式はプロダクション環境で進行する前提で整理

## 参考リンク

- 基準Wiki: https://wiki.workers-hub.com/display/CommunicationCompany/LINE+MINI+PF+-+Data+Platform+-+Metadata+Enrichment
- Research Result - Metadata Survey: https://wiki.workers-hub.com/pages/viewpage.action?pageId=4194710994
- Channel Description方法論Wiki: https://wiki.workers-hub.com/pages/viewpage.action?pageId=4134140714
- JIRA: https://jira.workers-hub.com/browse/LINEPLAN-82441
