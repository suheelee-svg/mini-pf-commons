---
title: line-android — Engineering Overview
owner: mini-pf-repo-manager
last_updated: 2026-06-23
---

> 자동 생성됨 (MINI PF Repo Manager baseline 스캔 2026-06-23)
> Feasibility 판단용 pseudocode — 실제 구현 코드가 아님

# LINE Android Mini Home Feature Feasibility 체크 문서

## API / 기능 목록

### 1. `openUri(activity: Activity, uri: Uri) -> Boolean`
- **목적**: Mini Home 내에서 URI 열기 핸들링
- **주요 파라미터**: 
  - `activity`: 현재 Android Activity 인스턴스
  - `uri`: 열려는 URI
- **반환값**: 성공적인 URI 열기 여부를 반환하는 Boolean

### 2. `openMiniAppHome(context: Context, listScreenType: MiniAppListScreenType)`
- **목적**: Mini App Home 화면 시작
- **주요 파라미터**:
  - `context`: Android Context 객체
  - `listScreenType`: Mini App 홈 화면의 여러 스크린 타입을 나타내는 MiniAppListScreenType 객체
- **반환값**: 없음

## 핵심 비즈니스 로직

### Mini Home URI 처리
- `MiniHomeUriDispatcher` 인터페이스는 Mini Home 내에서 URI 열기를 처리합니다. 이 인터페이스를 구현한 클래스는 URI를 열기 위해 해당 URI를 수신하고, 열기 성공 여부를 Boolean 값으로 반환합니다.

### Mini App Home 시작
- `MiniAppHomeLauncher` 인터페이스는 Mini App Home 페이지로 전환하는 기능을 제공합니다. `MiniAppHomeListActivity`를 사용하여 구체적인 스크린 유형을 기반으로 화면을 시작합니다.

### Mini App Home 화면
- `MiniAppHomeScreenType` 및 `MiniAppListScreenType` 인터페이스는 Mini App Home 화면의 여러 종류를 정의합니다. 예를 들어, "Your Activity" 또는 "Recommended" 페이지와 같은 화면을 가집니다.

### Mini App 목록 및 메타 데이터 관리
- Mini App과 관련된 데이터를 처리하기 위해 데이터 클래스 및 결과 래퍼가 사용됩니다. `MiniAppCategoryData`, `MiniAppMetaData`, `MiniAppListFetchData`, `MiniAppFetchResult` 등이 있으며, 각각 Mini App의 카테고리, 메타데이터, 페치 데이터, 그리고 페치 결과를 처리합니다.

## PM이 알아야 할 제약 및 주의사항

- **접근 제한**: `MiniAppHomeLauncherImpl` 클래스는 내부로 구현되어 있으며, `@AutoService`를 통해서만 액세스할 수 있습니다. 이는 외부에서 직접 접근이 금지된다는 의미입니다.
- **애플리케이션 플랫폼 의존성**: URI 및 화면 전환 로직은 Android 플랫폼에 대해 구현되어 있으며, Android SDK의 `Activity`, `Context` 등을 사용합니다.
- **외부 서비스 의존성**: Mini Home 기능이 제대로 작동하려면 서버에서 제공되는 카테고리 ID 등 외부 데이터가 필요할 수 있으며, 각 Mini App에는 `liffId`와 `appUri`가 필요합니다.
- **언어 및 지역화**: `MiniAppListScreenType`에 포함된 화면 제목은 `Context.getString()`을 통해 로컬라이징된 문자열 리소스를 가져오므로 다국어 지원이 포함됩니다.
- **메타 데이터 및 페이징**: `MiniAppListRequestData`는 페이징을 위한 오프셋 및 페치 사이즈를 하드코딩한 값 없이 설정할 수 있도록 유연성을 제공합니다.

이 정보를 기반으로 PM은 기능 구현 가능성, 외부 종속성 관리 및 애플리케이션 플랫폼 제약을 고려하여 프로젝트를 계획할 수 있습니다.

---

# Feasibility 체크 문서: LINE Android Mini Home 기능 분석

## API / 기능 목록

### Composable Functions (UI 관련)
- `MiniAppHomeContentList(miniAppTab, miniAppsFlow, toastHostState, ...)`: Mini 앱 목록 및 UI 상태 관리
  - 주요 파라미터: miniAppTab (탭 구분), miniAppsFlow (페이징 데이터 흐름)
  - 반환값: 없음 (화면 구성 및 표시)
  
- `MiniAppHomeListActivity`: 2단계 Mini Home 화면을 관리하는 Activity
  - Companion Object: `createIntent(context, screenType)` 
  - 목적: Mini Home List 화면 진입점
  - 주요 파라미터: context (Android Context), screenType (화면 타입)
  - 반환값: `Intent`

### 비즈니스 로직 관련
- `fetchMiniAppCategories()`: Mini App 카테고리 로드
  - 반환값: `MiniAppHomeResult<List<MiniAppCategoryData>, FetchError>`
  
- `fetchMiniAppList(tabType, categoryId, offset, limit)`: Mini App 목록 로드
  - 주요 파라미터: tabType (탭 타입), categoryId (카테고리 ID), offset, limit
  - 반환값: `MiniAppHomeResult<MiniAppListFetchData, FetchError>`

### ViewModel 및 UseCase
- `MiniAppHomeListViewModel`: UI 상태 및 이벤트 관리
  - 주요 기능: 초기 데이터 로드, 이벤트 로깅, 탭 전환 이벤트 로깅
  - `getPagingDataFlow(miniAppTab)`: Mini App 페이징 데이터 흐름 반환
  
- `MiniAppListDataUseCase`: 서버에서 Mini App 데이터 관리
  - `loadCategories()`: 카테고리 데이터 로드
  - `toggleFavoriteStatus(liffId, isFavorite)`: 즐겨찾기 토글

## 핵심 비즈니스 로직

### 데이터 흐름
1. **데이터 로드**: `viewModel`에서 초기화 시 `loadInitialData()` 호출하여 데이터 로드 시작
2. **페이징**: `PagingData`를 통해 무한 스크롤 구현
3. **즐겨찾기 기능**: `toggleFavoriteStatus` 메서드로 즐겨찾기 상태 토글 및 API 호출
4. **UI 상태 관리**: Composable 함수들(`MiniAppHomeContentList`, `MiniAppListScreen`)에서 상태 기반 UI 렌더링
5. **오류 처리 및 알림**: 페이징 오류 발생 시 토스트 알림 표시

### 외부 서비스 의존성
- **LIFF 서비스**: liffRemoteDataSource을 통해 Mini App 목록 및 카테고리 데이터를 가져옴
- **즐겨찾기 데이터 저장소**: LiffFavoriteDataRepository 사용, 즐겨찾기 변경 사항 반영

## PM이 알아야 할 제약 및 주의사항

- **접근 제한**: 이 기능은 `@ServerInternalAPI`로 표시되어 접근이 제한될 수 있으며, 분기 및 인증 고려 필요
- **Feature Flag**: `FeatureFlag.FEATURE_MINI_HOME_LIST_FOOTER_NOTE`에 따라 UI 수정 가능성 있음
- **페이징 설정**: 한 페이지의 기본 크기는 20개로 하드코딩되어 있으며, 수정이 필요할 수 있음
- **하드코딩된 문자열 리소스**: UI에서 사용하는 문자열은 공용 리소스에서 취합됨, 번역 이슈 등 주의 필요
- **ViewModel Lifecycle**: Activity 생명주기에 따라 ViewModel이 동작하며, 재생성 시 일부 상태는 저장되지 않음
- **오류 처리**: 데이터 로딩 실패 시 기본 오류로 처리되며, 구체적인 오류 분류 필요

이 분석은 Android 전용 구현에 대한 설명이며, iOS를 포함할 필요가 없다면 추가적인 정보가 필요하지 않습니다.

---

# LINE Android Mini App Home Analysis

## API / 기능 목록

### 1. MiniAppTabsState
- `fun getInitialState(screenType: MiniAppListScreenType): MiniAppTabsState`
  - **목적**: 초기 탭 상태를 설정합니다. Your Activity 페이지와 Recommended 페이지 각각의 상태를 반환.
  - **주요 파라미터**: `screenType` (Your Activity 또는 Recommended)
  - **반환값**: `MiniAppTabsState` (YourActivity 또는 Recommended)

### 2. MiniAppToastType
- `MiniAppToastType.FAVORITE_LIMIT_EXCEEDED`
  - **목적**: 즐겨찾기 수가 초과되었음을 알리는 토스트 메시지 ID.
- `MiniAppToastType.TEMPORARY_ERROR`
  - **목적**: 임시 오류를 알리는 토스트 메시지 ID.

### 3. MiniAppHomeEventLogger
- `fun logPageViewEvent(params: MiniAppHomeEventParams.PageView)`
  - **목적**: 페이지 뷰 이벤트를 로깅합니다.
  - **주요 파라미터**: `params` (YourActivity 또는 Recommended)
- `fun logClickEvent(params: MiniAppHomeEventParams.Click)`
  - **목적**: 클릭 이벤트를 로깅합니다.
  - **주요 파라미터**: `params` (HeaderClose, YourActivityItemClick, RecommendedItemClick, FavoriteClick)
- `fun logTabSwitchEvent(params: MiniAppHomeEventParams.TabSwitchEvent)`
  - **목적**: 탭 전환 이벤트를 로깅합니다.
  - **주요 파라미터**: `params` (YourActivityTabSwitch 또는 RecommendedTabSwitch)

## 핵심 비즈니스 로직

### MiniAppTabsState
- `YourActivity`와 `Recommended`의 상태는 각각 다른 탭으로 구성됩니다.
- `Recommended` 상태에서는 로딩 상태와 오류 상태가 있을 수 있으며, 이는 빈 탭 리스트로 처리됩니다.

### MiniAppToastType
- enum을 사용하여 두 가지 토스트 메시지를 정의합니다: FAVORITE_LIMIT_EXCEEDED 및 TEMPORARY_ERROR.

### MiniAppHomeEventLogger
- 이벤트 로깅 메커니즘은 `MiniAppHomeEventParams`에 기반한 파라미터 매핑을 통한 `TrackingManager`를 활용합니다.
- 페이지 뷰, 클릭, 탭 전환 이벤트에 따라 각각 적절한 UTSID, 화면 이름, 이벤트 카테고리 등을 지정하여 로그를 전송합니다.

## PM이 알아야 할 제약 및 주의사항

- **접근 제한**: 모든 클래스와 메서드는 internal로 설정되어 있어 모듈 내부에서만 접근 가능합니다.
- **하드코딩된 한계값**: 즐겨찾기 수 제한 메시지의 리소스 ID가 `FAVORITE_LIMIT_EXCEEDED`로 고정되어 있습니다.
- **외부 서비스 의존**
  - `MiniAppHomeEventLogger`는 `TrackingManager`의 `Tracker` 객체에 의존하여 이벤트를 로깅합니다.
- **실험 중인 기능**: 코드는 외부 로그 메커니즘 활용해 A/B 테스트 및 데이터 수집 목적으로 작성된 것으로 예상됩니다.
- **알려진 미구현/임시 구현**: 데이터 로딩 실패, 네트워크 오류 등을 위해 다양한 오류 타입이 지정되어 있지만 명시적인 처리 없이 인터페이스 수준에서 깔끔하게 정의되어 있습니다.
- **지금 분석은 Android 플랫폼 전용**이며, iOS와의 플랫폼 제약은 언급되지 않았습니다.

---

# LINE Android Feasibility Check Documentation

## MiniApp List Management

### API / 기능 목록

- `fetchMiniAppCategories()`: Fetches the list of mini-app categories. 
  - 주요 파라미터: 없음
  - 반환값: `MiniAppHomeResult` containing `List<MiniAppCategoryData>`
  
- `fetchMiniAppList(tabType, categoryId, offset, limit)`: Fetches the list of mini-apps according to specified criteria.
  - 주요 파라미터: `tabType (MiniAppTabType)`, `categoryId (Int?)`, `offset (Int)`, `limit (Int)`
  - 반환값: `MiniAppHomeResult` containing `MiniAppListFetchData`

### 핵심 비즈니스 로직

1. **MiniApp Category Fetching**:
   - Uses `LiffRemoteDataSource` to fetch and cache the categories available for mini-apps.
   - Processes the result and categorizes it into success or error states.

2. **MiniApp List Fetching**:
   - Retrieves mini-apps based on the tab type (e.g., Recently Seen, Recommended) and optional category ID.
   - Handles pagination with offset and limit to manage partial loading of data.

3. **Paging Source**:
   - Implements `PagingSource` to support infinite scrolling by sending requests to `MiniAppHomeListDataRepository` based on page size.

### PM이 알아야 할 제약 및 주의사항

- **외부 서비스 의존**: 
  - `LiffRemoteDataSource`에 의존하여 데이터 조회를 수행합니다. 네트워크 안정성에 따라 속도 및 오류 발생 빈도가 달라질 수 있습니다.
  - 캐시 TTL 및 데이터 일관성 처리에 주의가 필요합니다.
  
- **하드코딩된 한계값**:
  - 카테고리 개수 and 각 페이지의 데이터를 불러올 때 사용하는 페이지 크기 (기본 20) 등이 고정되어 있습니다.
  
- **알려진 미구현/임시 구현**:
  - 일부 오류 및 예외 처리 로직은 추가 구현이 필요할 수 있습니다.

## MiniApp Home Event Logging

### API / 기능 목록

- `logPageViewEvent(params)`: Logs page view events for mini-app activities.
  - 주요 파라미터: `params (MiniAppHomeEventParams)`
  - 반환값: 없음
  
- `logClickEvent(params)`: Logs click events within the mini-app activities.
  - 주요 파라미터: `params (MiniAppHomeEventParams)`
  - 반환값: 없음

### 핵심 비즈니스 로직

1. **Page View Logging**:
   - Utilizes `Tracker` to log view events for various mini-app screens, capturing tab types or category IDs as necessary.

2. **Click Event Logging**:
   - Captures interactions like item clicks or tab switches within the app and logs detailed event data using `Tracker`.

### PM이 알아야 할 제약 및 주의사항

- **외부 서비스 의존**: 
  - `Tracker` 서비스에 의존하여 로그 데이터를 전송합니다. 전송 성공 여부가 시스템 트러블슈팅에 영향을 줄 수 있습니다.
  
- **플랫폼 제약**:
  - 로그 기록의 프로세스가 Android 환경에서만 지원됩니다. iOS에서는 구현되지 않았으므로 별도 처리가 필요합니다.
  
- **알려진 미구현/임시 구현**:
  - 추가적인 로그 파라미터나 새로운 이벤트의 요청은 코드 변경 없이 즉각적으로 반영될 수 없습니다.

## MiniApp Home List View Management

### 핵심 비즈니스 로직

1. **ViewModel Initialization**:
   - Initializes with the specific `MiniAppListScreenType`, setting up flow collections for tab states and paging.

2. **Paging and Data Differentials**:
   - Handles paging data for each tab using `AsyncPagingDataDiffer`, ensuring data updates are reflected appropriately in the UI.

### PM이 알아야 할 제약 및 주의사항

- **Feature Flag / 실험 중인 기능**: 
  - 이 기능은 @Experimental 및 Async 기능을 사용하여 구현되었으므로, 안정성 및 성능 측면에서 사전 검토가 필요합니다.

- **알려진 미구현/임시 구현**:
  - 즐겨찾기 기능에서 발생할 수 있는 오류 처리(예: 즐겨찾기 최대 개수 초과)는 제한적으로 커버됩니다. 

- **요구사항 충족 여부**:
  - 특정 사용자 시나리오 (즐겨찾기 등)의 데이터 일관성이 높게 유지될 수 있어야 하며, 추가적인 테스팅과 검증이 필요할 수 있습니다.

이 가이드를 통해 관련 기능을 구현함에 있어 고려하셔야 할 제약사항 및 의존성을 파악할 수 있습니다. 추가적인 상세 요구사항에 따라 기능 확장 여부를 판단하세요.

---

# LIFF 브라우저 — 디바이스 분기 (2026-06-24 추가)

> 소스: `lib/minimize-browser-impl/`, `lib/liff-impl/`

## 태블릿 전용 분기: 없음

`minimize-browser-impl`과 `liff-impl` 모두 태블릿(폰 vs 태블릿) 분기 없음.

## 실제 존재하는 분기

| 모듈 | 분기 기준 | 용도 |
|------|----------|------|
| `minimize-browser-impl/UiModeChangeObserver.kt` | `Configuration.UI_MODE_NIGHT_MASK` | 다크모드 감지 |
| `liff-impl/multitab/component/LiffAppCardLayoutParams.kt` | `ORIENTATION_PORTRAIT` vs 기타 | 멀티탭 카드 레이아웃 크기 조정 |

## PM 주의사항

- Android는 iOS의 `isPad` 같은 태블릿 전용 처리 없음
- 화면 크기 대응은 Orientation(가로/세로) 기준이며, 태블릿과 폰을 구별하지 않음
- 태블릿 레이아웃 이슈 발생 시 Android 네이티브 코드가 아닌 CP 웹앱 CSS 문제일 가능성 높음