---
title: liff-sdk — Engineering Overview
owner: mini-pf-repo-manager
last_updated: 2026-06-23
---

> 자동 생성됨 (MINI PF Repo Manager baseline 스캔 2026-06-23)
> Feasibility 판단용 pseudocode — 실제 구현 코드가 아님

# PM Feasibility 체크용 문서

## In-App Purchase (IAP) 기능

### API / 기능 목록

- `createPayment({ productId, orderId })`
  - 목적: 특정 상품에 대한 결제 시작
  - 주요 파라미터: `productId` (상품 ID), `orderId` (주문 ID)
  - 반환값: Promise<void>

- `getPlatformProducts({ productIds })`
  - 목적: 플랫폼에서 제공하는 상품 정보를 가져옴
  - 주요 파라미터: `productIds` (조회할 상품 ID 목록)
  - 반환값: 상품 ID를 키로 하는 상품 정보 객체

- `requestConsentAgreement()`
  - 목적: 사용자에게 결제 동의 요청
  - 반환값: Promise<void>

### 핵심 비즈니스 로직

1. **결제 프로세스**
   - 결제는 `createPayment` 함수를 통해 시작되며, 내부적으로는 Native Bridge 호출을 통해 수행됩니다.
   - 개발 환경에 따라 `isIapSandbox`가 true인 경우 Virtual Confirm API를 호출하여 결제를 시뮬레이션합니다.
   - `window.confirm`을 사용하여 사용자 확인을 받으며, 그 결과에 따라 결제 진행 또는 취소됩니다.
   - 만약 네이티브 호출이 실패하면 적절한 에러 메시지가 제공됩니다.

2. **상품 정보 조회**
   - `getPlatformProducts`는 상품 ID 목록을 받아 플랫폼으로부터 해당 상품의 정보를 반환합니다.
   - 호출 실패 시 에러가 발생하며, 에러 코드와 설명이 제공됩니다.

3. **동의 요청**
   - `requestConsentAgreement`는 사용자에게 결제에 대한 동의를 요청하며, 동의가 되지 않을 경우 에러를 반환합니다.

### PM이 알아야 할 제약 및 주의사항

- **접근 제한**
  - 모든 기능은 `validators.iap`를 통해 적절한 권한이 있는지 체크됩니다. 권한이 없으면 `FORBIDDEN` 에러가 발생합니다.

- **환경 설정 제약**
  - 개발/테스트 환경에서는 `isIapSandbox`를 통해 실제 결제가 아닌 시뮬레이트된 결제를 진행할 수 있습니다.

- **외부 서비스 의존**
  - 모든 결제 및 상품 정보 조회는 `@liff/native-bridge`를 통해 외부 API와 통신합니다. 이 과정에서 발생할 수 있는 네트워크 지연, 오류에 대한 대처가 필요합니다.

- **오류 처리**
  - 오류 발생 시 대부분의 경우 `createLiffError`를 통해 사용자에게 명확한 오류 메시지를 제공하도록 구현되어 있습니다.
  - 네이티브 브리지 호출 실패 시 자세한 에러 코드와 설명이 제공되며, 모든 호출 실패에 대한 예외 처리가 필요합니다.

- **플랫폼 제약**
  - 일부 코드(예: `addToHomeScreen`)은 Android에서만 사용되는 것으로 추정됩니다.

- **알려진 제한**
  - `getPlatformProducts` 호출 시 상품 정보가 비어 있다면 빈 객체가 반환됩니다. 상품 ID 유효성 검사를 내부적으로 하지 않으므로, 외부에서 보장해야 합니다.

---

# PM Feasibility 체크 문서

## AddToHomeScreen 기능

### API / 기능 목록
- `createAddToHomeScreen(liff: InitialLiff): AddToHomeScreen`: LIFF 앱을 홈 화면에 추가하는 기능을 제공.  
  - 주요 파라미터: `liff` (LIFF 인스턴스)
  - 반환값: `AddToHomeScreen` 함수 객체

- `addToHomeScreen(params: AddToHomeScreenParams): Promise<number>`: 사용자가 LIFF 앱을 홈 화면에 추가할 수 있도록 함.
  - 주요 파라미터: `params` (앱 이름, 아이콘 URL 등)
  - 반환값: `Promise<number>` (상태 코드)

### 핵심 비즈니스 로직
1. `addToHomeScreen` 함수는 `params`를 검증 후, `liff.id` 값이 유효한지 확인.
2. 유효하다면 홈 화면에 추가할 구성 요소를 합성해 URL을 생성하고 `openWindow` 함수를 호출하여 사용자가 홈 화면에 추가할 수 있도록 유도.
3. 최종적으로 `ADD_TO_HOME_SCREEN_RESULT.UNKNOWN`를 반환.

### PM이 알아야 할 제약 및 주의사항
- 접근 제한 없음.
- 기본적으로 `liffId`가 존재해야 함.
- 외부 환경 변수 `IOS_HOMESCREEN_SHORTCUT_URL`이 필요.
- iOS 및 Android 플랫폼에 따라 다른 모듈을 사용.

## 사용자 프로필 관련 기능

### API / 기능 목록
- `getProfile(): Promise<Profile>`: 현재 사용자의 프로필 정보를 조회.
  - 반환값: `Promise<Profile>` (사용자 프로필 정보)

- `GetProfileModule`: Liff 모듈로 사용자 프로필을 가져오는 기능 제공.

### 핵심 비즈니스 로직
1. `getProfile` 함수는 `fetch` 함수를 통해 LINE 서버 API의 프로필 정보를 조회.
2. `GetProfileModule`은 `getProfile` 함수에 권한 검사기를 붙여 모듈 형태로 제공.

### PM이 알아야 할 제약 및 주의사항
- `verifyAccessToken`와 `fetch`를 사용하여 서버 API 의존.
- 프로필 정보는 `accessToken`이 필요하며, 적절한 권한이 없는 경우 예외 처리.

## 메시지 전송 기능

### API / 기능 목록
- `sendMessages(messages: SendMessagesParams): Promise<void>`: 사용자가 현재 열려있는 채팅 화면에 메시지를 전송.
  - 주요 파라미터: `messages` (전송할 메시지 배열)
  - 반환값: `Promise<void>`

- `SendMessagesModule`: 메시지를 전송하는 기능을 모듈 형태로 제공.
  
### 핵심 비즈니스 로직
1. `sendMessages` 함수는 입력된 메시지 형식과 개수를 검증하고, 최대 5개의 메시지를 `fetch` 함수를 통해 서버에 전송.
2. 서버는 요청된 메시지를 채팅 화면에 표시.
3. 오류 발생 시 `alertToPromptUpdate` 메서드를 통해 경고 알림을 나타냄.

### PM이 알아야 할 제약 및 주의사항
- 메시지 개수는 1에서 5개로 제한.
- `sendMessages` 사용 시 권한이 필요하고, 권한이 없는 경우 오류 발생.
- iOS 기기 및 특정 LINE 버전에서의 알림 표시 로직 존재.
  
## 권한 및 인증 관련 기능

### API / 기능 목록
- `getGrantedAll(): Promise<Array<string>>`: 사용자가 승인한 모든 권한을 반환.
  - 반환값: `Promise<Array<string>>` (권한 목록)

- `attachChecker(fn: FnType, permission: Permission): FnType`: 지정된 권한을 확인하여 API 호출 전 권한 검사를 수행.

### 핵심 비즈니스 로직
1. `getGrantedAll`은 현재 사용자에게 부여된 모든 권한을 `verifyAccessToken`을 통해 검증 후 반환.
2. `attachChecker` 함수는 제공된 함수 호출 전에 권한이 있는지 확인하고, 필요 시 `requestAll`로 권한을 자동 부여.

### PM이 알아야 할 제약 및 주의사항
- 모든 API 호출은 인증된 `accessToken`이 필요함.
- 권한 검사는 `query` 및 `requestAll` 호출을 수행.
- `IGNORE_PERMISSION_CHECK` 옵션을 통해 권한 검사를 무시할 수 있음. 

이 문서는 특정 기능과 관련된 제약 및 의존성을 고려하여 개발 feasibility를 검토하는 데 도움을 줍니다.

---

# LIFF SDK Feasibility Analysis Document

## API / 기능 목록

### Permissions 관련 기능

- **getUnauthorizedPermissions()**  
  - 목적: 아직 승인되지 않은 권한을 가져옵니다.  
  - 반환값: `{Promise<Array<Permission>>}` - 승인되지 않은 권한 목록.

- **PermissionModule**  
  - 목적: 권한 관리 메서드를 제공합니다.  
  - 메서드: `query`, `requestAll`, `getGrantedAll`.

- **query(permission: Permission)**  
  - 목적: 특정 권한이 승인되었는지 확인합니다.  
  - 주요 파라미터: `permission` - 확인할 권한.  
  - 반환값: `{Promise<PermissionStatus>}` - 권한의 현재 상태.

- **requestAll()**  
  - 목적: 모든 권한에 대해 증분적 동의 흐름을 통해 허가를 요청합니다.  
  - 반환값: `{Promise<void>}` - 완료 시 아무것도 반환하지 않음.
  
- **isPermissionAvailable(permission: Permission)**  
  - 목적: 주어진 권한이 LIFF 앱 범위 내에 있는지 확인합니다.  
  - 주요 파라미터: `permission` - 확인할 권한.  
  - 반환값: `boolean` - 권한의 가용성 여부.

### 기능 이용 가능 여부

- **isFeatureAvailable()**  
  - 목적: 특정 기능이 사용 가능한지 확인합니다.  
  - 반환값: `boolean` - 기능의 가용성 여부.

### 인증 및 컨텍스트 관련

- **fetchAndSetContext()**  
  - 목적: 서버로부터 LIFF의 컨텍스트 정보를 가져와 설정합니다.  
  - 반환값: `{Promise<void>}` - 완료 시 아무것도 반환하지 않음.

### 기타 기능

- **checkExpired()**  
  - 목적: 토큰이 만료되었는지 확인합니다.  
  - 반환값: `boolean` - 만료 여부.

- **escapeFromAndroidOpenedWindow()**  
  - 목적: 안드로이드 외부 브라우저에서 자동 로그인 문제를 우회합니다.  
  - 반환값: `{Promise<void>}` - 완료 시 아무것도 반환하지 않음.

## 핵심 비즈니스 로직

- 권한 관련 로직은 `getUnauthorizedPermissions` 함수를 통해 승인되지 않은 권한을 가져오고, `requestAll`을 통해 사용자 동의를 요청합니다. `query` 함수는 특정 권한의 상태를 반환하여 사용자가 해당 기능을 사용할 수 있는지 확인합니다.
- `fetchAndSetContext` 함수를 통해 LIFF ID를 바탕으로 서버에서 컨텍스트를 가져오고 이를 로컬에 저장합니다.
- `escapeFromAndroidOpenedWindow`는 안드로이드 클라이언트 버전에 따라 동작을 달리하여, 특정 버전 이상에서는 자동 로그인 문제에 대한 워크어라운드를 적용하지 않습니다.

## PM이 알아야 할 제약 및 주의사항

- **접근 제한**: `getUnauthorizedPermissions`, `requestAll` 등은 사용자 액세스 토큰이 필요합니다. 인증되지 않은 경우 예외가 발생합니다.
- **기능 제약**:
  - `isFeatureAvailable`: 특정 기능의 사용 가능성을 `context` 정보에 의존하여 결정합니다.
  - `escapeFromAndroidOpenedWindow`: 안드로이드 버전 `13.10.0` 이상에서는 우회 로직이 작동하지 않습니다.
- **알려진 미구현/임시 구현**: 현재 코드에는 TODO 주석이나 임시 구현 사항이 명시되어 있지 않습니다.
- **외부 서비스 의존**: `fetchContext`는 외부 API 호출을 통해 컨텍스트를 가져오며, 요청 실패 시에는 에러를 발생시킵니다.
- **하드코딩된 한계값**: 안드로이드 클라이언트 버전 `13.10.0` 이상은 특정 우회 로직이 작동하지 않습니다.

---

# LIFF SDK Feasibility Check Documentation

## API / 기능 목록

### `HandleLiffState.invoke()`
- **목적**: LIFF 앱의 위치를 liff.state에 지정된 영구 링크 위치로 리디렉션
- **주요 파라미터**: 없음 (내부적으로 `window.location.search`를 파싱)
- **반환값**: `Promise<void>`

### `callLiffCustomURLScheme({ pathname, query })`
- **목적**: LIFF 커스텀 URL 스킴을 호출
- **주요 파라미터**: `pathname` (string), `query` (object)
- **반환값**: `Promise<void>`

### `fetchFeatureTokenAndFeatures(liffId)`
- **목적**: 지정된 LIFF ID에 대한 featureToken 및 기타 기능을 서버에서 가져옴
- **주요 파라미터**: `liffId` (string)
- **반환값**: `Promise<Response>`

### `getMST(msit, mstVerifier)`
- **목적**: 세션 토큰을 얻기 위한 MST(Mobile Session Token) 가져오기
- **주요 파라미터**: `msit` (string | null), `mstVerifier` (string | null)
- **반환값**: `Promise<string | null>`

### `handleLoginAndInitFeatures({ liffId })`
- **목적**: 로그인 처리 및 기능 초기화
- **주요 파라미터**: `liffId` (string)
- **반환값**: `Promise<void>`

### `checkIsSubsequentLiffApp()`
- **목적**: 후속 LIFF 앱인지 확인
- **주요 파라미터**: 없음
- **반환값**: `void`

### `listenPageTransitionEvent()`
- **목적**: 페이지 전환 이벤트에 대한 리스너 등록
- **주요 파라미터**: 없음
- **반환값**: `void`

### `prepareCredentials(liffId)`
- **목적**: 로그인을 위해 필요한 자격 증명 준비
- **주요 파라미터**: `liffId` (string)
- **반환값**: `Promise<CREDENTIAL_OBJECTS>`

## 핵심 비즈니스 로직

### 상태 검증 및 URL 조작
- `HandleLiffState` 클래스: LIFF 상태를 해독하고 영구 링크로 리디렉션. 상태 값이 유효하지 않으면 오류를 발생시킴.
- URL 조작을 통해 현재 페이지와 목적지를 비교하고 필요에 따라 `location.replace()`를 사용하여 리디렉션.

### LIFF URL 스킴 호출
- `callLiffCustomURLScheme`: 주어진 경로 및 쿼리로 커스텀 URL 스킴을 생성하여 브라우저 위치를 설정.

### 기능 토큰 가져오기
- 서버 API를 통해 LIFF ID에 대한 기능 토큰을 가져오고, 최초 초기화 단계에서 사용.

### 로그인 처리 및 세션 관리
- `handleLoginAndInitFeatures`: LIFF ID를 기반으로 자격 증명을 준비하고, 초기화 후 필요에 따라 자동 로그인 수행.
- 기능 토큰 및 액세스 토큰 검증 후 저장.

### 페이지 전환 이벤트 리스닝
- 페이지 캐싱 및 전환 시 특정 조건을 만족하면 페이지를 새로고침하거나 커스텀 URL 스킴을 호출.

## PM이 알아야 할 제약 및 주의사항

- **접근 제한**: LIFF와 관련된 기능들은 주로 내부 API와 상호작용하며, 인증 및 액세스 토큰과 같은 요소에 의존.
- **외부 서비스 의존성**: 
  - 기능 토큰 및 자격 증명의 유효성을 검사하기 위해 외부 서버 API 호출 사용.
  - API 호출 시 환경 변수(`process.env.SERVER_END_POINT`)에 중요 정보를 저장.
- **하드코딩된 한계값**: 정확한 한계값의 하드코딩은 없음.
- **플랫폼 제약**: iOS에서 페이지 전환 문제를 해결하기 위해 `window.location.reload()` 사용.
- **알려진 미구현/임시 구현**: 현재로서는 명시된 TODO 또는 WIP 상태의 기능 없음.

이 문서의 정보는 LIFF SDK의 기능 구현 가능성과 제약 조건을 이해하는 데 도움을 줄 것입니다. 기능 확장이나 변경을 고려할 때 이 내용을 참고하여 프로젝트 계획에 반영하시기 바랍니다.

---

# PM Feasibility 체크 문서

## 기능 목록

### 기능: ready 이벤트 처리
- `ready()`: LIFF SDK가 `ready` 이벤트에 대응하는 함수.
  - 주요 파라미터: 없음
  - 반환값: `Promise<void>`

### 기능: 클라이언트에 ID 전송
- `sendLiffIdToClient(liffId: string, featureToken: string)`: LIFF ID와 기능 토큰을 네이티브 앱에 전송.
  - 주요 파라미터: `liffId`, `featureToken`
  - 반환값: 없음

### 기능: 메인 창 메시지 처리
- `handleMainWindowMessage()`: 메인 창의 메시지를 처리하여 앱의 컨텍스트를 설정.
  - 주요 파라미터: 없음
  - 반환값: `Promise<void>`

### 기능: OAuth 에러 처리
- `handleOAuthError(errorType: string, errorDescription: string)`: OAuth 에러를 처리하여 에러 객체 생성.
  - 주요 파라미터: `errorType`, `errorDescription`
  - 반환값: `LiffError`

### 기능: 로그인 리다이렉트 처리
- `handleRedirectedFromLoginServer(liffClientId: string)`: 로그인 서버에서 리다이렉트된 후 액세스 토큰과 ID 토큰 처리.
  - 주요 파라미터: `liffClientId`
  - 반환값: `Promise<void>`

### 기능: LIFF 앱 초기화
- `init(config: Config, successCallback?: () => void, errorCallback?: (error: Error) => void)`: LIFF 앱 초기화 및 토큰 획득.
  - 주요 파라미터: `config`, `successCallback`, `errorCallback`
  - 반환값: `Promise<void>`

### 기능: 로그인 서버 리다이렉트 검출
- `isRedirectedFromLoginServer(code: string)`: 사용자가 로그인 서버에서 리다이렉트되었는지 여부를 확인.
  - 주요 파라미터: `code`
  - 반환값: `boolean`

### 기능: 확장 로드 및 설치
- `loadAndInstallExtensions(liff: unknown)`: 확장을 로드하고 설치하는 함수.
  - 주요 파라미터: `liff`
  - 반환값: `Promise<void>`

## 핵심 비즈니스 로직

- **ready 이벤트 처리**: `ready` 이벤트가 특정 LINE 버전 이상에서 올바르게 처리될 수 있도록 이벤트 리스너를 추가 및 제거하는 로직.
- **클라이언트에 ID 전송**: `multipleLiffTransition` API의 사용 가능성을 확인하고, 가능하면 `liff://` URL 스킴을 통해 클라이언트 앱에 정보를 전송.
- **메인 창 메시지 처리**: 창간 메시지를 통해 앱 데이터 설정. 서브 윈도우의 초기화와 상태 업데이트를 위하여 메시지 버스 활용.
- **로그인 리다이렉트 처리**: 사용자가 로그인 서버를 통해 리다이렉트된 경우 토큰을 확인하고, ID 토큰을 검증하여 앱 상태에 저장.
- **LIFF 앱 초기화**: LIFF 앱을 초기화하고, 추가 확장 기능을 설치. 성공 및 에러 콜백을 통해 호출 결과 반환.
- **확장 로드 및 설치**: 확장 모듈을 로드하고 설치하며, 각 확장 모듈의 권한을 확인하고 필요한 경우 오류 처리.

## PM이 알아야 할 제약 및 주의사항

- **접근 제한**: 인증 및 권한에 대한 명시적인 확인은 코드에서 확인되지 않았으나, 다양한 메시지 및 상태 체크 로직이 존재.
- **외부 서비스 의존**: LINE 플랫폼 및 메시지 버스에 강하게 의존. 메시지 버스의 상태나 외부 API의 가용성에 따라 기능이 제한될 수 있음.
- **Feature Flag / 실험 중인 기능**: 몇몇 테스트 주석과 사용되지 않는 예외 처리 주석이 있음 (예: `@ts-expect-error`).
- **알려진 미구현/임시 구현**: `injectLiff` 및 메세지 리스너 관련된 FIXMEs와 TODOs 존재, 이는 기능이 완전히 구현되지 않았음을 시사.
- **하드코딩된 한계값**: 각기 컴포넌트의 내부 동작에서 사용되는 하드코딩된 값이나 특정 버전(예: 9.5.0 이상) 의존성이 있음.

---

# PM Feasibility 문서: LIFF SDK

## 1. 사용자 권한 및 확장 기능 관리

### API / 기능 목록

- `async loadAndInstallExtensions(liff: unknown): Promise<void>`
  - 목적: LIFF 확장 기능을 로드하고 설치한다.
  - 주요 파라미터: liff - LIFF 모듈 인스턴스
  - 반환값: 없음

### 핵심 비즈니스 로직

- `loadAndInstallExtensions` 함수는 CDN을 통해 확장 기능을 로드하고, 성공 시 특정 기능(예: `scanCode`, `addToHomeScreen`, `getAdvertisingId`)의 권한을 검사하여 설치합니다.
- 권한이 없는 경우, 에러를 발생시키거나 기능을 사용할 수 없도록 설정합니다.
- 확장 기능 로드 실패는 LIFF 초기화를 중단시키지 않습니다. 관련 API만 사용 불가 상태가 됩니다.

### PM이 알아야 할 제약 및 주의사항

- 접근 제한: `addToHomeScreen`, `scanCode`, `getAdvertisingId` 등은 각각의 권한이 필요합니다.
- 외부 서비스 의존: 확장 기능은 CDN에서 로드됩니다.
- 인증이 필요한 기능의 권한 부족 경우에는 에러를 반환합니다.

## 2. 컨텍스트 파싱

### API / 기능 목록

- `parseContext(contextStr: string): Context | null`
  - 목적: 해시 문자열에서 컨텍스트를 파싱하여 반환
  - 주요 파라미터: contextStr - 해시 문자열
  - 반환값: 파싱된 Context 객체 또는 null

### 핵심 비즈니스 로직

- `parseContext` 함수는 해시 문자열을 '+'와 '/' 문자로 변환 후 base64 디코딩하여 JSON 파싱을 시도합니다.
- 파싱에 실패하면 null을 반환합니다.

### PM이 알아야 할 제약 및 주의사항

- 하드코딩된 문자열 변환 방식이 사용됩니다.

## 3. OAuth 액세스 토큰 요청

### API / 기능 목록

- `requestAccessToken(): Promise<AccessToken>`
  - 목적: OAuth 서버에 액세스 토큰을 요청한다.
  - 반환값: `AccessToken` 객체

### 핵심 비즈니스 로직

- 현재 페이지의 URL 쿼리 및 저장된 설정을 사용하여 OAuth 서버로 POST 요청을 보냅니다.
- 요청 성공 시 액세스 토큰이 반환됩니다.

### PM이 알아야 할 제약 및 주의사항

- 외부 서비스 의존: OAuth 서버에 POST 요청으로 액세스 토큰을 요청합니다.
- 전달되는 파라미터들은 특정한 인증 흐름(auth code flow)에 맞춰 구성되어 있습니다.

## 4. 색상 테마 관리

### API / 기능 목록

- `setCssVariables(): void`
  - 목적: 브라우저의 색상 테마 변경에 대응하여 CSS 변수를 설정
- `setRootColorScheme(): void`
  - 목적: 사용자 환경 설정에 기반한 루트 색상 테마 설정

### 핵심 비즈니스 로직

- `setCssVariables` 함수는 사용자 환경에 따라 적합한 색상 테마를 설정합니다.
- 미디어 쿼리를 사용하여 사용자가 선호하는 색상 테마 변경을 감지하여 CSS 변수를 업데이트합니다.
- 각 색상 설정은 외부의 색상 라이브러리와 상호작용합니다.

### PM이 알아야 할 제약 및 주의사항

- 플랫폼 제약: 브라우저의 'prefers-color-scheme' 미디어 쿼리를 사용

## 5. LIFF 초기화

### API / 기능 목록

- `subsequentInit(config: Config, onBeforeFinished: () => Promise<void>): Promise<void>`
  - 목적: LIFF 애플리케이션 초기화 과정 처리
  - 주요 파라미터: config - 초기화에 필요한 설정 값

### 핵심 비즈니스 로직

- 초기 설정값을 기반으로 LIFF 초기화를 수행합니다.
- 오류가 발생하는 경우, 적절한 핸들링을 통해 초기화 중단 또는 다른 처리 흐름으로 분기합니다.
- 환경에 따라 (클라이언트 안과 밖) 서로 다른 초기화 과정을 진행합니다.

### PM이 알아야 할 제약 및 주의사항

- 인증 필요 여부: 클라이언트 내에서의 사용 여부에 따라 로그인 상태 체크 및 로그아웃 처리
- 외부 서비스 의존: OAuth 오류 처리, URL 및 파라미터 정리
- 알려진 미구현/임시 구현: 일부 기능은 아직 실험적인 상태로 구현될 수 있습니다.

---

# LIFF SDK Feasibility Check

## API / 기능 목록

### `call(type: string, params?: object, options?: { callbackId?: string, once?: boolean }): Promise<any>`
- 목적: 클라이언트로 이벤트와 데이터를 전송하고 콜백을 대기
- 주요 파라미터: `type` (이벤트 이름), `params` (전달할 데이터), `options` (콜백 ID, 단발성 옵션)
- 반환값: Promise (클라이언트에서 반환된 데이터 또는 에러)

### `createEvent<T>(detail: T): CustomEvent`
- 목적: 주어진 상세 정보를 기반으로 CustomEvent 생성
- 주요 파라미터: `detail` (이벤트에 포함될 세부 정보)
- 반환값: `CustomEvent` 객체

### `dispatch(json: string): void`
- 목적: JSON 문자열을 파싱하여 CustomEvent를 생성하고 이를 전역적으로 배포
- 주요 파라미터: `json` (이벤트 세부 정보를 나타내는 JSON 문자열)
- 반환값: 없음

### `postMessage(type: string, params?: object, callbackId?: string): void`
- 목적: 클라이언트에게 메시지를 전송
- 주요 파라미터: `type` (메시지 유형), `params` (전송할 데이터), `callbackId` (콜백 ID)
- 반환값: 없음

### `removeListener(type: string, callback: ClientCallback): void`
- 목적: 특정 유형의 리스너 콜백 제거
- 주요 파라미터: `type` (이벤트 유형), `callback` (제거할 콜백 함수)
- 반환값: 없음

### `getEndPoint<K extends keyof EndPointMap>(key: K): string`
- 목적: 주어진 키에 해당하는 엔드포인트 URL 반환
- 주요 파라미터: `key` (엔드포인트 식별자)
- 반환값: `string` (엔드포인트 URL)

## 핵심 비즈니스 로직

1. **이벤트 발생 & 데이터 전송 (call function)**: 
   - `call` 함수는 `type`과 `params`를 클라이언트로 전송합니다. 전송 전 `getFeatureToken`으로 토큰 검증을 하며, 실패 시 `FORBIDDEN` 에러를 반환합니다. 
   - 내부적으로 `addListener`를 통해 이벤트 리스너를 추가하며, 콜백이 실행되면 이벤트 리스너는 제거됩니다 (`once` 옵션 관련).

2. **CustomEvent 생성 및 분배 (createEvent & dispatch functions)**:
   - `createEvent` 함수는 `LIFF_EVENT` 타입의 `CustomEvent`를 생성하고, `dispatch`는 이를 전역 스코프에 배포합니다. JSON 파싱 오류 시 `INVALID_ARGUMENT` 에러를 반환합니다.

3. **메시지 전송 (postMessage function)**:
   - 클라이언트로 특정 유형의 메시지를 전송하며, `getFeatureToken`을 통해 유효성 검사를 합니다.
   - 실패 시 에러를 발생시키며, 전송된 메시지는 `window._liff` 객체의 `postMessage` 메서드를 통해 처리됩니다.

4. **엔드포인트 생성 및 관리 (getEndPoint function)**:
   - `createUrl` 함수를 사용하여 다양한 LIFF 서비스 엔드포인트 URL을 생성하고 관리합니다. 

## PM이 알아야 할 제약 및 주의사항

- **접근 제한**: 
  - `featureToken`이 유효하지 않을 경우 `call` 및 `postMessage` 호출이 실패할 수 있습니다. 이 토큰은 `getFeatureToken`으로 획득합니다.

- **외부 서비스 의존성**: 
  - `postMessage`는 `window._liff` 객체를 통한 메시지 전송을 기반으로 하며, 이 객체의 존재 및 해당 메서드의 가용성 여부에 따라 작동이 좌우됩니다.

- **플랫폼 제약**: 
  - 코드 내 `CustomEvent` Polyfill은 브라우저 환경에서만 동작하도록 설계되어 있으므로, Node.js 환경에서는 호환되지 않을 것으로 추정됩니다.

- **알려진 미구현/임시 구현**: 
  - `call` 함수 내 `params` 파라미터의 타입이 `any`로 명시되어 있어 타입 안전성이 떨어질 수 있으며, 추가적인 타입 정의가 필요합니다. 

- **하드코딩된 한계값**: 
  - `call` 함수의 `callbackId`는 기본적으로 12자의 영숫자로 무작위 생성됩니다. 이 길이값은 고정되어 있습니다.

---

# LIFF SDK Feasibility Analysis

## API / 기능 목록

### `function request(url: string, options?: RequestInit): Promise<any>`
- 목적: 주어진 URL에 대한 API 요청을 수행하고, 응답을 처리합니다.
- 주요 파라미터: `url` (요청 대상 URL), `options` (요청 옵션)
- 반환값: 응답 결과 (`Promise` 형태)

### `function requestWithoutErrorHandling(url: string, options?: RequestInit): Promise<any>`
- 목적: 에러 처리를 하지 않고 주어진 URL에 대한 API 요청을 수행합니다.
- 주요 파라미터: `url` (요청 대상 URL), `options` (요청 옵션)
- 반환값: 응답 결과 (`Promise` 형태)

### `function verifyAccessToken(accessToken: string): Promise<Response>`
- 목적: 주어진 access token을 검증합니다.
- 주요 파라미터: `accessToken` (검증할 토큰)
- 반환값: 토큰 검증 결과 (`Promise` 형태, `Response` 인터페이스 포함)

### `class PermanentLinkModule`
- 주요 메서드:
  - `createUrl(): string`: 현재 페이지에 대한 영구 링크를 생성합니다.
  - `createUrlBy(url: string): Promise<string>`: 제공된 URL에 대한 영구 링크를 생성합니다.

## 핵심 비즈니스 로직

### API 요청 및 응답 처리
- `request` 함수는 주어진 URL로 API 요청을 발송합니다.
- `createHeaders` 함수는 요청에 필요한 인증 토큰(`access_token`)을 포함하여 헤더를 생성합니다.
- `handleRes` 함수는 응답이 성공적인 경우 JSON으로 파싱하며, 실패한 경우 에러 코드를 분석하고 특정 에러 메시지를 생성합니다.

### 액세스 토큰 검증
- `verifyAccessToken` 함수는 액세스 토큰의 유효성을 확인하기 위해 외부 검증 URL로 요청을 보냅니다.
- 요청 시 액세스 토큰을 헤더에 포함합니다.

### Permalink 생성 및 검증
- `PermanentLinkModule`은 현재 페이지의 URL과 비교하여 영구 링크를 생성합니다.
- `validatePermalinkGeneratability` 함수는 두 URL의 유효성을 평가하고, 동작에 필요한 설정값을 검증합니다.

## PM이 알아야 할 제약 및 주의사항

- **접근 제한**: 모든 API 요청은 인증 토큰을 필요로 하며, `createLiffError`를 통해 인증 에러가 반환됩니다.
- **Feature Flag / 실험 중인 기능**: 여러 함수에 대한 TODO 주석이 달려 있으며, 이는 구현이 완벽하지 않거나, 추가적인 타입 안전성이 필요함을 의미합니다.
- **하드코딩된 한계값**: 영구 링크 생성 시 `PERMANENT_LINK_ORIGIN`과 같은 상수 값들이 사용되며, 이는 환경에 따라 변경될 수 있습니다.
- **외부 서비스 의존**: `verifyAccessToken`에서 외부 검증 API를 호출합니다. 이 호출의 성공 여부에 따라 전체 기능이 의존할 수 있습니다.
- **플랫폼 제약**: 현재 분석에서는 플랫폼에 따른 제약은 명시되지 않았습니다.
- **알려진 미구현/임시 구현**: 타입 유추 부분에서 명확하지 않은 타입이 있으며, 타입 안전성을 보장하지 않습니다.

이와 같은 내용을 토대로 기능 개발의 가능성을 검토할 수 있습니다. 특정 부분에 대해서는 추가 구현 작업이 필요할 수 있음을 고려해야 합니다.