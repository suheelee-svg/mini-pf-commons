<!-- auto-translated: 2026-06-24 -->

---
title: liff-server — エンジニアリング概要
owner: mini-pf-repo-manager
last_updated: 2026-06-23
---

> 自動生成 (MINI PF Repo Manager ベースラインスキャン 2026-06-23)
> 実現可能性評価用の疑似コード — 実際の実装コードではありません

# PM フィージビリティーチェック文書: LIFFサーバーの機能分析

## Add To Home Screen 機能

### API / 機能一覧
- `GET /api/shortcut`  
  - 目的: LIFFアプリに対するショートカットURLを生成。  
  - 主なパラメータ: `liffId`, `url`, `description`  
  - 戻り値: `shortcutPageUrl`
  
- `GET /SHORTCUT_PAGE`  
  - 目的: ショートカットアドレスに対するビューの提供。  
  - 主なパラメータ: `targetUrl`, `description`, `locale`

### コアビジネスロジック
- `getShortCutPageUrl`: ユーザーの認証トークンを使用して認証確認後、`AddToHomeScreenService`を利用してショートカットURLを生成。
- `shortCutPage`: 提供されたURLと説明に基づいてユーザーデバイスのアイコン情報とともにビューを生成。UIStaticResourceServiceが提供するデータを追加してユーザービューを構成。

### PMが知るべき制約と注意点
- **アクセス制限**: @AuthWithUserAccessTokenアノテーションを介しユーザーアクセストークンが必要。
- **外部サービス依存**: MessageSourceとObjectMapperを通じて多言語対応とJSON処理を実行。

## DevTest 環境専用機能

### API / 機能一覧
- `GET /-/test/tid`  
  - 目的: テスト環境でTIDを参照。  
  - 主なパラメータ: `mid`, `channelId`  
  
- `GET /-/test/redis`  
  - 目的: Redisから特定のキーの値を参照。  
  - 主なパラメータ: `key`  
  
- `POST /-/test/redis`  
  - 目的: Redisにキー-値ペアを一定時間保存。  
  - 主なパラメータ: `key`, `value`

### コアビジネスロジック
- テスト環境でのみ可能なAPIであり、TID検索、Redisデータの参照と設定、PubSubテスト、ログ生成、メモリエラーテストなどを含む。

### PMが知るべき制約と注意点
- **プラットフォーム制約**: @Profileアノテーションでテスト、ローカル、ベータ環境でのみ有効。
- **機能制限**: このAPIは開発およびテスト目的に限る。プロダクション環境での使用禁止。

## Incremental Agreement 機能

### API / 機能一覧
- `GET /liff/v2/incrementalAgreement/unauthorizedPermissions`  
  - 目的: ユーザーが追加で同意できる権限リストを返す。  
  - 主なパラメータ: `liffId`  
  - 戻り値: ユーザーが同意していない権限リスト。

### コアビジネスロジック
- LIFFアプリケーションの権限を確認し、ユーザーがまだ同意していない権限を返す。ユーザーのアクセストークンとLIFFアプリの所有者検証を行う。

### PMが知るべき制約と注意点
- **アクセス制限**: AuthWithUserAccessTokenアノテーションを通じてユーザー認証が必要。
- **権限検証**: 権限の増加に応じてシステムに対する同意検証が必要。

## Internal SubWindow API

### API / 機能一覧
- `POST /internal/liff/v1/sub/msit`  
  - 目的: MSIT発行を通じてセッション開始。  
  - 主なパラメータ: `mstChallenge`, `mainLiffId`, `subLiffId`, `appData`, `view`

### コアビジネスロジック
- 認証情報に基づいてサブLIFFセッションを開始しMSITを発行して返す。セッション開始に必要な設定をSubWindowServiceにて確認と処理。

### PMが知るべき制約と注意点
- **アクセス制限**: ServerRestAPIおよび内部的な認証処理で外部アクセスをシャットアウト。
- **機能検証**: 内部プラットフォーム間の連携で検証されたデータのみを使用。

## Permanent Link 機能

### API / 機能一覧
- `POST /liff/v2/permanentLink`  
  - 目的: 永久リンクを生成して返す。  
  - 主なパラメータ: `liffId`, `currentPageUrl`  
  - 戻り値: `permanentLinkUrl`

### コアビジネスロジック
- リクエストされたLIFF IDを基に現在のページに対する永久リンクを生成して返す。必要に応じてミニドメインを通じた確認を行う。

### PMが知るべき制約と注意点
- **アクセス制限**: ユーザーのアクセス経路に応じた変動的処理が必要。
- **外部連携**: PermanentLinkService活用時に外部API条件検討が必要。

---

# LIFFサーバーフィージビリティーチェック文書

## エラーハンドリング

### API / 機能一覧

- **`handleHttpStatusException(e: HttpStatusException)`**  
  目的: HttpStatusException発生時のリダイレクト  
  主なパラメータ: `HttpStatusException e`  
  戻り値: `RedirectView`

- **`handleException()`**  
  目的: 一般的な例外発生時のリダイレクト  
  戻り値: `RedirectView`

- **`error(request: HttpServletRequest, response: HttpServletResponse)`**  
  目的: エラーハンドリング及びエラーレスポンス生成  
  主なパラメータ: `HttpServletRequest request`, `HttpServletResponse response`  
  戻り値: エラーレスポンスオブジェクト

### コアビジネスロジック

- `RedirectExceptionHandlerAdvice`は例外を処理して特定のURLにリダイレクトします。HttpStatusExceptionの場合は特定のエラーコードと説明を含めてリダイレクトし、それ以外のすべての例外は一般的なサーバーエラーページに移動します。

- `RestErrorController`はウェブリクエストに対するエラー処理メカニズムを提供します。適切なエラー属性を収集して、`ExceptionHandleService`を介してエラーレスポンスを構築します。

### PMが知るべき制約と注意点

- アクセス制限: `RedirectExceptionHandlerAdvice`は特定のアノテーション(@LiffRedirectController)で制限されたコントローラーの例外のみを処理します。
- 外部サービス依存: `RestErrorController`は内部サービスである`ExceptionHandleService`を使ってエラーレスポンスを生成します。

## SubWindow 機能

### API / 機能一覧

- **`showMessageHandlerPage(identifier: String)`**  
  目的: メッセージハンドラーページの表示  
  主なパラメータ: `String identifier`  
  戻り値: `ModelAndView`

### コアビジネスロジック

- `SubWindowController`は`/liff/v2/sub/messageHandler`パスでPOSTリクエストを受け取り、特定の識別子と共にメッセージハンドラーページをレンダリングします。このページは静的リソースパス、バージョンタグなどを動的に設定します。

### PMが知るべき制約と注意点

- プラットフォーム制約: リクエストは`x-www-form-urlencoded`形式で渡す必要があります。
- 外部サービス依存: `UIStaticResourceService`で提供される環境設定に依存します。

## テストおよび内部API

### API / 機能一覧

- **`oaLiffHistory(req: CreateOaLiffUsageEventRequest)`**  
  目的: LIFF使用イベント記録  
  主なパラメータ: `CreateOaLiffUsageEventRequest req`  
  戻り値: `MiniAppSuggestionService.AppSuggestion`

### コアビジネスロジック

- `TestAPIController`は特定の使用イベントを記録します。この過程でユーザーMIDの確認と権限のチェックが行われ、その後`oaLiffHistoryService`が実際のイベント送信を処理します。

### PMが知るべき制約と注意点

- アクセス制限: サーバー内部APIであり@ServerInternalAPIアノテーションが適用されます。
- 認証及び権限: 中央管理設定(ACL)に従ってアクセスが制限されます。

## Thriftプロトコルハンドリング

### API / 機能一覧

- **`handleThriftLiff(...)`**  
  目的: Thriftプロトコルに基づくリクエスト処理  
  主なパラメータ: `HttpServletRequest request, HttpServletResponse response`  
  戻り値: なし (ストリームベースの応答)

### コアビジネスロジック

- `ThriftController`はThriftプロトコルのリクエストを処理します。HTTPヘッダー情報を通じてリクエストコンテキストを設定した後、実際のThriftサービス処理者を呼び出します。

### PMが知るべき制約と注意点

- プラットフォーム制約: 応答は"application/x-thrift"として提供されます。
- 外部依存: Thrift関連設定および外部サービス(サービス処理者)に依存します。

## 単語検討API

### API / 機能一覧

- **`checkWord(word: String, region: String?, criterions: List<WordCheckCriterion>?)`**  
  目的: 特定の単語の検討結果を返す  
  主なパラメータ: `String word`, `String? region`, `List<WordCheckCriterion>? criterions`  
  戻り値: `WordCheckResult`

### コアビジネスロジック

- `WordCheckController`は提供された単語と選択可能なパラメータを通じて単語使用の適切性を検討します。結果は`WordCheckService`を通じて得られます。

### PMが知るべき制約と注意点

- アクセス制限: 内部サーバーAPIに制限(@ServerInternalAPI)。
- 依存性: `WordCheckService`に依存します。

## YJ自動ログイン機能

### API / 機能一覧

- **`getYjAutoLoginStarterUrl(request: YjAutoLoginStarterUrlRequest)`**  
  目的: YJ自動ログイン起動URL生成  
  主なパラメータ: `YjAutoLoginStarterUrlRequest request`  
  戻り値: `YJAutoLoginStarterUrlResponse`

### コアビジネスロジック

- `YjAutoLoginController`は自動ログイン開始URLを生成するために様々なURL情報を収集、バリデーションを実施し、`YjAutoLoginService`を利用して結果を生成します。

### PMが知るべき制約と注意点

- データ検証必要: リクエストデータに対するバリデーション(@Validated)。
- クロスオリジンリクエスト許可: `@CrossOrigin`で設定されている。

---

# PM フィージビリティーチェック文書

## AccessToken関連機能

### API / 機能一覧
- `revokeAllLinkedTokens(accessTokens: List<String>)`  
  全ての連携されたアクセストークンを取り消します。  
  主なパラメータ: accessTokens (取り消すアクセストークン一覧)  
  戻り値: なし

### コアビジネスロジック
- 入力されたアクセストークンリストから他の連携されたトークンを収集。
- 収集した全てのトークンに対して非同期でトークン取り消しリクエストを送信。

### PMが知るべき制約と注意点
- `MAX_NUMS_REVOKE_ACCESS_TOKEN`が10に固定されており、これより多くのトークンが連携されている場合ログ警告が発生。
- 外部サービス依存: `channelService.revokeAccessToken`を呼び出し、失敗時に警告ログのみ残して進行。
- 基本アクセストークン有効期間は12時間で設定されている。

## AddToHomeScreen管理機能

### API / 機能一覧
- `createShortcutPageUrl(authResult: AuthResult, liffId: String, targetUrl: String, description: String?)`  
  ホームスクリーンに追加可能なURLを生成。  
  主なパラメータ: AuthResult, liffId, targetUrl, description  
  戻り値: 生成されたURL文字列

- `getShortcutSupportLiff(liffPermanentUrl: String)`  
  ShortcutサポートLIFFの情報を返す。  
  主なパラメータ: liffPermanentUrl (LIFF永続URL)  
  戻り値: LiffInfoオブジェクト

### コアビジネスロジック
- URLが有効であるかを検証し、認証情報と一致するかを確認。
- 認証されたLIFFのURLまたはミニアプリIDと比較してURLを生成。
- URL形式がhttpsまたはhttpでない場合例外を発生。

### PMが知るべき制約と注意点
- iOS専用機能であり、line schemeはサポートされない。
- `BAD_REQUEST`例外が発生する条件とメッセージが明示。
- 機能使用前に`ADD_TO_HOME_V2`フラグが必要。

## Athenz関連認証機能

### API / 機能一覧
- `buildAthenzClientHeaders(athenzProvider: AthenzProviderProperties)`  
  Athenzクライアントヘッダーを生成。  
  主なパラメータ: AthenzProviderProperties  
  戻り値: ヘッダーのマップ

### コアビジネスロジック
- Athenz新しいアクセストークンを発行し、これをキャッシュに保存。
- 定期的にトークンの有効性を確認し、期限切れ時に再発行。
- トークン有効時間が十分でない場合警告。

### PMが知るべき制約と注意点
- Athenz Client関連外部API呼び出しが必要。
- `TOKEN_TTL_MARGIN`が3分に設定されている。

## Auth関連機能

### API / 機能一覧
- `authWithUserAccessToken()`  
  ユーザーアクセストークンで認証を行う。  
  戻り値: なし

- `authWithLineAccessToken()`  
  LINEアクセストークンで認証を行う。  
  戻り値: なし

### コアビジネスロジック
- ユーザーリクエストヘッダーからアクセストークンを検証。
- Channelサービスと連携してトークン検証及びユーザー情報を取得。
- エラー発生時に例外を投げ適切なメッセージを返す。

### PMが知るべき制約と注意点
- 認証失敗時に`UnauthorizedException`発生。
- LINE Access Token解析中エラー発生時ログ警告。

## Channel Service管理機能

### API / 機能一覧
- `getChannel(channelId: Long)`  
  チャンネル情報を返す。  
  主なパラメータ: channelId  
  戻り値: Channelオブジェクト

- `verifyAccessToken(accessToken: String, remoteAddr: String)`  
  アクセストークンを認証し検証済み情報を返す。  
  戻り値: VerifyAccessTokenResponseオブジェクト

### コアビジネスロジック
- チャンネルGateway Client APIと相互作用してチャンネル及びアクセストークン情報を管理。
- キャッシュを活用してチャンネルと関連情報を効率的に管理。
- アクセストークンの有効性を精査し、失敗時にログ警告。

### PMが知るべき制約と注意点
- 外部サービス依存: チャンネルに関連する外部APIを多数呼び出し。
- UNAUTHORIZED状態から多様な例外処理を明示。

## Favorite LIFF管理機能

### API / 機能一覧
- `isUserLiffFavorite(mid: String, liffId: String): Boolean`  
  与えられたLIFF IDがユーザーのお気に入りか確認。  
  戻り値: Boolean

- `addFavorite(mid: String, liffId: String)`  
  ユーザーお気に入りにLIFF ID追加。  
  戻り値: なし

### コアビジネスロジック
- 与えられたMIDとLIFF IDでデータベース内を反復確認。
- 制限されたお気に入り最大数以上の場合例外発生。

### PMが知るべき制約と注意点
- ユーザー当たりお気に入り最大数の設定が必要（明示されたデフォルト値なし）。
- データベースの反復されたアクセスを最小化するためのトランザクション使用。

---

# LIFFサーバーサービス分析

## コア機能の概要
LIFFサーバーサービスは、LINE Front-end Framework (LIFF) アプリケーションをサポートするバックエンド機能の一部であり、セッション管理、バージョン互換性チェック、アプリバリデーション、履歴データの取得などの機能を提供しています。サービス分析に基づくインサイトは次の通りです：

### API / 機能一覧

1. **permanentLinkSupported(versionString: String?): Boolean**
   - 目的: 提供されたJS SDKバージョンが永久リンクをサポートするかの確認。
   - パラメータ: `versionString` (String)
   - 戻り値: Boolean

2. **isSPInboundModeApplicableTo(targetLocale: Locale): Boolean**
   - 目的: 指定されたロケールにSP Inbound Modeが適用可能かの判断。
   - パラメータ: `targetLocale` (Locale)
   - 戻り値: Boolean

3. **findById(liffId: String): LiffInfo**
   - 目的: LIFF IDを用いたLIFF情報の取得。
   - パラメータ: `liffId` (String)
   - 戻り値: LiffInfo

4. **findMiniApp(id: String): LiffInfo**
   - 目的: 必要な機能を含むミニアプリをIDで検索。
   - パラメータ: `id` (String)
   - 戻り値: LiffInfo
  
5. **getMiniAppList(userMid: String, source: MiniAppSource, lang: String, region: String, categoryId: Int?, offset: Int, limit: Int): GetMiniAppListResponse**
   - 目的: 指定したソース(履歴、お気に入り、または推薦)に基づくミニアプリリストの取得。
   - 主なパラメータ: `userMid` (String), `source` (MiniAppSource), `lang` (String), `region` (String)
   - 戻り値: GetMiniAppListResponse

6. **validate(forLiffAPI: LiffAPI, publicApi: Boolean, channelId: Long, liffId: String?, features: Collection<LiffNativeFeature>?, scopes: Collection<AllowedInfo>?)** 
   - 目的: LIFF APIリクエストの構造と権限の検証。
   - 主なパラメータ: `forLiffAPI`, `publicApi`, `channelId`, `liffId`

7. **startSession(liffSdkVersion: String?, originalSessionString: String?): String**
   - 目的: 指定されたJS SDKバージョンのセッションを初期化。
   - 主なパラメータ: `liffSdkVersion`, `originalSessionString`
   - 戻り値: sessionString (String)

### コアビジネスロジック

1. **バージョン検証**: `JsSdkVersionService`などのサービスは特定の機能が与えられたSDKバージョンでサポートされているかを確認する。渡されたバージョン文字列とハードコードされた最小バージョンを比較する。

2. **ロケールベースの評価**: `LandingPageService`のようなサービスは、ロケールに基づいて決定を下し、特定の地域にどの構成が適用されるかを判断する。

3. **リポジトリとの相互作用**: `LiffInfoService`などのサービスはリポジトリクラス(例: `LiffRepository`)を広範に使用し、ID、チャンネルデータ、あるいは記述に基づいて様々な検索メソッドを実装する。

4. **セッション及びコンテキスト管理**: `LiffTransitionService`はセッションIDを使用してセッションを管理し、適切なSDKバージョンを記録し確認する。一方、`LiffTokenService`は外部コンテキスト用にトークン化されたユーザーセッションコンテキストを構築する。

5. **MiniApp リスト取得**: `MiniAppHomeService`は履歴、お気に入りまたは推薦されたアプリを収集するために外部サービス呼び出しとデータベースを利用してミニアプリの分類されたリストを取得する。

### PMが知るべき制約と注意点

- **バージョン制約**: 一部の機能はハードコーディングされた最低SDKバージョンに基づいて条件付きでサポートされており、後方互換性を制限する可能性やクライアントアプリの更新を要求する場合があります。
  
- **ロケール特有のロジック**: 特定の機能や構成は指定されたロケールにのみ適用されることがあり、グローバルリリースの際には留意が必要です。

- **外部依存関係**: 複数のサービスがCentralDogmaやリポジトリなどの外部データソースに依存しており、これらのソースがダウンタイムや不整合で影響する可能性があります。

- **セッション依存**: 多くの機能がセッショントークンや文字列に依存しており、適切なセッション管理が無効または重複セッションを避けるために重要です。

- **プラットフォーム互換性**: 一部の機能や検証はプラットフォームに依存することがあり(iOSまたはAndroid専用バージョン)、ユーザーベース間で異なる振る舞いをもたらす可能性があります。

- **保留中の改善**: アノテーションとTODOによる判断から、一部のサービスはバージョンチェックとフラグシステムを指摘することで、部分的に実装されたまたは実験中の可能性があります。

この分析は、サービス相互作用の詳細を抽象化しながら、その能力と制約を要約したものです。ユーザー体験とインフラ需要の観点からの実装の影響を考慮し、サービス依存関係と特徴のロールアウトの潜在的影響に焦点を当てましょう。

---

# LIFFサーバーフィージビリティーチェック

## API / 機能一覧

### MiniCategoryService
- `findAll()`: 全てのカテゴリを返します。
- `findByCategoryId(categoryId: Int)`: 特定のカテゴリをIDで検索します。
- `save(category: Category)`: カテゴリを保存します。
- `delete(category: Category)`: カテゴリを削除します。
- `existsByLiffId(liffId: String)`: LIFF IDでカテゴリの存在を確認します。
- `getAllEnabledCategoriesByTypes(lang: String, region: String, categoryTypes: List<CategoryType>)`: キャッシュに保存された言語と地域別に有効なカテゴリリストをカテゴリタイプに従って返します。
- `getCategoriesWithApps(lang: String, region: String, orderedCategoryTypes: List<CategoryType>, maxCategories: Int, maxApps: Int, appsLowerLimit: Int, randomSeedForCategoryOrder: Int, randomSeedForAppOrder: Int, analyticsTag: String?)`: 言語と地域別にカテゴリと関連するLIFFアプリリストを返します。

### MiniVisitHistoryService
- `sendUserVisitEventIfNeeded(userMid: String, liffInfo: LiffInfo)`: 必要に応じてユーザーの訪問イベントをKafkaに送信します。
- `retrieveMiniHistory(userMid: String, offset: Int, maxHistory: Int)`: ユーザー履歴データをRedisから検索します。

### OaAddFriendRateLimitService
- `incAndCheck(userMid: String, channelId: Long)`: ユーザーの友達追加要求回数を増加させ、許容範囲を超えるか確認します。

### OaLiffHistoryService
- `sendOaLiffUsageEvent(userMid: String, botMid: String?, basicSearchId: String?, liffId: String, url: String)`: OA LIFF使用記録をイベントとして送信します。

### PermanentLinkService
- `convertToLiffJsRedirectUrlOrChannelCallbackUrl(channelId: Int?, redirectUriString: String?, baseUriString: String)`: LIFF JSリダイレクトURLまたはチャネルコールバックURLに変換します。
- `createPermanentLink(liffId: String, currentPageUrl: String, tryToCreateMiniUrl: Boolean)`: 永久リンクを生成します。

### ProviderService
- `buildProviderInfo(channel: ChannelInfo, liffInfo: LiffInfo)`: プロバイダー情報を生成します。
- `issueProviderSessionIdIfRequired(channel: ChannelInfo)`: 必要に応じてプロバイダーセッションIDを発行します。

### RecommendationService
- `existsByLiffId(liffId: String)`: LIFF IDで推薦データの存在を確認します。

### RequestRateLimitService
- `shouldReject(request: HttpServletRequest)`: リクエストを拒否するかどうかを判断します。

### SNSCrawlerService
- `isSNSCrawler(userAgent: String?)`: 提供されたUser-AgentがSNSクローラー調査対象か確認します。

### ServiceChannelService
- `getUserConsentUrl(userMid: String, chatMid: String?, lang: String?, channelId: Long, liffId: String, viewUrl: String, botPrompt: BotPrompt, permissions: Set<AllowedInfo>, sessionString: String, utm: Utm?)`: ユーザー同意URLを返します。
- `issueToken(userMid: String, channelId: Long, roomType: RoomType, scopes: List<String>)`: トークンを発行します。
- `postShareResult(ott: String, liffId: String, userMid: String, shareResultRequest: ShareResultRequest)`: 共有結果を送信します。

## コアビジネスロジック

- カテゴリーとLIFFアプリ管理: `MiniCategoryService`は多様な基準でカテゴリーと関連するLIFFアプリを検索及び管理します。データは主にDBから検索され、必要に応じてキャッシュが使用されます。
- ユーザー訪問履歴管理: `MiniVisitHistoryService`はユーザーのLIFFアプリ訪問記録をKafkaにイベントとして送信し、Redisに保存された履歴を検索します。
- Rate Limiting: `OaAddFriendRateLimitService`及び`RequestRateLimitService`は異なる基準でユーザーのリクエストを制限します。前者はRedisを、後者はCentralDogmaで操縦されます。
- プロバイダー及びチャネル関連機能: `ProviderService`と`ServiceChannelService`はユーザーが特定のチャネルやプロバイダーにアクセスするために必要な情報を提供し、ユーザー同意URLを提供します。

## PMが知るべき制約と注意点

- 最大カテゴリ数制限: `getCategoriesWithApps`関数でmaxCategories値は0〜20で制限されています。
- 外部サービス依存性: Kafkaを通じたイベント送信、Redisを通じたデータ保存、CentralDogmaを通じた設定管理などが含まれます。
- アクセス制限: データアクセス及び操縦は認証されたリクエストに限定します。
- キャッシュ使用: 一部APIは性能向上のためキャッシュを使用します。キャッシュTTL及び更新ポリシー確認が必要です。
- クライアント依存性: `ServiceChannelService`は外部API呼び出しにより動作失敗の可能性があります。
- リクエスト有効性: 誤った形式のURLリクエスト時に`BadRequestException`発生可能。
- ユーザーリクエストに対するRate Limitingが厳格に適用されます。重複リクエスト時に制限されることがあります。
- セキュリティ及び検証: `PermanentLinkService`の一部メソッドはセキュリティ問題で今後削除予定です。

---

# PM フィージビリティーチェック文書

## LIFF サービスに関連する機能分析

### SubWindowService - LIFF サブウィンドウセッション管理
#### API / 機能一覧
- `startSessionAndIssueMSIT(AuthenticationInfo, String, String, String, String?, SubLiffView)`: サブウィンドウセッションを開始しMSITトークンを発行します。
- `issueMST(AuthenticationInfo, String, String)`: MSITを基にMSTトークンを発行します。
- `getAppData(String)`: MST経由で保存されたアプリデータを取得します。
- `storeResult(AuthenticationInfo, String, SubLiffResult)`: サブウィンドウ操作結果を保存します。

#### コアビジネスロジック
1. **セッション生成及びトークン発行**: `startSessionAndIssueMSIT`はメインLIFFとサブウィンドウLIFFの情報を検証後、セッションを生成しMSIT及びMSTトークンを発行します。
2. **MST発行**: `issueMST`はMSITの有効性を検証した後、MSTを照会及び発行します。
3. **アプリデータ保存及び取得**: JSON形式のアプリデータを保存及び取得し、形式が適合しない場合は例外を発生させます。
4. **結果保存**: セッションに対応する結果情報の保存を処理します。

#### PMが知るべき制約と注意点
- **認証必須**: AuthenticationInfoを通じユーザーの認証情報が必要です。
- **外部サービス依存**: Redisなどを使用してセッションデータを保存及び取得します。
- **特定機能検証必要**: 特定LIFF機能(SUBWINDOW_COMMON_MODULE)の存在確認が必要です。

### TalkService - Square チャットルームメンバー検索
#### API / 機能一覧
- `getSquareChatMember(String, String): SquareChatMember`: Squareチャットルームの特定メンバー情報を検索します。

#### コアビジネスロジック
- **外部API呼び出し**: `SquareForAppPlatformClient`を利用して外部プラットフォームにチャットルームメンバー情報を要求します。

#### PMが知るべき制約と注意点
- **外部サービス依存**: `SquareForAppPlatformClient`を通じ外部APIに依存します。

### TestSettingService - テスト設定管理
#### API / 機能一覧
- `validateUserMid(String, String)`: APIのアクセス権を確認します。
- `versionUpdateChecker[LiffIDChecker]`: 特定LIFF IDに対するバージョン更新検査を実行します。
- `v3TokenRefreshChecker[LiffIDChecker]`: V3トークン更新チェックを実行します。
- `permanentLinkAPIChecker[LiffIDChecker]`: 永久リンクAPIエラーチェックを実行します。

#### コアビジネスロジック
1. **設定検査**: `CentralDogmaClient`を使用して設定ファイルから必要な設定をロードし、それぞれの条件検査ロジックに活用します。
2. **ユーザー認証管理**: APIアクセス時にユーザーMIDの許可有無を検査します。

#### PMが知るべき制約と注意点
- **テスト環境専用**: `@Profile(EXCEPT_TEST)`に指定されたプロファイルでのみ動作します。
- **外部設定依存**: 中央ドラマ設定からデータをロードして様々な設定を制御します。

### TidService - トラッキングID管理
#### API / 機能一覧
- `findTid(String, Long): String?`: 特定ユーザーのトラッキングID(TID)を検索します。

#### コアビジネスロジック
- **サーキットブレーカー連携**: 外部クライアントAPI呼び出し時にサーキットブレーカーを通じ損傷したサービス回避防止を実装します。
- **機能ライセンス確認**: ChannelServiceを通じ機能ライセンスが付与されているか確認します。

#### PMが知るべき制約と注意点
- **サーキットブレーカー動作**: 外部APIアクセス失敗時に