<!-- auto-translated: 2026-06-24 -->

---
title: line-ios — エンジニアリング概要
owner: mini-pf-repo-manager
last_updated: 2026-06-23
---

> 自動生成 (MINI PF Repo Manager ベースラインスキャン 2026-06-23)
> 実現可能性判断用擬似コード — 実際の実装コードではありません

# LINE iOS App 実現可能性チェック

## API / 機能一覧

### MiniTabHeader
- `MiniTabHeader.searchClickEvent()`: 検索クリックイベント生成 
  - 戻り値: `WalletUTSClickEvent`

- `MiniTabHeader.searchClickParameter()`: 検索クリックパラメータ生成 
  - 戻り値: `WalletTrackingParameter`

- `MiniTabHeader.agentIClickEvent()`: AIエージェントクリックイベント生成 
  - 戻り値: `WalletUTSClickEvent`

- `MiniTabHeader.agentIClickParameter()`: AIエージェントクリックパラメータ生成 
  - 戻り値: `WalletTrackingParameter`

- `MiniTabHeader.titleClickEvent()`: タイトルクリックイベント生成 
  - 戻り値: `WalletUTSClickEvent`

- `MiniTabHeader.titleClickParameter()`: タイトルクリックパラメータ生成 
  - 戻り値: `WalletTrackingParameter`

### MyMiniFamilyService
- `impressionTrackingParameters(position: Int)`: ファミリーサービスの印象追跡パラメータ生成 
  - 戻り値: `WalletTrackingParameter`
  
- `MyMiniFamilyService.shouldShowBadge(tappedList: [BadgeTappedRecord], date: Date)`: バッジが表示されるべきかを決定 
  - パラメータ: タップリスト、現在の日付
  - 戻り値: `Bool`

### MyMiniMiniApp
- `impressionTrackingParameters(position: Int)`: ミニアプリの印象追跡パラメータ生成 
  - 戻り値: `WalletTrackingParameter`

### WalletMyMini
- `createFirstDepthLayout(tappedRecords: [MyMiniFamilyService.BadgeTappedRecord])`: 第一階層レイアウト生成 
  - 戻り値: `[WalletMyMiniDisplayItem]`

- `createItemPool(tappedRecords: [MyMiniFamilyService.BadgeTappedRecord])`: 第一階層レイアウト用アイテムプール生成 
  - 戻り値: `[WalletMyMiniDisplayItem]`

- 各種 `create*Item` メソッド: Point、Coupon、Campaignなどのアイテム生成 
  - 戻り値: `WalletMyMiniDisplayItem`

### WalletMyMiniDisplayItem
- `clickParameters(moduleOrder: Int, position: Int, wrsModelId: String?)`: クリックイベントパラメータ生成 
  - 戻り値: `WalletTrackingParameter`

- `WalletMyMiniDisplayItemDelegate.didTapItem(item: WalletMyMiniDisplayItem, at position: Int)`: アイテムタップイベント処理 

### WalletMyMiniImpressionTracker
- `beginImpressionTracking()`: 印象追跡開始
- `suspendIfTracking()`: 中断状態での印象追跡中断
- `resumeIfSuspended()`: 中断された追跡再開
- `endImpressionTracking()`: 追跡を終了し印象ログ送信

## 核心ビジネスロジック

- **クリックイベント生成**: `MiniTabHeader`のメソッドは、UI要素のクリックに関するイベントと追跡パラメータを生成します。
- **バッジ状態決定**: `MyMiniFamilyService`と`MyMiniMiniApp`のメソッドはUI要素がバッジを表示するかを決定し、該当要素のクリック時に使用する追跡パラメータを生成します。
- **レイアウト生成**: `WalletMyMini`は、ユーザーインターフェースの第一階層レイアウトを生成し、一般的なアイテム構成および「もっと見る」ボタンの追加を含みます。ポイント、クーポン、キャンペーンなどのアイテムは、特定のルールに従ってレイアウトに配置されます。
- **印象追跡**: `WalletMyMiniImpressionTracker`は、UI要素の露出を追跡し、それに応じてログを生成し、印象データを追跡します。

## PMが知っておくべき制約事項

- **アクセス制限**: `@MainActor`及びUIKit上のクラス依存性が一部機能に含まれているため、メインスレッドで実行される必要があります。
- **外部サービス依存**: トラッキングデータは`TrackingManager`を通じ内部ストレージに維持され、正確な機能のために外部APIやストレージに依存する可能性があります。
- **iOSプラットフォーム依存性**: UIKitの使用によりAndroidプラットフォームでは直接使用できません。
- **バッジ活性化ロジック制限**: バッジはサーバから受け取るタイムスタンプに依存して表示されるかが決定されます。サーバとの同期が必要です。
- **保留機能**: 一部メソッドのフィールドは現在`nil`に設定された状態で動作しており、完全な動作を保証しません。

---

# WalletMyMini モジュール実現可能性チェック

## API / 機能一覧

- `func loadMyMini(forceRefresh: Bool) async throws -> WalletMyMini`: MyMiniデータをロードするメソッド（強制更新可能）。
- `static func myMiniClick(for displayItem: WalletMyMiniDisplayItem) -> WalletUTSClickEvent?`: MyMiniアイテムクリックイベント生成。
- `func request() async throws -> WalletMyMini`: My MiniデータをAPIから要求するクライアントメソッド。

## 核心ビジネスロジック

1. **MyMiniデータのロード**:
   - `WalletMyMiniUseCase`を通じて`loadMyMini`メソッドが`WalletMyMiniRepository`からデータを取得。
   - `WalletMyMiniRepository`は`WalletApiClientGetMyMini`を利用してAPIを呼び出し、データを取得し、必要に応じてリクエストを強制更新。

2. **データ変換**:
   - `WalletMiniThriftGetMyMiniResponse`などの様々なエクステンションがサーバからの応答データを内部で使用可能なタイプに変換。

3. **UI状態管理**:
   - `WalletMyMiniViewModel`がMyMiniデータをUIに伝達し、画面状態およびインタラクションを管理。

4. **ユーザーインタラクショントラッキング**:
   - `WalletUTSClickEvent`を通じてMyMiniアイテムのクリックイベントを記録し追跡可能。

5. **バッジタップ記録管理**:
   - `WalletMyMiniBadgeTappedRepository`はユーザーがタップしたFamilyServiceバッジを記録・保存、呼び出し機能を提供。

6. **エラー及びリトライ処理**:
   - `WalletMyMiniErrorReloadCell`及び関連するビューがエラーメッセージとリトライボタンをUIに提供。

## PMが知っておくべき制約事項

- **アクセス制限**:
  - API呼び出しが内部文書化されていることを示唆するコメントがあり、アクセス制限がある可能性が高い。
  - 一部機能は非同期関数で実装されており、同期管理に注意が必要。

- **外部サービス依存性**:
  - `WalletApiClientGetMyMini`が外部API呼び出しに依存。
  - サーバ応答のデータ構造に強く依存しており、構造変更時の影響可能性。
  - `LEGYClientInterface`を通じサーバにAPIリクエストを送り、これは内部実装であるため、変更可能性および安定性に注意。

- **UI/プラットフォーム制約**:
  - UIKit使用制限によりiOS専用として見られる。
  - デザインガイドおよびレイアウトが固定されており、カスタマイズに制限があるかもしれない。

- **エラー及び例外処理**:
  - APIリクエスト時に`WalletApiClientError`を発生させる可能性があり、これを適切にハンドリングする必要がある。
  - 各種データタイプ変換時の有効性検査及びエラー発生可能性に注意が必要。

---

# PM実現可能性チェック文書

## 機能一覧及び説明

### WalletMyMiniFamilyServiceCell
- `configure(with familyService: MyMiniFamilyService, tappedRecords: [MyMiniFamilyService.BadgeTappedRecord] = [])`
  - 目的: Family ServiceをCellに設定します。
  - 主要パラメータ: familyService - 表示するFamily Serviceオブジェクト、tappedRecords - タップされた記録
  - 戻り値: なし

### WalletMyMiniSectionHeaderView
- `configure(title: String, showGreenDot: Bool = false)`
  - 目的: タイトルと緑の点の表示有無を設定します。
  - 主要パラメータ: title - セクションタイトル、showGreenDot - 緑の点表示有無
  - 戻り値: なし

### WalletMyMiniBottomSheet
- `update()`
  - 目的: ViewModel基盤でUIを更新
  - 主要パラメータ: なし
  - 戻り値: なし

### WalletMyMiniButton
- `buttonTapped()`
  - 目的: ボタンタップイベント処理
  - 主要パラメータ: なし
  - 戻り値: なし

### WalletMyMini2ViewModel
- `reload(forceRefresh: Bool = false)`
  - 目的: My Miniデータを非同期で再ロード
  - 主要パラメータ: forceRefresh - 強制更新有無
  - 戻り値: なし

- `createUIState() -> WalletMyMini2UIState`
  - 目的: UI状態生成
  - 主要パラメータ: なし
  - 戻り値: WalletMyMini2UIStateオブジェクト

### WalletMyMini2BottomSheetViewController
- `setupTabBar()`
  - 目的: 画面上部のタブバー設定
  - 主要パラメータ: なし
  - 戻り値: なし

## 核心ビジネスロジック

1. **Family Service Cell設定**
   - Family Serviceオブジェクトを受け取り、その情報を基にセルを構成
   - 緑の点の表示有無は特定の条件により決定

2. **Bottom Sheet初期化**
   - ViewModelからデータを初期化および更新してUIを更新
   - CollectionViewを通じ様々なアイテムデータを動的に設定

3. **Bottom Sheetタブボタン管理**
   - My Mini 2の様々なコンテンツタイプ（例：favorite、history）に応じてタブボタンを構成
   - 現在選択されているタブの状態を管理し、変化を感知してUIを更新

4. **ボタンイベント処理**
   - 緑の点をクリックした場合の動作と一般クリックイベントを分けて処理

## PMが知っておくべき制約事項

- **Feature Flag / 実験機能**: 一部機能(例：Mini Appのfavoriteとhistory)はTODOコメントがあり、実装計画が確定されていません。追加実装または変更の可能性があります。
- **プラットフォーム制約**: iOS専用実装
- **外部サービス依存性**: `WalletImageRepositoryProtocol`を通じ画像ロード。したがって画像ロード関連エラーが発生する可能性があります。
- **状態管理**: `Task`を通じて非同期処理及びUI更新が行われるため、メインスレッドでのUI作業が必要です。
- **デザイン制約**: UI要素（例：緑の点、テキストラベル）の大きさと位置はハードコーディングされており、デザイン要件変更時にコード修正が必要です。

本書を通じて機能の実現可能性を判断し、必要な注意事項を事前に確認してください。

---

# Line iOS - WalletMyMini2 モジュール実現可能性分析

## API / 機能一覧

### WalletMyMini2View
- `update(uiState: WalletMyMini2UIState, viewModel: WalletMyMini2ViewModel)`
  - 目的: MyMiniV2 UI状態を更新し、Viewモデルから提供されたハンドラーを設定します。
  - 主要パラメータ: `uiState` (MyMiniV2の現在のUI状態), `viewModel` (ビューモデル)
  - 戻り値: なし

- `static func preferredSize(uiState: WalletMyMini2UIState, displayAreaWidth: CGFloat)`
  - 目的: 指定されたUI状態と表示エリアの幅に基づいてビューの推奨サイズを返します。
  - 主要パラメータ: `uiState` (MyMiniV2の現在のUI状態), `displayAreaWidth` (表示エリアの幅)
  - 戻り値: `CGSize`

### WalletMyMini2FirstDepthCardCell
- `configure(uiState: WalletMyMini2FirstDepthCardUIState)`
  - 目的: カードセルのUI状態を設定し、状態に応じてUI構成要素を表示または非表示にします。
  - 主要パラメータ: `uiState` (カードセルのUI状態)
  - 戻り値: なし

### WalletMyMini2FirstDepthAppCell
- `configure(miniApp: WalletMyMiniV2MiniApp)`
  - 目的: ミニアプリデータに基づいてセルを構成します。
  - 主要パラメータ: `miniApp` (ミニアプリ情報)
  - 戻り値: なし

### WalletMyMini2FirstDepthEmptyStateView
- `configure(mainText: String, onTap: (() -> Void)?)`
  - 目的: 空の場合に表示するテキストとクリック時の動作を設定します。
  - 主要パラメータ: `mainText` (メインテキスト), `onTap` (クリック時に実行するクロージャ)
  - 戻り値: なし

### WalletApiClientGetMyMiniV2
- `func request() async throws -> WalletMyMiniV2`
  - 目的: APIからMyMiniV2データを要求します。
  - 主要パラメータ: なし
  - 戻り値: `WalletMyMiniV2`

## 核心ビジネスロジック

- **UIデータフロー**: `WalletMyMini2View`はUI状態変更に応じてコレクションビューのデータを更新します。各セルは`WalletMyMini2FirstDepthCardCell`で、ミニアプリデータを表示します。
- **API通信フロー**: `WalletApiClientGetMyMiniV2`は外部APIを呼び出してMyMiniV2データを受信します。このデータはビューコンポーネントに渡されます。
- **ミニアプリデータロード**: 各ミニアプリセルは`WalletMyMini2FirstDepthAppCell`を通じて構成され、画像ローディングなど非同期作業を行います。
- **空の状態処理**: `WalletMyMini2FirstDepthCardCell`は空の状態とコンテンツがある状態を区別し、適切なビューを表示します。

## PMが知っておくべき制約事項

- **アクセス制限**
  - `WalletApiClientGetMyMiniV2`は`@ServerInternalAPI`で、外部サービス連携が必要です。
- **ハードコーディングされた限界値**
  - デザインガイドにおけるビューの大きさや配置に関してハードコーディングされた値（例：アイコンの大きさ、マージンなど）が多数存在します。
- **プラットフォーム制約**
  - このモジュールはiOS専用で実装されています。Androidでの動作は保証されていません。
- **知られている未実装/暫定実装**
  - UI設定コードにはいくつかのTODOコメントがあり、これらはデザインの調整など今後の追加実装が必要であることを示しています。
  - 空の状態のクリックに関するトラッキングロギングは明示的なTODOとして現在実装されていません。

---

# LineWallet iOS機能に関するPM実現可能性チェック文書

## API / 機能一覧

### WalletMyMiniV2Repository

- `getMyMiniV2(forceRefresh: Bool)`  
  - 目的: WalletタブでMyMiniV2データを非同期で取得します。  
  - 主要パラメータ: `forceRefresh`: Bool (ユーザーリクエストによる強制更新かどうか)  
  - 戻り値: `WalletMyMiniV2`データ  
  - 特記事項: API呼び出し問題時に`WalletApiClientError`を発生させます。

### WalletServiceShortcutMenuV2

- `getShortcutMenuV2(forceRefresh: Bool)`  
  - 目的: MINIタブでShortcutMenuV2データを非同期で取得します。  
  - 主要パラメータ: `forceRefresh`: Bool (ユーザーリクエストによる強制更新かどうか)  
  - 戻り値: `WalletServiceShortcutMenuV2`データ  
  - 特記事項: API呼び出し問題時に`WalletApiClientError`を発生させます。

- `loadShortcutMenuV2(forceRefresh: Bool) -> WalletServiceShortcutMenuV2`  
  - 目的: ShortcutMenuV2データをロードします。  
  - 主要パラメータ: `forceRefresh`: Bool (ユーザーリクエストによる強制更新かどうか)  
  - 戻り値: ShortcutMenuV2データ  
  - 特記事項: ロード失敗時にエラー発生

### WalletApiClientShortcutMenuV2

- `request() -> WalletServiceShortcutMenuV2`  
  - 目的: APIからShortcutMenuV2データを要求します。  
  - 戻り値: API応答として受け取った`WalletServiceShortcutMenuV2`データ  
  - 特記事項: API呼び出し問題時に`WalletApiClientError`を発生させます。

### WalletServiceShortcutMenuV2BadgeTappedRepository

- `getTappedRecords() -> [BadgeTappedRecord]`  
  - 目的: ユーザーのBadgeタップ記録を取得します。  
  - 戻り値: `BadgeTappedRecord`のリスト

- `upsertTappedRecord(record: BadgeTappedRecord)`  
  - 目的: Badgeタップ記録を追加または更新します。  
  - 主要パラメータ: `record`: BadgeTappedRecord

### WalletServiceShortcutMenuV2ViewModel

- `reload(forceRefresh: Bool)`  
  - 目的: UI状態を更新しShortcutMenuV2データを再ロードします。  
  - 主要パラメータ: `forceRefresh`: Bool  
  - 戻り値: なし

### WalletMiniSwitchingContent

- `isEnabled() -> Bool`  
  - 目的: Mini Tabが有効になっているかを確認します。  
  - 戻り値: Bool (true: Mini Tab有効, false: Wallet Tab有効)  
  - 制約事項: TODOによりリファクタリング予定

## 核心ビジネスロジック

- `WalletServiceShortcutMenuV2Repository`及び`WalletMyMiniV2Repository`は、それぞれShortcutMenuV2とMyMiniV2データを非同期で取得し、既存のリクエストがある場合は既存のリクエストの完了を待ちます。`forceRefresh`パラメータがtrueの場合、既存のリクエストはキャンセルされます。
- データロード及びUI更新は`WalletServiceShortcutMenuV2UseCase`と`WalletServiceShortcutMenuV2ViewModel`を通じて行われ、エラー発生時にはUI状態がエラーに設定されます。
- UI表現は`WalletServiceShortcutMenuV2UIState`に関連するUI状態変数を通じて管理され、データ状態に応じて適切なUI状態が設定されます。
- Badgeタップ記録は`WalletServiceShortcutMenuV2BadgeTappedRepository`を通じて管理され、JSONファイルとして保存およびロードされます。

## PMが知っておくべき制約事項

- アクセス制限: ほとんどのビジネスロジックは内部で処理され、ユーザーが直接呼び出せません。
- API依存: 外部サービスAPIに依存してデータを取得します。
- 未実装/仮実装: `WalletMiniSwitchingContent`はTODOコメントにより、今後リファクタリングが計画されています。
- ストレージ使用: Badgeタップ記録はJSONファイルとして保存されます。この過程でFileManager使用時のエラーハンドリングロジックが必要です。
- UI状態: 拡張/縮小状態はユーザー入力によって同期的に更新され、UI状態変化時にrefreshHandlerが呼び出されます。
- イベントトラッキング: イベントトラッキングが実装されており、ログ収集機能が内蔵されています。

---

# LIFFブラウザ — デバイス分岐 (2026-06-24追加)

> ソース: `LIFF/LIFF/ActionSheet/UI/LIFFDeviceMode.swift`, `LIFF/LIFF/LIFFBrowser/MainWindow/Presentation/LIFFViewPresentationType+Presentation.swift`

## LIFFDeviceMode

`UIDevice.current.isPad`に基づく3種分岐：

```swift
enum LIFFDeviceMode {
    case portraitPhone    // 縦向きスマートフォン
    case landscapePhone   // 横向きスマートフォン
    case pad              // iPad (方向無関係)
}
```

`EnvironmentValues`に注入され、下位ビューが`@Environment(\.deviceMode)`で参照。

## isPad基準機能別動作の違い

| 機能 | 携帯電話 | iPad |
|------|---------|------|
| モーダル表示方式 | `.sheet` / `.fullScreen` (タイプ別) | 常に`.formSheet` |
| 背景オーバーレイ | fullScreenの場合は非表示 | formSheetなため常に表示 |
| PiP(最小化ブラウザ) | full/fullFlexタイプのみ有効 | formSheetの場合は常に無効 |
| 可視性変更イベント | fullScreenの場合は未送信 | formSheetなため常に送信 |
| Action Sheet閉じるUTS | なし | iPadのみ送信 |

## PM注意事項

- **iPadでのPiP不可**: formSheet方式で開かれるため最小化ブラウザ機能が原則禁止
- **フローティングボタンなどオーバーレイ実装時**: `isPad`分岐を考慮する必要あり。formSheet上にオーバーレイを置く方法は携帯電話とは異なるレイアウト処理が必要になる可能性あり
- **MINIタブUI (LineWallet/MiniTab/)**: 別途iPad分岐なし—このデバイス分岐はLIFFブラウザモーダルにのみ適用