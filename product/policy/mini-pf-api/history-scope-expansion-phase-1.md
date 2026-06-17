---
title: "History Scope Expansion (Phase 1)"
owner: Jean.sjkim
last_updated: 2026-06-17
name: "History Scope Expansion (Phase 1)"
status: "release"
category: "mini-pf-api"
wikiurl: "https://wiki.workers-hub.com/pages/viewpage.action?pageId=3656773685"
---

# History Scope Expansion (Phase 1)

## 0. Quick Reference

| 항목 | 내용 |
| --- | --- |
| Source Project File | [history-scope-expansion-phase-1.md](/Users/user/mini-pm-docs/팀공통/projects/done/history-scope-expansion-phase-1.md) |
| Category Hub | [README.md](README.md) |
| Category | `mini-pf-api` |
| Related Core Spec | [05-history-redirection.md](05-history-redirection.md) |
| Target / Release | `26.3.0` |
| Date Range | ` ~ ` |
| Primary Link | `https://wiki.workers-hub.com/pages/viewpage.action?pageId=3656773685` |
| Release Analysis | `https://wiki.workers-hub.com/pages/viewpage.action?pageId=3762299360` |
| Expected Impact | LIFF 32건 + OA LIFF 3종 History 노출 확장 |
| Keywords | `history scope expansion`, `phase 1`, `LIFF`, `OA LIFF` |

## 1. Scenario Scope

| 항목 | 내용 |
| --- | --- |
| 시나리오 / 기능 | My MINI history scope expansion phase 1 |
| 목적 | 완료된 History Scope Expansion Phase 1의 최종 정책과 운영 메모를 다시 보기 쉽게 남겨두기 위한 보관 문서 |
| 관련 페이지 / Surface | My MINI / History / LIFF / OA LIFF |
| 관련 범위 | LIFF 32건과 OA LIFF 3종의 MINI Tab 노출 정책 정리 범위 / Feature Flag 기반 노출과 신규 데이터만 활용하는 No backfill 정책 범위 |
| 상태 | `RELEASE` / target `26.3.0` / done backfill note |

## 2. Spec Index

| Path | Page / Surface | Spec No | 항목 | 비고 |
| --- | --- | --- | --- | --- |
| Source Section | My MINI / History / LIFF / OA LIFF | `001` | Phase 1 기본 정책 | Retroactive processing of past data X |
| Source Section | My MINI / History / LIFF / OA LIFF | `002` | Feature Flag 정책 | MINI_HISTORY_PAGE / LIFF / MINI usage history 저장 및 history 관련 listing 제어 |
| Source Section | My MINI / History / LIFF / OA LIFF | `003` | Feature Flag 조합별 표시 결과 | 두 flag 모두 ON일 때 MINI Tab 표시 |
| Source Section | My MINI / History / LIFF / OA LIFF | `004` | History Display Policy | 같은 OA 계열 MINI App 다수 존재 시 UI의 가장 마지막 MINI app 1건만 노출 정책 |
| Source Section | My MINI / History / LIFF / OA LIFF | `005` | Feature Flag 일괄 적용 요청 | 미리 선정한 LIFF 목록의 flag OFF -> ON 일괄 전환 기반 MINI Tab 노출 운영 시나리오 포함 |
| Source Section | My MINI / History / LIFF / OA LIFF | `006` | Low Version Support | 저버전의 LIFFID unique ID 가정 자체 dedupe 로직에 따른 1-depth와 2-depth 상이 history 노… |
| Source Section | My MINI / History / LIFF / OA LIFF | `007` | Data Source | OA Name / OA name |
| Source Section | My MINI / History / LIFF / OA LIFF | `008` | 지원 범위 / 릴리즈 | LIFF 32건의 MINI Tab 표시 후보 포함 |
| Source Section | My MINI / History / LIFF / OA LIFF | `009` | 현재 기준으로 기억할 포인트 | 이 페이지의 Phase 1 final spec과 release 이후 운영 메모 혼재 문서 성격 |
| Source Section | My MINI / History / LIFF / OA LIFF | `010` | 적용 범위 / 비대상 | LIFF 32건과 OA LIFF 3종의 MINI Tab 노출 정책 정리 범위 |
| Source Section | My MINI / History / LIFF / OA LIFF | `011` | 프로젝트 효과 분석 요약 | Project: History Scope Expansion (Phase 1) |
| Source Section | My MINI / History / LIFF / OA LIFF | `012` | 후속 결정 사항 (2026-05-13) | 3rd Party LIFF 히스토리 제외 정책 공식 확정: 야마사키상(MINI Tab PO) + 오카모토상 동의 완료 |

## 3. Detailed Specs

### Spec 001. Phase 1 기본 정책

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | My MINI / History / LIFF / OA LIFF |
| 유저 액션 / 트리거 | 해당 기능의 동작 규칙이나 운영 정책을 설계·검토할 때 |
| 기본 동작 | Retroactive processing of past data X |
| 정책 | 즉, Phase 1의 과거 데이터 소급 반영 제외 정책 / PIA 관점의 과거 히스토리 활용 승인 부재에 따른 feature flag 이후 신규 생성 데이터만 화면 노출 대상 정책 |
| 예외 / 에러 | 즉, Phase 1의 과거 데이터 소급 반영 제외 정책 |
| XLT / Message | 없음 |
| 비고 / History | target `26.3.0` / OA-LIFF CTR 1.8% (출시 직후 3.9%), MINI 미사용 클릭 유저 3.9K; 신규 접점은 확인됐지만 KPI 개선은 제한적 |

#### Source Highlights

- `Retroactive processing of past data X`
- 즉, Phase 1의 과거 데이터 소급 반영 제외 정책
- PIA 관점의 과거 히스토리 활용 승인 부재에 따른 feature flag 이후 신규 생성 데이터만 화면 노출 대상 정책
- 과거 기록 보유 시에도 비노출 상태 유지 기본 정책

### Spec 002. Feature Flag 정책

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | My MINI / History / LIFF / OA LIFF |
| 유저 액션 / 트리거 | 해당 기능의 동작 규칙이나 운영 정책을 설계·검토할 때 |
| 기본 동작 | MINI_HISTORY_PAGE / LIFF / MINI usage history 저장 및 history 관련 listing 제어 |
| 정책 | FORCED_MINI_ACTIVITY_SUPPORT / MINI Tab 노출 허용 여부 제어 / 기본 노출 조건 / 두 flag가 모두 ON일 때 MINI Tab에 표시 |
| 예외 / 에러 | 없음 |
| XLT / Message | 없음 |
| 비고 / History | target `26.3.0` / OA-LIFF CTR 1.8% (출시 직후 3.9%), MINI 미사용 클릭 유저 3.9K; 신규 접점은 확인됐지만 KPI 개선은 제한적 |

#### Source Highlights

| 항목 | 정책 |
| --- | --- |
| `MINI_HISTORY_PAGE` | LIFF / MINI usage history 저장 및 history 관련 listing 제어 |
| `FORCED_MINI_ACTIVITY_SUPPORT` | MINI Tab 노출 허용 여부 제어 |
| 기본 노출 조건 | 두 flag가 모두 `ON`일 때 MINI Tab에 표시 |

#### 운영 메모

- 문서 후반 업데이트에서는 운영 효율화를 위해 `MINI_HISTORY_PAGE` 중심으로 history 저장과 display를 함께 관리하는 방향도 기록 상태
- `FORCED_MINI_ACTIVITY_SUPPORT`는 ON/OFF 반영 시점이 즉시가 아닐 수 있어 production 반영 타이밍을 유의해야 한다는 운영 메모가 잔존 상태
- 반대로 `MINI_HISTORY_PAGE`는 즉시 반영 방향으로 정리 상태

### Spec 003. Feature Flag 조합별 표시 결과

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | My MINI / History / LIFF / OA LIFF |
| 유저 액션 / 트리거 | release 후 성과와 영향도를 확인할 때 |
| 기본 동작 | 두 flag 모두 ON일 때 MINI Tab 표시 |
| 정책 | MINI_HISTORY_PAGE OFF 시 과거 데이터 잔존 여부와 무관한 기본 No history 처리 / FORCED_MINI_ACTIVITY_SUPPORT OFF 시 표시 권한 부재와 No display permission 상태 |
| 예외 / 에러 | 없음 |
| XLT / Message | 없음 |
| 비고 / History | target `26.3.0` / OA-LIFF CTR 1.8% (출시 직후 3.9%), MINI 미사용 클릭 유저 3.9K; 신규 접점은 확인됐지만 KPI 개선은 제한적 |

#### Source Highlights

- 두 flag 모두 `ON`일 때 MINI Tab 표시
- `MINI_HISTORY_PAGE` `OFF` 시 과거 데이터 잔존 여부와 무관한 기본 `No history` 처리
- `FORCED_MINI_ACTIVITY_SUPPORT` `OFF` 시 표시 권한 부재와 `No display permission` 상태
- 둘 중 하나의 `ON -> OFF` 전환 시 MINI Tab과 Recently Used 즉시 비노출
- 기존 데이터 비삭제 유지와 정책·flag 재개 시 재사용 가능 메모

### Spec 004. History Display Policy

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | My MINI / History / LIFF / OA LIFF |
| 유저 액션 / 트리거 | My MINI history scope expansion phase 1 범위 기능을 정리하거나 확인할 때 |
| 기본 동작 | 같은 OA 계열 MINI App 다수 존재 시 UI의 가장 마지막 MINI app 1건만 노출 정책 |
| 정책 | 각 CP 단위 저장·관리와 OA 기준 대표 entry 1건만 노출하는 UI 방향 / 하나의 OA 아래 여러 asset을 묶는 Group ID 정의 요구 |
| 예외 / 에러 | 없음 |
| XLT / Message | 없음 |
| 비고 / History | target `26.3.0` / OA-LIFF CTR 1.8% (출시 직후 3.9%), MINI 미사용 클릭 유저 3.9K; 신규 접점은 확인됐지만 KPI 개선은 제한적 |

#### Source Highlights

#### Use Case 1. 한 OA가 여러 OA asset을 가지는 경우

- 같은 OA 계열 MINI App 다수 존재 시 UI의 `가장 마지막 MINI app 1건`만 노출 정책
- 각 CP 단위 저장·관리와 OA 기준 대표 entry 1건만 노출하는 UI 방향
- 하나의 OA 아래 여러 asset을 묶는 `Group ID` 정의 요구
- 아이콘은 `OA icon`, 이름은 `OA name`만 노출하는 정책으로 정리 상태
- 데이터 기준 `LIFFID × botMID` 조합, 동일 bot 기준 여러 LIFF 조합 존재 시 가장 최근 이력 1건만 노출 정책

#### Use Case 2. 한 OA가 여러 LIFF 서비스를 가지는 경우

- `Starbucks Membership`, `Starbucks Order`처럼 동일 OA 아래 여러 LIFF 서비스 존재 시 각 LIFF 별도 노출 정책
- 해당 케이스의 중복 제거 미적용 정책
- OA와 LIFF 사이에 명시적 linkage data가 없어서, 별도 그룹핑 데이터 수집은 어렵다는 점도 문서에 명시 상태

### Spec 005. Feature Flag 일괄 적용 요청

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | My MINI / History / LIFF / OA LIFF |
| 유저 액션 / 트리거 | My MINI history scope expansion phase 1 범위 기능을 정리하거나 확인할 때 |
| 기본 동작 | 미리 선정한 LIFF 목록의 flag OFF -> ON 일괄 전환 기반 MINI Tab 노출 운영 시나리오 포함 |
| 정책 | 추가 개발 없는 LIFF 즉시 노출 목적 / 소량 시 TR팀 지원, 대량 시 MINI PF BE 팀 bulk update 방식 적합 운영 메모 |
| 예외 / 에러 | 없음 |
| XLT / Message | 없음 |
| 비고 / History | target `26.3.0` / OA-LIFF CTR 1.8% (출시 직후 3.9%), MINI 미사용 클릭 유저 3.9K; 신규 접점은 확인됐지만 KPI 개선은 제한적 |

#### Source Highlights

- 미리 선정한 LIFF 목록의 flag `OFF -> ON` 일괄 전환 기반 MINI Tab 노출 운영 시나리오 포함
- 추가 개발 없는 LIFF 즉시 노출 목적
- 소량 시 TR팀 지원, 대량 시 MINI PF BE 팀 bulk update 방식 적합 운영 메모

### Spec 006. Low Version Support

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | My MINI / History / LIFF / OA LIFF |
| 유저 액션 / 트리거 | My MINI history scope expansion phase 1 범위 기능을 정리하거나 확인할 때 |
| 기본 동작 | 저버전의 LIFFID unique ID 가정 자체 dedupe 로직에 따른 1-depth와 2-depth 상이 history 노출 이슈 |
| 정책 | 대응 방향 세 가지 / 사용자 대상 최신 버전 업데이트 유도 |
| 예외 / 에러 | 없음 |
| XLT / Message | 없음 |
| 비고 / History | target `26.3.0` / OA-LIFF CTR 1.8% (출시 직후 3.9%), MINI 미사용 클릭 유저 3.9K; 신규 접점은 확인됐지만 KPI 개선은 제한적 |

#### Source Highlights

- 저버전의 LIFFID unique ID 가정 자체 dedupe 로직에 따른 1-depth와 2-depth 상이 history 노출 이슈
- 대응 방향 세 가지
- 사용자 대상 최신 버전 업데이트 유도
- MINI PF가 API에 `apps > id` 값을 추가해 식별성을 제고
- MINI Tab의 기존 `target_id` 반영 기반 각 item 고유값 처리

### Spec 007. Data Source

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | My MINI / History / LIFF / OA LIFF |
| 유저 액션 / 트리거 | My MINI history scope expansion phase 1 범위 기능을 정리하거나 확인할 때 |
| 기본 동작 | OA Name / OA name |
| 정책 | OA Image / OA profile / OA URL / OA URL |
| 예외 / 에러 | 없음 |
| XLT / Message | OA Description / OA status message |
| 비고 / History | target `26.3.0` / OA-LIFF CTR 1.8% (출시 직후 3.9%), MINI 미사용 클릭 유저 3.9K; 신규 접점은 확인됐지만 KPI 개선은 제한적 |

#### Source Highlights

| 구분 | 값 |
| --- | --- |
| OA Name | OA name |
| OA Image | OA profile |
| OA URL | OA URL |
| OA Description | OA status message |
| LIFF Name | Developer Console의 Channel Name |
| LIFF Image | Developer Console의 Channel Icon |
| LIFF URL | Developer Console 등록 URL |
| LIFF Description | 현재 별도 데이터 없음 |

#### 데이터 소스 메모

- OA Description의 OA 계정 보유자 Admin 시스템 직접 등록 상태 메시지 사용
- LIFF description 별도 데이터 부재 확인 상태

### Spec 008. 지원 범위 / 릴리즈

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | My MINI / History / LIFF / OA LIFF |
| 유저 액션 / 트리거 | 배포 시점, rollout 조건, 후속 운영 이력을 확인할 때 |
| 기본 동작 | LIFF 32건의 MINI Tab 표시 후보 포함 |
| 정책 | OA LIFF (Family Service)는 OA Coupon, OA ShopCard, OA Membership 3종이 명시 상태 / 대상 섹션 My MINI (Recently Used), Featured MINI, Recommended for y… |
| 예외 / 에러 | 이후 문서의 OA LIFF release, LIFF Release (5 item), QA Verification Report 등 운영 후속 메모 누적 상태 |
| XLT / Message | 없음 |
| 비고 / History | target `26.3.0` / OA-LIFF CTR 1.8% (출시 직후 3.9%), MINI 미사용 클릭 유저 3.9K; 신규 접점은 확인됐지만 KPI 개선은 제한적 |

#### Source Highlights

### 대상 범위

- `LIFF 32건`의 MINI Tab 표시 후보 포함
- `OA LIFF (Family Service)`는 `OA Coupon`, `OA ShopCard`, `OA Membership` 3종이 명시 상태
- 대상 섹션 `My MINI (Recently Used)`, `Featured MINI`, `Recommended for you`
- 지역 표 `JP`, `TW`, `TH` 포함 상태와 글로벌 확장 필요 시 traffic impact 평가 대응 가능 메모 잔존 상태

### 릴리즈 메모

- Platform 개발, QA, Release 흐름이 문서에 정리 상태
- 백로그 기준 완료 프로젝트 표에는 `26.3.0`, `'26.03`, `RELEASE`로 기록 상태
- 이후 문서의 `OA LIFF release`, `LIFF Release (5 item)`, `QA Verification Report` 등 운영 후속 메모 누적 상태

### Spec 009. 현재 기준으로 기억할 포인트

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | My MINI / History / LIFF / OA LIFF |
| 유저 액션 / 트리거 | My MINI history scope expansion phase 1 범위 기능을 정리하거나 확인할 때 |
| 기본 동작 | 이 페이지의 Phase 1 final spec과 release 이후 운영 메모 혼재 문서 성격 |
| 정책 | Phase 2는 현재 별도 위키로 분리 관리된다고 문서에 직접 기재 상태 / 재확인 우선 대상 Phase 1 정책, display policy, feature flag, low-version support |
| 예외 / 에러 | 운영 중 추가된 LIFF release, QA verification, feature flag update 메모의 후속 변경 흔적 성격 |
| XLT / Message | 없음 |
| 비고 / History | target `26.3.0` / OA-LIFF CTR 1.8% (출시 직후 3.9%), MINI 미사용 클릭 유저 3.9K; 신규 접점은 확인됐지만 KPI 개선은 제한적 |

#### Source Highlights

- 이 페이지의 `Phase 1 final spec`과 `release 이후 운영 메모` 혼재 문서 성격
- `Phase 2`는 현재 별도 위키로 분리 관리된다고 문서에 직접 기재 상태
- 재확인 우선 대상 `Phase 1 정책`, `display policy`, `feature flag`, `low-version support`
- 운영 중 추가된 `LIFF release`, `QA verification`, `feature flag update` 메모의 후속 변경 흔적 성격

### Spec 010. 적용 범위 / 비대상

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | My MINI / History / LIFF / OA LIFF |
| 유저 액션 / 트리거 | My MINI history scope expansion phase 1 범위 기능을 정리하거나 확인할 때 |
| 기본 동작 | LIFF 32건과 OA LIFF 3종의 MINI Tab 노출 정책 정리 범위 |
| 정책 | Feature Flag 기반 노출과 신규 데이터만 활용하는 No backfill 정책 범위 / Phase 2 backfill과 dropped mapping 확장은 별도 위키 / 후속 검토 범위 |
| 예외 / 에러 | Phase 2 backfill과 dropped mapping 확장은 별도 위키 / 후속 검토 범위 |
| XLT / Message | 없음 |
| 비고 / History | target `26.3.0` / OA-LIFF CTR 1.8% (출시 직후 3.9%), MINI 미사용 클릭 유저 3.9K; 신규 접점은 확인됐지만 KPI 개선은 제한적 |

#### Source Highlights

- `LIFF 32건`과 `OA LIFF 3종`의 MINI Tab 노출 정책 정리 범위
- `Feature Flag` 기반 노출과 신규 데이터만 활용하는 `No backfill` 정책 범위
- `Phase 2` backfill과 dropped mapping 확장은 별도 위키 / 후속 검토 범위
- 완료 프로젝트라 일정과 support 값 일부는 운영 메모 수준 보존 상태

### Spec 011. 프로젝트 효과 분석 요약

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | My MINI / History / LIFF / OA LIFF |
| 유저 액션 / 트리거 | release 후 성과와 영향도를 확인할 때 |
| 기본 동작 | Project: History Scope Expansion (Phase 1) |
| 정책 | Analysis Source: [2026-04][App Update] MINI / History Expansion in My MINI Phase 1 (pageId=3762299360, Data Insight) / Primary Spec: LINE M… |
| 예외 / 에러 | 이번 릴리즈는 서비스 타입 기준 History 노출 커버리지 확대는 달성했지만, 이를 명확한 KPI 개선으로 연결짓기에는 효과가 제한적이었다. |
| XLT / Message | 없음 |
| 비고 / History | target `26.3.0` / OA-LIFF CTR 1.8% (출시 직후 3.9%), MINI 미사용 클릭 유저 3.9K; 신규 접점은 확인됐지만 KPI 개선은 제한적 |

#### Source Highlights

- Project: `History Scope Expansion (Phase 1)`
- Analysis Source: `[2026-04][App Update] MINI | History Expansion in My MINI Phase 1` (`pageId=3762299360`, `Data Insight`)
- Primary Spec: `LINE MINI PF_MINI Tab History Expansion - Specification` (`pageId=3656773685`)
- Comparison Period: `Before 2026-03-11~03-31` vs `After 2026-04-02~04-21`
- Analysis Scope: `JP / Android only` (`iOS` excluded due to data issue)
- Added: `2026-05-11`

### 한줄 결론

- 이번 릴리즈는 `서비스 타입 기준 History 노출 커버리지 확대`는 달성했지만, 이를 `명확한 KPI 개선`으로 연결짓기에는 효과가 제한적이었다.
- 다만 `OA-LIFF`가 실제 신규 접점으로 작동하고 `MINI` 미사용 유저 접점 확대 가능성을 일부 보여준 점은 약한 긍정 신호로 볼 수 있다.

### 달성된 부분

- 기존 `History` 비대상이던 `OA Coupon`, `OA ShopCard`, `OA Membership`이 기록/노출 대상에 포함되며 서비스 타입 기준 커버리지가 확대되었다.
- `OA-LIFF`의 After 기간 일평균 `View user 5.5%`, `Click user 2.6%`가 확인되어 실제 사용 로그 기준 신규 접점으로는 작동했다.
- `Mini_History CTR`은 일평균 `+0.3%p`, `My MINI > Mini CTR`도 `+0.3%p`로 표면적인 개선 신호가 있었다.
- `OA-LIFF` click 유저 중 `MINI` 미사용 유저 비중은 `8.9%`로 기존 `MINI 3.2%`보다 높아, 신규 유저 접점 확대 가능성을 일부 보여줬다.
- Release 직후 `OA-LIFF CTR`이 `3.9%`까지 나타나 초기 관심 반응 자체는 확인됐다.

### 제한된 부분

- `OA-LIFF CTR`은 일평균 `1.8%`로 기존 `LIFF 3.3%`, `MINI 3.9%`보다 낮았다.
- `OA-LIFF CTR`은 `2026-04-01 3.9% -> 2026-04-21 1.3%`로 빠르게 하락해 반응 유지력이 약했다.
- `Mini_History CTR`은 일평균 기준으로는 올랐지만, period total 기준 `-0.4%p`라 일관된 개선으로 보기는 어렵다.
- `OA-LIFF` click 유저 중 `MINI` 미사용 유저의 절대 규모는 `3.9K`로 작아 신규 유입 기여도는 제한적이었다.
- `3rd Party LIFF`도 보조 확인 기준 일별 `View user 30~50명`, `Click user 5명 미만` 수준으로 매우 작아 상위 KPI에 유의미한 영향을 주기 어려운 규모였다.
- 상위 KPI 개선도 확인되지 않았다: `My MINI 전체 CTR -0.6%p`, `MINI AU -0.3%`.

### 종합 해석

- 이번 Phase 1은 `무엇을 History에 포함할 수 있는가`의 범위를 넓힌 릴리즈였지만, `실제 클릭 확대`와 `활성 유저 증가`까지 연결되지는 못했다.
- `3rd Party LIFF` 역시 트래픽 규모가 미미해 Phase 1 전체 효과를 설명하는 주요 임팩트 요인으로 보기 어렵다.
- 따라서 `커버리지 확대`와 `신규 접점 가능성`은 확인했지만, `의미 있는 성과`로 보기 위해서는 노출 우선순위와 대상 서비스 최적화가 추가로 필요하다.

### 회의 공유용 3줄

- `OA-LIFF`를 `History`에 포함하면서 서비스 타입 기준 노출 커버리지는 넓어졌다.
- 다만 `OA-LIFF`와 `3rd Party LIFF` 모두 상위 KPI를 유의미하게 움직일 만큼의 반응 규모는 확인되지 않았다.
- 즉, `신규 접점 가능성`은 확인됐지만 `확실한 KPI 임팩트`로 보긴 어려운 결과다.

### Spec 012. 후속 결정 사항 (2026-05-13)

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | My MINI / History / LIFF / OA LIFF |
| 유저 액션 / 트리거 | My MINI history scope expansion phase 1 범위 기능을 정리하거나 확인할 때 |
| 기본 동작 | 3rd Party LIFF 히스토리 제외 정책 공식 확정: 야마사키상(MINI Tab PO) + 오카모토상 동의 완료 |
| 정책 | - Phase 1 분석 결과 트래픽 규모가 미미해 KPI 임팩트 없음이 데이터로 확인됨 / - CP 데이터 동의 미취득 + Apple 심사 리스크도 추가 근거 |
| 예외 / 에러 | 3rd Party LIFF 히스토리 제외 정책 공식 확정: 야마사키상(MINI Tab PO) + 오카모토상 동의 완료 |
| XLT / Message | 없음 |
| 비고 / History | target `26.3.0` / OA-LIFF CTR 1.8% (출시 직후 3.9%), MINI 미사용 클릭 유저 3.9K; 신규 접점은 확인됐지만 KPI 개선은 제한적 |

#### Source Highlights

- **3rd Party LIFF 히스토리 제외 정책 공식 확정**: 야마사키상(MINI Tab PO) + 오카모토상 동의 완료
  - Phase 1 분석 결과 트래픽 규모가 미미해 KPI 임팩트 없음이 데이터로 확인됨
  - CP 데이터 동의 미취득 + Apple 심사 리스크도 추가 근거
  - 해당 5건(LIFF #7/#12/#20/#21/#25) Feature Flag OFF 완료 (소정님, 2026-05-13)

## 4. Related Notes

- category hub: [README.md](README.md)
- source project: [history-scope-expansion-phase-1.md](/Users/user/mini-pm-docs/팀공통/projects/done/history-scope-expansion-phase-1.md)
- related core spec: [05-history-redirection.md](05-history-redirection.md)
- primary wiki: `https://wiki.workers-hub.com/pages/viewpage.action?pageId=3656773685`
- release analysis: `https://wiki.workers-hub.com/pages/viewpage.action?pageId=3762299360`
- release summary: OA-LIFF CTR 1.8% (출시 직후 3.9%), MINI 미사용 클릭 유저 3.9K; 신규 접점은 확인됐지만 KPI 개선은 제한적
- jira: -
---

## 日本語訳

> 多国籍チームで参照しやすいように追加した日本語要約です。仕様判断では、上部の原文と最新の担当チーム確認を優先してください。

### 概要

History Scope Expansion Phase 1 の最終方針、feature flag 条件、OA LIFF 表示方針、low-version support をまとめた保管用 spec note です。

### 確認ポイント

- 対象 Surface は My MINI、History、LIFF、OA LIFF です。
- Phase 1 は過去データの retroactive processing を行わず、feature flag 後に新規生成された history data だけを表示対象にします。
- `MINI_HISTORY_PAGE` は history 保存および history listing 制御、`FORCED_MINI_ACTIVITY_SUPPORT` は MINI Tab 表示許可を制御します。
- 2つの flag がともに ON の場合のみ MINI Tab に表示されます。
- 同じ OA 配下に複数 MINI App/OA asset がある場合、UI では代表 entry の扱いに注意が必要です。
- 小規模な flag 一括変更は TR team support、大量変更は MINI PF BE bulk update が適しています。
- low version では LIFF ID unique 前提の dedupe により、1-depth と 2-depth の history 表示差分が発生する可能性があります。
- target は `26.3.0` で、OA-LIFF CTR は release 直後 `3.9%` から `1.8%` として記録されています。
