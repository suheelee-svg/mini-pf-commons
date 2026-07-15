---
title: "MINI Tab - Specification 사양 자산화"
owner: Jean.sjkim
last_updated: 2026-07-15
name: "MINI Tab - Specification"
status: "release"
category: "mini-pf-api"
wikiurl: "https://wiki.workers-hub.com/pages/viewpage.action?pageId=3172045214"
---

# MINI Tab - Specification 사양 자산화

## 0. Source Anchor

| 항목 | 내용 |
| --- | --- |
| Topic | `MINI Tab - Specification` / `MINI Tab Phase1` / `Featured MINI` / `My MINI` / `History Redirect` |
| Parent Source | `pageId=3172045214` / `https://wiki.workers-hub.com/pages/viewpage.action?pageId=3172045214` |
| Parent 역할 | MINI Tab 관련 모듈 스펙, LP 운영, 캠페인 연동, 후속 개선이 함께 모여 있는 컨테이너 페이지 |
| 정리 기준 | Wallet-side 전체 스펙 대신 `MINI PF가 실제로 준비하거나 제어해야 하는 조건` 중심으로 direct child page를 재구성 |
| 문서 목적 | MINI Tab의 모듈별 상세 사양과 운영 절차를 `기능/모듈 기준`으로 빠르게 찾기 |

## 1. Feature Map

| 구분 | Source Page | 역할 | 핵심 사양 축 |
| --- | --- | --- | --- |
| Core Spec | `MINI Tab Phase 1_MINI PF's CBC & BE Requirements` | Phase1 기준 문서 | General Setting, Notice, My MINI, Featured MINI, Trending Now |
| Core Spec | `MINI Internal API Integration Guide` | 내부 API 연동 가이드 | categories API, Athenz auth |
| Core Spec | `MINI Tab_(26/03) Featured MINI_2nd Depth Landing Page` | 2-depth LP 운영 스펙 | LP Contents, LIFF 설정, go-live handoff |
| Core Spec | `MINI Tab_(26/03) Sally Campaign_MINI PF Support` | Sally v1 연동 | `subEventId`, POST API, edge case |
| Core Spec | `MINI Tab_(26/04) Refine Redirection Logic for MINI App History` | My MINI history 개선 | last viewed restore, BE injection, PIA guardrail |
| Planning | `MINI Tab_(26/XX) Sally Campaign Renewal_MINI PF Support` | 차기 캠페인 | `liff.utm_medium`, daily mission, option review |
| Supplemental Backfill | `MINI Home - LIFF Features` | MINI Home / MINI Tab feature flag 운영 정리 | `MINI_HISTORY_PAGE`, `MINI_FAVORITE`, `MINI_RANKING`, `DISABLE_MULTI_TAB` |

## 2. Feature Files

| Feature | File | 핵심 키워드 |
| --- | --- | --- |
| Phase1 Module Baseline | [01-phase1-module-baseline.md](01-phase1-module-baseline.md) | `MINI Notice`, `My MINI`, `Featured MINI`, `Trending Now` |
| Internal API Integration | [02-internal-api-integration.md](02-internal-api-integration.md) | `internal api`, `Athenz`, `categories` |
| Featured MINI Landing Page | [03-featured-mini-landing-page.md](03-featured-mini-landing-page.md) | `Landpress`, `Channel Portal`, `LIFF Admin`, `See More` |
| Sally Campaign v1 | [04-sally-campaign-v1.md](04-sally-campaign-v1.md) | `subEventId`, `POST API`, `3001`, `consent` |
| History Redirection | [05-history-redirection.md](05-history-redirection.md) | `liff.preferCachedInstance`, `OA LIFF`, `12시간`, `PIA` |
| Sally Campaign Renewal | [06-sally-renewal.md](06-sally-renewal.md) | `liff.utm_medium`, `daily mission`, `weekly mission` |
| MINI Home LIFF Features | [mini-home-liff-features.md](mini-home-liff-features.md) | `MINI_HISTORY_PAGE`, `MINI_FAVORITE`, `MINI_RANKING`, `DISABLE_MULTI_TAB` |

## 3. 상세 사양 요약

### Feature 1. MINI Tab Phase1 Module Baseline

#### 2.1 Scenario Scope

| 항목 | 내용 |
| --- | --- |
| 시나리오 / 기능 | MINI Tab Phase1에서 MINI PF가 준비해야 하는 공통 모듈 사양 |
| 목적 | Wallet Tab 기반 화면에서 MINI 모듈을 어떤 데이터/운영 방식으로 노출할지 정의 |
| 관련 기능 | General Setting / MINI Notice / My MINI / Featured MINI / Trending Now |
| 관련 경로 / 페이지 | MINI Tab 1-depth / 2-depth / Wallet CMS / MINI API |
| 관련 플랫폼 / Surface | JP / Wallet Tab -> MINI Tab |
| 우선순위 | `P0` |

#### 2.2 Spec Index

| Path | Page / Surface | Spec No | 항목 | 비고 |
| --- | --- | --- | --- | --- |
| General Setting | Module common | `001` | 데이터 소스 / metadata fallback / 운영 흐름 | CMS + MINI API |
| MINI Notice | Notice banner | `002` | MINI API + Wallet CMS dual operation | API 실패 시 hide |
| My MINI | History / Favorite / Recommendation | `003` | 모듈 구성과 중복 제거 우선순위 | Favorite > History > Recommendation |
| Featured MINI | Featured cards | `004` | card / button / shuffle 정책 | 1st depth |
| Trending Now | Ranking / category tabs | `005` | ranking number / DAU 기준 / title rule | Ranking tab 특화 |

#### Spec 001. 공통 데이터 소스와 metadata fallback

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | MINI Tab 공통 module data |
| 유저 액션 / 트리거 | MINI Tab이 각 모듈 데이터를 불러옴 |
| 기본 동작 | 모듈 title은 Phase1부터 `Wallet CMS Setting`을 기준으로 관리하고, MINI PF는 내부 API와 CMS 연동을 지원 |
| 정책 | 카테고리 편집은 승인 workflow 없이 즉시 반영, 변경 이력은 서버 access log로 최대 1년 추적 |
| 예외 / 에러 | metadata가 비어 있으면 fallback 우선순위를 따르며, 이름/설명/카테고리/배지의 source가 필드별로 다름 |
| XLT / Message | 이름/설명은 언어 fallback 적용 |
| 비고 / History | app name은 최신 스펙에서 `DPP -> i18n -> fallback` 순으로, description은 실질적으로 i18n fallback에 의존 |

#### Spec 002. MINI Notice dual operation

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | MINI Notice module |
| 유저 액션 / 트리거 | MINI Tab 진입 시 notice module 조회 |
| 기본 동작 | Wallet CMS가 일반 notice와 MINI API notice 중 source를 전환할 수 있고, MINI API 응답이 있으면 이를 그대로 노출 |
| 정책 | icon size `20x20`, text limit `18 W`, 초과 시 ellipsis, URL이 있을 때만 arrow 표시 |
| 예외 / 에러 | MINI API error 또는 endpoint 미설정 시 notice module 자체를 숨김 |
| XLT / Message | alt text는 API payload에 포함되어야 함 |
| 비고 / History | API payload는 `appName / text / url / iconUrl` 구조, personalization이 필요하면 cache `0`으로 운영 |

#### Spec 003. My MINI 모듈 구성과 우선순위

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | My MINI |
| 유저 액션 / 트리거 | 사용자가 MINI Tab에서 My MINI 영역 확인 |
| 기본 동작 | Wallet family service, Sally promotion slot, promotional MINI, history/favorites MINI, fallback wallet shortcut을 조합해서 노출 |
| 정책 | UI 구성 우선순위는 `Recommendation > Favorite > History`, API dedupe 우선순위는 `Favorite > History > Recommendation` |
| 예외 / 에러 | MINI history/favorites가 없으면 Wallet family service를 노출 |
| XLT / Message | 없음 |
| 비고 / History | family service가 MINI App으로 전환돼도 Wallet shortcut과 중복 노출되지 않도록 BE flag filtering 필요 |

#### Spec 004. Featured MINI 1-depth 정책

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Featured MINI cards |
| 유저 액션 / 트리거 | Featured MINI module 진입 |
| 기본 동작 | 1st depth banner는 LP Contents 기반으로 관리하고, 카드 목록은 MINI API로 제공 |
| 정책 | banner shuffle은 `1일 1회`, card list shuffle은 `1시간 1회`, 버튼 노출 여부는 MINI Tab CMS의 ON/OFF가 모든 카드에 일괄 적용 |
| 예외 / 에러 | internal release는 button OFF / landing URL 없음, real release는 모든 URL 준비 후에만 button ON |
| XLT / Message | 없음 |
| 비고 / History | image는 LP Contents, URL은 LIFF Admin/Channel 설정으로 운영하는 구조 |

#### Spec 005. Trending Now / Ranking Tab

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Trending Now / Ranking tab |
| 유저 액션 / 트리거 | 사용자가 Trending Now에 진입하거나 tab을 전환 |
| 기본 동작 | Ranking tab은 전일 DAU 기준 상위 20개 MINI를 자동 노출하고, ranking number는 Ranking tab에서만 표시 |
| 정책 | cutoff는 `JST 4:00 AM`, other tabs는 `1시간 1회 shuffle`, Ranking tab에서는 service badge를 숨겨 랭킹 가독성 우선 |
| 예외 / 에러 | description 없는 MINI가 DAU 급상승으로 Ranking에 노출될 수 있음 |
| XLT / Message | `26.2.0`부터 Ranking tab title은 `Daily top trends`, 그 외는 `Trending Now` |
| 비고 / History | 후속 버전에서 Ranking 최대 노출 수 50개 확대, fallback/XLT 규칙 강화 검토 |

### Feature 2. MINI Internal API Integration

#### 2.3 Scenario Scope

| 항목 | 내용 |
| --- | --- |
| 시나리오 / 기능 | Wallet 등 내부 서비스가 MINI 데이터를 호출하기 위한 내부 API 연동 |
| 목적 | 카테고리/콘텐츠 데이터를 MINI PF 서버에서 programmatic하게 제공 |
| 관련 기능 | Categories API / Internal consumer auth |
| 관련 경로 / 페이지 | Internal API / Wallet Tab |
| 관련 플랫폼 / Surface | Internal Service Developers |
| 우선순위 | `P0` |

#### 2.4 Spec Index

| Path | Page / Surface | Spec No | 항목 | 비고 |
| --- | --- | --- | --- | --- |
| Endpoint | Internal API | `001` | categories API request contract | `lang / region / maxCategories ...` |
| Auth | Athenz | `002` | domain / group 전달 방식 | env별 값 구분 |
| Consumer | Internal Service | `003` | 사용 대상과 용도 | Wallet 등 내부 서비스 전용 |

#### Spec 001. Categories API contract

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | `GET /internal/mini/categories` |
| 유저 액션 / 트리거 | Wallet 같은 내부 서비스가 MINI 카테고리 목록을 요청 |
| 기본 동작 | `lang`, `region`, `maxCategories`, `maxApps`, `appsLowerLimit`, `analyticsTag` 조합으로 카테고리와 앱 리스트를 조회 |
| 정책 | 범용 public API가 아니라 내부 서비스 호출용 contract로 관리 |
| 예외 / 에러 | 없음 |
| XLT / Message | 없음 |
| 비고 / History | API spec portal에 정의된 내부 endpoint를 기준으로 연동 |

#### Spec 002. Athenz 인증 규칙

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Athenz authorization |
| 유저 액션 / 트리거 | API consumer가 dev/prod 권한을 요청 |
| 기본 동작 | 호출 서비스는 dev/prod 각각의 Athenz `domain`과 `group` 값을 MINI PF에 전달해야 함 |
| 정책 | 예시: local/beta는 `line-wallet-server.dev`, real/staging은 `line-wallet-server.prod` 계열로 분리 |
| 예외 / 에러 | env별 group 명칭도 beta/release로 구분됨 |
| XLT / Message | 없음 |
| 비고 / History | internal API guide는 연동 전에 domain/group 전달을 선행 조건으로 둠 |

#### Spec 003. 내부 서비스 소비 범위

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Internal service integration |
| 유저 액션 / 트리거 | Wallet Tab 등이 MINI 카테고리/콘텐츠를 불러오려는 경우 |
| 기본 동작 | 내부 서비스가 MINI App categories와 contents를 programmatic하게 조회할 수 있도록 가이드 제공 |
| 정책 | target audience는 internal service developers |
| 예외 / 에러 | 외부 공개용이 아니므로 외부 consumer는 범위 밖 |
| XLT / Message | 없음 |
| 비고 / History | guide 문서는 active draft 상태로 운영됨 |

### Feature 3. Featured MINI 2-depth Landing Page

#### 2.5 Scenario Scope

| 항목 | 내용 |
| --- | --- |
| 시나리오 / 기능 | Featured MINI의 2-depth LP를 Landpress + LIFF로 운영 |
| 목적 | Wallet 1-depth 카드가 전달하지 못하는 가치 설명을 2-depth LP에서 보강하고 CTR을 개선 |
| 관련 기능 | PickUp LP / Seasonal LP / LIFF setup / Wallet CMS handoff |
| 관련 경로 / 페이지 | Featured MINI -> `See More` / LP Contents / Channel Portal / LIAM |
| 관련 플랫폼 / Surface | JP / MINI Tab |
| 우선순위 | `P0` |

#### 2.6 Spec Index

| Path | Page / Surface | Spec No | 항목 | 비고 |
| --- | --- | --- | --- | --- |
| LP Scope | 2-depth LP | `001` | LP 유형과 운영 범위 | PickUp / Seasonal |
| Contents Model | Landpress Contents | `002` | miniapps -> sections -> tabs -> pages | 탭 없는 페이지도 tabs 필요 |
| LIFF Setting | Channel Portal / Dev Console / LIAM | `003` | LIFF 생성 및 feature flag 설정 | 3단계 모두 필요 |
| Go Live | Wallet CMS | `004` | pageId와 최종 URL handoff | `See More` ON |

#### Spec 001. LP 유형과 운영 범위

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Featured MINI 2-depth LP |
| 유저 액션 / 트리거 | 사용자가 Featured MINI 카드의 landing page로 이동 |
| 기본 동작 | `PickUp LP(상설)`와 `Seasonal LP(특설)` 두 종류를 운영 |
| 정책 | JP 우선 지원, ENG 대응은 방문자 비중 대비 운영 공수가 커서 기본 범위가 아님 |
| 예외 / 에러 | 없음 |
| XLT / Message | 페이지별 개별 콘텐츠 등록 |
| 비고 / History | Wallet Tab의 낮은 CTR을 보완하기 위한 LP 도입 목적이 명확함 |

#### Spec 002. Landpress Contents 구조

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Landpress Contents |
| 유저 액션 / 트리거 | CBD/PM/FE가 LP 콘텐츠를 구성 |
| 기본 동작 | `miniapps / carousels`를 먼저 만들고, 이를 `sections -> tabs -> pages` 순으로 relation field로 조합해 페이지를 완성 |
| 정책 | 실제 탭 UI가 없는 페이지여도 시스템 구조상 `tabs` container는 반드시 생성해야 함 |
| 예외 / 에러 | Landscape에서 `A / D3 / D4` module은 미지원이므로 동일 내용을 다른 module로 치환해야 함 |
| XLT / Message | LP contents에 직접 입력 |
| 비고 / History | 최종 page 생성 후에는 relation field 연결을 다시 점검해야 함 |

#### Spec 003. LIFF 생성과 Admin 설정

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Channel Portal / LINE Developers / LIAM Hub LIFF Admin |
| 유저 액션 / 트리거 | LP를 실제 LIFF URL로 개통 |
| 기본 동작 | `Channel Portal -> Dev Console -> LIFF Admin`의 3단계를 순서대로 완료해야 실제 LP URL 발급 가능 |
| 정책 | `Full-Flex`, `Profile only`, `Module mode OFF`, `FORCED_MINI_ACTIVITY_SUPPORT=OFF`, `MINI_HISTORY_PAGE=OFF`, `Landing Page Mode=ON`, `Landing Page Env=PC-Web`, `Adaptable Color Schemes=ON` |
| 예외 / 에러 | `TRUSTED_DOMAIN` 설정이 빠지면 header subtitle(URL) 숨김이 깨질 수 있음 |
| XLT / Message | 없음 |
| 비고 / History | LIFF Admin approval은 보통 2~3일 소요 |

#### Spec 004. Go-live handoff

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | LP Contents publish / Wallet CMS |
| 유저 액션 / 트리거 | 실제 REAL release 준비 |
| 기본 동작 | CBD가 REAL contents를 publish하고 `pageId`를 확인, FE가 배포한 LIFF ID와 결합해 최종 URL을 만들고 Wallet PM이 CMS에 등록 |
| 정책 | 최종 URL 형식은 `https://liff.line.me/<LIFF_ID>?pageId=<pageId>` |
| 예외 / 에러 | pageId 또는 LIFF endpoint가 맞지 않으면 See More 버튼만 열리고 실제 페이지는 연결되지 않음 |
| XLT / Message | 없음 |
| 비고 / History | go-live의 마지막 액션은 Wallet CMS에서 `See More` 버튼 ON |

### Feature 4. Sally Campaign v1 Support

#### 2.7 Scenario Scope

| 항목 | 내용 |
| --- | --- |
| 시나리오 / 기능 | Sally Campaign에서 MINI 진입을 미션 완료로 처리 |
| 목적 | Sally 유입을 MINI DAU 증가로 연결하고 Wallet reward 시스템과 연동 |
| 관련 기능 | URL parameter / participation API / consent pass-through |
| 관련 경로 / 페이지 | Sally page -> MINI App / Family Service |
| 관련 플랫폼 / Surface | JP / Wallet -> MINI |
| 우선순위 | `P0` |

#### 2.8 Spec Index

| Path | Page / Surface | Spec No | 항목 | 비고 |
| --- | --- | --- | --- | --- |
| Inflow | Campaign URL | `001` | `subEventId` 기반 유입 판별 | 존재하면 campaign inflow |
| Mission Completion | Consent / Access | `002` | 미션 완료 정의 | URL handoff 기준 |
| Participation API | Wallet API | `003` | POST만 사용, duplicate는 3001 | GET check 제거 |
| Edge Cases | Error / timeout / invalid id | `004` | 예외 처리 | 1008 / 1012 등 |

#### Spec 001. Campaign inflow 판별

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Sally -> MINI URL |
| 유저 액션 / 트리거 | 사용자가 Sally campaign에서 MINI를 탭 |
| 기본 동작 | URL에 `liff.campaign_sub_event_id={mission ID}`가 있으면 campaign inflow로 간주 |
| 정책 | MINI PF는 `subEventId`를 수정하지 않고 추출해 Wallet Participation API로 전달 |
| 예외 / 에러 | `subEventId`가 없으면 natural inflow로 처리 |
| XLT / Message | 없음 |
| 비고 / History | `subEventType = MINI_APP_MISSION` 기준 사용 |

#### Spec 002. Mission 완료 정의

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Consent screen / MINI main page |
| 유저 액션 / 트리거 | 사용자가 consent를 통과하고 MINI에 진입 |
| 기본 동작 | MINI App은 `1) consent 동의 2) target URL이 LINE Client에 성공적으로 전달된 시점`을 완료로 본다 |
| 정책 | 이미 consent를 한 사용자는 동의 화면을 건너뛰어도 `subEventId`만 있으면 동일하게 POST 트리거 |
| 예외 / 에러 | 실제 첫 화면 render 여부는 MINI PF BE가 알 수 없으므로 완료 판단 기준에서 제외 |
| XLT / Message | 없음 |
| 비고 / History | Family Service는 consent 없이 URL handoff만으로 완료 처리 |

#### Spec 003. Participation API 호출

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Wallet Mission Participate API |
| 유저 액션 / 트리거 | 미션 완료 조건 충족 |
| 기본 동작 | MINI PF는 별도 GET 사전확인 없이 바로 Wallet의 POST participation API를 호출 |
| 정책 | Wallet이 duplicate를 자체 판정하며, `3001` 응답은 MINI PF에서 중복 참여로 무시 |
| 예외 / 에러 | 중복이 아니면 Wallet이 stamp / point를 부여 |
| XLT / Message | 없음 |
| 비고 / History | “참여 여부 조회 GET”은 최종 스펙에서 제거됨 |

#### Spec 004. Edge Case 처리

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Campaign participation |
| 유저 액션 / 트리거 | consent 후 drop, timeout, invalid id, multi-device |
| 기본 동작 | consent 후 URL handoff까지 성공했으면 화면 render를 못 추적해도 success로 처리 |
| 정책 | timeout/error로 main screen 진입 실패 시 미완료, refresh 후 성공하면 완료 |
| 예외 / 에러 | expired campaign=`1008`, invalid `subEventId`=`1012`는 natural inflow 취급, 동일 MID의 multi-device는 duplicate 취급 |
| XLT / Message | 없음 |
| 비고 / History | v1은 Wallet server가 duplication과 eligibility를 최종 판단 |

### Feature 5. MINI App History Redirection Logic

#### 2.9 Scenario Scope

| 항목 | 내용 |
| --- | --- |
| 시나리오 / 기능 | My MINI History에서 마지막 본 페이지로 복귀 |
| 목적 | Top page reset을 줄이고 task continuity를 유지 |
| 관련 기능 | last viewed restore / BE parameter injection / PIA guardrail |
| 관련 경로 / 페이지 | MINI Tab `Your MINI Apps` history |
| 관련 플랫폼 / Surface | MINI Tab 1-depth / LIFF Browser |
| 우선순위 | `P0` |

#### 2.10 Spec Index

| Path | Page / Surface | Spec No | 항목 | 비고 |
| --- | --- | --- | --- | --- |
| Redirect Scope | My MINI history | `001` | 12시간 이내 active instance 복귀 | no cache면 top page |
| Server Injection | MINI PF BE | `002` | `liff.preferCachedInstance=true` 추가 | client URL 수정 없음 |
| Guardrail | OA LIFF / LIFF context | `003` | OA 제외 + client-side block | PIA driven |
| Limitation | Context-dependent MINI | `004` | table order / offline 예외 | 별도 CP 대응 필요 |

#### Spec 001. 12시간 이내 last viewed restore

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | My MINI History |
| 유저 액션 / 트리거 | 사용자가 history에서 특정 MINI를 다시 열기 |
| 기본 동작 | active `WebView instance`가 살아 있으면 마지막 본 페이지로 복귀하고, 없으면 top page로 fallback |
| 정책 | 기본 판단 기준은 `12시간 이내 active instance` |
| 예외 / 에러 | 12시간이 지나거나 cache가 더 빨리 사라진 경우에는 top page 복귀 |
| XLT / Message | 없음 |
| 비고 / History | table-order처럼 context 의존도가 높은 MINI는 별도 UX 문제를 남길 수 있음 |

#### Spec 002. 서버 주도 parameter injection

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | MINI PF BE / History API |
| 유저 액션 / 트리거 | MINI Tab이 history list를 요청 |
| 기본 동작 | MINI Tab client는 표준 URL을 호출하고, MINI PF BE가 응답 URL에 `liff.preferCachedInstance=true`를 inject |
| 정책 | app version과 무관하게 parameter가 붙을 수 있으나, `liff.` prefix라 CP 콘텐츠에 영향은 없다고 판단 |
| 예외 / 에러 | older version에서도 redundant parameter만 추가될 뿐 기능 오류를 일으키지 않는 전제 |
| XLT / Message | 없음 |
| 비고 / History | client 수정안보다 server-side inject안이 유연성과 운영성을 이유로 채택됨 |

#### Spec 003. PIA-driven guardrail

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | OA LIFF / generic LIFF / Client redirect |
| 유저 액션 / 트리거 | redirect/session resume 조건이 충족된 것처럼 보일 때 |
| 기본 동작 | OA LIFF는 BE filtering으로 제외하고, client는 LIFF context를 감지하면 redirect/session-resume parameter를 무시 |
| 정책 | `Backend parameter presence`는 trigger candidate일 뿐, 최종 허용 조건이 아님 |
| 예외 / 에러 | Coupon / ShopCard / Membership 같은 OA LIFF는 shared LIFF ID로 brand mismatch 위험이 있어 restore 금지 |
| XLT / Message | 없음 |
| 비고 / History | `Case A: parameter O + LIFF -> block`, `Case B: parameter O + non-LIFF -> allow` |

#### Spec 004. 범위 밖 케이스

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Context-dependent MINI |
| 유저 액션 / 트리거 | table-order / offline-context MINI를 history에서 다시 열기 |
| 기본 동작 | active instance가 없으면 top page fallback |
| 정책 | 이런 MINI는 CP가 별도 대체 landing page를 제공해야 UX가 완성됨 |
| 예외 / 에러 | known MINI category 기준 약 6% 수준이라 전체 UX 개선 효과에는 제한적 영향으로 판단 |
| XLT / Message | 없음 |
| 비고 / History | Wallet / MINI PF / PIA alignment 전제로 진행 |

### Feature 6. Sally Campaign Renewal

#### 2.11 Scenario Scope

| 항목 | 내용 |
| --- | --- |
| 시나리오 / 기능 | MINI Tab 유입을 Daily Mission으로 간주하는 차기 Sally Campaign |
| 목적 | Wallet 주도 진입뿐 아니라 MINI Tab 자체 inflow를 미션화 |
| 관련 기능 | `liff.utm_medium`, daily mission, weekly mission |
| 관련 경로 / 페이지 | MINI Tab -> MINI / Wallet Campaign |
| 관련 플랫폼 / Surface | JP / `2026/08~` 검토 |
| 우선순위 | `P1` |

#### 2.12 Spec Index

| Path | Page / Surface | Spec No | 항목 | 비고 |
| --- | --- | --- | --- | --- |
| Daily Mission | MINI Tab inflow | `001` | `liff.utm_medium`로 inflow 식별 | `subEventId` 없음 |
| Daily Mission | Option Review | `002` | Option A 권장 | Wallet dedupe 담당 |
| Weekly Mission | Previous Sally flow | `003` | 기존 `subEventId + POST` 유지 | 26/03 스펙 재사용 |
| Open Points | Campaign planning | `004` | 아직 미정인 조건 | in progress |

#### Spec 001. Daily Mission inflow 식별

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | MINI Tab inflow |
| 유저 액션 / 트리거 | 사용자가 MINI Tab에서 아무 MINI App을 열기 |
| 기본 동작 | MINI PF는 `liff.utm_medium`을 보고 MINI Tab 유입인지 식별 |
| 정책 | `subEventId`가 없는 Daily Mission에서는 `utm_medium`이 primary signal |
| 예외 / 에러 | 어떤 module까지 MINI Tab inflow로 볼지는 아직 scope review 필요 |
| XLT / Message | 없음 |
| 비고 / History | Daily Mission은 “당일 첫 방문”을 핵심 기준으로 검토 중 |

#### Spec 002. Option A 권장안

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Daily Mission API flow |
| 유저 액션 / 트리거 | Daily Mission 조건 충족 |
| 기본 동작 | Option A는 MINI Tab inflow면 참여 여부 사전확인 없이 Wallet Campaign Server를 항상 호출 |
| 정책 | Wallet server가 MID 기준으로 dedupe와 eligibility를 담당 |
| 예외 / 에러 | non-participant까지 API 호출하므로 트래픽은 늘지만, 새로운 MID list API 설계/PIA가 필요 없는 장점이 큼 |
| XLT / Message | 없음 |
| 비고 / History | 문서상 `MINI PF - Recommended`로 표시된 안 |

#### Spec 003. Weekly Mission은 기존 Sally 재사용

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Weekly Mission |
| 유저 액션 / 트리거 | Wallet이 지정한 weekly mission MINI 접근 |
| 기본 동작 | `subEventId`를 전달받아 POST participation API를 호출하는 기존 26/03 Sally flow를 그대로 재사용 |
| 정책 | consent/access 정의, duplicate 3001 처리, invalid id/expired handling 모두 기존 스펙을 따름 |
| 예외 / 에러 | 없음 |
| XLT / Message | 없음 |
| 비고 / History | Renewal 문서에서도 weekly mission은 “same as previous Sally Campaign”으로 명시 |

#### Spec 004. 아직 열린 조건

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Renewal planning |
| 유저 액션 / 트리거 | 스펙 확정 전 검토 |
| 기본 동작 | open point를 확정하기 전까지는 planning 상태로 유지 |
| 정책 | 어떤 module이 campaign access인지, Daily Mission용 `subEventId` 구조, Daily/Weekly 동시 충족 시 처리 로직이 남아 있음 |
| 예외 / 에러 | 없음 |
| XLT / Message | 없음 |
| 비고 / History | `pageId=4109829517`는 아직 진행 중인 검토 문서 |

## 4. Descendant Index

| 분류 | 제목 | pageId | 역할 |
| --- | --- | --- | --- |
| Direct Spec | MINI Internal API Integration Guide | `3472517338` | internal API guide |
| Direct Spec | MINI Tab Phase 1_MINI PF's CBC & BE Requirements | `2982655401` | Phase1 기준 문서 |
| Direct Spec | MINI Tab_(26/03) Featured MINI_2nd Depth Landing Page | `3530166269` | Featured MINI 2-depth LP |
| Direct Spec | MINI Tab_(26/03) Sally Campaign_MINI PF Support | `3633675032` | Sally v1 연동 |
| Direct Spec | MINI Tab_(26/04) Refine Redirection Logic for MINI App History | `3365002101` | history redirect |
| Direct Spec | MINI Tab_(26/XX) Sally Campaign Renewal_MINI PF Support | `4109829517` | Sally renewal |
| Supplemental Source | MINI Home - LIFF Features | `3903843089` | MINI Home / MINI Tab feature flag 운영 |
| Support | MINI PF_Release History (15.18.0~26.3.0) | `4221883664` | 릴리즈 히스토리 |
| Support | Featured MINI_Contents & URLs | `3858340339` | Featured MINI URL 인벤토리 |
| Support | 26/04_PIA Details regarding MY MINI History Redirection Logic | `4105833219` | history redirect PIA 세부 |
| Support | MINI PF's Release Analysis_for Feature Updates on MINI Tab | `4105837459` | 기능 업데이트 성과 |
| Support | 26/03 MINI App Sally Campaign_Result Analysis | `4099874648` | Sally 결과 분석 |
| Support | Featured MINI_CBD Management | `3852540640` | CBD 운영 관리 |
| Support | Featured MINI_Enhancement | `3858357761` | Featured MINI 후속 개선 |
| Support | Phase 2_Wallet Tab = MINI Tab - Schedule discussion | `3165263452` | Phase2 일정 논의 |

## 5. Completed Project Notes

| Source Project | File | 기준 |
| --- | --- | --- |
| Featured MINI - LIFF Transition Spec | [featured-mini-liff-transition-spec.md](featured-mini-liff-transition-spec.md) | done `RELEASE` 문서 backfill |
| Featured MINI V.1 | [featured-mini-v1.md](featured-mini-v1.md) | done `RELEASE` 문서 backfill |
| Featured MINI V.2 | [featured-mini-v2.md](featured-mini-v2.md) | done `RELEASE` 문서 backfill |
| History Expansion for LIFF 5 | [history-expansion-liff-5.md](history-expansion-liff-5.md) | done `RELEASE` 문서 backfill |
| History page on feature flag unification | [history-page-on-feature-flag-unification.md](history-page-on-feature-flag-unification.md) | done `RELEASE` 문서 backfill |
| History scope expansion - Phase 1 | [history-scope-expansion-phase-1.md](history-scope-expansion-phase-1.md) | done `RELEASE` 문서 backfill |
| Support for OA-LIFF Dedup Removal in MyMINI | [support-for-oa-liff-dedup-removal-in-mymini.md](support-for-oa-liff-dedup-removal-in-mymini.md) | done `RELEASE` 문서 backfill |
| MINI AOA update | [mini-aoa-update.md](mini-aoa-update.md) | done `RELEASE` 문서 backfill |
| Ranking Tab_Expanding MINI Apps | [ranking-tab-expanding-mini-apps.md](ranking-tab-expanding-mini-apps.md) | done `RELEASE` 문서 backfill |
| Ranking Tab Filter-out Logic | [ranking-tab-filter-out-logic.md](ranking-tab-filter-out-logic.md) | done `RELEASE` 문서 backfill |
| Sally Campaign MINI App 미션 지원 | [sally-campaign-mini-support.md](sally-campaign-mini-support.md) | done `RELEASE` 문서 backfill |
| TH Wallet MINI Module | [th-wallet-mini-module.md](th-wallet-mini-module.md) | done `RELEASE` 문서 backfill |
---

## 日本語訳

> 多国籍チームで参照しやすいように追加した日本語訳です。仕様判断では、上部の原文と最新の担当チーム確認を優先してください。

#MINI Tab - Specification 仕様の自動化

## 0. Source Anchor

|アイテム|コンテンツ|
| --- | --- |
|トピック| 「MINI Tab - Specification」/「MINI Tab Phase1」/「Featured MINI」/「My MINI」/「History Redirect」
| Parent Source | `pageId=3172045214` / `https://wiki.workers-hub.com/pages/viewpage.action?pageId=3172045214` |
| Parentの役割| MINI Tab関連モジュール仕様、LP運営、キャンペーン連動、その後の改善が集まっているコンテナページ
|整理基準Wallet-side全体の仕様ではなく、「MINI PFが実際に準備または制御する必要がある条件」を中心にdirect child pageを再構成します。
|文書の目的MINI Tabのモジュール固有の詳細仕様と操作手順を「機能/モジュール基準」としてすばやく見つける

## 1. Feature Map

|区分ソースページ|役割|コア仕様軸|
| --- | --- | --- | --- |
| Core Spec | 「MINI Tab Phase 1_MINI PF's CBC＆BE Requirements」 Phase1基準文書| General Setting, Notice, My MINI, Featured MINI, Trending Now |
| Core Spec | 「MINI Internal API統合ガイド」内部APIインターロックガイド| categories API、Athenz auth |
| Core Spec | 「MINI Tab_（26/03）Featured MINI_2nd Depth Landing Page」| 2-depth LP操作仕様| LPコンテンツ、LIFF設定、go-live handoff |
| Core Spec | 「MINI Tab_（26/03）Sally Campaign_MINI PF Support」| Sally v1連動| `subEventId`、POST API、エッジケース|
| Core Spec | 「MINI Tab_（26/04）Refine Redirection Logic for MINI App History」| My MINI historyの改善last viewed restore, BE injection, PIA guardrail | REVOLVE
| Planning | `MINI Tab_(26/XX) Sally Campaign Renewal_MINI PF Support` |次期キャンペーン| `liff.utm_medium`、daily mission、option review |
| Supplemental Backfill | 「MINI Home - LIFF Features」| MINI Home / MINI Tab feature flag 運営整理`MINI_HISTORY_PAGE`、`MINI_FAVORITE`、`MINI_RANKING`、`DISABLE_MULTI_TAB` |

## 2. Feature Files|特集 |ファイル | 핵심 키워드 |
| --- | --- | --- |
| Phase1 モジュールのベースライン | [01-フェーズ1-モジュール-ベースライン.md](01-フェーズ1-モジュール-ベースライン.md) | `MINI のお知らせ`、`My MINI`、`注目の MINI`、`Trending Now` |
|内部 API 統合 | [02-内部-api-統合.md](02-内部-api-統合.md) | `内部 API`、`アテネ`、`カテゴリー` |
|注目の MINI ランディング ページ | [03-特集ミニランディングページ.md](03-特集ミニランディングページ.md) | `Landpress`、`チャンネルポータル`、`LIFF管理者`、`もっと見る` |
|サリー キャンペーン v1 | [04-サリー-キャンペーン-v1.md](04-サリー-キャンペーン-v1.md) | `subEventId`、`POST API`、`3001`、`consent` |
|履歴のリダイレクト | [05-history-redirection.md](05-history-redirection.md) | `liff.preferCachedInstance`、`OA LIFF`、`12시간`、`PIA` |
|サリーキャンペーンリニューアル | [06-サリー-リニューアル.md](06-サリー-リニューアル.md) | `liff.utm_medium`、`デイリーミッション`、`ウィークリーミッション` |
| MINIホームLIFFの特長 | [mini-home-liff-features.md](mini-home-liff-features.md) | `MINI_HISTORY_PAGE`、`MINI_FAVORITE`、`MINI_RANKING`、`DISABLE_MULTI_TAB` |

## 3. 상세 사양 요약

### 機能 1. MINI Tab Phase1 モジュール ベースライン

#### 2.1 シナリオの範囲

| 항목 | 내용 |
| --- | --- |
| 시나리오 / 기능 | MINI Tab Phase1 は MINI PF の機能を備えています。
| 목적 |ウォレット タブ 기반 화면에서 MINI 모듈을 어떤 데이터/운영 방식으로 노출할지 정의 |
| 관련 기능 |一般設定 / MINI 通知 / My MINI / 注目の MINI / トレンド |
| 관련 경로 / 페이지 | MINI Tab 1 深さ / 2 深さ / ウォレット CMS / MINI API |
| 관련 플랫폼 / 表面 | JP / ウォレットタブ -> MINIタブ |
| 우선순위 | `P0` |

#### 2.2 スペックインデックス| Path | Page / Surface | Spec No |アイテム|備考
| --- | --- | --- | --- | --- |
| General Setting |モジュール共通| `001` |データソース / metadata fallback / 運用フローCMS + MINI API |
| MINI Notice | Notice banner | `002` | MINI API +ウォレットCMSデュアルオペレーション| APIが失敗した場合はhide
| My MINI | History / Favorite / Recommendation | `003` |モジュール構成と重複排除の優先順位Favorite > History > Recommendation |
| Featured MINI | Featured cards | `004` | card / button / shuffleポリシー| 1st depth |
| Trending Now |ランキング/カテゴリタブ| `005` | ranking number / DAUベース/ title rule | Ranking tab特化|

#### Spec 001. 共通データソースと metadata fallback

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | MINI Tab共通モジュールデータ|
|ユーザーアクション/トリガーMINI Tabが各モジュールデータを呼び出す
|基本動作モジュール title は Phase1 から `Wallet CMS Setting` に基づいて管理し、MINI PF は内部 API と CMS 連携をサポート
|ポリシー|カテゴリの編集は承認ワークフローなしで即座に反映され、変更履歴はサーバーアクセスログで最大1年間追跡されます。
|例外/エラー| metadataが空の場合はfallbackの優先順位に従い、名前/説明/カテゴリ/バッジのソースがフィールドによって異なります。
| XLT /メッセージ|名前/説明は言語fallbackを適用します。
|備考/歴史app nameは最新仕様で `DPP -> i18n -> fallback`の順で、descriptionは実質的にi18n fallbackに依存

#### Spec 002. MINI Notice dual operation

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | MINI Notice module |
|ユーザーアクション/トリガーMINI Tabに入るとnotice moduleを見る
|基本動作ウォレットCMSが一般的な通知とMINI APIの通知の間でソースを切り替えることができ、MINI APIの応答がある場合はそのまま公開
|ポリシー| icon size `20x20`、text limit `18 W`、超過時 ellipsis、URL がある場合のみ arrow 表示
|例外/エラー| MINI API errorまたはendpoint未設定時にnotice module自体を隠す
| XLT /メッセージ| alt textはAPIペイロードに含める必要があります。
|備考/歴史APIペイロードは `appName / text / url / iconUrl`構造であり、personalizationが必要な場合はcache `0`として動作します。

#### Spec 003. My MINIモジュールの構成と優先順位|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | My MINI |
|ユーザーアクション/トリガーユーザーがMINI TabでMy MINIゾーンを確認する
|基本動作Wallet family service, Sally promotion slot, promotional MINI, history/favorites MINI, fallback wallet shortcutを組み合わせて露出
|ポリシー| UI設定の優先順位は `Recommendation> Favorite> History`、API dedupe優先順位は `Favorite> History> Recommendation` |
|例外/エラー| MINI history/favoritesがない場合はウォレットファミリーサービスを公開
| XLT /メッセージ|なし
|備考/歴史ファミリーサービスがMINIアプリに移行してもウォレットショートカットと重複して露出しないようにBEフラグをフィルタリングする必要があります。

#### Spec 004. Featured MINI 1-depthポリシー

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | Featured MINIカード|
|ユーザーアクション/トリガーFeatured MINI moduleエントリー|
|基本動作1st depth bannerはLP Contentsベースで管理し、カードリストはMINI APIとして提供
|ポリシー| banner shuffleは「1日1回」、card list shuffleは「1時間1回」、ボタン露出可否はMINI Tab CMSのON/OFFがすべてのカードに一括適用
|例外/エラー| internal releaseはbutton OFF / landing URLなし、real releaseはすべてのURL準備後にのみbutton ON
| XLT /メッセージ|なし
|備考/歴史imageはLP Contents、URLはLIFF Admin / Channel設定で動作する仕組み

#### Spec 005. Trending Now / Ranking Tab

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | Trending Now / Ranking tab |
|ユーザーアクション/トリガーユーザーがTrending Nowに入るか、tabを切り替えます。
|基本動作Ranking tabは前日のDAUベースの上位20個のMINIを自動的に公開し、ranking numberはRanking tabでのみ表示されます。
|ポリシー| cutoffは「JST 4:00 AM」、other tabsは「1時間1回shuffle」、Ranking tabではservice badgeを隠しランキング可読性優先
|例外/エラー|説明のないMINIがDAU急上昇でRankingにさらされる可能性があります。
| XLT /メッセージ| 「26.2.0」以降、Ranking tab titleは「Daily top trends」、その他は「Trending Now」
|備考/歴史後続のバージョンでRankingの最大インプレッション数50を拡大、fallback / XLTルールを強化レビュー

### Feature 2. MINI Internal API Integration

#### 2.3 Scenario Scope|アイテム|コンテンツ|
| --- | --- |
|シナリオ/機能| Walletなどの内部サービスがMINIデータを呼び出すための内部API連携
|目的|カテゴリ/コンテンツデータをMINI PFサーバーからプログラム的に提供
|関連機能| Categories API / Internal consumer auth |
|関連パス/ページ| Internal API / Wallet Tab |
|関連プラットフォーム/ Surface | Internal Service Developers |
|優先順位「P0」|

#### 2.4 Spec Index

| Path | Page / Surface | Spec No |アイテム|備考
| --- | --- | --- | --- | --- |
|エンドポイント| Internal API | `001` | categories API request contract | `lang/region/maxCategories...` |
| Auth | Athenz | `002` |ドメイン/グループ配信方法| envによる値の区切り|
|消費者Internal Service | `003` |用途と用途Walletなどの内部サービスのみ

#### Spec 001. Categories API contract

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | `GET /internal/mini/categories` |
|ユーザーアクション/トリガーWalletのような内部サービスがMINIカテゴリのリストを要求
|基本動作「lang」、「region」、「maxCategories」、「maxApps」、「appsLowerLimit」、「analyticsTag」の組み合わせでカテゴリとアプリのリストを検索します。
|ポリシー|汎用パブリックAPIではなく、内部サービス呼び出し用のcontractで管理
|例外/エラー|なし
| XLT /メッセージ|なし
|備考/歴史API spec portalで定義された内部エンドポイントに基づいて連動

#### Spec 002. Athenz認証ルール

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | Athenz authorization |
|ユーザーアクション/トリガーAPI consumerがdev / prod権限を要求
|基本動作呼び出しサービスはdev / prodのそれぞれのAthenz `domain`と`group`の値をMINI PFに渡すべきです。
|ポリシー|例：local / betaは `line-wallet-server.dev`、real / stagingは `line-wallet-server.prod`ファミリーに分割されます。
|例外/エラー| env別グループ名もbeta / releaseで区切られています。
| XLT /メッセージ|なし
|備考/歴史internal API guideは、連動前にドメイン/グループ配信を前提条件にします。

#### Spec 003. 内部サービス消費範囲|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface |内部サービス統合|
|ユーザーアクション/トリガーWallet TabなどがMINIカテゴリ/コンテンツを読み込む場合
|基本動作内部サービスがMINIアプリカテゴリとコンテンツをプログラム的に照会できるようにガイドを提供します。
|ポリシー| target audienceはinternal service developers |
|例外/エラー|外部公開用ではないため、外部消費者は範囲外です。
| XLT /メッセージ|なし
|備考/歴史ガイド文書はアクティブドラフト状態で動作します。

### Feature 3. Featured MINI 2-depth Landing Page

#### 2.5 Scenario Scope

|アイテム|コンテンツ|
| --- | --- |
|シナリオ/機能| Featured MINIの2-depth LPをLandpress+LIFFとして運営
|目的| Wallet 1-depthカードが伝えられない価値の説明を2-depth LPで補強し、CTRを改善
|関連機能| PickUp LP / Seasonal LP / LIFF setup / Wallet CMS handoff |マウサー
|関連パス/ページ| Featured MINI -> `See More` / LP Contents / Channel Portal / LIAM | REVOLVE
|関連プラットフォーム/ Surface | JP / MINI Tab |
|優先順位「P0」|

#### 2.6 Spec Index

| Path | Page / Surface | Spec No |アイテム|備考
| --- | --- | --- | --- | --- |
| LP Scope | 2-depth LP | `001` | LPタイプと運用範囲| PickUp / Seasonal |
|コンテンツモデル| Landpress Contents | `002` | miniapps -> sections -> tabs -> pages |タブのないページもタブが必要
| LIFF設定| Channel Portal / Dev Console / LIAM | `003` | LIFFの生成と機能フラグの設定| 3つのステップすべてが必要
| Go Live | Wallet CMS | `004` | pageIdと最終URL handoff | 「See More」ON |

#### Spec 001. LPタイプと動作範囲

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | Featured MINI 2-depth LP |マウサー
|ユーザーアクション/トリガーユーザーがFeatured MINIカードのランディングページに移動する
|基本動作「PickUp LP（常設）」と「Seasonal LP（特設）」の2種類を運営
|ポリシー| JP優先支援、ENG対応は訪問者比重対比運用工数が大きく、基本範囲ではない
|例外/エラー|なし
| XLT /メッセージ|ページごとの個別コンテンツの登録
|備考/歴史Wallet Tabの低CTRを補完するためのLP導入の目的は明確です。

#### Spec 002. Landpress Contents構造|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | Landpress Contents |
|ユーザーアクション/トリガーCBD / PM / FEがLPコンテンツを構成する
|基本動作`miniapps / carousels`を最初に作成し、それを `sections -> tabs -> pages`の順にrelation fieldに組み合わせてページを完成します。
|ポリシー|実際のタブUIを持たないページであっても、システム構造上 `tabs` containerは必ず生成する必要があります。
|例外/エラー| Landscapeでは、`A / D3 / D4`モジュールは未サポートなので、同じ内容を別のモジュールに置き換える必要があります。
| XLT /メッセージ| LP contentsに直接入力|
|備考/歴史最後のページを作成したら、relation field接続を再確認する必要があります。

#### Spec 003. LIFFの生成と管理設定

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | Channel Portal / LINE Developers / LIAM Hub LIFF Admin |
|ユーザーアクション/トリガーLPを実際のLIFF URLに開く|
|基本動作「Channel Portal -> Dev Console -> LIFF Admin」の手順3を順番に完了する必要があります。
|ポリシー| 「Full-Flex」、「Profile only」、「Module mode OFF」、「FORCED_MINI_ACTIVITY_SUPPORT = OFF」、「MINI_HISTORY_PAGE = OFF」、「Landing Page Mode = ON」、「Landing Page Env = PC-Web」、「Adaptable Color Schemes = ON」
|例外/エラー| `TRUSTED_DOMAIN`設定が外れると、ヘッダーサブタイトル（URL）が隠れることがあります。
| XLT /メッセージ|なし
|備考/歴史LIFF Admin approvalは通常2〜3日かかります。

#### Spec 004. Go-live handoff

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | LP Contents publish / Wallet CMS |マウサー
|ユーザーアクション/トリガー本当のREALリリースの準備
|基本動作CBDがREAL contentsをpublishして`pageId`を確認し、FEが配布したLIFF IDと組み合わせて最終URLを作成し、ウォレットPMがCMSに登録
|ポリシー|最終的なURL形式は `https://liff.line.me/<LIFF_ID>?pageId=<pageId>` |
|例外/エラー| pageIdまたはLIFFエンドポイントが合わない場合は、See Moreボタンのみが開き、実際のページはリンクされません。
| XLT /メッセージ|なし
|備考/歴史go-liveの最後のアクションはウォレットCMSで `See More`ボタンON

### Feature 4. Sally Campaign v1 Support

#### 2.7 Scenario Scope|アイテム|コンテンツ|
| --- | --- |
|シナリオ/機能| Sally CampaignでMINIエントリーをミッション完了として扱う
|目的| Sally 流入を MINI DAU 増加につなげ、ウォレット報酬システムと連動
|関連機能| URL parameter / participation API / consent pass-through |
|関連パス/ページ| Sally page -> MINIアプリ/ファミリーサービス|
|関連プラットフォーム/ Surface | JP / Wallet -> MINI |
|優先順位「P0」|

#### 2.8 Spec Index

| Path | Page / Surface | Spec No |アイテム|備考
| --- | --- | --- | --- | --- |
| Inflow | Campaign URL | `001` | `subEventId`ベースの流入判別|存在する場合、campaign inflow |
| Mission Completion | Consent / Access | `002` |ミッション完了定義URLハンドオフ基準|
| Participation API | Wallet API | `003` | POSTのみを使用し、duplicateは3001 | GETチェックを削除|
| Edge Cases | Error / timeout / invalid id | `004` |例外処理| 1008 / 1012など|

#### Spec 001. Campaign inflow 判別

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | Sally -> MINI URL |
|ユーザーアクション/トリガーユーザーがSally campaignでMINIをタップ
|基本動作URLに `liff.campaign_sub_event_id={mission ID}`が含まれている場合は、campaign inflowと見なされます。
|ポリシー| MINI PFは `subEventId`を変更せずに抽出してWallet Participation APIに渡します。
|例外/エラー| `subEventId`が存在しない場合は、自然インフローで処理されます。
| XLT /メッセージ|なし
|備考/歴史`subEventType = MINI_APP_MISSION`基準を使用する|

#### Spec 002. Mission完了定義

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | Consent screen / MINIメインページ|
|ユーザーアクション/トリガーユーザーがconsentを通過し、MINIに入る
|基本動作MINIアプリは `1）consent同意2）ターゲットURLがLINE Clientに正常に配信された時点を完了と見ます。
|ポリシー|すでにconsentをしているユーザーは、同意画面をスキップしても `subEventId`だけがあれば同じようにPOSTトリガー
|例外/エラー|実際の最初の画面レンダリングはMINI PF BEが不明であるため、完了判断基準から除外されます。
| XLT /メッセージ|なし
|備考/歴史Family ServiceはconsentなしでURL handoffだけで完了処理

#### Spec 003. Participation API 呼び出し|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | Wallet Mission Participate API |
|ユーザーアクション/トリガーミッション完了条件を満たす
|基本動作MINI PFは、別のGET事前確認なしでWalletのPOST participation APIを呼び出す
|ポリシー|ウォレットはデュプリケートを自己決定し、「3001」応答はMINI PFでの重複参加として無視されます。
|例外/エラー|重複していない場合、ウォレットはスタンプ/ポイントを与えます。
| XLT /メッセージ|なし
|備考/歴史「参加可否照会GET」は最終仕様から削除されました。

#### Spec 004. Edge Case 処理

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | Campaign participation |
|ユーザーアクション/トリガーconsent後drop、timeout、invalid id、マルチデバイス|
|基本動作consentの後にURL handoffまで成功した場合、画面レンダリングを追跡できなくても成功
|ポリシー| timeout / errorでmain screenエントリに失敗した場合は未完了、refresh後に成功すると完了
|例外/エラー| expired campaign=`1008`, invalid `subEventId`=`1012` は natural inflow 扱い、同一 MID の multi-device は duplicate 扱い
| XLT /メッセージ|なし
|備考/歴史v1はウォレットサーバーがデュプリケーションとエリジビリティを最終的に判断しました。

### Feature 5. MINI App History Redirection Logic

#### 2.9 Scenario Scope

|アイテム|コンテンツ|
| --- | --- |
|シナリオ/機能| My MINI Historyから最後に見たページに戻る
|目的|トップページのリセットを減らし、タスクの継続性を維持します。
|関連機能| last viewed restore / BE parameter injection / PIA guardrail | REVOLVE
|関連パス/ページ| MINI Tab `Your MINI Apps` history | REVOLVE
|関連プラットフォーム/ Surface | MINI Tab 1-depth / LIFF Browser | REVOLVE
|優先順位「P0」|

#### 2.10 Spec Index

| Path | Page / Surface | Spec No |アイテム|備考
| --- | --- | --- | --- | --- |
| Redirect Scope | My MINI history | `001` | 12時間以内にアクティブなインスタンスに戻るno cacheならトップページ|
| Server Injection | MINI PF BE | `002` | `liff.preferCachedInstance = true`追加| client URL変更なし|
| Guardrail | OA LIFF / LIFFコンテキスト`003` | OA除外+ client-side block | PIAドライブ|
| Limitation | Context-dependent MINI | `004` | table order/offline 例外別途CP対応が必要#### Spec 001. 12時間以内にlast viewed restore

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | My MINI History |
|ユーザーアクション/トリガーユーザーが履歴で特定のMINIを再度開く
|基本動作active `WebView instance`が生きていれば最後のページに戻り、なければトップページに戻ります。
|ポリシー|基本的な判断基準は「12時間以内にアクティブなインスタンス」です。
|例外/エラー| 12時間が経過した場合、またはキャッシュが早く消えた場合は、トップページに戻る
| XLT /メッセージ|なし
|備考/歴史table-orderのようにコンテキスト依存度の高いMINIは別々のUXの問題を残すことがあります。

#### Spec 002. サーバー主導 parameter injection

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | MINI PF BE / History API |
|ユーザーアクション/トリガーMINI Tabがhistory listを要求
|基本動作MINI Tabクライアントは標準URLを呼び出し、MINI PF BEは応答URLに `liff.preferCachedInstance = true`を入力します。
|ポリシー| app versionとは無関係にパラメータが付くことがありますが、 `liff.` prefixはCPコンテンツには影響しません。
|例外/エラー| older versionでもredundant parameterだけが追加されるだけで機能エラーを起こさない前提
| XLT /メッセージ|なし
|備考/歴史clientの修正よりもサーバーサイドインジェクトは柔軟性と運用性の理由で採用されています。

#### Spec 003. PIA-driven guardrail

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | OA LIFF /ジェネリックLIFF /クライアントリダイレクト|
|ユーザーアクション/トリガーredirect/session resume 条件が満たされたように見える場合
|基本動作OA LIFF は BE filtering 以外、client は LIFF コンテキストを検出すると redirect/session-resume パラメータを無視します。
|ポリシー| 「Backend parameter presence」はトリガー candidateであり、最終的な許容条件ではありません。
|例外/エラー| Coupon / ShopCard / MembershipのようなOA LIFFはshared LIFF IDでブランドのマスタッチの危険があり、restoreを禁止します。
| XLT /メッセージ|なし
|備考/歴史`Case A：parameter O + LIFF -> block`、`Case B：parameter O + non-LIFF -> allow` |

#### Spec 004. 範囲外ケース|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | Context-dependent MINI |
|ユーザーアクション/トリガーtable-order / offline-context MINIをhistoryで再度開く
|基本動作active instanceがない場合は、トップページのフォールバック|
|ポリシー|このようなMINIは、CPが別の代替ランディングページを提供しなければUXが完成しました。
|例外/エラー| known MINI category基準約6％レベルであり、全体のUX改善効果には制限的な影響と判断
| XLT /メッセージ|なし
|備考/歴史Wallet / MINI PF / PIAアライメントの前提に進む

### Feature 6. Sally Campaign Renewal

#### 2.11 Scenario Scope

|アイテム|コンテンツ|
| --- | --- |
|シナリオ/機能| MINI Tabの流入をDaily Missionと見なす次期Sally Campaign |
|目的|ウォレット主導の進入だけでなく、MINIタブ自体のインフローをミッション化
|関連機能| `liff.utm_medium`、daily mission、weekly mission |
|関連パス/ページ| MINI Tab -> MINI / Wallet Campaign |マウサー
|関連プラットフォーム/ Surface | JP / `2026/08〜`レビュー|
|優先順位「P1」|

#### 2.12 Spec Index

| Path | Page / Surface | Spec No |アイテム|備考
| --- | --- | --- | --- | --- |
|デイリーミッションMINI Tab inflow | `001` | `liff.utm_medium`でインフローを識別する`subEventId`なし|
|デイリーミッションOption Review | `002` | Option A推奨| Wallet dedupe担当|
| Weekly Mission | Previous Sally flow | `003` |既存の`subEventId + POST`を維持する| 26/03仕様の再利用|
|オープンポイント| Campaign planning | `004` |まだ未定の条件in progress |

#### Spec 001. Daily Mission inflowの識別

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | MINI Tab inflow |
|ユーザーアクション/トリガーユーザーがMINIタブでMINIアプリを開く
|基本動作MINI PFは `l​​iff.utm_medium`を見て、MINI Tabが入っているかどうかを識別します。
|ポリシー| `subEventId`を持たないデイリーミッションでは、`utm_medium`はプライマリシグナル|
|例外/エラー|どのモジュールまでMINI Tab inflowと見なすかはまだscope reviewが必要
| XLT /メッセージ|なし
|備考/歴史デイリーミッションは「当日初めての訪問」を中心に検討しています。

#### Spec 002. Option A 推奨事項|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | Daily Mission APIフロー|
|ユーザーアクション/トリガーデイリーミッション条件を満たす
|基本動作オプションAは、MINI Tabインフローの場合に参加するかどうかを事前に確認せずにWallet Campaign Serverを常に呼び出します。
|ポリシー|ウォレットサーバーがMIDに基づいてdedupeとeligibilityを担当
|例外/エラー| non-participantまでAPIを呼び出すのでトラフィックは増えますが、新しいMID list API設計/PIAを必要としない利点があります。
| XLT /メッセージ|なし
|備考/歴史文書上「MINI PF - Recommended」とマークされていません。

#### Spec 003. Weekly Missionは既存のSallyを再利用

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | Weekly Mission |
|ユーザーアクション/トリガーウォレットが指定したweekly mission MINIアプローチ
|基本動作`subEventId`を渡してPOST participation APIを呼び出す既存の26/03 Sally flowをそのまま再利用
|ポリシー| consent/access 定義、duplicate 3001 処理、invalid id/expired handling すべて既存の仕様に従います。
|例外/エラー|なし
| XLT /メッセージ|なし
|備考/歴史Renewal文書でもweekly missionは「same as previous Sally Campaign」と明

#### Spec 004. まだ開いている条件

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | Renewal planning |
|ユーザーアクション/トリガースペック確定前レビュー|
|基本動作オープンポイントを確定するまで、プランニングのままにしてください。
|ポリシー|どのモジュールが campaign access であるか、Daily Mission の `subEventId` 構造、 Daily/Weekly 同時満たしても処理ロジックが残る
|例外/エラー|なし
| XLT /メッセージ|なし
|備考/歴史「pageId = 4109829517」はまだ進行中のレビューです。

## 4. Descendant Index| 분류 | 제목 |ページID | 역할 |
| --- | --- | --- | --- |
|ダイレクトスペック | MINI 内部 API 統合ガイド | `3472517338` |内部 API ガイド |
|ダイレクトスペック | MINI Tab フェーズ 1_MINI PF の CBC および BE 要件 | `2982655401` | Phase1 は、
|ダイレクトスペック | MINI Tab_(26/03) 注目の MINI_2nd Depth ランディング ページ | `3530166269` |注目の MINI 2 深度 LP |
|ダイレクトスペック | MINI Tab_(26/03) サリーキャンペーン_MINI PF サポート | `3633675032` |サリー v1 バージョン |
|ダイレクトスペック | MINI Tab_(26/04) MINI アプリ履歴のリダイレクト ロジックを改良 | `3365002101` |履歴リダイレクト |
|ダイレクトスペック | MINI Tab_(26/XX) サリーキャンペーンリニューアル_MINI PF サポート | `4109829517` |サリーリニューアル |
|補足情報源 | MINI ホーム - LIFF の特長 | `3903843089` | MINI ホーム / MINI タブ機能フラグ 운영 |
|サポート | MINI PF_リリース履歴 (15.18.0~26.3.0) | `4221883664` | 릴리즈 히스토리 |
|サポート |注目の MINI_Contents と URL | `3858340339` |注目の MINI URL 인벤토리 |
|サポート | 26/04_PIA MY MINI履歴リダイレクトロジックの詳細 | `4105833219` |履歴リダイレクト PIA 세부 |
|サポート | MINI PF のリリース分析 - MINI タブの機能アップデート | `4105837459` | 기능 업데이트 성과 |
|サポート | 26/03 MINIアプリサリーキャンペーン_結果分析 | `4099874648` |サリー 결과 분석 |
|サポート |注目の MINI_CBD 管理 | `3852540640` | CBD 운영 관리 |
|サポート |注目の MINI_Enhancement | `3858357761` |注目の MINI 후속 개선 |
|サポート |フェーズ 2_ウォレット タブ = MINI タブ - ディスカッションのスケジュール | `3165263452` | Phase2 정 논의 |

## 5. 完了したプロジェクトのメモ|ソースプロジェクト |ファイル | 기준 |
| --- | --- | --- |
|注目のMINI - LIFF移行仕様 | [フィーチャードミニリフトランジション仕様.md](フィーチャーミニリフトランジション仕様.md) |完了 `RELEASE` 문서 バックフィル |
|注目のMINI V.1 | [フィーチャードミニv1.md](フィーチャードミニv1.md) |完了 `RELEASE` 문서 バックフィル |
|注目のMINI V.2 | [フィーチャードミニ-v2.md](フィーチャードミニ-v2.md) |完了 `RELEASE` 문서 バックフィル |
| LIFF 5 の歴史の拡張 | [history-expansion-liff-5.md](history-expansion-liff-5.md) |完了 `RELEASE` 문서 バックフィル |
|機能フラグの統合に関する履歴ページ | [機能フラグ統一の履歴ページ](機能フラグ統一の履歴ページ) |完了 `RELEASE` 문서 バックフィル |
|履歴範囲の拡張 - フェーズ 1 | [履歴スコープ-拡張フェーズ-1.md](履歴スコープ-拡張フェーズ-1.md) |完了 `RELEASE` 문서 バックフィル |
| OA-LIFF dedup 削除の MyMINI 対応 | [support-for-oa-liff-dedup-removal-in-mymini.md](support-for-oa-liff-dedup-removal-in-mymini.md) |完了 `RELEASE` 문서 バックフィル |
| MINI AOA アップデート | [mini-aoa-update.md](mini-aoa-update.md) |完了 `RELEASE` 문서 バックフィル |
|ランキングタブ_MINIアプリの展開 | [ランキングタブエキスパンディングミニアプリ.md](ランキングタブエキスパンディングミニアプリ.md) |完了 `RELEASE` 문서 バックフィル |
| 「ランキング」タブのフィルタアウトロジック | [ランキング タブ フィルターアウト ロジック.md](ランキング タブ フィルターアウト ロジック.md) |完了 `RELEASE` 문서 バックフィル |
|サリーキャンペーンMINIアプリ 미션 지원 | [サリーキャンペーンミニサポート.md](サリーキャンペーンミニサポート.md) |完了 `RELEASE` 문서 バックフィル |
| TH ウォレット MINI モジュール | [th-wallet-mini-module.md](th-wallet-mini-module.md) |完了 `RELEASE` 문서 バックフィル |
