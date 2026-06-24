<!-- auto-translated: 2026-06-24 -->

---
title: line-android — エンジニアリング概要
owner: mini-pf-repo-manager
last_updated: 2026-06-23
---

> 自動生成（MINI PF Repo Manager ベースラインスキャン 2026-06-23）
> 実現可能性判断用の擬似コード — 実際の実装コードではありません

# LINE Android Mini Home 機能実現可能性チェック文書

## API / 機能一覧

### 1. `openUri(activity: Activity, uri: Uri) -> Boolean`
- **目的**: Mini Home 内での URI 開き処理
- **主なパラメータ**: 
  - `activity`: 現在の Android Activity インスタンス
  - `uri`: 開こうとしている URI
- **返り値**: URI 開き成功かどうかを返す Boolean

### 2. `openMiniAppHome(context: Context, listScreenType: MiniAppListScreenType)`
- **目的**: Mini App Home 画面の開始
- **主なパラメータ**:
  - `context`: Android Context オブジェクト
  - `listScreenType`: Mini App ホーム画面の各種スクリーンタイプを示す MiniAppListScreenType オブジェクト
- **返り値**: なし

## 主要なビジネスロジック

### Mini Home URI 処理
- `MiniHomeUriDispatcher` インターフェースは Mini Home 内で URI を開く処理を行います。このインターフェースを実装したクラスは URI を受信し、開きの成否を Boolean 値で返します。

### Mini App Home 開始
- `MiniAppHomeLauncher` インターフェースは Mini App Home ページに遷移する機能を提供します。`MiniAppHomeListActivity` を使用して具体的なスクリーンタイプに基づいて画面を開始します。

### Mini App Home 画面
- `MiniAppHomeScreenType` および `MiniAppListScreenType` インターフェースは Mini App Home 画面の様々な種類を定義します。例えば、「Your Activity」や「Recommended」ページなどの画面があります。

### Mini App リストおよびメタデータ管理
- Mini App に関連するデータを処理するためにデータクラスと結果ラッパーが使用されます。`MiniAppCategoryData`、`MiniAppMetaData`、`MiniAppListFetchData`、`MiniAppFetchResult` などがあり、それぞれ Mini App のカテゴリ、メタデータ、フェッチデータ、そしてフェッチ結果を処理します。

## PMが知っておくべき制約および注意事項

- **アクセス制限**: `MiniAppHomeLauncherImpl` クラスは内部に実装されており、`@AutoService` を通じてのみアクセス可能です。これは外部からの直接アクセスが禁止されていることを意味します。
- **アプリケーションプラットフォーム依存性**: URI および画面遷移ロジックは Android プラットフォームに対して実装されており、Android SDK の `Activity`、`Context` などを使用します。
- **外部サービスの依存性**: Mini Home 機能が正しく動作するにはサーバーから提供されるカテゴリ ID などの外部データが必要な場合があり、各 Mini App には `liffId` と `appUri` が必要です。
- **言語およびローカライズ**: `MiniAppListScreenType` に含まれる画面タイトルは `Context.getString()` を通じてローカライズされた文字列リソースを取得するため、多言語サポートが含まれます。
- **メタデータおよびページング**: `MiniAppListRequestData` はページングのためのオフセットおよびフェッチサイズをハードコーディングした値なしで設定できるように柔軟性を提供します。

この情報に基づいて、PMは機能の実現可能性、外部依存性管理、およびアプリケーションプラットフォームの制約を考慮してプロジェクトを計画できるようにします。

---

# 実現可能性チェック文書: LINE Android Mini Home 機能分析

## API / 機能一覧

### Composable Functions (UI 関連)
- `MiniAppHomeContentList(miniAppTab, miniAppsFlow, toastHostState, ...)`: Mini アプリのリストおよび UI 状態管理
  - 主なパラメータ: miniAppTab (タブ区別), miniAppsFlow (ページングデータフロー)
  - 返り値: なし (画面構成および表示)
  
- `MiniAppHomeListActivity`: 2段階 Mini Home 画面を管理する Activity
  - コンパニオンオブジェクト: `createIntent(context, screenType)` 
  - 目的: Mini Home リスト画面エントリーポイント
  - 主なパラメータ: context (Android Context), screenType (画面タイプ)
  - 返り値: `Intent`

### ビジネスロジック関連
- `fetchMiniAppCategories()`: Mini App カテゴリのロード
  - 返り値: `MiniAppHomeResult<List<MiniAppCategoryData>, FetchError>`
  
- `fetchMiniAppList(tabType, categoryId, offset, limit)`: Mini App リストのロード
  - 主なパラメータ: tabType (タブタイプ), categoryId (カテゴリID), offset, limit
  - 返り値: `MiniAppHomeResult<MiniAppListFetchData, FetchError>`

### ViewModel および UseCase
- `MiniAppHomeListViewModel`: UI 状態およびイベント管理
  - 主な機能: 初期データロード、イベントロギング、タブ切り替えイベントロギング
  - `getPagingDataFlow(miniAppTab)`: Mini App ページングデータフローを返す
  
- `MiniAppListDataUseCase`: サーバーからの Mini App データ管理
  - `loadCategories()`: カテゴリデータロード
  - `toggleFavoriteStatus(liffId, isFavorite)`: お気に入りトグル

## 主要なビジネスロジック

### データフロー
1. **データロード**: `viewModel`で初期化時に `loadInitialData()` を呼び出しデータロード開始
2. **ページング**: `PagingData`を通じて無限スクロール実装
3. **お気に入り機能**: `toggleFavoriteStatus` メソッドでお気に入り状態をトグルおよび API 呼び出し
4. **UI 状態管理**: Composable 関数（`MiniAppHomeContentList`、`MiniAppListScreen`）で状態に基づく UI レンダリング
5. **エラー処理および通知**: ページングエラー発生時にトースト通知表示

### 外部サービスの依存性
- **LIFF サービス**: liffRemoteDataSource を介して Mini App リストおよびカテゴリデータを取得
- **お気に入りデータ保存庫**: LiffFavoriteDataRepository 使用、お気に入りの変更反映

## PMが知っておくべき制約および注意事項

- **アクセス制限**: この機能は `@ServerInternalAPI` でマークされており、アクセスが制限される可能性あり、分岐および認証の考慮が必要
- **Feature Flag**: `FeatureFlag.FEATURE_MINI_HOME_LIST_FOOTER_NOTE` に基づき UI の修正可能性あり
- **ページング設定**: 1ページのデフォルトサイズは20個でハードコーディングされており、修正が必要となるかもしれません
- **ハードコーディングされた文字列リソース**: UI で使用される文字列は共用リソースから収集され、翻訳問題など注意が必要
- **ViewModel ライフサイクル**: Activity のライフサイクルに応じて ViewModel が動作し、再生成時に一部の状態は保存されません
- **エラー処理**: データロード失敗時に基本エラーとして処理され、具体的なエラー分類が必要

この分析は Android 専用の実装に関する説明であり、iOS を含める必要がない場合は追加の情報は不要です。

---

# LINE Android Mini App Home 分析

## API / 機能一覧

### 1. MiniAppTabsState
- `fun getInitialState(screenType: MiniAppListScreenType): MiniAppTabsState`
  - **目的**: 初期タブ状態を設定します。「Your Activity」ページと「Recommended」ページそれぞれの状態を返す。
  - **主なパラメータ**: `screenType`（「Your Activity」または「Recommended」）
  - **返り値**: `MiniAppTabsState`（YourActivity または Recommended）

### 2. MiniAppToastType
- `MiniAppToastType.FAVORITE_LIMIT_EXCEEDED`
  - **目的**: お気に入り数が超過したことを知らせるトーストメッセージ ID。
- `MiniAppToastType.TEMPORARY_ERROR`
  - **目的**: 一時的なエラーを知らせるトーストメッセージ ID。

### 3. MiniAppHomeEventLogger
- `fun logPageViewEvent(params: MiniAppHomeEventParams.PageView)`
  - **目的**: ページビューイベントをロギングします。
  - **主なパラメータ**: `params`（YourActivity または Recommended）
- `fun logClickEvent(params: MiniAppHomeEventParams.Click)`
  - **目的**: クリックイベントをロギングします。
  - **主なパラメータ**: `params`（HeaderClose、YourActivityItemClick、RecommendedItemClick、FavoriteClick）
- `fun logTabSwitchEvent(params: MiniAppHomeEventParams.TabSwitchEvent)`
  - **目的**: タブ切り替えイベントをロギングします。
  - **主なパラメータ**: `params`（YourActivityTabSwitch または RecommendedTabSwitch）

## 主要なビジネスロジック

### MiniAppTabsState
- `YourActivity` と `Recommended` の状態はそれぞれ異なるタブで構成されます。
- `Recommended` 状態では、読み込み状態とエラー状態が存在する可能性があり、これは空のタブリストとして扱われます。

### MiniAppToastType
- enum を使用して2つのトーストメッセージを定義します: FAVORITE_LIMIT_EXCEEDED および TEMPORARY_ERROR。

### MiniAppHomeEventLogger
- イベントロギングメカニズムは `MiniAppHomeEventParams` に基づいたパラメータマッピングを通じた `TrackingManager` を活用します。
- ページビュー、クリック、タブ切り替えイベントに応じてそれぞれ適切な UTSID、画面名、イベントカテゴリなどを指定してログを送信します。

## PMが知っておくべき制約および注意事項

- **アクセス制限**: すべてのクラスとメソッドは internal に設定されており、モジュール内からのみアクセス可能です。
- **ハードコーディングされた限界値**: お気に入り数制限メッセージのリソース ID が `FAVORITE_LIMIT_EXCEEDED` に固定されています。
- **外部サービス依存**
  - `MiniAppHomeEventLogger` は `TrackingManager` の `Tracker` オブジェクトに依存してイベントをロギングします。
- **実験中の機能**: コードは外部ログメカニズムを活用して A/B テストおよびデータ収集目的で書かれていると予想されます。
- **既知の未実装/一時的実装**: データロード失敗、ネットワークエラーなどのさまざまなエラータイプが指定されていますが、明示的な処理なしにインターフェースレベルで簡潔に定義されています。
- **今の分析は Android プラットフォーム専用**であり、iOS とのプラットフォーム制約は言及されていません。

---

# LINE Android 実現可能性チェック文書

## MiniApp リスト管理

### API / 機能一覧

- `fetchMiniAppCategories()`: ミニアプリカテゴリのリストを取得します。 
  - 主なパラメータ: なし
  - 返り値: `MiniAppHomeResult` が `List<MiniAppCategoryData>` を含む
  
- `fetchMiniAppList(tabType, categoryId, offset, limit)`: 指定された条件に従ってミニアプリのリストを取得します。
  - 主なパラメータ: `tabType (MiniAppTabType)`, `categoryId (Int?)`, `offset (Int)`, `limit (Int)`
  - 返り値: `MiniAppHomeResult` が `MiniAppListFetchData` を含む

### 主要なビジネスロジック

1. **MiniApp カテゴリの取得**:
   - `LiffRemoteDataSource` を使用してミニアプリの利用可能なカテゴリを取得し、キャッシュします。
   - 取得結果を処理し、成功またはエラーステートに分類します。

2. **MiniApp リストの取得**:
   - タイプ（例: 最近見た、推薦された）およびオプションのカテゴリ ID に基づいてミニアプリを取得します。
   - オフセットとリミットを用いたページネーションを処理し、データの部分読み込みを管理します。

3. **ページングソース**:
   - `PagingSource` を実装して無限スクロールをサポートし、ページサイズに基づいて `MiniAppHomeListDataRepository` にリクエストを送信します。

### PMが知っておくべき制約および注意事項

- **外部サービス依存**: 
  - `LiffRemoteDataSource` に依存してデータの照会を行います。ネットワークの安定性により、速度およびエラー発生頻度が変動する可能性があります。
  - キャッシュ TTL およびデータ整合性の処理に注意が必要です。
  
- **ハードコーディングされた限界値**:
  - カテゴリ数と各ページのデータを呼び出す際に使用するページサイズ（デフォルト20）などが固定されています。
  
- **既知の未実装/一時的実装**:
  - 一部のエラーおよび例外処理ロジックは追加実装が必要となる可能性があります。

## MiniApp Home イベントロギング

### API / 機能一覧

- `logPageViewEvent(params)`: ミニアプリアクティビティのページビューイベントをロギングします。
  - 主なパラメータ: `params (MiniAppHomeEventParams)`
  - 返り値: なし
  
- `logClickEvent(params)`: ミニアプリアクティビティ内のクリックイベントをロギングします。
  - 主なパラメータ: `params (MiniAppHomeEventParams)`
  - 返り値: なし

### 主要なビジネスロジック

1. **ページビューロギング**:
   - `Tracker` を利用して様々なミニアプリ画面のビューイベントをロギングし、必要に応じてタブタイプやカテゴリIDをキャプチャします。

2. **クリックイベントのロギング**:
   - アプリ内でのアイテムクリックやタブ切り替えといったインタラクションをキャプチャし、`Tracker` を用いて詳細なイベントデータをロギングします。

### PMが知っておくべき制約および注意事項

- **外部サービス依存**: 
  - `Tracker` サービスに依存してログデータを送信します。送信成功の有無がシステムのトラブルシューティングに影響を与える可能性があります。
  
- **プラットフォーム制約**:
  - ログ記録のプロセスが Android 環境でのみサポートされています。iOS では実装されておらず、別途処理が必要です。
  
- **既知の未実装/一時的実装**:
  - 追加のログパラメータや新しいイベントのリクエストは、コード変更なしには直ちに反映されません。

## MiniApp Home リストビュー管理

### 主要なビジネスロジック

1. **ViewModel 初期化**:
   - 特定の `MiniAppListScreenType` で初期化し、タブステートおよびページングのフロー集合を設定します。

2. **ページングとデータ異差**:
   - `AsyncPagingDataDiffer` を用いて各タブのページングデータを処理し、データの更新が UI に適切に反映されるようにします。

### PMが知っておくべき制約および注意事項

- **Feature Flag / 実験中の機能**: 
  - この機能は @Experimental および Async 機能を用いて実装されているため、安定性および性能の観点から事前のレビューが必要です。

- **既知の未実装/一時的実装**:
  - お気に入り機能で発生する可能性のあるエラー処理（例: お気に入り最高個数超過）は限定的にカバーされています。 

- **要求事項の満足度**:
  - 特定のユーザーシナリオ（お気に入りなど）のデータ整合性を高く維持できる必要があり、追加のテストおよび検証が必要となる可能性があります。

このガイドを通じて関連機能の実装において考慮すべき制約事項および依存性を把握できます。追加の詳細要求に応じて機能拡張の可否を判断してください。

---

# LIFF ブラウザ — デバイス分岐（2026-06-24 追加）

> ソース: `lib/minimize-browser-impl/`, `lib/liff-impl/`

## タブレット専用分岐: なし

`minimize-browser-impl` および `liff-impl` にはタブレット（フォン vs タブレット）分岐はありません。

## 実際に存在する分岐

| モジュール | 分岐基準 | 用途 |
|------|----------|------|
| `minimize-browser-impl/UiModeChangeObserver.kt` | `Configuration.UI_MODE_NIGHT_MASK` | ダークモード検出 |
| `liff-impl/multitab/component/LiffAppCardLayoutParams.kt` | `ORIENTATION_PORTRAIT` vs その他 | マルチタブカードレイアウトサイズ調整 |

## PMの注意事項

- Android は iOS の `isPad` のようなタブレット専用処理はありません
- 画面サイズの対応は Orientation（縦/横）基準であり、タブレットとフォンを区別しません
- タブレットレイアウトの問題発生時には Android ネイティブコードではなく、CP ウェブアプリの CSS の問題である可能性が高いです