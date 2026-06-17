---
title: "Universal Search 2025 사양 자산화"
owner: Jean.sjkim
last_updated: 2026-06-17
name: "Universal search 2025"
status: "release"
category: "mini-universal-search"
wikiurl: "https://wiki.workers-hub.com/pages/viewpage.action?pageId=3670527038"
---

# Universal Search 2025 사양 자산화

## 0. Source Anchor

| 항목 | 내용 |
| --- | --- |
| Topic | `LINE MINI PF - Universal search_ 2025` / `Universal Search` / `Wallet tab MINI Search` |
| Parent Source | `pageId=3670527038` / `https://wiki.workers-hub.com/pages/viewpage.action?pageId=3670527038` |
| Parent 역할 | PRD, 실제 phase1 스펙, TODO/기타 참고 페이지를 모아둔 컨테이너 |
| 정리 기준 | `검색 entry/result에서 유저가 실제로 보는 사양`과 `MINI-only search surface`를 중심으로 direct child를 재구성 |
| 문서 목적 | `검색에서 MINI가 어떻게 노출되는지`를 entry/result/surface 기준으로 바로 찾기 |

## 1. Feature Map

| 구분 | Source Page | 역할 | 핵심 사양 축 |
| --- | --- | --- | --- |
| Core Direction | `Product Requirement Document (PRD) - MINI PF Universal Search` | 전체 로드맵 / 배경 | phase1~3, SLM 제약, out-of-scope |
| Core Spec | `MINI PF - Universal search (Phase1)` | 실제 phase1 명세 | search order, icon/label, recent search, wallet integration |
| Support | `MINI PF - Universal search Others` | 기타 정리용 페이지 | 실질 내용 거의 없음 |
| Support | `MINI PF - Universal search TODO` | backlog / 미완료 메모 | 후속 작업 참조 |

## 2. Feature Files

| Feature | File | 핵심 키워드 |
| --- | --- | --- |
| Search Entry Branding and Ordering | [01-search-entry-branding-order.md](01-search-entry-branding-order.md) | `search order`, `MINI App`, `Service -> MINI`, `recent search` |
| Search Result Phase1 | [02-search-result-phase1.md](02-search-result-phase1.md) | `result icon`, `SLM`, `verified icon` |
| MINI-only Search Surfaces | [03-mini-only-search-surfaces.md](03-mini-only-search-surfaces.md) | `Wallet tab search`, `MINI Home search`, `local DB`, `recent search sync` |
| Roadmap and Constraints | [04-roadmap-and-constraints.md](04-roadmap-and-constraints.md) | `phase1`, `phase2`, `phase3`, `SLM`, `new API` |

## 3. 상세 사양 요약

### Feature 1. Search Entry Branding and Ordering

#### 2.1 Scenario Scope

| 항목 | 내용 |
| --- | --- |
| 시나리오 / 기능 | Universal Search entry에서 MINI 우선순위와 브랜딩 강화 |
| 목적 | Home/Chat search에서 MINI를 더 빨리 인지하고 바로 찾게 만들기 |
| 관련 기능 | Search order / icon & label / recent search |
| 관련 경로 / 페이지 | Home tab search / Chat tab search / Search by category |
| 관련 플랫폼 / Surface | JP / Universal Search |
| 우선순위 | `P0` |

#### 2.2 Spec Index

| Path | Page / Surface | Spec No | 항목 | 비고 |
| --- | --- | --- | --- | --- |
| Search Entry | Home / Chat search | `001` | MINI 노출 순서 상향 | JP `15.16.0+` |
| Branding | Category / Result / Tab | `002` | `Service -> MINI App` icon/label 변경 | JP 중심 |
| Recent Search | Search Entry | `003` | MINI recent search 카드화 | local DB, max 20 |

#### Spec 001. Search order 상향

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Home tab search / Chat tab search / Search by category |
| 유저 액션 / 트리거 | 사용자가 Home 또는 Chat search bar에서 검색 |
| 기본 동작 | 검색 entry/result에서 MINI를 OA/OpenChat보다 앞 단에 재배치 |
| 정책 | JP `v15.16.0+`에서만 신규 순서를 적용하고, TW/TH/기타 국가는 기존 순서를 유지 |
| 예외 / 에러 | OA/OpenChat 측 영향이 크면 재조정 가능하다는 전제 하에 모니터링 필요 |
| XLT / Message | 없음 |
| 비고 / History | PRD의 `1-1 MINI order in the Search`를 phase1에서 구현 |

##### 상태표

| Entry | Result order | Tab order | Search by category |
| --- | --- | --- | --- |
| Home tab | `Friends > Chats > Messages > Stickers > MINI App > OA > OpenChat > Themes` | `All > Friends > Chats > Messages > MINI App > OpenChat > Stickers > Themes > OA` | `Stickers > MINI App > OA > OpenChat` |
| Chat tab | `Chats > Messages > Friends > Stickers > MINI App > OA > OpenChat > Themes` | `All > Chats > Messages > Friends > MINI App > OpenChat > Stickers > Themes > OA` | `Stickers > MINI App > OA > OpenChat` |

#### Spec 002. Service icon/label을 MINI App으로 전환

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Search by category / Result / Tab |
| 유저 액션 / 트리거 | 사용자가 search entry/result를 확인 |
| 기본 동작 | 기존 `Service` 아이콘/라벨을 `MINI App` 기준 아이콘/라벨로 교체 |
| 정책 | category에서는 JP용 query/라벨 `おすすめミニアプリ`, result에서는 `JP=ミニアプリ`, `EN/기타=MINI App` 사용 |
| 예외 / 에러 | JP 외 국가는 phase1에서 기존 icon/label 유지 |
| XLT / Message | label key branching 필요 |
| 비고 / History | 브랜드 인지 강화가 핵심 목적 |

#### Spec 003. MINI Recent Search 카드화

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Recent Search |
| 유저 액션 / 트리거 | 사용자가 MINI를 보고 recent search 영역을 다시 확인 |
| 기본 동작 | MINI recent search는 단순 keyword가 아니라 `thumbnail + verified MINI icon + MINI name` 형태로 표시하고, 탭 시 MINI URL로 바로 진입 |
| 정책 | recent search 최대 수는 전체 유형 합산 `20`, LINE Service는 기존처럼 keyword로만 노출 |
| 예외 / 에러 | 기기 변경 시 local DB 기반이라 이전 recent search는 새 기기로 동기화되지 않음 |
| XLT / Message | 없음 |
| 비고 / History | Home/Chat/Wallet(MINI) search 간 동일 local DB를 공유 |

### Feature 2. Search Result Phase1

#### 2.3 Scenario Scope

| 항목 | 내용 |
| --- | --- |
| 시나리오 / 기능 | Search Result에서 MINI 결과를 더 명확히 식별 |
| 목적 | 같은 검색 결과 안에서 MINI를 빠르게 구분하도록 함 |
| 관련 기능 | MINI icon in result / SLM 구조 제약 |
| 관련 경로 / 페이지 | Search Result / MINI tab result |
| 관련 플랫폼 / Surface | Universal Search result |
| 우선순위 | `P0` |

#### 2.4 Spec Index

| Path | Page / Surface | Spec No | 항목 | 비고 |
| --- | --- | --- | --- | --- |
| Search Result | Result card | `001` | 결과 카드에 MINI icon 추가 | verified only |
| Search Result | MINI tab result | `002` | phase1의 SLM 혼재 제약 | LINE Service 일부 포함 가능 |

#### Spec 001. Search Result에 MINI icon 표시

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Search result card |
| 유저 액션 / 트리거 | 사용자가 검색 결과 목록을 봄 |
| 기본 동작 | MINI 결과 카드에 `thumbnail + name + MINI icon`을 함께 표시 |
| 정책 | verified MINI만 지원하므로 phase1 icon도 verified icon만 사용 |
| 예외 / 에러 | app type 결과는 기존 download icon을 그대로 유지, LINE Service에는 MINI icon 비적용 |
| XLT / Message | server가 XLT message 기준으로 MINI 여부를 판정 |
| 비고 / History | unverified MINI icon은 phase2 이후 검토 |

#### Spec 002. Phase1의 SLM 제약

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | `MINI App` tab result |
| 유저 액션 / 트리거 | 사용자가 MINI tab에서 검색 결과 확인 |
| 기본 동작 | phase1은 SLM 구조를 그대로 쓰기 때문에 `MINI App` tab 안에도 일부 LINE Service가 섞일 수 있음 |
| 정책 | phase1은 `기존 MINI Data structure 유지 + SLM 사용`이 전제 |
| 예외 / 에러 | keyword에 따라 LINE Service가 결과에 섞일 수도 있고 안 섞일 수도 있음 |
| XLT / Message | 없음 |
| 비고 / History | PRD에서 phase2에 `MINI server 신규 API`로 전환해 이 제약을 해소하는 방향을 명시 |

### Feature 3. MINI-only Search Surfaces

#### 2.5 Scenario Scope

| 항목 | 내용 |
| --- | --- |
| 시나리오 / 기능 | MINI Home / Wallet tab처럼 MINI만 보여야 하는 검색 surface |
| 목적 | Universal Search 엔진을 재사용하되 결과는 MINI 전용으로 한정 |
| 관련 기능 | MINI Home search / Wallet tab MINI Search / recent search sync |
| 관련 경로 / 페이지 | MINI Home search / Wallet tab search |
| 관련 플랫폼 / Surface | Wallet tab / MINI Home |
| 우선순위 | `P0` |

#### 2.6 Spec Index

| Path | Page / Surface | Spec No | 항목 | 비고 |
| --- | --- | --- | --- | --- |
| Planned Surface | MINI Home | `001` | PRD 기준 MINI Home search 방향 | MINI-only |
| Delivered Surface | Wallet tab | `002` | Wallet tab MINI Search 실제 구현 | `15.18.0` |
| Recent Search Sync | Local DB | `003` | Home/Chat/Wallet 간 sync rule | MINI type만 표시 |

#### Spec 001. MINI Home search 방향

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | MINI Home search bar |
| 유저 액션 / 트리거 | 사용자가 MINI Home search bar에서 검색 |
| 기본 동작 | Universal Search를 사용하되, MINI Home 진입에서는 MINI data만 보여야 함 |
| 정책 | entry collection 비노출, recent search도 MINI type만 표시, result sub-tab도 비노출 |
| 예외 / 에러 | 없음 |
| XLT / Message | 없음 |
| 비고 / History | PRD의 `3-1 MINI search in MINI home` 항목 |

#### Spec 002. Wallet tab MINI Search 실제 구현

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Wallet tab search |
| 유저 액션 / 트리거 | 사용자가 Wallet tab에서 search 진입 |
| 기본 동작 | Universal Search UI를 사용하지만, result는 `MINI` data만 노출하고 sub-tab은 숨김 |
| 정책 | search entry/back/close는 Wallet page로 복귀, entry collection 비노출, recent search는 MINI type만 필터링 |
| 예외 / 에러 | 검색어가 길면 기존 search 규칙을 그대로 따름 |
| XLT / Message | 없음 |
| 비고 / History | `v15.18.0` Wallet integration으로 출시 |

#### Spec 003. Recent Search 동기화 규칙

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Local DB / recent search |
| 유저 액션 / 트리거 | Home/Chat 또는 Wallet/MINI search에서 history를 삭제하거나 auto save를 변경 |
| 기본 동작 | Home/Chat search는 모든 유형 recent search를 보여주고, Wallet/MINI search는 `MINI type`만 보여주지만 DB는 함께 공유 |
| 정책 | `MINI type`은 최대 20개 저장, auto save ON/OFF도 Home/Chat과 Wallet 쪽이 서로 동기화 |
| 예외 / 에러 | Wallet에서 delete all을 하면 MINI type만 삭제되고, Home/Chat의 일반 keyword/friend/message history는 유지 |
| XLT / Message | 없음 |
| 비고 / History | local DB 기반이라 cross-device sync는 없음 |

##### 상태표

| 구분 | Home/Chat search | Wallet/MINI search |
| --- | --- | --- |
| Display type | 모든 타입 recent search | MINI type만 |
| Max count | 전체 20 | MINI 20 |
| Delete one | 삭제 후 다른 타입 history가 다시 채워질 수 있음 | MINI history 수만 감소 |
| Delete all | 전체 recent search 삭제 | MINI type만 삭제 |
| Data source | local DB shared | same local DB shared |

### Feature 4. Roadmap / Constraint

#### 2.7 핵심 정리

| Spec No | 항목 | 요구사항 요약 |
| --- | --- | --- |
| `R-001` | Phase1 | 현재 SLM 구조를 유지한 채 `order / icon-label / recent search / MINI-only surface`를 먼저 구현 |
| `R-002` | Phase2 | `sorting`, `detailed MINI info`, `MINI server 신규 API`, `recommend logic`으로 확장 |
| `R-003` | Phase3 | recommend keyword / banner / discovery 강화를 통한 추가 탐색 유도 |
| `R-004` | Spec Out | OA 정보 노출, rolling search keyword는 phase 범위 밖으로 정리 |
| `R-005` | Remaining Task | darkmode MINI icon 적용은 별도 남은 과제로 관리 |

## 4. Descendant Index

| 분류 | 제목 | pageId | 역할 |
| --- | --- | --- | --- |
| Direct Spec | MINI PF - Universal search (Phase1) | `2462724657` | phase1 실제 스펙 |
| Direct Spec | MINI PF - Universal search Others | `2429051432` | 기타/비어 있는 보조 페이지 |
| Direct Spec | MINI PF - Universal search TODO | `2499287357` | backlog / TODO |
| Direct Spec | Product Requirement Document (PRD) - MINI PF Universal Search | `2418518201` | 전체 PRD / roadmap |
| Support | Universal search data - After release Phase1 | `3117881090` | 출시 후 데이터 |
| Support | Universal search data before Phase1 | `2616871100` | 출시 전 데이터 |
| Support | MINI PF - Universal search TS (Phase1) | `2702915228` | TS log |
| Support | Search from MINI Home - Native hierarchy check | `2551735358` | MINI Home 적용 검토 |
| Support | MINI PF Universal Search - Recommend service issue | `2314490723` | 추천 이슈 |
| Support | (Archived)MINI PF Universal Search - Feature list | `2314492428` | 초기 feature list |

## 5. Completed Project Notes

| Source Project | File | 기준 |
| --- | --- | --- |
| Universal Search MINI API Migration | [universal-search-mini-api-migration.md](universal-search-mini-api-migration.md) | done `RELEASE` 문서 backfill |
---

## 日本語訳

> 多国籍チームで参照しやすいように追加した日本語要約です。仕様判断では、上部の原文と最新の担当チーム確認を優先してください。

### 概要

Universal Search 2025 category の hub document です。Search Entry、Search Result、MINI-only Search Surfaces、Roadmap/Constraints を feature 単位で参照できます。

### 確認ポイント

- Search Entry では JP `v15.16.0+` で MINI の表示順を上げ、`Service` label/icon を `MINI App` に寄せます。
- Search Result では verified MINI に MINI icon を表示しますが、phase1 では SLM structure の制約により LINE Service が混在する可能性があります。
- MINI Home / Wallet tab search では Universal Search UI/engine を使いつつ result を MINI data のみに制限します。
- Recent Search は local DB を共有し、Home/Chat と Wallet/MINI で表示 type と delete all の対象が異なります。
- Roadmap では phase2 以降に MINI server new API、sorting、recommend logic の拡張を検討します。
