---
title: MINI PF 개발 레포 가이드
owner: mini-pf-team
last_updated: 2026-06-23
---

> PM이 Feasibility 체크, 기획 검토, 개발팀 커뮤니케이션 시 참고하는 레포 구조 가이드.
> 각 레포의 역할과 어디서 무엇을 확인할 수 있는지를 정리한다.

---

## 레포 전체 구조 한눈보기

```
┌─────────────────────────────────────────────────────────────────┐
│                        MINI Tab / MINI PF                       │
├───────────────┬──────────────────┬──────────────┬──────────────┤
│  liff-server  │    liff-sdk      │  line-ios    │line-android  │
│  (BE: Kotlin) │  (FE SDK: TS)    │  (iOS:Swift) │  (AOS:Kotlin)│
│               │                  │              │              │
│ REST API 제공 │ JS SDK API 정의  │ MINI Tab UI  │ MINI Tab UI  │
│ 비즈니스 로직 │ 클라이언트 진입점│ iOS 클라이언트│AOS 클라이언트│
└───────────────┴──────────────────┴──────────────┴──────────────┘
```

---

## 레포별 상세

### 1. liff-server (BE)

**Git**: `git.linecorp.com/LIFFSERVER/liff-server`
**언어**: Kotlin (Spring Boot)
**담당 개발 PIC**: Onoue Yoshinori (Server Lead), Uchino Shunsuke, Nakano Shuhei

#### 모듈 구조

| 모듈 | 역할 |
|------|------|
| `server/` | MINI Tab에 제공하는 REST API 서버 (메인 모듈) |
| `mini/mini-home-gcs/` | MINI 모듈 정보를 다른 서비스에 gRPC로 제공하는 업스트림 서버 |
| `mini-search-indexer/` | MINI 앱 검색 인덱싱 |
| `common/` | 공통 유틸리티 |
| `batch/` | 배치 작업 |

#### PM이 볼 핵심 경로

- **API 진입점**: `server/src/main/kotlin/web/controller/`
  - `MiniInternalApiController.kt` — MINI Tab 앱 추천/카테고리/공지 API
  - `LiffInternalApiController.kt` — LIFF 내부 API
- **비즈니스 로직**: `server/src/main/kotlin/service/`
  - `MiniAppSuggestionService.kt` — 즐겨찾기/방문기록/추천 앱 로직
  - `MiniCategoryService.kt` — 카테고리별 앱 목록 로직
  - `MiniVisitHistoryService.kt` — 방문기록 저장/조회

#### Feasibility 체크 시 확인 포인트
- `@ServerInternalAPI` 어노테이션: 클라이언트 직접 호출 불가, 서버 내부 전용 API
- `@ServerRestAPI` 어노테이션: 클라이언트가 직접 호출 가능한 API
- 파라미터에 `@Min` / `@Max` 어노테이션: 하드코딩된 범위 제약 존재
- `TODO:` 주석: 미구현/임시 구현 상태

---

### 2. liff-sdk (FE SDK)

**Git**: `git.linecorp.com/liff/liff-sdk`
**언어**: TypeScript (Lerna 모노레포)
**담당 개발 PIC**: Lee Keunhee (Lead), Kato Keisuke, Hirakida Yosuke, Yamamichi Daichi, Sekiguchi Shu

#### 패키지 구조

`packages/@liff/` 아래 기능별 패키지로 분리됨.

| 패키지 | 역할 | PM 관련도 |
|--------|------|-----------|
| `iap/` | 인앱결제 (IAP) API | ⭐⭐⭐ |
| `add-to-home-screen/` | 홈 화면 추가 | ⭐⭐⭐ |
| `init/` | LIFF 초기화 | ⭐⭐ |
| `get-profile/` | 사용자 프로필 조회 | ⭐⭐ |
| `send-messages/` | 메시지 전송 | ⭐⭐ |
| `permission/` | 권한 요청 | ⭐⭐ |
| `native-bridge/` | 네이티브 앱 통신 인터페이스 | ⭐⭐ |
| `server-api/` | 서버 API 호출 래퍼 | ⭐⭐ |
| `permanent-link/` | MINI 앱 영구 링크 | ⭐⭐ |
| `scan-code/` | QR/바코드 스캔 | ⭐ |

#### PM이 볼 핵심 경로

- **공개 API 진입점**: 각 패키지의 `src/index.ts`
- **실제 로직**: 각 패키지의 `src/*.ts`

#### Feasibility 체크 시 확인 포인트
- `@Experimental` 또는 `@deprecated` 어노테이션: 안정성 주의
- `isInClient()` 분기: LINE 앱 내부에서만 동작하는 기능 여부
- 플랫폼별 분기 (`ios`, `android`, `web`): 특정 플랫폼 미지원 여부

---

### 3. line-ios (iOS 클라이언트)

**Git**: `git.linecorp.com/LINE-Client/line-ios`
**언어**: Swift
**담당 개발 PIC**: Morikubo Naoki (iOS Lead), Ito Kiichi

#### MINI 관련 핵심 경로

| 경로 | 역할 |
|------|------|
| `LineWallet/MiniTab/` | MINI Tab UI 전체 (메인 진입점) |
| `LineWallet/MiniTab/MyMini2/` | 즐겨찾기/방문기록 UI (현재 버전) |
| `LineWallet/MiniTab/ShortcutMenuV2/` | MINI Tab 하단 숏컷 메뉴 |
| `LineHomeTabServiceList-Resources/MiniAppHistory.xcdatamodeld` | 방문기록 로컬 데이터 모델 |

#### 폴더 패턴 (Clean Architecture 구조)

```
{기능}/
  UI/           - ViewController, View, Cell
  Presentation/ - ViewModel, UIState
  BusinessLogic/- UseCase, Service
  Infra/        - Repository, API Client
```

#### Feasibility 체크 시 확인 포인트
- `Infra/WalletApiClient*.swift`: 실제 API 호출 — 어떤 엔드포인트를 쓰는지 확인
- `BusinessLogic/*UseCase.swift`: 비즈니스 규칙 — 제약조건, 분기 로직
- `Thrift` 파일: Thrift 프로토콜 기반 API (일부 레거시 인터페이스)

---

### 4. line-android-v2 (Android 클라이언트)

**Git**: `git.linecorp.com/LINE-Client/line-android-v2`
**언어**: Kotlin
**담당 개발 PIC**: Ogawa Takuya (Android Lead), Baligod John

#### MINI 관련 핵심 경로

| 경로 | 역할 |
|------|------|
| `lib/mini-home-api/` | MINI 홈 화면 공개 인터페이스 (API 모듈) |
| `lib/mini-home-impl/` | MINI 홈 화면 구현체 |
| `lib/minimize-browser-api/` | 미니브라우저(LIFF) 최소화 인터페이스 |
| `lib/minimize-browser-impl/` | 미니브라우저 구현체 |

#### 모듈 패턴 (api/impl 분리)

```
mini-home-api/   ← 외부에서 사용하는 인터페이스 정의 (런처, 데이터 모델)
mini-home-impl/  ← 실제 구현 (UI, 서비스, 레포지토리)
```

#### Feasibility 체크 시 확인 포인트
- `*api/` 모듈의 `Launcher.kt`: 화면 진입 방식 (어떤 파라미터로 열리는지)
- `*api/` 모듈의 데이터 클래스: 주고받는 데이터 구조
- `*impl/` 모듈의 서비스/레포지토리: 실제 API 호출 및 캐시 전략

---

## 레포 간 데이터 흐름 (MINI Tab 기준)

```
사용자 액션
    │
    ▼
line-ios / line-android (클라이언트 UI)
    │  네이티브 앱 → liff-sdk 호출
    ▼
liff-sdk (JS SDK — LIFF WebApp이 사용)
    │  HTTP REST 호출
    ▼
liff-server (server/)
    │  내부 gRPC 호출
    ▼
liff-server (mini/mini-home-gcs/)  ← MINI 모듈 메타데이터
```

---

## 자동 생성 API 카탈로그 파일

MINI PF Repo Manager가 주 1회 자동 업데이트:

| 파일 | 내용 |
|------|------|
| `ko/product/dev-overview/liff-server-overview.md` | liff-server API 카탈로그 |
| `ko/product/dev-overview/liff-sdk-overview.md` | liff-sdk SDK 기능 카탈로그 |
| `ko/product/dev-overview/line-ios-overview.md` | iOS MINI Tab 화면/기능 구조 |
| `ko/product/dev-overview/line-android-overview.md` | Android MINI Tab 화면/기능 구조 |
