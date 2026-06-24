---
title: line-ios — Engineering Overview
owner: mini-pf-repo-manager
last_updated: 2026-06-23
---

> 자동 생성됨 (MINI PF Repo Manager baseline 스캔 2026-06-23)
> Feasibility 판단용 pseudocode — 실제 구현 코드가 아님

# LINE iOS App Feasibility Check

## API / 기능 목록

### MiniTabHeader
- `MiniTabHeader.searchClickEvent()`: 검색 클릭 이벤트 생성 
  - 반환값: `WalletUTSClickEvent`

- `MiniTabHeader.searchClickParameter()`: 검색 클릭 파라미터 생성 
  - 반환값: `WalletTrackingParameter`

- `MiniTabHeader.agentIClickEvent()`: AI 에이전트 클릭 이벤트 생성 
  - 반환값: `WalletUTSClickEvent`

- `MiniTabHeader.agentIClickParameter()`: AI 에이전트 클릭 파라미터 생성 
  - 반환값: `WalletTrackingParameter`

- `MiniTabHeader.titleClickEvent()`: 타이틀 클릭 이벤트 생성 
  - 반환값: `WalletUTSClickEvent`

- `MiniTabHeader.titleClickParameter()`: 타이틀 클릭 파라미터 생성 
  - 반환값: `WalletTrackingParameter`

### MyMiniFamilyService
- `impressionTrackingParameters(position: Int)`: 가족 서비스의 인상 추적 파라미터 생성 
  - 반환값: `WalletTrackingParameter`
  
- `MyMiniFamilyService.shouldShowBadge(tappedList: [BadgeTappedRecord], date: Date)`: 배지가 표시되어야 하는지 결정 
  - 매개변수: 탭 목록, 현재 날짜
  - 반환값: `Bool`

### MyMiniMiniApp
- `impressionTrackingParameters(position: Int)`: 미니 앱의 인상 추적 파라미터 생성 
  - 반환값: `WalletTrackingParameter`

### WalletMyMini
- `createFirstDepthLayout(tappedRecords: [MyMiniFamilyService.BadgeTappedRecord])`: 첫 번째 깊이 레이아웃 생성 
  - 반환값: `[WalletMyMiniDisplayItem]`

- `createItemPool(tappedRecords: [MyMiniFamilyService.BadgeTappedRecord])`: 첫 번째 깊이 레이아웃을 위한 아이템 풀 생성 
  - 반환값: `[WalletMyMiniDisplayItem]`

- 각종 `create*Item` 메서드: Point, Coupon, Campaign과 같은 아이템 생성 
  - 반환값: `WalletMyMiniDisplayItem`

### WalletMyMiniDisplayItem
- `clickParameters(moduleOrder: Int, position: Int, wrsModelId: String?)`: 클릭 이벤트 파라미터 생성 
  - 반환값: `WalletTrackingParameter`

- `WalletMyMiniDisplayItemDelegate.didTapItem(item: WalletMyMiniDisplayItem, at position: Int)`: 아이템 탭 이벤트 처리 

### WalletMyMiniImpressionTracker
- `beginImpressionTracking()`: 시작 인상 추적
- `suspendIfTracking()`: 중단 상태에서 인상 추적 중단
- `resumeIfSuspended()`: 중단된 추적 재개
- `endImpressionTracking()`: 추적을 종료하고 인상 로그 전송

## 핵심 비즈니스 로직

- **클릭 이벤트 생성**: `MiniTabHeader`의 메서드는 UI 요소 클릭에 대한 이벤트와 추적 파라미터를 생성합니다.
- **배지 상태 결정**: `MyMiniFamilyService`와 `MyMiniMiniApp`의 메서드는 UI 요소가 배지를 표시할지 결정하고, 해당 요소의 클릭 시 사용할 추적 파라미터를 생성합니다.
- **레이아웃 생성**: `WalletMyMini`는 사용자 인터페이스의 첫 번째 깊이 레이아웃을 생성하며, 일반적인 아이템 구성 및 "더 보기" 버튼 추가를 포함합니다. 포인트, 쿠폰, 캠페인 등의 아이템들은 특정 규칙에 따라 레이아웃에 배치됩니다.
- **인상 추적**: `WalletMyMiniImpressionTracker`는 UI 요소의 노출 여부를 추적하고 그에 따라 로그를 생성하여 인상 데이터를 추적합니다.

## PM이 알아야 할 제약 및 주의사항

- **접근 제한**: `@MainActor` 및 UIKit 상의 클래스 의존성이 일부 기능에 포함되어 있어 메인 스레드에서 실행되어야 하는 제약이 있습니다.
- **외부 서비스 의존**: 트래킹 데이터는 `TrackingManager`를 통해 내부 저장소에 유지되며, 정확한 기능을 위해서는 외부 API나 저장소에 의존할 수 있습니다.
- **iOS 플랫폼 의존성**: UIKit 사용으로 인해 Android 플랫폼에서는 직접 사용이 불가능합니다.
- **배지 활성화 로직 제한**: 배지는 서버에서 받는 타임스탬프에 의존하여 표시 여부를 결정합니다. 서버와의 동기화가 필요합니다.
- **보류 기능**: 일부 메서드의 필드는 현재 `nil`로 설정된 상태에서 작동하며, 완전한 동작을 보장하지 않습니다.

---

# WalletMyMini Module Feasibility Check

## API / 기능 목록

- `func loadMyMini(forceRefresh: Bool) async throws -> WalletMyMini`: MyMini 데이터를 로드하는 메서드 (강제 새로 고침 가능).
- `static func myMiniClick(for displayItem: WalletMyMiniDisplayItem) -> WalletUTSClickEvent?`: MyMini 아이템 클릭 이벤트 생성.
- `func request() async throws -> WalletMyMini`: My Mini 데이터를 API로부터 요청하는 클라이언트 메서드.

## 핵심 비즈니스 로직

1. **MyMini 데이터 로딩**:
   - `WalletMyMiniUseCase`를 통해 `loadMyMini` 메서드가 `WalletMyMiniRepository`로부터 데이터를 가져옴.
   - `WalletMyMiniRepository`는 `WalletApiClientGetMyMini`를 활용하여 API를 호출하고 데이터를 가져오며, 필요에 따라 요청을 강제로 새로 고침.

2. **데이터 변환**:
   - `WalletMiniThriftGetMyMiniResponse` 등의 여러 익스텐션이 서버에서 응답받은 데이터를 내부에서 사용 가능한 타입으로 변환.

3. **UI 상태 관리**:
   - `WalletMyMiniViewModel`이 MyMini 데이터를 UI로 전달하며, 화면 상태 및 상호작용을 관리.

4. **사용자 상호작용 트래킹**:
   - `WalletUTSClickEvent`를 통해 MyMini 아이템 클릭 이벤트를 기록하고 추적할 수 있음.

5. **배지 탭 기록 관리**:
   - `WalletMyMiniBadgeTappedRepository`는 사용자가 탭한 FamilyService 배지를 기록하고 저장, 불러오기 기능을 제공.

6. **에러 및 재시도 처리**:
   - `WalletMyMiniErrorReloadCell` 및 연관된 뷰들이 에러 메시지와 재시도 버튼을 UI에 제공.

## PM이 알아야 할 제약 및 주의사항

- **접근 제한**:
  - API 호출이 내부 문서화되어 있음을 시사하는 주석이 있어 접근 제한이 있을 가능성이 큼.
  - 일부 기능은 비동기 함수로 구현되어 있어 동시성 관리에 주의가 필요.

- **외부 서비스 의존성**:
  - `WalletApiClientGetMyMini`가 외부 API 호출에 의존.
  - 서버 응답의 데이터 구조에 강하게 의존하고 있어 해당 구조 변경 시 영향 가능성.
  - `LEGYClientInterface`를 통해 서버에 API 요청을 보내며, 이는 내부 구현이므로 변경 가능성 및 안정성에 주의.

- **UI/플랫폼 제약**:
  - UIKit 사용 제한으로 인해 iOS 전용으로 보임.
  - 디자인 가이드 및 레이아웃이 고정되어 있어 커스터마이징에 제한이 있을 수 있음.

- **에러 및 예외 처리**:
  - API 요청 시 `WalletApiClientError`를 발생시킬 수 있으며, 이를 적절히 핸들링해야 함.
  - 각종 데이터 타입 변환 시 유효성 검사 및 에러 발생 가능성에 주의해야 함.

---

# PM Feasibility 체크 문서

## 기능 목록 및 설명

### WalletMyMiniFamilyServiceCell
- `configure(with familyService: MyMiniFamilyService, tappedRecords: [MyMiniFamilyService.BadgeTappedRecord] = [])`
  - 목적: Family Service를 Cell에 설정합니다.
  - 주요 파라미터: familyService - 표시할 Family Service 객체, tappedRecords - 탭된 기록
  - 반환값: 없음

### WalletMyMiniSectionHeaderView
- `configure(title: String, showGreenDot: Bool = false)`
  - 목적: 제목과 녹색 점의 표시 여부를 설정합니다.
  - 주요 파라미터: title - 섹션 제목, showGreenDot - 녹색 점 표시 여부
  - 반환값: 없음

### WalletMyMiniBottomSheet
- `update()`
  - 목적: ViewModel 기반으로 UI 업데이트
  - 주요 파라미터: 없음
  - 반환값: 없음

### WalletMyMiniButton
- `buttonTapped()`
  - 목적: Button 탭 이벤트 처리
  - 주요 파라미터: 없음
  - 반환값: 없음

### WalletMyMini2ViewModel
- `reload(forceRefresh: Bool = false)`
  - 목적: My Mini 데이터를 비동기 방식으로 다시 로드
  - 주요 파라미터: forceRefresh - 강제 새로 고침 여부
  - 반환값: 없음

- `createUIState() -> WalletMyMini2UIState`
  - 목적: UI 상태 생성
  - 주요 파라미터: 없음
  - 반환값: WalletMyMini2UIState 객체

### WalletMyMini2BottomSheetViewController
- `setupTabBar()`
  - 목적: 화면 상단의 탭바 설정
  - 주요 파라미터: 없음
  - 반환값: 없음

## 핵심 비즈니스 로직

1. **Family Service Cell 설정**
   - Family Service 객체를 받아 해당 객체의 정보를 기준으로 셀을 구성
   - 녹색 점의 표시 여부는 특정 조건에 따라 결정

2. **Bottom Sheet 초기화**
   - ViewModel로부터 데이터를 초기화 및 업데이트 하여 UI 갱신
   - CollectionView를 통해 각종 아이템 데이터를 동적으로 설정

3. **Bottom Sheet 탭 버튼 관리**
   - My Mini 2의 여러 콘텐츠 타입(예: favorite, history)에 따라 탭 버튼 구성
   - 현재 선택된 탭의 상태를 관리하며, 변화를 감지하여 UI 업데이트

4. **버튼 이벤트 처리**
   - 녹색 점을 클릭할 경우 수행할 동작과 일반 클릭 이벤트를 분리하여 처리

## PM이 알아야 할 제약 및 주의사항

- **Feature Flag / 실험 중인 기능**: 일부 기능은 (예: Mini App의 favorite과 history) TODO 주석이 존재하여 구현 계획이 확정되지 않음. 추가 구현 또는 변경 가능성 있음.
- **플랫폼 제약**: iOS 전용 구현
- **외부 서비스 의존성**:  `WalletImageRepositoryProtocol`을 통해 이미지 로드. 따라서 이미지 로드 관련 오류가 발생할 수 있음.
- **상태 관리**: `Task`를 통해 비동기 처리 및 UI 업데이트가 진행됨에 따라, 메인 스레드에서의 UI 작업이 필요함.
- **디자인 제약**: UI 요소 (예: 녹색 점, 텍스트 라벨)의 크기와 위치는 하드코딩되어 있어, 디자인 요구 사항 변경 시 코드 수정이 필요함. 

본 문서를 통해 기능의 구현 가능성을 판단하고 필요한 주의사항을 사전에 확인하시기 바랍니다.

---

# Line iOS - WalletMyMini2 Module Feasibility Analysis

## API / 기능 목록

### WalletMyMini2View
- `update(uiState: WalletMyMini2UIState, viewModel: WalletMyMini2ViewModel)`
  - 목적: MyMiniV2 UI 상태를 업데이트하고, View 모델로 전달받은 핸들러를 설정합니다.
  - 주요 파라미터: `uiState` (MyMiniV2의 현재 UI 상태), `viewModel` (View 모델)
  - 반환값: 없음

- `static func preferredSize(uiState: WalletMyMini2UIState, displayAreaWidth: CGFloat)`
  - 목적: 주어진 UI 상태와 표시 영역 너비를 기반으로 뷰의 선호 크기를 반환합니다.
  - 주요 파라미터: `uiState` (MyMiniV2의 현재 UI 상태), `displayAreaWidth` (표시 영역 너비)
  - 반환값: `CGSize`

### WalletMyMini2FirstDepthCardCell
- `configure(uiState: WalletMyMini2FirstDepthCardUIState)`
  - 목적: 카드 셀의 UI 상태를 설정하고, 상태에 따라 UI 구성 요소를 표시하거나 숨깁니다.
  - 주요 파라미터: `uiState` (카드 셀의 UI 상태)
  - 반환값: 없음

### WalletMyMini2FirstDepthAppCell
- `configure(miniApp: WalletMyMiniV2MiniApp)`
  - 목적: 미니앱 데이터를 기반으로 셀을 구성합니다.
  - 주요 파라미터: `miniApp` (미니앱 정보)
  - 반환값: 없음

### WalletMyMini2FirstDepthEmptyStateView
- `configure(mainText: String, onTap: (() -> Void)?)`
  - 목적: 비어 있을 때 표시할 텍스트와 클릭 시 동작을 설정합니다.
  - 주요 파라미터: `mainText` (메인 텍스트), `onTap` (클릭 시 실행할 클로저)
  - 반환값: 없음

### WalletApiClientGetMyMiniV2
- `func request() async throws -> WalletMyMiniV2`
  - 목적: API에서 MyMiniV2 데이터를 요청합니다.
  - 주요 파라미터: 없음
  - 반환값: `WalletMyMiniV2`

## 핵심 비즈니스 로직

- **UI 데이터 흐름**: `WalletMyMini2View`는 UI 상태 변경에 따라 콜렉션 뷰의 데이터를 업데이트합니다. 각 셀은 `WalletMyMini2FirstDepthCardCell`이고, 이는 미니앱 데이터를 표시합니다.
- **API 통신 흐름**: `WalletApiClientGetMyMiniV2`는 외부 API를 호출하여 MyMiniV2 데이터를 수신합니다. 이 데이터는 뷰 컴포넌트들에게 전달됩니다.
- **미니앱 데이터 로딩**: 각 미니앱 셀은 `WalletMyMini2FirstDepthAppCell`을 통해 구성되며, 이미지 로딩 등 비동기 작업을 수행합니다.
- **비어 있는 상태 처리**: `WalletMyMini2FirstDepthCardCell`은 비어 있는 상태와 콘텐츠가 있는 상태를 구분하여 적절한 뷰를 표시합니다.

## PM이 알아야 할 제약 및 주의사항

- **접근 제한**
  - `WalletApiClientGetMyMiniV2`는 `@ServerInternalAPI`로, 외부 서비스 연동이 필요합니다.
- **하드코딩된 한계값**
  - 디자인 가이드 상 뷰 크기와 배치에 대해 하드코딩된 값(예: 아이콘 크기, 여백 등)이 다수 존재합니다.
- **플랫폼 제약**
  - 이 모듈은 iOS 전용으로 구현되어 있습니다. Android에서의 동작은 보장되지 않습니다.
- **알려진 미구현/임시 구현**
  - UI 설정 코드에 여러 TODO 주석이 있으며, 이는 디자인 조정 등 나중에 추가 구현이 필요함을 시사합니다.
  - 비어 있는 상태 클릭에 대한 트래킹 로깅은 명시적인 TODO로 현재 구현되어 있지 않습니다.

---

# PM Feasibility Check Document for the LineWallet iOS Feature

## API / 기능 목록

### WalletMyMiniV2Repository

- `getMyMiniV2(forceRefresh: Bool)`  
  - 목적: Wallet 탭에서 MyMiniV2 데이터를 비동기적으로 가져옵니다.  
  - 주요 파라미터: `forceRefresh`: Bool (사용자 요청을 강제 새로고침 여부)  
  - 반환값: `WalletMyMiniV2` 데이터  
  - 특별 사항: API 호출 문제 시 `WalletApiClientError`를 발생시킵니다.

### WalletServiceShortcutMenuV2

- `getShortcutMenuV2(forceRefresh: Bool)`  
  - 목적: MINI 탭에서 ShortcutMenuV2 데이터를 비동기적으로 가져옵니다.  
  - 주요 파라미터: `forceRefresh`: Bool (사용자 요청을 강제 새로고침 여부)  
  - 반환값: `WalletServiceShortcutMenuV2` 데이터  
  - 특별 사항: API 호출 문제 시 `WalletApiClientError`를 발생시킵니다.

- `loadShortcutMenuV2(forceRefresh: Bool) -> WalletServiceShortcutMenuV2`  
  - 목적: ShortcutMenuV2 데이터를 로드합니다.  
  - 주요 파라미터: `forceRefresh`: Bool (사용자 요청을 강제 새로고침 여부)  
  - 반환값: ShortcutMenuV2 데이터  
  - 특별 사항: 로딩 실패 시 애러 발생

### WalletApiClientShortcutMenuV2

- `request() -> WalletServiceShortcutMenuV2`  
  - 목적: API에서 ShortcutMenuV2 데이터를 요청합니다.  
  - 반환값: API 응답으로 받은 `WalletServiceShortcutMenuV2` 데이터  
  - 특별 사항: API 호출 문제 시 `WalletApiClientError`를 발생시킵니다.

### WalletServiceShortcutMenuV2BadgeTappedRepository

- `getTappedRecords() -> [BadgeTappedRecord]`  
  - 목적: 사용자의 Badge 탭 기록을 가져옵니다.  
  - 반환값: `BadgeTappedRecord` 목록

- `upsertTappedRecord(record: BadgeTappedRecord)`  
  - 목적: Badge 탭 기록을 추가 또는 갱신합니다.  
  - 주요 파라미터: `record`: BadgeTappedRecord

### WalletServiceShortcutMenuV2ViewModel

- `reload(forceRefresh: Bool)`  
  - 목적: UI 상태를 갱신하고 ShortcutMenuV2 데이터를 다시 로드합니다.  
  - 주요 파라미터: `forceRefresh`: Bool  
  - 반환값: 없음

### WalletMiniSwitchingContent

- `isEnabled() -> Bool`  
  - 목적: Mini Tab이 활성화되었는지 여부를 확인합니다.  
  - 반환값: Bool (true: Mini Tab 활성화, false: Wallet Tab 활성화)  
  - 제약사항: TODO로 인해 리팩토링 예정

## 핵심 비즈니스 로직

- `WalletServiceShortcutMenuV2Repository` 및 `WalletMyMiniV2Repository`는 각각 ShortcutMenuV2와 MyMiniV2 데이터를 비동기적으로 가져오며, 이미 존재하는 요청이 있을 시 기존 요청의 완료를 기다립니다. `forceRefresh` 파라미터가 true면 기존 요청은 취소됩니다.
- 데이터 로드 및 UI 갱신은 `WalletServiceShortcutMenuV2UseCase`와 `WalletServiceShortcutMenuV2ViewModel`을 통해 진행됩니다. 오류 발생 시 UI 상태는 에러로 설정됩니다.
- UI 표현은 `WalletServiceShortcutMenuV2UIState`와 관련된 UI 상태 변수를 통해 관리되며, 데이터 상태에 따라 적절한 UI 상태가 설정됩니다.
- Badge 탭 기록은 `WalletServiceShortcutMenuV2BadgeTappedRepository`를 통해 관리되며, JSON 파일로 저장 및 로드됩니다.

## PM이 알아야 할 제약 및 주의사항

- 접근 제한: 대부분의 비즈니스 로직은 내부적으로 처리되며, 사용자가 직접 호출할 수 없습니다.
- API 의존: 외부 서비스 API에 의존하여 데이터를 가져옵니다.
- 미구현/임시 구현: `WalletMiniSwitchingContent`는 TODO 주석으로 인해 향후 리팩토링이 계획되어 있습니다.
- 저장소 사용: Badge 탭 기록은 JSON 파일로 저장됩니다. 이 과정에서 FileManager 사용 시 에러 처리 로직이 필요합니다.
- UI 상태: 확장/축소 상태는 사용자의 입력에 따라 동기적으로 업데이트되며, UI 상태 변화 시 refreshHandler가 호출됩니다.
- 이벤트 트래킹: 이벤트 트래킹이 구현되어 있어 로그 수집 기능이 내장되어 있습니다.

---

# LIFF 브라우저 — 디바이스 분기 (2026-06-24 추가)

> 소스: `LIFF/LIFF/ActionSheet/UI/LIFFDeviceMode.swift`, `LIFF/LIFF/LIFFBrowser/MainWindow/Presentation/LIFFViewPresentationType+Presentation.swift`

## LIFFDeviceMode

`UIDevice.current.isPad`를 기준으로 3종 분기:

```swift
enum LIFFDeviceMode {
    case portraitPhone    // 세로 스마트폰
    case landscapePhone   // 가로 스마트폰
    case pad              // iPad (방향 무관)
}
```

`EnvironmentValues`에 주입되어 하위 뷰들이 `@Environment(\.deviceMode)`로 참조.

## isPad 기준 기능별 동작 차이

| 기능 | 폰 | iPad |
|------|-----|------|
| 모달 표시 방식 | `.sheet` / `.fullScreen` (타입별) | 항상 `.formSheet` |
| 배경 오버레이 | fullScreen이면 숨김 | formSheet이므로 항상 표시 |
| PiP(최소화 브라우저) | full/fullFlex 타입만 활성화 | formSheet이면 항상 비활성화 |
| 가시성 변경 이벤트 | fullScreen이면 미전송 | formSheet이므로 항상 전송 |
| Action Sheet 닫기 UTS | 없음 | iPad만 전송 |

## PM 주의사항

- **iPad에서 PiP 불가**: formSheet 방식으로 열리기 때문에 최소화 브라우저 기능이 원천 차단됨
- **플로팅 버튼 등 오버레이 구현 시**: `isPad` 분기 고려 필요. formSheet 위에 오버레이를 얹는 방식은 폰과 다른 레이아웃 처리 필요할 수 있음
- **MINI Tab UI (LineWallet/MiniTab/)**: 별도 iPad 분기 없음 — 이 디바이스 분기는 LIFF 브라우저 모달에만 적용