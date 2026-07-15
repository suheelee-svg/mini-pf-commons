---
owner: kyungmin-chune
last_updated: 2026-07-15
title: OA LIFF 즐겨찾기 지원 — PM Feasibility 분석
scope: liff-server
last-reviewed: 2026-06-24
author: kyungmin (auto-generated via Repo Manager engineering scan)
---

# OA LIFF 즐겨찾기 지원 — PM Feasibility 분석

## 배경

현재 즐겨찾기(Favorites) 기능은 일반 MINI App(`liffId` 기준)만 지원. OA LIFF 3종 (OA Coupon, Membership, Shop Card)은 `basicSearchId`로 식별되는 OA(Official Account) 단위 앱으로, 즐겨찾기 적용 가능 여부를 기술적으로 검토함.

---

## 현재 아키텍처 요약

### 즐겨찾기 (Favorites) 데이터 모델

**테이블**: `favorite` (MySQL, 별도 datasource)

| 컬럼 | 타입 | 비고 |
|------|------|------|
| `favorite_id` | BIGINT (PK, auto-increment) | |
| `mid` | VARCHAR(33) | 사용자 LINE MID |
| `liff_id` | VARCHAR | LIFF App ID |
| `relative_url` | VARCHAR (nullable) | Phase 1 미사용, 예약 필드 |
| `created_at` | DATETIME | |
| `updated_at` | DATETIME | |

- **유니크 제약**: `(mid, liff_id)` 조합이 식별 키
- **인덱스**: `idx_mid_liff_id` (`countByMidForUpdate` 쿼리의 `FORCE INDEX` 힌트로 명시 사용)
- **`basicSearchId` 없음**: DB 스키마, Service, Handler 전 레이어에서 `basicSearchId` 미사용
- **최대 개수**: `app.favorite.maxFavoritesPerUser` (기본 500)
- **지원 리전**: JP만 (`LIFF_FAVORITE_FEATURE_SUPPORTED_REGION`)

**핵심 파일**:
- `server/src/main/kotlin/storage/db/favorite/FavoriteRepository.kt`
- `server/src/main/kotlin/service/FavoriteService.kt`
- `server/src/main/kotlin/thrift/handler/FavoriteHandler.kt`

### Favorites Thrift API

```
getFavoriteData(GetFavoriteDataRequest)  → GetFavoriteDataResponse
storeFavoriteData(StoreFavoriteDataRequest)
```

두 API 모두 `targetUrl` (liff.me 영구 링크)을 받아 서버가 `permanentLinkService.extractLiffIdOrThrow(targetUrl)`로 `liffId`를 추출. **`basicSearchId` 파라미터 없음.**

### Feature Flag 게이팅

`isFavoriteAllowed` 조건 (LiffViewRequestHandler.kt:782–786):
1. 리전 = JP
2. LIFF 엔티티에 `MINI_FAVORITE` (dbCode: `"MF"`) 피처 플래그 설정됨
3. 모듈 모드 아님
4. 뷰 타입이 즐겨찾기 허용

OA LIFF는 별도 경로(`OaLiffHistoryService`)를 통해 처리되며, `MINI_FAVORITE` 플래그 체크가 적용되지 않음.

---

## OA LIFF 아키텍처 (History 기준)

OA LIFF는 `basicSearchId` 또는 `botMid`로 진입하며, History 기능에서만 현재 특별 처리됨.

### 데이터 흐름

```
클라이언트 → POST /-/test/oa-liff-history
  {userMid, basicSearchId (또는 botMid), liffId, url}
    ↓
OaLiffHistoryService.sendOaLiffUsageEvent()
  basicSearchId → oaInternalDataRepository.findByBasicSearchId()
               → botMid 해결 (write 시점에 변환, basicSearchId는 저장 안 됨)
    ↓
Kafka OaLiffUsageEvent {userMid, botMid, liffId, url}
    ↓
Decaton Processor → Redis MiniHistory {liffId, url, botMid}
```

### `basicSearchId` 역할

- `oa_internal_data` 테이블에서 `botMid`의 공개 대체 식별자
- 클라이언트에게 `botMid`(개인정보) 대신 `basicSearchId`를 노출
- App Suggestion의 de-dupe 키: `"oa-liff:${bot.basicSearchId}"`
- 같은 OA를 다른 `liffId`로 접근해도 하나의 History 항목으로 통합

### `oa_internal_data` 테이블

| 필드 | 비고 |
|------|------|
| `botMid` (PK) | OA 식별자 |
| `bot_metadata` (JSON) | `basicSearchId`, `displayName`, `statusMessage`, `profileImageUrl`, `isProhibit` 포함 |

**주의**: `findByBasicSearchId()` 쿼리에 DB 인덱스 없음 (코드 주석에 "slow, for test purposes only" 명시).

**핵심 파일**:
- `server/src/main/kotlin/service/OaLiffHistoryService.kt`
- `server/src/main/kotlin/service/MiniAppSuggestionService.kt`
- `server/src/main/kotlin/storage/db/liff/OaInternalDataRepository.kt`
- `common/redis/src/main/kotlin/repository/MiniHistoryRepository.kt`

---

## Feasibility 판단

### 가능 여부

**기술적으로 가능하나, 상당한 스키마·서비스 변경이 필요함.**

현재 즐겨찾기와 OA LIFF History는 독립적인 아키텍처. 두 기능을 연결하려면 여러 레이어 변경이 필요.

### 필요 변경 사항

| 레이어 | 변경 내용 | 난이도 |
|--------|----------|--------|
| **DB 스키마** | `favorite` 테이블에 `basic_search_id` 컬럼 추가; 유니크 제약을 `(mid, liff_id, basic_search_id)`로 변경 (또는 OA 전용 테이블 분리) | 중 |
| **`FavoriteRepository`** | `existsByMidAndLiffId`, `deleteByMidAndLiffId` 쿼리에 `basicSearchId` 파라미터 추가 | 하 |
| **`FavoriteService`** | `addFavorite`, `removeFavorite`, `isUserLiffFavorite` 시그니처에 `basicSearchId?: String` 추가 | 하 |
| **`FavoriteHandler` (Thrift)** | `targetUrl`에서 `liffId`만 추출하는 현재 방식 → OA LIFF의 경우 `basicSearchId`도 함께 전달받는 방식으로 프로토콜 변경 | 중 |
| **`MiniAppSuggestionService`** | FAVORITE 타입의 `buildSuggestion` 경로에 OA LIFF 분기 추가 — `basicSearchId`로 `botMid` 해결 후 `AppSuggestion.Bot` 생성 | 중 |
| **Feature Flag** | OA LIFF 즐겨찾기 전용 피처 플래그 추가 여부 결정 (또는 `MINI_FAVORITE` 플래그 재사용) | 하 |
| **`oa_internal_data` 인덱스** | `basicSearchId`로의 즐겨찾기 추가/확인 경로가 생기면 `bot_metadata.basicSearchId` 인덱스 필수 — 현재 없음 | 중 |

### 리스크 및 고려사항

1. **인덱스 없는 basicSearchId 조회 (High Risk)**: `findByBasicSearchId()`에 인덱스 없음. 즐겨찾기 추가/확인 API는 사용자 액션에 직접 호출되므로 성능 문제 발생 가능. **인덱스 추가 또는 컬럼 분리 필수.**

2. **OA LIFF liffId 1:N 관계**: 같은 OA(botMid)에 여러 liffId가 매핑될 수 있음. History에서는 `basicSearchId`로 de-dupe 처리하지만, 즐겨찾기에서도 같은 de-dupe 정책이 필요한지 결정 필요.

3. **Thrift 프로토콜 변경**: `GetFavoriteDataRequest` / `StoreFavoriteDataRequest`에 새 필드 추가는 하위 호환 가능하나, 클라이언트(LINE App)에서 `basicSearchId`를 함께 전송하도록 변경 필요 → iOS/Android 릴리즈 일정 연동.

4. **`relative_url` 필드 활용 가능성**: `relative_url`은 현재 Phase 1 미사용 예약 필드. OA LIFF URL 저장에 재활용 가능한지 검토 여지 있음.

5. **`MINI_FAVORITE` 피처 플래그**: 현재 LIFF 엔티티 기준. OA LIFF는 LIFF 엔티티에 이 플래그가 없을 가능성이 높으므로, OA LIFF 즐겨찾기 허용 여부를 별도 게이팅으로 관리해야 할 수 있음.

---

## PM 결론

| 항목 | 내용 |
|------|------|
| **기술적 가능 여부** | 가능 (아키텍처 확장 필요) |
| **공수 규모 추정** | Server 중간 규모 (스키마 마이그레이션 포함 2~3 Sprint) + 클라이언트 변경 필요 |
| **블로커** | ① 클라이언트에서 `basicSearchId` 즐겨찾기 API 전달 지원 ② `oa_internal_data` basicSearchId 인덱스 |
| **선행 결정 필요** | OA LIFF의 즐겨찾기 단위를 `basicSearchId`(OA 단위)로 할지 `liffId`(앱 단위)로 할지 |
| **참고 History 구현** | `OaLiffHistoryService.kt` — basicSearchId → botMid 변환 패턴 재사용 가능 |
