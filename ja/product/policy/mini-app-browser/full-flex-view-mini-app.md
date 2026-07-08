---

title: "Full-Flex View（パイロット）"
owner: Jean.sjkim
last_updated: 2026-06-17
name: "Full-Flex View（パイロット）"
status: "release"
category: "mini-app-browser"
wikiurl: "https://wiki.workers-hub.com/display/CommunicationCompany/LINE+MINI+PF+-+Full-Flex+View+in+MINI+App"

---
<!-- auto-translated: 2026-06-24 -->


# Full-Flex View（パイロット）

## 0. クイックリファレンス

| 項目 | 内容 |
| --- | --- |
| Source Project File | [full-flex-view-mini-app.md](/Users/user/mini-pm-docs/팀공통/projects/done/full-flex-view-mini-app.md) |
| Category Hub | [README.md](README.md) |
| カテゴリ | `mini-app-browser` |
| Related Core Spec | - |
| ターゲット/リリース | `26.8.0` |
| Date Range | `2026-05-25 ~ 2026-07-07` |
| Primary Link | `https://wiki.workers-hub.com/display/CommunicationCompany/LINE+MINI+PF+-+Full-Flex+View+in+MINI+App` |
| Release Analysis | - |
| Expected Impact | Game MINI App DAU 1M追加獲得 |
| キーワード | `full-flex view`、`floating view`、`pilot test`、`game mini app`、`game session analysis`、`category session`、`DarkTranslucent`、`MODULE_MODE OFF`、`session time` |

## 1. シナリオスコープ

| 項目 | 内容 |
| --- | --- |
| シナリオ/機能 | Game MINI App Full-Flex View pilot rollout |
| 目的 | Pilot Testと正式なローンチ判断前に必要な仕様、リスク、KPI baselineを保管するための基準文書 |
| 関連ページ/サーフェス | Full-Flex View / Floating View / Action Menu / Developer Console |
| 関連範囲 | Gameカテゴリ中心の認証されたMINI AppパイロットテストとFull-Flex / floating方針整理範囲/TWパイロットテストの対象とJP / TW / THのサポート可能性検討範囲 |
| 状態 | `RELEASE` / ターゲット `26.8.0` / 完了バックフィルノート |

## 2. 仕様インデックス

| パス | ページ/サーフェス | 仕様番号 | 項目 | 備考 |
| --- | --- | --- | --- | --- |
| ソースセクション | Full-Flex View / Floating View / Action Menu / Developer Console | `001` | 導入方式とリリースプラン | 適用方式 / MINI App共通ヘッダ構造 / ゲーム中心の没入型Full-Flex運営 |
| ソースセクション | Full-Flex View / Floating View / Action Menu / Developer Console | `002` | 実現可能性チェック/実装方針 | ネイティブ開発 / 新規ビュータイプのように見えますが、別途開発必要性検討 / 既存Full-Flex MenuStyl… |
| ソースセクション | Full-Flex View / Floating View / Action Menu / Developer Console | `003` | フローティングビュー仕様の違い | Menu Style / LightIcon, DarkIcon / DarkTranslucent |
| ソースセクション | Full-Flex View / Floating View / Action Menu / Developer Console | `004` | 開発者コンソール制約 | サイズオプション / フル、フローティング |
| ソースセクション | Full-Flex View / Floating View / Action Menu / Developer Console | `005` | サポート範囲/ロールアウト条件 | ポリシー上フローティングビューのGameカテゴリ限定許可 |
| ソースセクション | Full-Flex View / Floating View / Action Menu / Developer Console | `006` | 現在確認ポイント | 現在追跡基準状態はRELEASEであり、PILOT TESTは補助状態としてのみ保持 |
| ソースセクション | Full-Flex View / Floating View / Action Menu / Developer Console | `007` | 現在基準として知っておくべき未定事項 | リリースチェックリスト未定 |
| ソースセクション | Full-Flex View / Floating View / Action Menu / Developer Console | `008` | 適用範囲/非適用 | Gameカテゴリ中心の認証済みMINI AppパイルとテストとFull-Flex/floatingポリシー整理範囲 |
| ソースセクション | Full-Flex View / Floating View / Action Menu / Developer Console | `009` | 問題点 | サービス型とは無関係の一律ブラウザタイプネイティブヘッダーの使用 |
| ソースセクション | KPI /カテゴリセッション分析 | `010` | カテゴリ別セッションベースライン | Gameはキャンペーン除外基準で1人当たりのセッション数2.12、30秒以上のセッション平均20.1分 |

## 3. 詳細仕様

### Spec 001. 導入方式とリリースプラン

| 区分 | 内容 |
| --- | --- |
| 関連ページ/サーフェス | Full-Flex View / Floating View / Action Menu / Developer Console |
| ユーザーアクション/トリガー | 配布時、ロールアウト条件、後続運営履歴を確認する際 |
| 基本動作 | 適用方式 / MINI App共通ヘッダ構造 / ゲーム中心の没入型Full-Flex運営 |
| ポリシー | 初期適用範囲 / 全共通UI / 選定された上位サービスPilot Test後段階的拡張 / ローンチ方式 / 既存ビュータイプ維持 / 成功時フローティングビュータイプオプション正式運営 |
| 例外/エラー | なし |
| XLT / メッセージ | なし |
| 備考/履歴 | ターゲット `26.8.0` |

#### ソースハイライト

| 項目 | As-Is | To-Be |
| --- | --- | --- |
| 適用方式 | MINI App共通ヘッダ構造 | ゲーム中心の没入型Full-Flex運営 |
| 初期適用範囲 | 全共通UI | 選定された上位サービスPilot Test後段階的拡張 |
| ローンチ方式 | 既存ビュータイプ維持 | 成功時`floating`ビュータイプオプション正式運営 |

#### リリースプラン

- `ステップ1`: 選定されたゲームサービス対象でPilot Test
- `ステップ2`: テスト成功時`floating`ビュータイプ公式ローンチ
- `ステップ3`: ポリシー変更に合わせてCP移行誘導
- KPI低下やクリティカルイシュー発生時、Pilot Test中断と原因分析/再配布基準運営

### Spec 002. 実現可能性チェック/実装方針

| 区分 | 内容 |
| --- | --- |
| 関連ページ/サーフェス | Full-Flex View / Floating View / Action Menu / Developer Console |
| ユーザーアクション/トリガー | 該当機能の動作規則や運営ポリシーを設計・検討するとき |
| 基本動作 | ネイティブ開発 / 新しいビュータイプのように見えても別途開発必要可能性検討 / 既存Full-Flex MenuStyle再利用、ネイティブ開発無しでserver-side control |
| ポリシー | Action Menu/既存Full-Flexではoptional/pilot QA基準Actionボタンvisible維持、MODULE_MODE OFF基準強化/UTS Log/新規view typeなら追加ログ可能性/… |
| 例外/エラー | Backボタンネイティブ実装除外とCP側LUI対応整理 |
| XLT / メッセージ | なし |
| 備考/履歴 | ターゲット `26.8.0` |

#### ソースハイライト

| 項目 | As-Is | To-Be |
| --- | --- | --- |
| ネイティブ開発 | 新しいビュータイプのように見えても別途開発必要可能性検討 | 既存Full-Flex MenuStyle再利用、ネイティブ開発無しでserver-side control |
| Action Menu | 既存Full-Flexではoptional | pilot QA基準`Action button visible`維持、`MODULE_MODE OFF`基準強化 |
| UTS Log | 新規view typeなら追加ログ可能性 | 新規view type開発ではないため変更なし |
| PIA / データ使用 | 確認必要 | Pilot Test UI転換はデータ基盤転換ではないためPIA対象外 |

#### 実現可能性チェック結果

- `DarkTranslucent` メニュースタイル基盤既存Full-Flex View活用
- 最新available snapshot基準`Full-Flex View sub-option`項目追加
- `Action button visible`維持基準`MODULE_MODE OFF`運営方向整理
- ネイティブクライアント変更無しサーバーレスポンス基準UI実装方向
- `Back`ボタンのネイティブ実装除外とCP側LUI対応整理
- レガシーMINIの専用server-side control基盤のビュータイプ転換支援検討

### Spec 003. フローティングビュー仕様の違い

| 区分 | 内容 |
| --- | --- |
| 関連ページ/サーフェス | Full-Flex View / Floating View / Action Menu / Developer Console |
| ユーザーアクション/トリガー | 該当機能の動作規則や運営ポリシーを設計・検討するとき |
| 基本動作 | メニュースタイル / LightIcon, DarkIcon / DarkTranslucent |
| ポリシー | Action Menu / Optional / Mandatory / Cancel / Mandatory / Mandatory |
| 例外/エラー | なし |
| XLT / メッセージ | なし |
| 備考/履歴 | ターゲット `26.8.0` |

#### ソースハイライト

| 項目 | 既存Full-Flex View | フローティングビュー方向 |
| --- | --- | --- |
| メニュースタイル | `LightIcon`, `DarkIcon` | `DarkTranslucent` |
| Action Menu | Optional | Mandatory |
| Cancel | Mandatory | Mandatory |
| Back | Optional | 初めはmandatory考察、以降`Spec Out` |
| Header Background Color | Optional | `N/A` |

#### 主なUIルール

- `Action Menu`のページ深度無関係常時表示
- `Action Menu`選択時、既存Full Viewと同様のAction Sheet仕様使用
- `Cancel`常時表示と選択時アプリ終了ポリシー
- `Back`の初期必須化検討後`2026-04-08`基準spec out転換
- ファミリーサービスに比べて低いレイアウト柔軟性に伴う`Action Menu`拡張・探査のコアエントリー役割

### Spec 004. 開発者コンソール制約

| 区分 | 内容 |
| --- | --- |
| 関連ページ/サーフェス | Full-Flex View / Floating View / Action Menu / Developer Console |
| ユーザーアクション/トリガー | Game MINI App Full-Flex View パイロットロールアウト範囲機能を整理または確認するとき |
| 基本動作 | サイズオプション / full, floating |
| ポリシー | Gameカテゴリ / フローティング選択可能 / Non-Gameカテゴリ / フローティング選択不可能 |
| 例外/エラー | Non-Gameカテゴリ / フローティング選択不可能 |
| XLT / メッセージ | なし |
| 備考/履歴 | ターゲット `26.8.0` |

#### ソースハイライト

| 項目 | ルール |
| --- | --- |
| サイズオプション | `full`, `floating` |
| Gameカテゴリ | `floating`選択可能 |
| Non-Gameカテゴリ | `floating`選択不可能 |
| Review validation | Game以外のカテゴリで`floating`選択時リジェクト |

#### 運営メモ

- 開発者コンソール側実装主体`CBD`、確定状態`TBD`
- metadata enrichment連携基盤カテゴリ値検証接続方向提案状態

### Spec 005. サポート範囲/ロールアウト条件

| 区分 | 内容 |
| --- | --- |
| 関連ページ/サーフェス | Full-Flex View / Floating View / Action Menu / Developer Console |
| ユーザーアクション/トリガー | 配布時、ロールアウト条件、その後の運営履歴を確認する際 |
| 基本動作 | ポリシー上フローティングビューのGameカテゴリ限定許可 |
| ポリシー | 初期パイロットの選定された上位Gameサービス限定適用 / パイロットテスト関連メモ上THは参加意思無し記載 |
| 例外/エラー | JP、TW、TH及びデバイス/モード別行列存在、実際サポート欄空欄による詳細サポート範囲未定状態 |
| XLT / メッセージ | なし |
| 備考/履歴 | ターゲット `26.8.0` |

#### ソースハイライト

- ポリシー上`floating`ビューの`Game`カテゴリ限定許可
- 初期パイロットの`選定された上位Gameサービス`限定適用
- パイロットテスト関連メモ上`TH`は参加意思無し記載
- `TW`パイロットターゲットはGamesofa、Xforce、Funplayが明示状態
- `JP`、`TW`、`TH`とデバイス/モード別行列存在、実際サポート欄空欄による詳細サポート範囲未定状態
- LIFFタイプの観点におけるベリファイドMINI App、レガシーMINI、ファミリーサービスのレビューと実際の初期目標のGame中心ソート

### Spec 006. 現確認ポイント

| 区分 | 内容 |
| --- | --- |
| 関連ページ/サーフェス | Full-Flex View / Floating View / Action Menu / Developer Console |
| ユーザーアクション/トリガー | Game MINI App Full-Flex View パイロットロールアウト範囲機能を整理または確認する際 |
| 基本動作 | 現在追跡基準状態はRELEASEであり、PILOT TESTは補助状態としてのみ保持 |
| ポリシー | JPパイロットターゲットはまだTBDであり、TW対象サービスのみ明示状態 / リリースチェックリスト、データ分析、パイロットテスト結果報告書いずれも未定 |
| 例外/エラー | JPパイロットターゲットはまだTBDであり、TWターゲットサービスのみ明示状態 |
| XLT / メッセージ | なし |
| 備考/履歴 | ターゲット `26.8.0` |

#### ソースハイライト

- 現在追跡基準状態は`RELEASE`であり、`PILOT TEST`は補助状態としてのみ保持
- `JP`パイロットターゲットはまだ`TBD`であり、`TW`ターゲットサービスのみ明示状態
- `リリースチェックリスト`、`データ分析`、`パイロットテスト結果報告書`いずれも`TBD`
- KPI視点から`Churn`と既存プランニングwikiの`Exit Rate`定義整合性確認が必要
- `Session Time Per User` と `sessions/user` 単位解釈の分離必要メモ
- `Back`ボタン初期mandatory検討後spec out転換、以降カテゴリ拡張時再議論可能性
- リリース後`パイロットテスト`運営影響確認と結果確認が残っている状態
- スコープ表のregion/device/mode別サポート欄多数空欄、完全なサポート範囲確定文書として見るには不十分な状態

### Spec 007. 現在基準として知っておくべき未定事項

| 区分 | 内容 |
| --- | --- |
| 関連ページ/サーフェス | Full-Flex View / Floating View / Action Menu / Developer Console |
| ユーザーアクション/トリガー | Game MINI App Full-Flex View パイロットロールアウト範囲機能を整理または確認する際 |
| 基本動作 | リリースチェックリスト未定 |
| ポリシー | JPパイロットテスト対象サービス未定 / データ分析、パイロットテスト結果報告書未定 |
| 例外/エラー | リリースチェックリスト未定 |
| XLT / メッセージ | なし |
| 備考/履歴 | ターゲット `26.8.0` |

#### ソースハイライト

- `リリースチェックリスト` `TBD`
- `JP`パイロットテスト対象サービス`TBD`
- `データ分析`、`パイロットテスト結果報告書` `TBD`
- region/device/modeサポートマトリックス具体値空欄
- `開発者コンソール`のサイズオプション/検証実装`CBD`主導`TBD`状態
- Game以外のカテゴリ拡大時の`Back`ボタンとビューポリシー再定義可능性

### Spec 008. 適用範囲/非適用

| 区分 | 内容 |
| --- | --- |
| 関連ページ/サーフェス | Full-Flex View / Floating View / Action Menu / Developer Console |
| ユーザーアクション/トリガー | Game MINI App Full-Flex View パイロットロールアウト範囲機能を整理または確認する際 |
| 基本動作 | Gameカテゴリ中心の認証されたMINI Appパイロットテスト及びFull-Flex/floating方針整理範囲 |
| ポリシー | TWパイロットテストの対象とJP / TW / THサポート可能性検討範囲 / 非ゲームカテゴリの全面拡大と全サービス即時ローンチは直接実装から外れた段階的検討範囲 |
| 例外/エラー | サポートマトリックス空欄は残るが、個別管理基準ターゲットバージョンは26.8.0に固定した状態 |
| XLT / メッセージ | なし |
| 備考/履歴 | ターゲット `26.8.0` |

#### ソースハイライト

- `Game`カテゴリ中心の認証されたMINI Appパイロットテスト及び`Full-Flex/floating`方針整理範囲
- `TW`パイロットテストの対象及び`JP / TW / TH`サポート可能性検討範囲
- 非ゲームカテゴリの全面拡大と全サービス即時ローンチは直接実装から外れた段階的検討範囲
- サポートマトリックス空欄は残るが、個別管理基準ターゲットバージョンは`26.8.0`に固定した状態

### Spec 009. 問題点

| 区分 | 内容 |
| --- | --- |
| 関連ページ/サーフェス | Full-Flex View / Floating View / Action Menu / Developer Console |
| ユーザーアクション/トリガー | 既存動作の問題点や制約を確認するとき |
| 基本動作 | サービス型とは無関係で一律のブラウザタイプネイティブヘッダー使用 |
| ポリシー | 結果としてゲームコンテンツが占める視覚領域が縮小/コンテンツよりも先にヘッダーが表示されるため没入型体験が難しい |
| 例外/エラー | 固定されたヘッダー背面に残存構造によるコンテンツ拡張制約の可能性 |
| XLT / メッセージ | なし |
| 備考/履歴 | ターゲット `26.8.0` |

#### ソースハイライト

### 1. ゲームコンテンツに最適化されていない共通ヘッダー構造

- サービス型とは関係なく一律のブラウザ型ネイティブヘッダーの使用
- 結果としてゲームコンテンツが占める視覚領域が縮小
- コンテンツよりも先にヘッダーが表示されるため没入型体験の提供が難しい

### 2. 没入度低下がパフォーマンス指標低下に繋がる可能性

- ユーザー集中度低下による平均セッション期間の短縮可能性
- 再訪率とリテンション低下可能性
- ゲームコンテンツ特性へのUI最適化不十分とengagement改善の余地

### 3. 現行Full-Flexをそのまま適用しにくい構造

- 既存Full-Flex Viewのゲーム用`Action Menu`中心探索構造保証不足
- 固定されたヘッダ背面に残存構造によるコンテンツ拡張制約の可能性
- カテゴリ拡張時の`Back`ボタンポリシーと開発主体再整理課題

### Spec 010. カテゴリ別セッションベースライン

| 区分 | 内容 |
| --- | --- |
| 関連ページ/サーフェス | KPIベースライン/ゲームカテゴリ/Full-Flexパイロット論拠 |
| ユーザーアクション/トリガー | Full-Flex Viewパイロットの対象カテゴリと没入型UI必要性を検討する際 |
| 基本動作 | `Game`カテゴリはキャンペーン流入を除いた基準で平均セッション時間`11.2分`、セッション数`1,411,534`、UU`664,618`、1人当たりセッション数`2.12`として解釈 |
| ポリシー | `Game > 30s`基準は平均セッション時間`20.1分`、セッション数`518,546`、UU`226,717`、1人当たりセッション数`2.29`として、初期途中離脱を除いた没入利用の参考値として使用 |
| 例外/エラー | `Mobile Order`の店内注文は、食事中メニュー確認と追加注文の流れが反映されるため、Gameとアプリケーション効果の違いにより直接比較しない |
| XLT / メッセージ | なし |
| 備考/履歴 | `20260521 - アプリカテゴリ別セッション時間分析`（`pageId=4185832289`、`v88`）基準、JP `1/1~4/8`の平均値 |

#### ソースハイライト

| カテゴリ | 平均セッション時間 | セッション数 | UU | 1人当たりセッション数 |
| --- | --- | --- | --- | --- |
| `Game`（キャンペーン除く） | `11.2分` | `1,411,534` | `664,618` | `2.12` |
| `Game > 30s` | `20.1分` | `518,546` | `226,717` | `2.29` |
| `My Card` | `3.74分` | `460,830` | `389,042` | `1.18` |
| `Waiting` | `7.79分` | `87,258` | `70,411` | `1.24` |
| `Mobile Order (All)` | `13.92分` | `158,829` | `128,868` | `1.23` |
| `Take-out` | `5.86分` | `83,286` | `73,957` | `1.13` |
| `点内注文` | `23.00分` | `50,583` | `37,593` | `1.35` |
| `Hair Salon` | `4.84分` | `14,700` | `11,748` | `1.25` |

#### Interpretation

- `Game`は全てのカテゴリ中で絶対最長の滞在ではありませんが、`My Card`、`Hair Salon`、`Waiting`よりは滞在が長く、`1人当たりのセッション数`は最も高い
- `Game`の`30秒以上`のセッションは平均`20.1分`で、中央値は`13.0分`で、初期離脱を除けば実際の没入利用度はより高いと見える
- したがって、FFVパイロットの基盤は`全カテゴリ中の最長滞在`ではなく、`短く複数回再進入するゲーム使用パターン`と`没入型UI必要性`と解釈すべき

## 4. 関連メモ

- カテゴリハブ：[README.md](README.md)
- ソースプロジェクト：[full-flex-view-mini-app.md](/Users/user/mini-pm-docs/팀공통/projects/done/full-flex-view-mini-app.md)
- 関連する中核仕様： -
- プライマリーウィキ: `https://wiki.workers-hub.com/display/CommunicationCompany/LINE+MINI+PF+-+Full-Flex+View+in+MINI+App`
- リリース分析: -
- リリース概要: -
- ジラ: -