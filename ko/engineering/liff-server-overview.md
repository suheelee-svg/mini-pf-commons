---
title: liff-server — Engineering Overview
owner: mini-pf-repo-manager
last_updated: 2026-06-23
---

> 자동 생성됨 (MINI PF Repo Manager baseline 스캔 2026-06-23)
> Feasibility 판단용 pseudocode — 실제 구현 코드가 아님

# PM Feasibility 체크 문서: LIFF Server 기능 분석

## Add To Home Screen 기능

### API / 기능 목록
- `GET /api/shortcut`  
  - 목적: LIFF 앱에 대한 단축 URL을 생성.  
  - 주요 파라미터: `liffId`, `url`, `description`  
  - 반환값: `shortcutPageUrl`
  
- `GET /SHORTCUT_PAGE`  
  - 목적: 단축 주소에 대한 화면 뷰 제공.  
  - 주요 파라미터: `targetUrl`, `description`, `locale`

### 핵심 비즈니스 로직
- `getShortCutPageUrl`: 사용자의 인증 토큰을 사용해 인증 확인 후, `AddToHomeScreenService`를 이용하여 단축 URL을 생성.
- `shortCutPage`: 제공된 URL과 optional한 설명을 바탕으로 사용자 디바이스의 아이콘 정보와 함께 뷰를 생성. UIStaticResourceService에서 제공하는 데이터를 추가하여 사용자 뷰를 구성.

### PM이 알아야 할 제약 및 주의사항
- **접근 제한**: @AuthWithUserAccessToken 어노테이션을 통해 사용자 액세스 토큰 필요.
- **외부 서비스 의존**: MessageSource와 ObjectMapper를 통해 다국어 지원 및 JSON 처리를 수행.

## DevTest 환경 전용 기능

### API / 기능 목록
- `GET /-/test/tid`  
  - 목적: 테스트 환경에서 TID 조회.  
  - 주요 파라미터: `mid`, `channelId`  
  
- `GET /-/test/redis`  
  - 목적: Redis에서 특정 키의 값 조회.  
  - 주요 파라미터: `key`  
  
- `POST /-/test/redis`  
  - 목적: Redis에 키-값 쌍을 일정 시간 동안 저장.  
  - 주요 파라미터: `key`, `value`

### 핵심 비즈니스 로직
- 테스트 환경에서만 사용 가능한 API로, TID 검색, Redis 데이터 조회 및 설정, PubSub 테스트, 로그 생성, 메모리 오류 테스트 등을 포함.

### PM이 알아야 할 제약 및 주의사항
- **플랫폼 제약**: @Profile 어노테이션으로 테스트, 로컬, 베타 환경에서만 사용 가능.
- **기능 제한**: 이 API는 개발 및 테스트 목적에 한정. 프로덕션 환경에 사용 금지.

## Incremental Agreement 기능

### API / 기능 목록
- `GET /liff/v2/incrementalAgreement/unauthorizedPermissions`  
  - 목적: 사용자가 추가적으로 동의할 수 있는 권한 목록 반환.  
  - 주요 파라미터: `liffId`  
  - 반환값: 사용자가 동의하지 않은 권한 목록.

### 핵심 비즈니스 로직
- LIFF 애플리케이션의 권한을 조회하여 사용자가 아직 동의하지 않은 권한을 반환. 사용자의 액세스토큰과 LIFF 앱의 소유자 검증을 수행.

### PM이 알아야 할 제약 및 주의사항
- **접근 제한**: AuthWithUserAccessToken 어노테이션으로 사용자 인증 필요.
- **권한 검증**: 권한의 증가에 따라 시스템에 대한 동의 검증 필요.

## Internal SubWindow API

### API / 기능 목록
- `POST /internal/liff/v1/sub/msit`  
  - 목적: MSIT 발급을 통한 세션 시작.  
  - 주요 파라미터: `mstChallenge`, `mainLiffId`, `subLiffId`, `appData`, `view`  

### 핵심 비즈니스 로직
- 인증 정보를 바탕으로 서브 LIFF 세션을 시작하고 MSIT를 발급하여 반환. 세션 시작에 필요한 설정을 SubWindowService를 통해 확인 및 처리.

### PM이 알아야 할 제약 및 주의사항
- **접근 제한**: ServerRestAPI 및 내부적인 인증 처리로 외부 접근 차단.
- **기능 검증**: 내부 플랫폼간 연동에서 검증된 데이터만 사용.

## Permanent Link 기능

### API / 기능 목록
- `POST /liff/v2/permanentLink`  
  - 목적: 영구 링크 생성 및 반환.  
  - 주요 파라미터: `liffId`, `currentPageUrl`  
  - 반환값: `permanentLinkUrl`

### 핵심 비즈니스 로직
- 요청된 LIFF ID를 바탕으로 현재 페이지에 대한 영구 링크를 생성하여 반환. 필요한 경우 미니 도메인을 통한 확인을 수행.

### PM이 알아야 할 제약 및 주의사항
- **접근 제한**: 사용자의 접근 경로에 따른 가변적 처리 필요.
- **외부 연동**: PermanentLinkService 활용 시 외부 API 조건 검토 필요.

---

# LIFF Server Feasibility Check Documentation

## Error Handling

### API / 기능 목록

- **`handleHttpStatusException(e: HttpStatusException)`**  
  목적: HttpStatusException 발생 시 리다이렉트  
  주요 파라미터: `HttpStatusException e`  
  반환값: `RedirectView`

- **`handleException()`**  
  목적: 일반적인 예외 발생 시 리다이렉트  
  반환값: `RedirectView`

- **`error(request: HttpServletRequest, response: HttpServletResponse)`**  
  목적: 에러 핸들링 및 에러 응답 생성  
  주요 파라미터: `HttpServletRequest request`, `HttpServletResponse response`  
  반환값: 에러 응답 객체

### 핵심 비즈니스 로직

- `RedirectExceptionHandlerAdvice`는 예외를 처리하여 특정 URL로 리다이렉트합니다. HttpStatusException인 경우 특정 오류 코드와 설명을 포함하여 리다이렉트하고, 그 외의 모든 예외는 일반 서버 오류 페이지로 이동합니다.

- `RestErrorController`는 웹 요청에 대한 에러 처리 메커니즘을 제공합니다. 적절한 에러 속성을 수집하여 `ExceptionHandleService`를 통해 에러 응답을 빌드합니다.

### PM이 알아야 할 제약 및 주의사항

- 접근 제한: `RedirectExceptionHandlerAdvice`는 특정 애노테이션(@LiffRedirectController)으로 제한된 컨트롤러의 예외만 처리합니다.
- 외부 서비스 의존: `RestErrorController`는 내부 서비스인 `ExceptionHandleService`를 사용하여 에러 응답을 생성합니다.

## SubWindow 기능

### API / 기능 목록

- **`showMessageHandlerPage(identifier: String)`**  
  목적: 메시지 핸들러 페이지 표시  
  주요 파라미터: `String identifier`  
  반환값: `ModelAndView`

### 핵심 비즈니스 로직

- `SubWindowController`는 `/liff/v2/sub/messageHandler` 경로에서 POST 요청을 받아 특정 식별자와 함께 메시지 핸들러 페이지를 렌더링합니다. 이 페이지는 정적 리소스 경로, 버전 태그 등을 동적으로 설정합니다.

### PM이 알아야 할 제약 및 주의사항

- 플랫폼 제약: 요청은 `x-www-form-urlencoded` 형식으로 전달되어야 합니다.
- 외부 서비스 의존: `UIStaticResourceService`에서 제공하는 환경 설정에 의존합니다.

## 테스트 및 내부 API

### API / 기능 목록

- **`oaLiffHistory(req: CreateOaLiffUsageEventRequest)`**  
  목적: LIFF 사용 이벤트 기록  
  주요 파라미터: `CreateOaLiffUsageEventRequest req`  
  반환값: `MiniAppSuggestionService.AppSuggestion`

### 핵심 비즈니스 로직

- `TestAPIController`는 특정 사용 이벤트를 기록합니다. 이 과정에서 사용자 MID 검증과 권한 검사가 수행되며, 그 후 `oaLiffHistoryService`가 실제 이벤트 전송을 처리합니다.

### PM이 알아야 할 제약 및 주의사항

- 접근 제한: 서버 내부 API로 @ServerInternalAPI 애노테이션이 적용됩니다.
- 인증 및 권한: 중앙 관리 설정(ACL)에 따라 접근이 제한됩니다.

## Thrift 프로토콜 핸들링

### API / 기능 목록

- **`handleThriftLiff(...)`**  
  목적: Thrift 프로토콜 기반 리케스트 처리  
  주요 파라미터: `HttpServletRequest request, HttpServletResponse response`  
  반환값: 없음 (스트림 기반 응답)

### 핵심 비즈니스 로직

- `ThriftController`는 Thrift 프로토콜 요청을 처리합니다. HTTP 헤더 정보를 통해 요청 컨텍스트를 설정한 후, 실제 Thrift 서비스 처리자를 호출합니다.

### PM이 알아야 할 제약 및 주의사항

- 플랫폼 제약: 응답은 "application/x-thrift"로 제공됩니다.
- 외부 의존: Thrift 관련 설정 및 외부 서비스(서비스 처리자)에 의존합니다.

## 단어 검토 API

### API / 기능 목록

- **`checkWord(word: String, region: String?, criterions: List<WordCheckCriterion>?)`**  
  목적: 특정 단어의 검토 결과 반환  
  주요 파라미터: `String word`, `String? region`, `List<WordCheckCriterion>? criterions`  
  반환값: `WordCheckResult`

### 핵심 비즈니스 로직

- `WordCheckController`는 제공된 단어와 선택적 파라미터를 통해 단어 사용의 적절성을 검토합니다. 결과는 `WordCheckService`를 통해 얻어집니다.

### PM이 알아야 할 제약 및 주의사항

- 접근 제한: 내부 서버 API로 제한(@ServerInternalAPI).
- 의존성: `WordCheckService`에 의존합니다.

## YJ 자동로그인 기능

### API / 기능 목록

- **`getYjAutoLoginStarterUrl(request: YjAutoLoginStarterUrlRequest)`**  
  목적: YJ 자동로그인 시동 URL 생성  
  주요 파라미터: `YjAutoLoginStarterUrlRequest request`  
  반환값: `YJAutoLoginStarterUrlResponse`

### 핵심 비즈니스 로직

- `YjAutoLoginController`는 자동 로그인 시작 URL을 생성하기 위해 다양한 URL 정보를 수집, 유효성 검사를 하고, `YjAutoLoginService`를 이용해 결과를 생성합니다.

### PM이 알아야 할 제약 및 주의사항

- 데이터 검증 필요: 요청 데이터에 대한 유효성 검사(@Validated).
- 크로스 오리진 요청 허용: `@CrossOrigin`으로 설정되어 있음.

---

# PM Feasibility 체크 문서

## AccessToken 관련 기능

### API / 기능 목록
- `revokeAllLinkedTokens(accessTokens: List<String>)`  
  모든 연결된 액세스 토큰을 취소합니다.  
  주요 파라미터: accessTokens (취소할 액세스 토큰 목록)  
  반환값: 없음

### 핵심 비즈니스 로직
- 입력받은 액세스 토큰 리스트로부터 다른 연결된 토큰을 수집.
- 수집한 모든 토큰에 대해 비동기로 토큰 취소 요청을 전송.

### PM이 알아야 할 제약 및 주의사항
- `MAX_NUMS_REVOKE_ACCESS_TOKEN`이 10으로 고정되어 있어, 이보다 많은 토큰이 연결되어 있는 경우 로그 경고가 발생.
- 외부 서비스 의존: `channelService.revokeAccessToken`를 호출하며, 실패 시 경고 로그만 남긴 채 진행.
- 기본 액세스 토큰 유효 기간은 12시간으로 설정되어 있음.

## AddToHomeScreen 관리 기능

### API / 기능 목록
- `createShortcutPageUrl(authResult: AuthResult, liffId: String, targetUrl: String, description: String?)`  
  홈 스크린에 추가 가능한 URL을 생성.  
  주요 파라미터: AuthResult, liffId, targetUrl, description  
  반환값: 생성된 URL 문자열

- `getShortcutSupportLiff(liffPermanentUrl: String)`  
  Shortcut 지원 LIFF의 정보를 반환.  
  주요 파라미터: liffPermanentUrl (LIFF 영구 URL)  
  반환값: LiffInfo 객체

### 핵심 비즈니스 로직
- URL이 유효한지를 검증하고, 인증 정보와 일치하는지 확인.
- 인증된 LIFF의 URL 또는 미니앱 ID와 비교하여 URL을 생성.
- URL 형식이 https 또는 http가 아니면 예외를 발생시킴.

### PM이 알아야 할 제약 및 주의사항
- iOS 전용 기능이며, line scheme은 지원되지 않음.
- `BAD_REQUEST` 예외가 발생할 수 있는 조건 및 메시지가 명시.
- 기능 사용 전 `ADD_TO_HOME_V2` 플래그가 필요.

## Athenz 관련 인증 기능

### API / 기능 목록
- `buildAthenzClientHeaders(athenzProvider: AthenzProviderProperties)`  
  Athenz 클라이언트 헤더를 생성.  
  주요 파라미터: AthenzProviderProperties  
  반환값: 헤더의 맵

### 핵심 비즈니스 로직
- Athenz 새로운 액세스 토큰을 발행하고 이를 캐시에 저장.
- 주기적으로 토큰의 유효성을 확인하여 만료 시 새로 발급.
- 토큰 유효 시간이 충분하지 않은 경우 경고.

### PM이 알아야 할 제약 및 주의사항
- Athenz Client 관련 외부 API 호출 필요.
- `TOKEN_TTL_MARGIN`이 3분으로 설정되어 있음.

## Auth 관련 기능

### API / 기능 목록
- `authWithUserAccessToken()`  
  사용자 엑세스 토큰으로 인증 수행.  
  반환값: 없음

- `authWithLineAccessToken()`  
  LINE 액세스 토큰으로 인증 수행.  
  반환값: 없음

### 핵심 비즈니스 로직
- 사용자 요청 헤더에서 액세스 토큰을 검증.
- Channel 서비스와 연동하여 토큰 검증 및 사용자 정보를 획득.
- 오류 발생 시 예외를 던지고 적절한 메시지를 반환.

### PM이 알아야 할 제약 및 주의사항
- 인증 실패 시 `UnauthorizedException` 발생.
- LINE Access Token 파싱 중 오류 발생 시 로그 경고.

## Channel Service 관리 기능

### API / 기능 목록
- `getChannel(channelId: Long)`  
  채널 정보를 반환.  
  주요 파라미터: channelId  
  반환값: Channel 객체

- `verifyAccessToken(accessToken: String, remoteAddr: String)`  
  액세스 토큰을 인증하고 검증된 정보를 반환.  
  반환값: VerifyAccessTokenResponse 객체

### 핵심 비즈니스 로직
- 채널 Gateway Client API와 상호작용하여 채널 및 액세스 토큰 정보를 관리.
- 캐시를 활용하여 채널과 관련된 정보를 효율적으로 관리.
- 액세스 토큰의 유효성을 검토하여 실패 시 로그 경고.

### PM이 알아야 할 제약 및 주의사항
- 외부 서비스 의존: 채널과 관련된 외부 API를 다수 호출.
- UNAUTHORIZED 상태로부터 다양한 예외 처리를 명시. 

## Favorite LIFF 관리 기능

### API / 기능 목록
- `isUserLiffFavorite(mid: String, liffId: String): Boolean`  
  주어진 LIFF ID가 사용자의 즐겨찾기인지 확인.  
  반환값: Boolean

- `addFavorite(mid: String, liffId: String)`  
  사용자 즐겨찾기에 LIFF ID 추가.  
  반환값: 없음

### 핵심 비즈니스 로직
- 주어진 MID와 LIFF ID로 데이터베이스에서 반복 확인.
- 제한된 즐겨찾기 최대 수 이상 시 예외 발생.

### PM이 알아야 할 제약 및 주의사항
- 사용자당 즐겨찾기 최대 개수 설정 필요 (명시된 기본값 없음).
- 데이터베이스의 반복된 접근을 최소화하기 위한 트랜잭션 사용.

---

# LIFF Server Service Analysis

## Core Functionality Overview
LIFF server services are part of the backend functionalities supporting LINE Front-end Framework (LIFF) applications, offering features like session management, version compatibility checks, app validations, and historical data retrieval. Here are the insights based on the service analysis:

### API / 기능 목록

1. **permanentLinkSupported(versionString: String?): Boolean**
   - 목적: Check if a given JS SDK version supports permanent links.
   - 파라미터: `versionString` (String)
   - 반환값: Boolean

2. **isSPInboundModeApplicableTo(targetLocale: Locale): Boolean**
   - 목적: Determine if SP Inbound Mode is applicable for a given locale.
   - 파라미터: `targetLocale` (Locale)
   - 반환값: Boolean

3. **findById(liffId: String): LiffInfo**
   - 목적: Retrieve LIFF information by ID.
   - 파라미터: `liffId` (String)
   - 반환값: LiffInfo

4. **findMiniApp(id: String): LiffInfo**
   - 목적: Find a Mini App by ID and ensure it includes required features.
   - 파라미터: `id` (String)
   - 반환값: LiffInfo
  
5. **getMiniAppList(userMid: String, source: MiniAppSource, lang: String, region: String, categoryId: Int?, offset: Int, limit: Int): GetMiniAppListResponse**
   - 목적: Fetch Mini App list based on the specified source (history, favorites, or recommended).
   - 주요 파라미터: `userMid` (String), `source` (MiniAppSource), `lang` (String), `region` (String)
   - 반환값: GetMiniAppListResponse

6. **validate(forLiffAPI: LiffAPI, publicApi: Boolean, channelId: Long, liffId: String?, features: Collection<LiffNativeFeature>?, scopes: Collection<AllowedInfo>?)** 
   - 목적: Validate a LIFF API request for structure and permissions.
   - 주요 파라미터: `forLiffAPI`, `publicApi`, `channelId`, `liffId`

7. **startSession(liffSdkVersion: String?, originalSessionString: String?): String**
   - 목적: Initialize a session for a given JS SDK version.
   - 주요 파라미터: `liffSdkVersion`, `originalSessionString`
   - 반환값: sessionString (String)

### 핵심 비즈니스 로직

1. **Version Validation**: Services like `JsSdkVersionService` check if certain features are supported in given SDK versions. Comparisons of passed version strings with hard-coded minimum versions are regularly executed.

2. **Locale-Based Evaluation**: Services such as `LandingPageService` make decisions based on locale, determining which configurations apply to certain geographical regions.

3. **Repository Interaction**: `LiffInfoService` and other services extensively use repository classes (e.g., `LiffRepository`) to fetch and manage persistent data, implementing various find methods based on IDs, channel data, or descriptions.

4. **Session and Context Management**: The `LiffTransitionService` manages sessions using session IDs, ensuring that proper SDK versions are logged and verified, whereas `LiffTokenService` constructs user session contexts secure with tokenization for external contexts.

5. **MiniApp List Retrieval**: `MiniAppHomeService` retrieves categorized lists of mini-apps by employing external service calls and databases to gather history, favorite, or recommended apps.

### PM이 알아야 할 제약 및 주의사항

- **Version Constraints**: Some features are conditionally supported based on hardcoded minimum SDK versions, which might limit backward compatibility or require updates in client apps.
  
- **Locale-Specific Logic**: Certain features or configurations may only apply in specified locales, which needs to be considered for global releases.

- **External Dependencies**: Several services depend on external data sources like CentralDogma or repositories, implying that any downtime or inconsistency in these sources can impact service reliability.

- **Session Dependency**: Many functionalities depend on session tokens or strings, ensuring proper session management is crucial to avoid invalid or duplicate sessions.

- **Platform Compatibility**: Some functionalities or validations might be platform-dependent (e.g., iOS or Android specific versions), potentially leading to differential behavior across user bases.

- **Pending Enhancements**: Judging by the annotations and TODOs, observed services may still have partially implemented or experimental features indicated by version checks and feature flag systems.

This analysis abstracts the detailed service interactions while summarizing their capacities and constraints. Consider these implementations' impacts on user experience and infrastructure demands, focusing on service dependencies and potential feature rollout impacts.

---

# LIFF Server Feasibility 분석

## API / 기능 목록

### MiniCategoryService
- `findAll()`: 모든 카테고리를 반환합니다.
- `findByCategoryId(categoryId: Int)`: 특정 카테고리를 ID로 조회합니다.
- `save(category: Category)`: 카테고리를 저장합니다.
- `delete(category: Category)`: 카테고리를 삭제합니다.
- `existsByLiffId(liffId: String)`: LIFF ID로 카테고리 존재 여부를 확인합니다.
- `getAllEnabledCategoriesByTypes(lang: String, region: String, categoryTypes: List<CategoryType>)`: 캐시에 저장된 언어와 지역별로 활성화된 카테고리 목록을 카테고리 타입에 따라 반환합니다. 
- `getCategoriesWithApps(lang: String, region: String, orderedCategoryTypes: List<CategoryType>, maxCategories: Int, maxApps: Int, appsLowerLimit: Int, randomSeedForCategoryOrder: Int, randomSeedForAppOrder: Int, analyticsTag: String?)`: 언어와 지역별로 카테고리와 관련된 LIFF 앱 목록을 반환합니다.

### MiniVisitHistoryService
- `sendUserVisitEventIfNeeded(userMid: String, liffInfo: LiffInfo)`: 필요 시 사용자의 방문 이벤트를 Kafka로 전송합니다.
- `retrieveMiniHistory(userMid: String, offset: Int, maxHistory: Int)`: 사용자 이력 데이터를 Redis에서 조회합니다.

### OaAddFriendRateLimitService
- `incAndCheck(userMid: String, channelId: Long)`: 사용자의 친구 추가 요청 횟수를 증가시키고, 허용 범위를 초과하는지 확인합니다.

### OaLiffHistoryService
- `sendOaLiffUsageEvent(userMid: String, botMid: String?, basicSearchId: String?, liffId: String, url: String)`: OA LIFF 사용 기록을 이벤트로 전송합니다.

### PermanentLinkService
- `convertToLiffJsRedirectUrlOrChannelCallbackUrl(channelId: Int?, redirectUriString: String?, baseUriString: String)`: LIFF JS 리디렉트 URL 또는 채널 콜백 URL로 변환합니다.
- `createPermanentLink(liffId: String, currentPageUrl: String, tryToCreateMiniUrl: Boolean)`: 영구 링크를 생성합니다.

### ProviderService
- `buildProviderInfo(channel: ChannelInfo, liffInfo: LiffInfo)`: 제공자 정보를 생성합니다.
- `issueProviderSessionIdIfRequired(channel: ChannelInfo)`: 필요한 경우 제공자 세션 ID를 발행합니다.

### RecommendationService
- `existsByLiffId(liffId: String)`: LIFF ID로 추천 데이터의 존재 여부를 확인합니다.

### RequestRateLimitService
- `shouldReject(request: HttpServletRequest)`: 요청을 거부할지 여부를 판단합니다.

### SNSCrawlerService
- `isSNSCrawler(userAgent: String?)`: 주어진 User-Agent가 SNS 크롤러 조사의 대상인지 확인합니다.

### ServiceChannelService
- `getUserConsentUrl(userMid: String, chatMid: String?, lang: String?, channelId: Long, liffId: String, viewUrl: String, botPrompt: BotPrompt, permissions: Set<AllowedInfo>, sessionString: String, utm: Utm?)`: 사용자 동의 URL을 반환합니다.
- `issueToken(userMid: String, channelId: Long, roomType: RoomType, scopes: List<String>)`: 토큰을 발급합니다.
- `postShareResult(ott: String, liffId: String, userMid: String, shareResultRequest: ShareResultRequest)` : 공유 결과를 전송합니다.

## 핵심 비즈니스 로직

- 카테고리 및 LIFF 앱 관리: `MiniCategoryService`는 다양한 기준으로 카테고리와 관련 LIFF 앱을 조회 및 관리합니다. 데이터가 주로 DB에서 조회되며, 필요한 경우 캐시를 사용합니다.
- 사용자 방문 이력 관리: `MiniVisitHistoryService`는 사용자의 LIFF 앱 방문 기록을 Kafka에 이벤트로 전송하고 Redis에 저장된 이력을 조회합니다.
- Rate Limiting: `OaAddFriendRateLimitService` 및 `RequestRateLimitService`는 각기 다른 기준으로 사용자의 요청을 제한합니다. 전자는 Redis를, 후자는 CentralDogma에서 조작됩니다.
- Provider 및 Channel 관련 기능: `ProviderService`와 `ServiceChannelService`는 사용자가 특정 채널이나 제공자에 접근할 수 있도록 필요한 정보를 제공하고, 사용자 동의 URL을 제공합니다.

## PM이 알아야 할 제약 및 주의사항

- 최대 카테고리 수 제한: `getCategoriesWithApps` 함수에서 maxCategories 값은 0~20으로 제한되어 있습니다.
- 외부 서비스 의존성: Kafka를 통한 이벤트 전송, Redis를 통한 데이터 저장, CentralDogma를 통한 설정 관리 등이 포함됩니다.
- 접근 제한: 데이터 접근 및 조작은 인증된 요청에 한정합니다.
- 캐시 사용: 일부 API는 성능 향상을 위해 캐시를 사용합니다. 캐시 TTL 및 갱신 정책 확인이 필요합니다.
- 클라이언트 의존성: `ServiceChannelService`는 외부 API 호출에 따라 동작 실패 가능성 있음.
- 요청 유효성: 잘못된 형식의 URL 요청 시 `BadRequestException` 발생 가능.
- 사용자 요청에 대한 Rate Limiting이 엄격하게 적용됩니다. 중복 요청 시 제한될 수 있습니다.
- 보안 및 검증: `PermanentLinkService` 일부 메소드는 보안 문제로 제거될 예정입니다.

---

# PM Feasibility 체크 문서

## LIFF 서비스와 관련된 기능 분석

### SubWindowService - LIFF 하위 창 세션 관리
#### API / 기능 목록
- `startSessionAndIssueMSIT(AuthenticationInfo, String, String, String, String?, SubLiffView)`: 하위 창 세션을 시작하고 MSIT 토큰을 발급합니다.
- `issueMST(AuthenticationInfo, String, String)`: MSIT를 기반으로 MST 토큰을 발급합니다.
- `getAppData(String)`: MST를 통해 저장된 앱 데이터를 가져옵니다.
- `storeResult(AuthenticationInfo, String, SubLiffResult)`: 하위 창 작업 결과를 저장합니다.

#### 핵심 비즈니스 로직
1. **세션 생성 및 토큰 발급**: `startSessionAndIssueMSIT`는 메인 LIFF와 하위 창 LIFF의 정보를 검증 후 세션을 생성하고 MSIT 및 MST 토큰을 발급합니다.
2. **MST 발급**: `issueMST`는 MSIT의 유효성을 검사한 뒤 MST를 조회 및 발급합니다.
3. **앱 데이터 저장 및 조회**: JSON 형식의 앱 데이터를 저장 및 조회하며, 형식이 맞지 않을 경우 예외를 발생시킵니다.
4. **결과 저장**: 세션에 상응하는 결과 정보의 저장을 처리합니다.

#### PM이 알아야 할 제약 및 주의사항
- **인증 필요**: AuthenticationInfo를 통해 사용자의 인증 정보가 요구됩니다.
- **외부 서비스 의존**: Redis 등을 사용하여 세션 데이터를 저장 및 조회합니다.
- **특정 기능 검증 필요**: 특정 LIFF 기능(SUBWINDOW_COMMON_MODULE)의 존재 여부를 확인합니다.

### TalkService - Square 대화방 멤버 조회
#### API / 기능 목록
- `getSquareChatMember(String, String): SquareChatMember`: Square 대화방의 특정 멤버 정보를 조회합니다.

#### 핵심 비즈니스 로직
- **외부 API 호출**: `SquareForAppPlatformClient`를 통해 외부 플랫폼에 대화방 멤버 정보를 요청합니다.

#### PM이 알아야 할 제약 및 주의사항
- **외부 서비스 의존**: `SquareForAppPlatformClient`를 통해 외부 API에 의존합니다.

### TestSettingService - 테스트 설정 관리
#### API / 기능 목록
- `validateUserMid(String, String)`: API의 접근 권한을 확인합니다.
- `versionUpdateChecker[LiffIDChecker]`: 특정 LIFF ID에 대해 버전 업데이트 검사를 수행합니다.
- `v3TokenRefreshChecker[LiffIDChecker]`: V3 토큰 갱신 검사를 수행합니다.
- `permanentLinkAPIChecker[LiffIDChecker]`: 영구 링크 API 오류 검사를 수행합니다.

#### 핵심 비즈니스 로직
1. **설정 검사**: `CentralDogmaClient`를 통한 설정 파일에서 필요한 설정을 로드하여 각각의 조건 검사 로직에 활용합니다.
2. **사용자 인증 관리**: API 접근 시 사용자 MID의 허용 여부를 검사합니다.

#### PM이 알아야 할 제약 및 주의사항
- **테스트 환경 전용**: `@Profile(EXCEPT_TEST)`로 지정된 프로파일에서만 동작합니다.
- **외부 설정 의존**: 중앙 Dogma 설정에서 데이터를 로드하여 다양한 설정을 제어합니다.

### TidService - 트래킹 ID 관리
#### API / 기능 목록
- `findTid(String, Long): String?`: 특정 사용자의 트래킹 ID(TID)를 검색합니다.

#### 핵심 비즈니스 로직
- **Circuit Breaker 연동**: 외부 클라이언트 API 호출 시 Circuit Breaker를 통해 손상된 서비스 회피 방지를 구현합니다.
- **기능 라이선스 확인**: ChannelService를 통해 기능 라이선스가 부여되었는지 확인합니다.

#### PM이 알아야 할 제약 및 주의사항
- **Circuit Breaker 동작**: 외부 API 접근 실패 시 지정된 기간 차단 상태를 유지합니다.

### UIStaticResourceService - UI 정적 자원 설정
#### API / 기능 목록
- `UIStaticSetting`: 중앙 Dogma를 통해 최신 UI 정적 리소스를 조회하는 설정을 제공합니다.

#### 핵심 비즈니스 로직
- **정적 리소스 관리**: 중앙 Dogma 클라이언트를 사용하여 UI 리소스 설정을 관리합니다.

#### PM이 알아야 할 제약 및 주의사항
- **정적 설정 의존**: 중앙 Dogma에서 관리되는 설정 파일에 의존합니다.

### ZapClientService - ZAP API 인증 토큰 관리
#### API / 기능 목록
- `getAccessToken(): String`: ZAP API 호출에 필요한 인증 토큰을 반환합니다.

#### 핵심 비즈니스 로직
1. **토큰 발급 및 갱신**: RSA 서명을 생성하여 새로운 인증 토큰을 발급받고, TTL(TTL Margin 적용)의 기준으로 갱신을 관리합니다.
2. **동시성 제어**: `ReentrantLock`을 사용하여 토큰 갱신 시 동시성을 제어합니다.

#### PM이 알아야 할 제약 및 주의사항
- **인증 구성 필요**: 개인 JWK를 통한 RSA 서명 및 인증 요구.
- **Token TTL Margin**: 토큰 갱신의 안정성을 위해 남은 시간을 30초로 보장.

### ZapService - ID 연합 상태 확인
#### API / 기능 목록
- `isIdFederationComplete(String): Boolean`: 특정 사용자의 ID 연합 상태를 확인합니다.

#### 핵심 비즈니스 로직
- **연합 서비스 상태 체크**: ZAP API를 통해 사용자 ID 연합 상태를 확인합니다. 연결 여부를 파악하고, 모든 그룹 서비스(애플 계정 등)에 연결이 완료되었는지 검증합니다.

#### PM이 알아야 할 제약 및 주의사항
- **외부 서비스 의존**: ZapClient와 통신하여 사용자 계정의 연합 상태를 확인합니다.

---

# LIFF Server - Word Check and Character Validation

## API / 기능 목록

### CharWhitelistService
- `validate(text: String): List<String>`  
  주어진 문자열에서 허용되지 않은 문자를 식별하고 반환합니다.
  - 주요 파라미터: `text` - 검증할 문자열
  - 반환값: 허용되지 않은 문자 목록

- `isValid(codePoint: Int): Boolean`  
  주어진 유니코드 포인트가 허용된 블록인지 확인합니다.
  - 주요 파라미터: `codePoint` - 검증할 유니코드 포인트
  - 반환값: Boolean 값으로 유효성 여부

### InvalidCharService
- `sanitize(src: String): String`  
  유효하지 않은 제어 문자를 제거한 문자열을 반환합니다.
  - 주요 파라미터: `src` - 변환할 문자열
  - 반환값: 변환된 문자열

- `findSpaceAndIdeographicSpaceAtHeadOrTail(src: String): String?`  
  문자열의 시작과 끝에 있는 공백 확인 후 첫 번째 발견된 공백 반환
  - 주요 파라미터: `src` - 검증할 문자열
  - 반환값: 발견된 공백 문자열 또는 null

- `findMultipleWhitespaces(src: String): String?`  
  두 개 이상의 연속적인 공백을 찾습니다.
  - 주요 파라미터: `src` - 검증할 문자열
  - 반환값: 발견된 공백 문자열 또는 null

- `validateCommon(src: String): List<String>`  
  주어진 문자열에 대해 표준 invalid char의 유효성을 검사합니다.
  - 주요 파라미터: `src` - 검증할 문자열
  - 반환값: 유효하지 않은 단어 목록

### WordCheckService
- `check(word: String, region: String?, criterions: List<WordCheckCriterion>): WordCheckResult`  
  단어의 다양한 검증 기준을 확인합니다.
  - 주요 파라미터: `word` - 확인할 단어, `region` - 지역 정보, `criterions` - 검증 기준 목록
  - 반환값: WordCheckResult로 검증 결과

- `forceReloadWordRules()`  
  강제로 단어 검증 규칙을 다시 로드합니다.

## 핵심 비즈니스 로직

- `CharWhitelistService` 클래스는 CentralDogma에서 유니코드 허용 블록 정보를 조회하여, 문자열 내 각 문자 코드포인트가 허용된 블록에 속하는지 검증합니다.
  
- `InvalidCharService`는 문자열에서 허용되지 않는 특수 공백이나 제어 문자를 탐지하고, 유효한 공백/문자로 인해 유효성을 정의합니다.

- `WordCheckService`는 NG 단어, 예약어 및 유효하지 않은 문자를 확인하며, CentralDogma를 통해 최신 검증 규칙을 주기적으로 로드하여 사용합니다.

## PM이 알아야 할 제약 및 주의사항

- **접근 제한:** 제공된 소스 코드에는 특정 접근 제한 어노테이션이나 표시가 없으므로, 외부에 직접 노출되지 않는 내부 서비스일 가능성이 높습니다.
  
- **외부 서비스 의존:** CentralDogma에 대한 의존성이 있으며 검증 데이터 및 규칙을 끌어옵니다. 이러한 외부 서비스의 데이터 가용성에 시스템이 의존할 가능성이 있습니다.
  
- **Feature Flag/실험:** 없음 (명시적으로 코드에 표시된 곳이 없음)
  
- **하드코딩된 한계값:** 유효성 검증을 위한 문자 집합이나 규칙들이 고정된 Set으로 정의되어 있으며 변경이 필요할 경우 코드 수정이 필요합니다.
  
- **알려진 미구현/임시 구현:** 없음 (코드에 TODO 또는 WIP 주석이 없음)