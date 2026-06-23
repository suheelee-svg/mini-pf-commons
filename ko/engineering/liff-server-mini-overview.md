---
title: liff-server-mini — Engineering Overview
owner: mini-pf-repo-manager
last_updated: 2026-06-23
---

> 자동 생성됨 (MINI PF Repo Manager baseline 스캔 2026-06-23)
> Feasibility 판단용 pseudocode — 실제 구현 코드가 아님

### MiniHomeGcsUpstreamServerApp: 역할 한 줄
- Main application class to initialize and start the MINI Home GCS Upstream Server.

```pseudocode
- Exclude security auto-configuration for UserDetailsService.
- Use LiffModule to set the application name.
- Initialize and run the application.
```

### ServerApiLoggingAspect: 역할 한 줄
- Aspect for logging API calls in gRPC services.

```pseudocode
- Profile: EXCEPT_TEST
- Around: Intercept calls within gRPC services in the package.
- Log the call details such as method name, parameters, and execution time.
- Handle HttpStatus exceptions for logging.
```

### ChannelGatewayClient: 역할 한 줄
- Interface for fetching channel information from the Channel Gateway Service.

```pseudocode
- Endpoint: [GET] /v1/internal/login/channels/{channelId}
- Method: getChannelInfo
- Input: channelId (Long)
- Returns: ResultHolder<ChannelInfo>
```

### ChannelGatewayClientConfiguration: 역할 한 줄
- Configuration for setting up ChannelGatewayClient with necessary properties and decorators.

```pseudocode
- Profile: EXCEPT_TEST
- Set up a Bean for ChannelGatewayClient using RetrofitClientFactory.
- Use ChannelAccessTokenService for authentication.
```

### ExternalPropsConfig and CommonBeansConfiguration: 역할 한 줄
- Configuration for external properties and scanning common beans across packages.

```pseudocode
- Enable configuration properties for GcsUpstreamAthenz.
- Scan and include various common configurations and service classes.
```

### R2dbcConfiguration: 역할 한 줄
- Configuration class for R2DBC setup with custom type converters.

```pseudocode
- Define connection factory.
- Provide custom converters like I18nListConverter for database operations.
```

### WebSecurityConfiguration: 역할 한 줄
- Web security configuration to allow global access and disable typical security measures.

```pseudocode
- Define security filter chain to permit all requests.
- Disable session creation, CSRF protection, HTTP Basic auth, frame options.
- Allow all header values.
```

### GcsUpstreamInternalModuleService: 역할 한 줄
- Service to handle gRPC requests for retrieving and verifying module information.

```pseudocode
- Method: getModulesByModuleIds
  - Input: GetModulesByModuleIdsRequest
  - Processes request and returns module contents and metadata.
- Method: verifyModuleIds
  - Input: VerifyModuleIdsRequest
  - Returns verification status for module IDs.
```

### GrpcExceptionHandler: 역할 한 줄
- Handles exceptions in gRPC services and maps them to appropriate gRPC status.

```pseudocode
- Profile: EXCEPT_TEST
- Map specific exceptions like GcsUpstreamRuntimeException to gRPC status codes.
- Log error details.
```

### AthenzAuthInterceptor: 역할 한 줄
- Server interceptor for authenticating gRPC requests using Athenz role tokens.

```pseudocode
- Profile: EXCEPT_TEST
- Skip authentication for health check methods.
- Validate role tokens in headers.
- Throw exception if authentication fails.
```

---

## 파일명: 역할 한 줄

### `GrpcHttpLoggingInterceptor.kt`
- 역할: gRPC 호출에 대한 HTTP 로그를 수집 및 로깅하는 인터셉터 제공.

```pseudocode
@Profile(EXCEPT_TEST) // 활성화 프로필 설정
@GlobalServerInterceptor // 전역 gRPC 서버 인터셉터 선언
@Order(FilterOrder.HttpLoggingFilter) // 필터 순서 정의

function interceptCall(serverCall, headers, next)
    Initialize startTime and startTimeMark
    Generate or fetch requestId
    Create a context with LIFF_REQUEST_CONTEXT_KEY
    Create a LoggingServerCall instance
    return interceptCall for context

class LoggingServerCall extends ForwardingServerCall
    function createGrpcDumpLogBuilder(serverCall, headers, context)
        return HttpCallDumpLog.Builder with context and call details
    
    function close(status, trailers)
        Invoke superclass close method
        Attempt to build and send HttpCallDumpLog via HttpLoggingService
        Handle errors silently
```

### `MDCInterceptor.kt`
- 역할: gRPC 호출에 대한 요청의 MDC(Mapped Diagnostic Context) 정보를 설정 및 해제.

```pseudocode
@Profile(EXCEPT_TEST) // 활성화 프로필 설정
@GlobalServerInterceptor // 전역 gRPC 서버 인터셉터 선언
@Order(FilterOrder.MDCFilter) // 필터 순서 정의

function interceptCall(call, headers, next)
    Clear existing MDC
    Set request fields in a new MDCHolder
    Create a context with GrpcMdcBridge.MDC_HOLDER
    return interceptCall for context and MDCServerCall wrapper

class MDCServerCall extends ForwardingServerCall
    function close(status, trailers)
        Invoke superclass close method
        Clear MDC
```

### `ChannelService.kt`
- 역할: 채널 정보를 가져오는 서비스 제공.

```pseudocode
@Service
function getChannelInfo(channelId)
    @Cacheable(GET_CHANNEL_INFO) // 캐싱 annotation
    Call channelGatewayClient.getChannelInfo(channelId)
    Validate channel status
    Return ChannelInfo or throw NotFoundException
```

### `LiffInfoService.kt`
- 역할: Liff 앱 정보를 처리하는 서비스 제공.

```pseudocode
@Service
function getMiniAppName(liffInfo, locale)
    Resolve names using i18n and fallback to channel info if needed

function getIconUrl(liffInfo, useIconImageThumbnail, allowFallback)
    Determine and return appropriate IconUrl or fallback as necessary
```

### `DefaultRecommendationRepository.kt`
- 역할: 기본 추천 정보에 대한 데이터베이스 연산 제공.

```pseudocode
interface DefaultRecommendationRepository
    ReactiveCrudRepository with DefaultRecommendation as entity

    @Query // Inline query annotation for custom SQL
    function findByRegionOrderByDisplayOrderAsc(region, pageable)
        Return Flux of DefaultRecommendation sorted by display order for specific region
```

### `LiffRepository.kt`
- 역할: LIFF 정보에 대한 데이터베이스 연산 제공.

```pseudocode
interface LiffRepository
    ReactiveCrudRepository with LiffInfo as entity

    function findAllByLiffIdIn(liffId)
        Return Flux of LiffInfo matching given liffId list

class LiffInfo
    Method buildLiffTopUrl(domain)
        Return constructed URL for LIFF app
```

### `I18nListConverter.kt`
- 역할: I18nList 타입과 데이터베이스 값 간 변환을 위한 Converter 제공.

```pseudocode
@ReadingConverter
class I18nListConverter implements Converter
    function convert(jsonString)
        Return parsed I18nList from jsonString
```

### `Util.kt` (network and logging utilities)
- 역할: 네트워크 관련 유틸리티 및 로깅 관련 기능 제공.

```pseudocode
function ServerCall.clientRemoteIp()
    Retrieve and return client's IP address

function <T> T.grpcLogger()
    Return a KLogger wrapped to use gRPC-specific MDC

function AuthorizedLineUserInfo.toApplicationInfo(phase)
    Convert and return ApplicationInfo using device and phase
```

### `Gcs.kt`
- 역할: 프로토콜 버퍼에서 정의된 에러 및 모듈 정보를 활용.

```pseudocode
object Gcs
    Constant MODULE_NOT_FOR_CURRENT_USER of type ModuleOrigin
```

### `ContextUtil.kt`
- 역할: gRPC Context 관련 유틸리티 제공 및 LIFF Request Context 처리.

```pseudocode
val LIFF_REQUEST_CONTEXT_KEY
    Context key definition for LiffRequestContext

val liffRequestContext
    Retrieve current LiffRequestContext

function updateLiffRequestContext(block)
    Modify LiffRequestContext in current Context

function AuthorizedUserInfo.updateLiffRequestContext(phase, also)
    Update LiffRequestContext with user info and optional block logic
```

---

## com.linecorp.liff.mini.home.gcs.util: 역할 한 줄

gRPC 요청 정보를 위한 MDC (Mapped Diagnostic Context) 설정 및 관리

- `MDCHolder`: Holds request metadata such as requestId, remoteAddress, apiName, and requestHeaders.
- `MDCHolder.setRequestFields`: Sets request metadata in MDC for logging.
- `GrpcMdcBridge.withMdc(block)`: Executes block with MDC context, ensuring MDC is cleared after execution.
- `GrpcMdcBridge.getMdcHolder()`: Retrieves current MDCHolder from gRPC context.

## com.linecorp.liff.mini.home.gcs: 역할 한 줄

Spring Boot 환경의 테스트 컨텍스트 초기화

- 사용된 어노테이션:
  - `@SpringBootTest(webEnvironment = RANDOM_PORT)`: 애플리케이션을 임의의 포트로 초기화하여 컨텍스트 테스트.
  - `@ApplyExtension(SpringExtension::class)`: Spring 통합 테스트 확장을 적용.
  - `@ActiveProfiles(TEST_PROFILE)`: 테스트 프로파일 설정으로 실행.

## com.linecorp.liff.mini.home.gcs.grpc: 역할 한 줄

모듈 ID 확인 및 조회를 위한 gRPC 서비스 테스트

- `getModulesByModuleIds(request)`: 요청된 모듈 ID에 대한 ModuleOrigin 정보를 반환.
  - 제약조건: `request`에 포함된 모듈 ID에 따라 응답 내 해당 모듈 정보 제공.
- `verifyModuleIds(request)`: 제공된 모듈 ID를 항상 검증된 것으로 표시.
  - 제약조건: 모든 요청된 모듈 ID에 대해 `true`로 검증 결과 반환.

## com.linecorp.liff.mini.home.gcs.integration.configuration: 역할 한 줄

테스트 환경에서 사용되는 더미 클라이언트 및 MySQL 컨테이너 설정

- `TestDummyConfiguration.channelGatewayClient()`: 테스트 프로파일에서 더미 ChannelGatewayClient 객체를 생성.
  - 프로파일: `TEST_PROFILE`.
- `TestMySqlContainerConfiguration.mysqlContainer()`: 통합 테스트를 위한 MySQL 컨테이너 제공.
  - 제약조건: Testcontainers 기반, 프로파일 `TEST_PROFILE`에서 사용, production과 같은 MySQL 버전 사용(8.0.19).

각 파일은 특정 역할을 담당하며 서로 명확하게 분리되어 있습니다. 이 구성을 통해 Test 및 gRPC 로그 관리를 효율적으로 수행할 수 있습니다.