---
title: Universal Search (Phase 2)
owner: Jean.sjkim
last_updated: 2026-07-20
status: DESIGN
domain: PLATFORM
target: TBD
startDate: 2026-04-28
---


# Universal Search (Phase 2) Spec & Status

- Local alias: `Universal Search (Phase 2)`
- Year: `2026`
- PIC: `김소정`
- Document Category: `기획 사양 / 상태 추적 / 히스토리 기준 문서`
- Target Reader: `기획 / 개발 / QA / 검색 운영 / MINI PF Server / Universal Search`
- Primary Source: [MINI PF - Universal Search (Phase2)_MINI Search Enhancement](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4062650936) (`pageId=4062650936`, `v47`)
- Source Updated At: `2026-07-20 KST 확인 기준: primary wiki v47 유지 / 지난주 wrap-up 섹션 반영`
- 스킬 실행 일자: `260720`

## 스킬 실행 시 업데이트 1줄 요약

- `v47 기준 Phase 2는 MINI와 Universal Search를 분리하지 않고 공통 구조에서 진행하되, 이번 업데이트는 지난주 API 문서 수신 / kick-off 공유 / UTM follow-up을 주간 섹션에 반영`

## 한눈에 보기

| 항목 | 내용 |
| --- | --- |
| 기획서 상태 | `DESIGN` |
| 프로젝트 상태 | `DESIGN`, 디자인 가이드 준비 중 |
| 일정 메모 | `2026-07-31 디자인 초안 공유 목표`, `2026년 8월 둘째 주 디자인 가이드 전달 목표` |
| 관련 티켓 | `LINEPLAN-82463`, `MINIPF-103`, `CONSULTINGDD-339` |
| 핵심 변화 축 | `MINI API 전환`, `검색 결과 정렬 변경`, `메타데이터 표시`, `추천 MINI 검색 결과 API 변경`, `UTM은 MINI PF API 제공`, `Entry Page 추천 MINI / 신규 UTS Spec Out` |
| 현재 기억할 포인트 | `6/8에는 MINI와 Universal Search 분리 방향 검토`, `6/16 개발 회의 후 현재 구조를 유지하며 양쪽 검색에 같이 반영하는 방향으로 전환`, `7/15 Red 업데이트에서 MVP scope 축소` |

## 문서 목적

- Universal Search Phase 2의 최신 사양, 상태, 변경 배경을 한 문서에서 다시 확인하기 위한 기준 문서
- 위키 본문, History, 회의록, Slack 결정이 다르게 보일 때 어떤 기준을 우선할지 남기기 위한 문서

## 이 문서로 바로 답할 수 있는 질문

- Phase 2에서 실제로 남아 있는 사양과 제외된 사양이 무엇인지
- MINI와 Universal Search를 분리하려던 방향이 왜 공통 반영 방향으로 바뀌었는지
- 7/15 사양 변경의 배경과 후속 액션이 무엇인지
- API와 디자인에서 무엇이 준비되어야 하는지

## 적용 범위 / 비대상

| 구분 | 내용 |
| --- | --- |
| 적용 범위 | MINI 검색 결과 제공 구조를 `SLM` 중심에서 `MINI API` 기반으로 전환 |
| 적용 범위 | Universal Search와 MINI Tab 검색에 같은 검색 결과 구조와 메타데이터 표시 방향 적용 |
| 적용 범위 | 검색 결과 정렬을 최신순 중심에서 사용 유저 수 기반 정렬로 변경 |
| 적용 범위 | 추천 MINI 검색 결과를 SLM keyword 기반에서 MINI Tab Daily Top Trends ranking 기반으로 변경 |
| 적용 범위 | Category / Description / Text Badge를 검색 결과에 표시 |
| 적용 범위 | Universal Search / MINI Tab Search 유입 측정용 UTM을 MINI PF API에서 제공 |
| 비대상 | Search Query Highlighting |
| 비대상 | Category Sub-tab |
| 비대상 | MINI Tab Search Entry Page 내 추천 MINI App 최대 10개 표시 |
| 비대상 | Entry Page 추천 MINI App용 신규 Click / Impression UTS |
| 후속 범위 | Phase 3의 개인화 검색, 데이터 활용, 검색 구조 분리 재검토 |

## 상태 현황

- Primary wiki는 `v47` 기준으로 `Red0715 Updated` 이력과 `OA-LIFF inclusion` 명확화 이력이 추가된 상태
- Wiki Status는 `DESIGN`으로 관리
- `ongoing.md`의 active project status는 아직 `DEV`지만, project-specific primary wiki와 최신 요청 기준 이 문서에서는 `DESIGN`으로 관리
- 2026-07-14 회의에서 Universal Search 측은 API 인터페이스와 디자인 가이드가 나온 뒤 일정 검토가 가능하다고 답변
- API 문서는 2026-07-13 Slack 기준 구현 메모 위키가 공유된 상태이나, 정돈된 최종 API 문서로 보기는 어려운 상태
- 디자인은 2026-07-31 초안 공유, 특별 이슈가 없을 경우 2026년 8월 둘째 주 디자인 가이드 전달 목표

## 배경

- Phase 1 분석 결과, MINI를 더 앞에 보여주는 것만으로는 검색 성과를 크게 바꾸기 어려웠음
- 기존 Search / SLM 중심 구조에서는 MINI가 원하는 정렬, 추천, 메타데이터 표시를 유연하게 반영하기 어려웠음
- 2026-06-08 논의에서는 API 전환과 UI 변경을 분리하고, MINI Tab 검색 중심으로 먼저 개선하는 방향이 제안됐음
- 2026-06-16 개발 회의에서 현재 MINI Tab 검색이 Universal Search 모듈을 사용하고 있어 완전 분리는 개발·운영 비용이 크다는 점이 확인됐음
- 그 결과 Phase 2는 MINI와 Universal Search를 분리하지 않고, 현재 구조를 유지한 채 양쪽 검색 경험에 같이 반영하는 방향으로 전환됐음
- 2026-07-14 회의에서는 개발 책임 범위와 관리 리스크를 줄이기 위해 Entry Page 추천 MINI 표시와 그에 필요한 신규 UTS를 MVP에서 제외하기로 결정됐음

## 문제점

### 1. 기존 검색 결과 운영 구조의 한계

- SLM 중심 구조라 MINI 요구사항을 반영할 때 MINI PF와 Universal Search 양쪽 작업이 반복되는 상태
- 검색 결과 표시 정보, 추천 결과, 정렬 기준을 MINI가 직접 관리하기 어려운 구조
- SLM에 저장된 정보만으로는 Description / Category / Text Badge 같은 확장 정보 표시가 제한되는 상태

### 2. 검색 결과 선택 근거 부족

- 검색 결과에 MINI App의 성격을 빠르게 판단할 정보가 부족한 상태
- 유저가 어떤 MINI App을 먼저 눌러야 할지 판단하는 데 시간이 걸리는 구조
- 최신순 중심 정렬로 인해 실제로 많이 쓰는 MINI App이 하단에 위치할 수 있는 구조

### 3. 일정 확정 전 선행 조건 부족

- Universal Search 측 일정은 API 인터페이스와 디자인 가이드 확인 후 검토 가능한 상태
- API 공유 스레드 기준 구현 메모는 있으나 최종 스키마와 프로토콜 정리가 추가로 필요한 상태
- 디자인 가이드가 아직 나오지 않아 client 개발 공수 협의가 어려운 상태

## 목표

- Search / SLM 의존도를 줄이고 MINI API 기반 검색 구조로 전환
- 많이 쓰는 MINI App이 더 잘 보이도록 검색 결과 정렬 기준 변경
- Universal Search와 MINI Tab 검색 모두에서 Category / Description / Text Badge 표시
- 추천 MINI 검색 결과를 Daily Top Trends ranking 기반으로 바꿔 추천 결과 최신성과 운영성을 개선
- UTM을 MINI PF API에서 제공해 Universal Search와 MINI Tab 검색 유입을 구분 측정

## KPI / Expected Impact

| 지표 | 가설 / 목표 | 기준치 / 비고 |
| --- | --- | --- |
| `MINI Search Click UU` | MINI API 전환과 정렬 변경으로 검색을 통한 MINI 유입 확대 | `Search MINI inflow ratio + N%`, 목표치 `TBD` |
| `MINI 검색 결과 CTR` | 사용 유저 수 기반 정렬과 메타데이터 표시로 결과 클릭률 상승 | `CTR +5%` 초안, 추가 검증 필요 |
| `CSM 영역 추천 MINI CTR` | 고정 운영이 아닌 MINI Tab ranking 기반 추천으로 추천 영역 반응 증가 | `CTR +10%` 초안, 현재 scope에서는 Result Page 추천 검색 결과 중심 |
| `MINI App Session` | 검색 품질과 추천 탐색 개선으로 최종 MINI App session 증가 | `MINI App Session + N%`, 목표치 `TBD` |

### 현재 기획서상 데이터 근거

| 근거 | 현재 수치 / 상태 | 해석 |
| --- | --- | --- |
| Phase 1 결과 | MINI / Service CTR은 일부 상승했으나 전체 검색 개선은 제한적 | 단순 노출 순서 변경만으로는 부족 |
| 최근 MINI 검색어 클릭 | `Chat tab 일평균 1,950명`, `Home tab 일평균 982명` | 고정 추천만으로는 충분한 선택 행동을 만들기 어려움 |
| MINI 검색 결과 클릭 유저 | 일평균 `4,137명` | 결과 정보와 정렬 변경의 영향을 확인할 수 있는 규모 존재 |
| MINI 검색 결과 CTR | `Chat tab 10.8%`, `Home tab 7.9%` | 검색 결과 품질 개선의 기준 수치로 활용 가능 |
| MINI Tab Search 클릭 | `2026년 5월 누적 1.3M` | 검색 진입점 자체의 이용 규모가 큰 편 |
| Metadata Survey | 클릭 의향 `28.2% -> 60.4%`, `+32.2%p` | Description / Badge 등 정보가 선택 판단에 도움 |

## 사양

이 섹션은 primary wiki `Specification`의 `Scope`와 `Detail`을 Stage 2 상세 요구사항 관점으로 재정리한 기준이다. 원문에 번호가 있는 항목은 `Spec No`를 보존한다.

### Specification Scope

| Scope 축 | 원문 기준 | 현재 반영 / 확인 상태 |
| --- | --- | --- |
| Supported Region | `JP`, `TW/TH/Others` | `JP`는 MINI API 전환 대상, `Others`는 원문 기준 SLM 유지 |
| Supported Device | `Android SP`, `Android Secondary login`, `iOS SP`, `iPad Primary login`, `iPad Secondary login`, `DT` | 원문 Scope에 항목은 있으나 support 값은 비어 있음. QA / Client 검토 필요 |
| Supported Mode | `Dark mode`, `Landscape mode / Large Screen`, `Liquid Glass`, `Theme`, `Accessibility` | 원문 Scope에 항목은 있으나 support 값은 비어 있음. 디자인 가이드와 QA 기준 필요 |
| Supported MINI LIFF Service Type | `MINI App (3rd party) - Verified`, `MINI App (3rd party) - Unverified`, `Legacy MINI App`, `Family Service (1&2nd party)`, `Other 3rd Party LIFF`, `OA-LIFF` | `MINI App`, `Family Service`, `OA-LIFF` 포함 여부 확인 필요. v47에서 OA-LIFF inclusion 명확화 이력 존재 |
| Supported LIFF / non-LIFF | `LIFF`, `non-LIFF (IAB)` | 원문 Scope에 항목은 있으나 support 값은 비어 있음. 이동 URL / 실행 방식 확인 필요 |
| Supported Search Service | `MINI Tab Search Entry Page`, `MINI Tab Search Result Page`, `Universal Search Entry Page`, `Universal Search Result Page` | 현재 MVP는 Result Page 중심. Entry Page 추천 MINI는 Spec Out |
| Supported Search Collection | `All`, `MINI`, `Others` | 원문 Scope에 항목은 있으나 support 값은 비어 있음. MINI 결과 / 추천 MINI 결과 중심으로 확인 필요 |

### Spec Index

| Path | Page / Surface | Spec No | 항목 | 상태 |
| --- | --- | --- | --- | --- |
| Path 1 | MINI API / Search backend | `1-001` | MINI 검색 결과 제공 방식 변경 | In scope |
| Path 1 | MINI API / Search backend | `1-002` | MINI API DATA | In scope |
| Path 1 | Country / App version | `1-003` | Country & App Version | TBD / 개발 중 확인 |
| Path 2 | Result Page | `2-001` | 검색 결과 정렬 변경 | In scope |
| Path 3 | Result Page metadata | `3-001` | Category 표시 | In scope |
| Path 3 | Result Page metadata | `3-002` | Description 표시 | In scope |
| Path 3 | Result Page metadata | `3-003` | Text Badge 표시 | In scope |
| Path 4 | Result Page recommended MINI | `4-001` | 추천 MINI 선택 시 검색 결과 호출 API 변경 | In scope |
| Path 5 | Entry Page recommended MINI | `5-001` | 추천 MINI App 표시 | Spec Out |
| Path 5 | Entry Page recommended MINI | `5-002` | 추천 MINI 선택 시 이동 | Spec Out |
| Path 6 | UTM Parameter | `6-001` | Universal Search 유입 UTM | In scope |
| Path 6 | UTM Parameter | `6-002` | MINI Tab Search 유입 UTM | In scope |
| Path 7 | UTS | `7-001` | 추천 MINI App Click Event | Spec Out |
| Path 7 | UTS | `7-002` | 추천 MINI App Impression Event | Spec Out |

### Path 1. MINI API 전환

#### Spec 1-001. MINI 검색 결과 제공 방식 변경

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Universal Search / MINI Tab 검색 결과 제공 구조 |
| 유저 액션 / 트리거 | 유저가 Universal Search 또는 MINI Tab Search에서 MINI 관련 검색어 입력 |
| 기본 동작 | MINI 검색 결과 데이터를 기존 `SLM`이 아니라 `MINI API`에서 획득 |
| As-Is | `SLM`에서 MINI / Family Service 검색 결과 제공 |
| To-Be | `MINI API`에서 MINI / Family Service 검색 결과 제공 |
| 정책 | Family Service는 MINI API에 포함. 기존 SLM에서 지원하던 JP Family Service 검색 list는 API 전환 시 유지 여부 확인 필요 |
| 예외 / 에러 | 원문에 별도 명시 없음. API 실패 시 기존 Universal Search fallback 적용 범위 확인 필요 |
| 비고 / History | `Blue0622 Updated`: API와 UI를 분리하지 않고 Universal Search와 공통 적용하는 방향으로 재정리 |

##### 개발 확인 요청 사항

- 기존 SLM에서 지원하던 JP Family Service list를 MINI API에서 동일하게 반환해야 하는지 확인
- API 실패 시 SLM fallback을 적용하는지, 또는 Universal Search 기존 에러 사양을 따르는지 확인

#### Spec 1-002. MINI API DATA

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | MINI API response / Universal Search Client 표시 데이터 |
| 유저 액션 / 트리거 | 검색 결과 또는 추천 MINI 결과를 표시하기 위해 MINI API response 수신 |
| 기본 동작 | MINI API는 검색 결과 표시와 이동, 메타데이터 표시, 검색 대상 판정에 필요한 데이터를 제공 |
| 정책 | 아래 데이터는 원문상 “사양 측면에서 필요한 데이터 위주로 임의 명시한 내용”이며, 최종 API WIKI 정리본 확인 필요 |
| 예외 / 에러 | Metadata Migration이 완료되지 않은 MINI App은 `Description`, `Category`, `Text Badge` 값이 없을 수 있음 |
| 비고 / History | `Red0715 Updated`: 현재 MINI PF에서 개발 중인 MINI PF API 사양 정리본 추가 예정 |

| Data | 원문 기준 요구사항 |
| --- | --- |
| `Status` | SLM의 `searchable` 필드를 기준으로 검색 결과 표시 여부 판단. `(PUBLISHED)` |
| `MINI App Name` | Channel Name 정보로 표시. LINE 설정 언어에 따라 다국어 표시. 예: EN / JP 이름 분기 |
| `MINI App Icon` | Channel icon 정보로 표시. 값이 없는 경우 기본 default 값 적용 |
| `MINI App URL` | 특정 MINI App 선택 시 이동할 URL |
| `Search Country` | LINE 계정 국가 기준. 일본 계정 유저는 `search country = JP`인 검색 결과만 조회 가능. SLM `category > country` 정보로 마이그레이션 |
| `Search Keyword` | 유저 입력 검색어와 설정 검색어가 일치할 경우 검색 결과로 반환. SLM `Search keyword` 값으로 마이그레이션 |
| `Description` | MINI App 한 줄 소개. LIFF Admin 등록값 활용. Metadata Migration project와 연결 |
| `Category` | MINI App 카테고리. LIFF Admin 등록값 활용. Metadata Migration project와 연결 |
| `Text Badge` | MINI App을 설명하는 태그. LIFF Admin 등록값 활용. Metadata Migration project와 연결 |

##### 개발 확인 요청 사항

- `Status` 판정은 channel status가 아니라 SLM `searchable` 기준이라는 원문 Back-End Dev Comment를 API 사양에 명시할지 확인
- `Search Keyword` 마이그레이션 대상과 다국어/표기 흔들림 처리 범위 확인
- `Description`, `Category`, `Text Badge`의 null / empty response 표현 방식 확인

#### Spec 1-003. Country & App Version

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | API routing / rollout condition |
| 유저 액션 / 트리거 | 유저가 검색을 실행할 때 계정 국가와 client version 조건에 따라 검색 결과 API 결정 |
| 기본 동작 | 원문 기준 `JP`와 version 조건에 따라 `MINI API` 또는 `SLM`을 사용 |
| 정책 | `JP`는 target version 이상에서 MINI API, target version 미만은 SLM. `Others`는 all version에서 SLM |
| 예외 / 에러 | 실제 API 개발 과정에서 이슈가 있으면 client update version별로 기존 API와 MINI API를 분기 관리 |
| 비고 / History | 원문 target version은 Project Information에서 `TBD`. Spec 표에는 `JP >= 15.16.0 (TBD)`로 남아 있으나, 최신 target은 별도 확정 필요 |

| Country | App version | API |
| --- | --- | --- |
| `JP` | `>= target version` | `MINI API` |
| `JP` | `< target version` | `SLM` |
| `Others` | All version | `SLM` |

##### 개발 확인 요청 사항

- Project Information의 `Target Version = TBD`와 Spec 표의 과거 version 표기 간 최신 기준 정리 필요
- 하위 버전까지 일관 변경 가능한지 API 개발 중 issue 확인 후 확정 필요

### Path 2. Result Page: 검색 결과 정렬

#### Spec 2-001. 사용 유저가 많은 순으로 검색 결과 정렬 변경

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Universal Search Result Page / MINI Tab Search Result Page |
| 유저 액션 / 트리거 | 유저가 검색어 입력 후 MINI 검색 결과 목록 확인 |
| 기본 동작 | 검색 결과를 최신순이 아니라 사용 유저가 많은 MINI App 순으로 정렬 |
| As-Is | 최신순. SLM `serviceID` 증가 기준. Old -> New serviceID increased |
| To-Be | DAU + MAU가 높은 MINI App 순. 사용 유저 수가 많은 순 |
| 정책 | 1일 1회 데이터 업데이트. 정렬 공식 초안은 `(similarity score) + {(DAU) + (MAU / 30)} / (constant value)` |
| 예외 / 에러 | `constant value`, 배치 source, 갱신 실패 시 fallback은 원문에 미확정 |
| 비고 / History | 하위 검색 결과 CTR이 낮고, 검색 결과 ordering 자체가 CTR에 영향을 준다는 분석 근거 기반 |

##### 개발 확인 요청 사항

- `similarity score`, `DAU`, `MAU`, `constant value`의 계산 주체와 source table 확인
- 1일 1회 업데이트 실패 시 기존 ranking 유지인지, SLM order fallback인지 확인
- 동점 처리, 신규 MINI App의 DAU/MAU 부족 시 정렬 정책 확인

### Path 3. Result Page: 메타 데이터 정보 표시

신규 정보 표시 외 Paging, Error, 검색 결과 호출 등은 기존 Universal Search 사양을 준수한다.

#### Spec 3-001. Category

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Result Page 검색 결과 item |
| 유저 액션 / 트리거 | 유저가 검색 결과 목록에서 MINI App item 확인 |
| 기본 동작 | MINI API를 통해 획득한 `Category` 정보를 표시 |
| 정책 | XLT가 아닌 API에 내재된 정보를 사용 |
| 예외 / 에러 | MINI App별 Category 정보가 없는 경우 정보 미표시 |
| XLT / Message | XLT 미사용 |
| 비고 / History | Metadata Migration project와 연결 |

#### Spec 3-002. Description

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Result Page 검색 결과 item |
| 유저 액션 / 트리거 | 유저가 검색 결과 목록에서 MINI App item 확인 |
| 기본 동작 | API에서 제공되는 Description 정보를 표시 |
| 정책 | 최대 1줄 표시. 2줄 처리는 허용하지 않음 |
| 예외 / 에러 | MINI App별 Description 정보가 없는 경우 정보 미표시 |
| XLT / Message | XLT 미사용. API 제공값 표시 |
| 비고 / History | 말줄임 기준은 `N자 (TBD)` 초과 시 말줄임 처리 |

##### 개발 확인 요청 사항

- iOS / Android의 1줄 기준, 말줄임 기준 글자 수 또는 width 기준 확정 필요
- Description이 빈 문자열 / null일 때 미표시 처리 방식 확인

#### Spec 3-003. Text Badge

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Result Page 검색 결과 item |
| 유저 액션 / 트리거 | 유저가 검색 결과 목록에서 MINI App item 확인 |
| 기본 동작 | API에 제공되는 Text Badge 정보를 표시 |
| 정책 | API 내 MINI App당 최소 0개에서 최대 2개까지 보유 가능. 보유한 정보 수에 따라 0~2개 표시 |
| 예외 / 에러 | 데이터가 없는 경우 미표시 |
| XLT / Message | XLT 미사용. API 제공값 표시 |
| 비고 / History | 데이터 제공 순서는 Text Badge 등록순이며, MINI Tab 표시 순서를 준수 |

##### 개발 확인 요청 사항

- API 제공 순서와 등록순이 항상 동일한지 확인
- 2개 초과 데이터가 내려오는 경우 client가 잘라야 하는지, server가 최대 2개만 보장하는지 확인

### Path 4. 추천 MINI APP 검색 결과 변경: Result Page

#### Spec 4-001. 추천 MINI 선택 시 검색 결과 호출 API 변경

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Result Page / 추천 MINI APP 검색 결과 |
| 유저 액션 / 트리거 | 유저가 추천 MINI 영역을 선택 |
| 기본 동작 | 추천 MINI 선택 시 SLM이 아니라 MINI API를 호출해 추천 MINI 검색 결과를 표시 |
| As-Is | SLM에서 특정 검색어 `おすすめミニアプリ`로 설정한 경우 표시 |
| To-Be | MINI API에서 MINI Tab Admin 정보 기반 추천 결과 제공. `MINI Tab Daily Top Trends`의 Ranking 정보 only |
| 정책 | 추천 MINI App 정보는 총 50개 표시. 검색 결과 메타데이터 표시 사양은 Path 3과 동일하게 적용 |
| 예외 / 에러 | 호출 실패 시 Universal Search 기존 사양 준수 |
| 비고 / History | GreenDot 개발로 Client check 유지. Wallet Tab MINI Category Configuration Manual 참조 |

##### GreenDot 상태표

| 조건 | 결과 |
| --- | --- |
| 본 업데이트 완료 시 | GreenDot 최초 1회 ON |
| 추천 MINI 영역 선택 시 | GreenDot OFF |
| 추천 MINI 영역을 아직 선택하지 않은 경우 | GreenDot 계속 유지 |
| 그 외 조건 | OFF 조건 없음 |

##### 개발 확인 요청 사항

- 추천 MINI 50개 기준이 ranking category 기준인지, API response limit 기준인지 확인
- 추천 MINI 결과의 paging 여부와 50개 초과/미만 처리 확인
- GreenDot ON/OFF 상태 저장 위치와 reinstall / login 상태 변화 시 유지 정책 확인

### Path 5. 추천 MINI APP 정보 표시: Entry Page - MINI Tab으로부터의 검색 Only

`Red0715 Updated` 기준, Kick-Off MTG에서 Universal Search와 MINI PF 각각의 우려사항 확인 후 Spec Out으로 결정됐다.

#### Spec 5-001. 추천 MINI App 표시

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | MINI Tab Search Entry Page |
| 상태 | Spec Out |
| 이전 검토안 | MINI Tab의 Daily Top Trends에서의 Ranking 정보 제공. 1순위~10순위 한정 |
| Client 표시안 | MINI API를 통해 획득한 추천 MINI App 정보 최대 10개 표시 |
| 표시 요소 | Title, MINI App Icon, MINI App Name |
| 정책 | Icon이 없는 경우 기본 default 이미지 표시. App Name은 API 내재 정보 표시, 다국어 지원 포함. 최대 2줄 표시, 3줄 처리 불가 |
| XLT / Message | Title XLT: iOS `TBD`, Android `TBD` |
| 제외 배경 | Universal Search는 MINI PF API를 직접 저장/관리하는 구조에 운영 및 책임 범위 우려. MINI PF는 LIFF 기반이 아닌 타 프로덕트 코드 의존 구조에 유지보수 책임 우려 |

#### Spec 5-002. 추천 MINI 선택 시

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | MINI Tab Search Entry Page -> MINI App Browser |
| 상태 | Spec Out |
| 유저 액션 / 트리거 | 유저가 Entry Page 추천 MINI App 선택 |
| 기본 동작 | 해당 MINI App으로 이동 |
| 정책 | 해당 MINI App의 Browser에서 `닫기` 선택 시 기존 Entry Page로 이동 |
| 비고 / History | #5 전체가 MVP scope에서 제외 |

### Path 6. UTM Parameter

`Yellow0611 Updated` 기준, MINI PF Server와 협의한 결과 MINI API에서 UTM Parameter를 제공한다.

#### Spec 6-001. Universal Search 유입 UTM

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Universal Search -> MINI App / LIFF 이동 |
| 유저 액션 / 트리거 | 유저가 Universal Search 검색 결과에서 MINI App / LIFF로 진입 |
| 기본 동작 | MINI API가 Universal Search 유입 식별용 UTM Parameter 제공 |
| 정책 | `liff.utm_source=line`, `liff.utm_medium=universal_search`, `liff.utm_team=mini` |
| 목적 | Universal Search 기반 유입 규모 및 현황 확인 |
| 비고 / History | LIFF UTM Parameters 기준과 정합성 확인 필요 |

#### Spec 6-002. MINI Tab Search 유입 UTM

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | MINI Tab Search -> MINI App / LIFF 이동 |
| 유저 액션 / 트리거 | 유저가 MINI Tab 검색 결과에서 MINI App / LIFF로 진입 |
| 기본 동작 | MINI API가 MINI Tab Search 유입 식별용 UTM Parameter 제공 |
| 정책 | `liff.utm_source=line`, `liff.utm_medium=mini_tab_search`, `liff.utm_team=mini` |
| 목적 | MINI Tab 검색을 통한 유입 규모 및 현황 확인 |
| 비고 / History | LIFF UTM Parameters 기준과 정합성 확인 필요 |

### Path 7. UTS

`Red0715 Updated` 기준, #5 Entry Page 추천 MINI App 정보 표시가 제외되었으므로 추가 UTS 로그도 필요하지 않다.

#### Spec 7-001. 추천 MINI App Click Event

| 구분 | 내용 |
| --- | --- |
| 상태 | Spec Out |
| 이전 목적 | 추천 MINI App에 대한 유저 관심도 및 클릭 유도 효과 확인, 실제 서비스 유입 현황 확인, 노출 대비 클릭 전환율 확인 |
| Source | `TBD` |
| 제외 배경 | #5 솔루션 제외에 따라 신규 Click UTS 불필요 |

#### Spec 7-002. 추천 MINI App Impression Event

| 구분 | 내용 |
| --- | --- |
| 상태 | Spec Out |
| 이전 목적 | 추천 MINI App 노출 규모 및 사용자 도달 현황 확인, 탐색 대비 실제 서비스 진입 비율 확인 |
| Source | `TBD` |
| 제외 배경 | #5 솔루션 제외에 따라 신규 Impression UTS 불필요 |

## 영향 범위 / 의존성

| 영역 | 의존 내용 |
| --- | --- |
| MINI PF Server / LIFF Server | MINI API 제공, OpenSearch 질의, SLM data daily batch 동기화, UTM 제공 |
| Universal Search Server | 기존 검색 요청 구조와 MINI API 결과 연동 |
| Universal Search Client | 메타데이터 표시, 정렬 결과 표시, 추천 MINI 결과 표시, GreenDot 표시 |
| MINI Tab | Daily Top Trends ranking 정보와 검색 진입 / 결과 UX 영향 |
| Metadata Migration | Description / Category / Text Badge 데이터 품질과 커버리지 |
| Design | 2026-07-31 초안, 2026년 8월 둘째 주 guide 목표 |
| QA | Server / UI / QA assignee가 7/15 History 기준 추가된 상태 |
| PIA / DD | API, IU External Use, Solution review는 위키 기준 Done, 추가 데이터 활용은 후속 검토 |

## 현재 확인 포인트

| 영역 | 현재 확인된 내용 | 남은 확인 / 액션 | 근거 |
| --- | --- | --- | --- |
| API 문서 | 구현 메모 위키 공유 완료 | 최종 API schema / protocol 정리 필요 | [API 공유 Slack](https://group-workers-hub.slack.com/archives/C08P98ADE8Y/p1783989741850399) |
| 디자인 일정 | 2026-07-31 디자인 초안, 2026년 8월 둘째 주 guide 목표 | 디자인 guide 공유 후 client 공수 산정 필요 | [디자인 일정 Slack](https://group-workers-hub.slack.com/archives/C08DKSGGEES/p1784022782970799?thread_ts=1777423744.546399&cid=C08DKSGGEES) |
| 하위 버전 대응 | 일괄 변경 가능성이 있으나 미확정 | API 개발 중 issue 확인 후 version 분기 여부 결정 | [2026-07-14 회의록](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4390089637) |
| 정렬 계산식 | `DAU + MAU / 30` 반영 초안 | `constant value`, 배치 source, 갱신 주기 확정 필요 | Primary wiki `Specification` |
| Description / Text Badge | API 값이 있으면 표시, 없으면 미표시 | 말줄임 기준과 디자인 상세 확정 필요 | Primary wiki `Result Page: 메타 데이터 정보 표시` |
| GreenDot | 업데이트 완료 후 최초 1회 ON 초안 | 기존 Universal Search green dot 규칙과 충돌 여부 확인 필요 | Primary wiki `추천 MINI APP 검색 결과 변경` |
| Release Checklist | 아직 미기재 | 배포 전 checklist 작성 필요 | Primary wiki `Project Information` |

## 지원 범위 / 롤아웃 조건

이번 Phase 2의 지원 범위는 `JP`, `MINI 검색 결과`, `MINI API로 반환되는 MINI App / Family Service`를 중심으로 본다.
Entry Page에 신규 추천 MINI UI를 추가하는 안은 제외됐지만, 기존 추천 MINI 진입 후 Result Page를 구성하는 API 변경은 유지한다.

### Supported Region

| Region | Support | 현재 기준 | 확인 필요 |
| --- | --- | --- | --- |
| JP | Supported | target version 이상에서 MINI API 기반 검색 결과 전환 대상 | target version 최종 확정 |
| TW / TH / Others | Not supported in MVP | 기존 SLM 기반 검색 결과 유지 | 후속 rollout 여부 |

### Supported App Version

| App Version | API | 현재 기준 | 확인 필요 |
| --- | --- | --- | --- |
| JP `>= target version` | MINI API | target version 이상에서 MINI API 적용 후보 | API 개발 중 client 영향 확인 후 확정 |
| JP `< target version` | SLM 또는 분기 후보 | 현재 구조상 일괄 변경 가능성이 있으나 확정 전 | 이슈 발생 시 version별 API 분기 여부 |
| Others / all version | SLM | MVP에서는 기존 검색 구조 유지 | 글로벌 확장 여부 |

### Supported Search Service

| Search Service | Support | 반영 범위 | 비고 |
| --- | --- | --- | --- |
| Universal Search Entry Page | Partial | 기존 Entry 구조 유지, 추천 MINI 선택 후 Result Page 호출 source 변경 | 신규 추천 MINI App UI 추가는 비대상 |
| Universal Search Result Page | Supported | MINI API 결과, 정렬, Category / Description / Text Badge 표시 적용 | MINI 결과 영역 기준 |
| MINI Tab Search Entry Page | Partial | 기존 Entry 구조 유지 | 추천 MINI App 최대 10개 신규 노출은 Spec Out |
| MINI Tab Search Result Page | Supported | Universal Search Result Page와 같은 MINI 결과 구조 적용 | MINI Tab 검색 결과 기준 |

### Supported Search Collection

| Search Collection | Support | 반영 범위 | 비고 |
| --- | --- | --- | --- |
| All | Partial | All 결과 안의 MINI 결과에 MINI API 결과와 메타데이터 표시 적용 | MINI 외 결과는 기존 Universal Search 사양 유지 |
| MINI | Supported | MINI 검색 결과에 MINI API, 정렬, 메타데이터 표시 적용 | 핵심 적용 collection |
| Recommended MINI result | Supported | MINI Tab Daily Top Trends ranking 기반 추천 MINI 50개 결과 표시 | 기존 SLM keyword 기반 추천 결과 대체 |
| Others | Not changed | 기존 Universal Search 결과 유지 | 이번 MVP 변경 대상 아님 |

### Supported MINI LIFF Service Type

| Service Type | Support | 현재 기준 | 확인 필요 |
| --- | --- | --- | --- |
| MINI App (3rd party) - Verified | Supported | MINI API 검색 결과 대상 | API schema 최종 확인 |
| MINI App (3rd party) - Unverified | Supported | MINI API 검색 결과 대상 | SLM `searchable` migration 기준 확인 |
| Legacy MINI App | Supported | 기존 SLM 검색 대상 유지 및 migration 대상 | Legacy 데이터 매핑 확인 |
| Family Service (1st / 2nd party) | Supported | 기존 Universal Search Service tab에 포함된 family service를 유지하기 위해 SLM data를 LIFF server DB로 daily batch 동기화 | family service list와 표시 정책 확인 |
| OA-LIFF | Conditional / 확인 필요 | Family Service 또는 SLM searchable migration 범위에 포함되는 경우에만 지원 후보 | 단독 OA-LIFF를 MINI 검색 대상으로 볼지 별도 확인 필요 |
| Other 3rd Party LIFF | Not supported | MINI App / Family Service 범위 밖의 일반 LIFF는 MVP 대상 아님 | 후속 확장 여부 |
| non-LIFF (IAB) | Not supported | LIFF 기반 검색 결과 전환 범위 밖 | 후속 확장 여부 |

### Metadata / Excluded Scope

| 항목 | 현재 기준 |
| --- | --- |
| Metadata 표시 | API에 값이 있는 `Category`, `Description`, `Text Badge`만 표시 |
| Metadata 미보유 앱 | 값이 없는 항목은 빈 영역 없이 미표시 |
| Entry Page 추천 MINI | 이번 MVP 비대상 |
| 신규 UTS | 이번 MVP 비대상 |

## 현재 기준으로 알아둬야 할 미확정 사항

| 우선순위 | 미확정 항목 | 왜 중요한지 | 필요한 결정 / 확인 |
| --- | --- | --- | --- |
| P0 | target version | Universal Search는 target 확정 후 변경 기준이 높은 편이라 선확정 리스크 존재 | API / 디자인 준비 후 최종 확정 |
| P0 | API schema / protocol | client와 server 공수 산정의 선행 조건 | MINI PF Server / Universal Search Server 인터페이스 확정 |
| P0 | 디자인 guide | client 개발 검토와 target version 협의의 선행 조건 | 2026-07-31 초안, 2026년 8월 둘째 주 guide 일정 추적 |
| P0 | Supported Service Type | OA-LIFF / Family Service / Legacy MINI App 포함 기준이 검색 결과와 QA 범위에 직접 영향 | service type별 검색 대상 여부 최종 확인 |
| P1 | Supported Search Service / Collection | Entry Page 비대상과 Result Page 적용 범위를 구분하지 않으면 개발 범위가 흔들릴 수 있음 | Search Service / Collection별 적용 범위 개발팀 확인 |
| P1 | 하위 버전 일원화 | 기존 API와 신규 API 분기 관리 여부에 영향 | 개발 중 이슈 확인 후 확정 |
| P1 | 정렬 계산식 상세 | 검색 결과 순서와 데이터 freshness에 영향 | constant value / 배치 source / 갱신 주기 확정 |
| P1 | 말줄임 / XLT | iOS / Android 표시 품질과 QA 항목에 영향 | 디자인 guide와 client 기준 확정 |
| P1 | GreenDot 상세 | 기존 Search UI 알림 규칙과 충돌 가능성 존재 | 노출 조건, OFF 조건, QA 기준 확정 |

## 의사결정 히스토리

| 일자 | 근거 | 의사결정 / 사양 반영 | 히스토리 메모 |
| --- | --- | --- | --- |
| 2026-06-08 | [MINI x Universal Search (Phase 2) Sync Up Meeting Note](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4275667236) | API 전환과 UI 변경을 분리하고, MINI Tab 검색 중심으로 먼저 검토하는 방향 제안 | 검색 데이터/PII 제약과 Universal Search UI 영향 범위를 줄이려는 의도 |
| 2026-06-12 | [Slack: 초기 분리 방향 보조 논의](https://group-workers-hub.slack.com/archives/C08P98ADE8Y/p1781248760653239?thread_ts=1779770757.653439&cid=C08P98ADE8Y) | MINI 검색 데이터와 Universal Search 데이터 활용 제약을 분리 관점에서 정리 | 후속 6/16 개발 회의에서 실제 구조 기준으로 재검토 |
| 2026-06-16 | [2026-06-16 MINI PF Detailed Discussion meeting](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4265510031) | 현재 구조를 유지하고 Universal Search와 MINI Tab 검색에 같이 반영하는 방향으로 전환 | 완전 분리는 Universal Search를 하나 더 만드는 수준의 큰 작업이라는 개발 의견 반영 |
| 2026-06-22 | [Slack: Search Phase 2 Proposal thread](https://group-workers-hub.slack.com/archives/C08P98ADE8Y/p1782107244742379?thread_ts=1782107057.023599&cid=C08P98ADE8Y) | Phase 2 방향을 `현재 MINI x Universal Search 관계 유지`, `양쪽 검색 경험 동시 개선`으로 재공유 | 하이라이팅과 Category Sub-tab 제외, 메타데이터/추천 결과 API/정렬 개선 유지 |
| 2026-07-14 | [2026-07-14 MINI PF Detailed Discussion meeting](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4390089637) | Entry Page 추천 MINI 표시를 MVP에서 제외하고 1~4번 솔루션 중심 진행 | Universal Search와 MINI PF 양쪽의 책임 경계와 유지보수 우려 반영 |
| 2026-07-15 | Primary wiki `Red0715 Updated` | Solution #5 Spec Out, Solution #7 신규 UTS도 함께 Spec Out | 7/14 회의 결과를 wiki History와 본문에 반영 |
| 2026-07-13 | [Slack: API 문서 공유 thread](https://group-workers-hub.slack.com/archives/C08P98ADE8Y/p1783989741850399) | MINI API 관련 구현 메모 위키 공유 | 정돈된 API 문서가 아니라 구현 검토 메모이므로 schema 확정 필요 |
| 2026-07-14 | [Slack: 디자인 일정 확인 thread](https://group-workers-hub.slack.com/archives/C08DKSGGEES/p1784022782970799?thread_ts=1777423744.546399&cid=C08DKSGGEES) | 2026-07-31 디자인 초안 공유, 2026년 8월 둘째 주 guide 전달 목표 확인 | 디자인 guide 일정 기반으로 개발 일정 협의 예정 |

## 사양변경사항

### 위키에 명시된 변경 이력

| 일자 | 내용 | 비고 |
| --- | --- | --- |
| 2026-04-29 | 위키 생성 | 초기 생성 |
| 2026-06-02 | 누락 사양 업데이트 | `UTS`, `API Response` 추가 |
| 2026-06-05 | kick-off 논의 포인트 반영 | `0605 Updated` |
| 2026-06-11 | Search PM 논의 기반으로 Phase 2를 API update와 UI update로 분리 | 현재는 과거 이력 |
| 2026-06-22 | 6/16 개발 회의 이후 Universal Search와 MINI Tab 검색을 같이 적용하는 방향으로 재정리 | `Blue0622 Updated` |
| 2026-07-15 | 7/14 kick-off 결과를 반영해 사양 변경 | `Red0715 Updated` |

### 2026-07-15 변경 상세

| 변경 항목 | 최신 반영 |
| --- | --- |
| Mockup #4 / 추천 MINI 검색 결과 | 유저 리서치 결과 반영, client-side 신규 구현 불필요로 정리 |
| Solution #5 | MINI Tab Search Entry Page 추천 MINI 표시 Spec Out |
| Solution #7 | Solution #5 제외에 따라 신규 UTS도 Spec Out |
| 담당자 | Server, UI, QA assignee 추가 |
| 하위 버전 | 일괄 변경 가능성은 있으나 API 개발 중 이슈 확인 후 확정 |

## 다음 액션

| 우선순위 | Action | 확인 대상 | 근거 |
| --- | --- | --- | --- |
| P0 | MINI API schema / protocol 정리본 확보 | MINI PF Server / Universal Search Server | API 공유 Slack |
| P0 | 2026-07-31 디자인 초안 수신 후 client 개발 검토 요청 | UI / Universal Search Client | 디자인 일정 Slack |
| P1 | UTM Parameter 범위 정리 후 Universal Search 측 후속 필요 여부 회신 | PM / Bokyung / Universal Search | 2026-07-16 wrap-up |
| P1 | 하위 버전 일괄 적용 가능 여부 확인 | Universal Search Client / Server | 7/14 회의록 |
| P1 | GreenDot, 말줄임, XLT 상세 확정 | UI / Client | Primary wiki |
| P1 | Release Checklist 작성 | PM / QA | Primary wiki |

## Source of Truth / Sync Basis

| Source | Current Basis | When It Wins | Last Checked |
| --- | --- | --- | --- |
| Primary Wiki | [pageId=4062650936](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4062650936), `v47` | 최신 사양 본문과 History 기준 | 2026-07-20 |
| Meeting Notes | 2026-06-08, 2026-06-16, 2026-07-14 회의록 | 방향 변경 배경과 회의 결정 기준 | 2026-07-16 |
| Slack | API 공유, 디자인 일정, Search proposal thread | 위키에 아직 반영되지 않은 schedule / owner / follow-up 기준 | 2026-07-16 |
| Jira | [LINEPLAN-82463](https://jira.workers-hub.com/browse/LINEPLAN-82463), [MINIPF-103](https://jira.workers-hub.com/browse/MINIPF-103), [CONSULTINGDD-339](https://jira.workers-hub.com/browse/CONSULTINGDD-339) | 티켓 상태, 담당, review tracking 기준 | 2026-07-16 |
| Roadmap / ongoing | [ongoing.md](/Users/user/aiwork/md/me/ongoing.md) | active project list와 보조 상태 기준 | 2026-07-20 |
| 충돌 처리 원칙 | Primary wiki v47과 7/14 회의록 우선 | 과거 6/8 분리안, 기존 Entry Page 추천 MINI TBD 메모, 과거 UTS 검토 메모와 충돌할 때 | 현재 적용 중 |

## Related Documents

| Type | Document | Role | Latest Basis |
| --- | --- | --- | --- |
| Project Wiki | [MINI PF - Universal Search (Phase2)_MINI Search Enhancement](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4062650936) | 기획 / 사양 기준 | `v47` |
| Meeting Note | [2026-07-14 MINI PF Detailed Discussion meeting](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4390089637) | 7/15 사양 변경 배경 | `v8` |
| Meeting Note | [2026-06-16 MINI PF Detailed Discussion meeting](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4265510031) | MINI와 Universal Search 공통 반영 결정 근거 | `v14` |
| Meeting Note | [MINI x Universal Search (Phase 2)_Sync Up Meeting Note_260608](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4275667236) | API / UI 분리 검토의 과거 방향 근거 | `v7` |
| API Memo | [LIFF-890: Setup MINI search](https://wiki.workers-hub.com/pages/viewpage.action?pageId=2824579408) | MINI search backend 구현 메모 | `v17` |
| API Memo | [LIFF-890: SLM -> MINI API migration](https://wiki.workers-hub.com/pages/viewpage.action?pageId=3634728985) | SLM data sync와 migration 구현 메모 | `v17` |
| Analysis Wiki | [Universal Search Phase1 analysis](https://wiki.workers-hub.com/display/DataI/%5B2025-12%5D%5BApp+Update%5D+MINI+%7C+Universal+Search+Phase1) | Phase 1 분석 근거 | Primary wiki link 기준 |
| Local Policy | [Universal Search Roadmap and Constraints](/Users/user/mini-pm-docs/팀공통/projects/policy/mini-universal-search/04-roadmap-and-constraints.md) | 과거 roadmap / 구조 제약 보조 근거 | 2026-06-17 |
| Local Done | [Universal Search MINI API Migration](/Users/user/mini-pm-docs/팀공통/projects/done/universal-search-mini-api-migration.md) | Phase 2 전 API migration 완료 이력 | DONE 문서 기준 |
| Jira | [LINEPLAN-82463](https://jira.workers-hub.com/browse/LINEPLAN-82463) | plan ticket / 전체 추적 | 확인 필요 |
| Jira | [MINIPF-103](https://jira.workers-hub.com/browse/MINIPF-103) | MINI PF 개발 추적 | 확인 필요 |
| Jira | [CONSULTINGDD-339](https://jira.workers-hub.com/browse/CONSULTINGDD-339) | Solution review 기록 | Wiki 기준 Done |
| Figma / Design | 확인 필요 | 최신 화면 / 디자인 guide 기준 | 2026-07-31 초안 예정 |

## Communication Channels

| Thread | Topic | 핵심 요약 | 현재 결론 / 반영 위치 |
| --- | --- | --- | --- |
| [Slack: 초기 분리 방향 보조 논의](https://group-workers-hub.slack.com/archives/C08P98ADE8Y/p1781248760653239?thread_ts=1779770757.653439&cid=C08P98ADE8Y) | MINI와 Universal Search 분리 검토 | 데이터 활용 제약과 Universal Search 구조 분리 가능성을 정리한 thread | 6/16 회의 이후 공통 구조 유지 방향으로 업데이트, `의사결정 히스토리` |
| [Slack: Search Phase 2 Proposal thread](https://group-workers-hub.slack.com/archives/C08P98ADE8Y/p1782107244742379?thread_ts=1782107057.023599&cid=C08P98ADE8Y) | 6/16 회의 후 방향 재공유 | 현재 MINI x Universal Search 관계를 유지하고 양쪽 검색 경험을 함께 개선하는 방향 공유 | 하이라이팅 / Category Sub-tab 제외, 메타데이터 / 추천 결과 API / 정렬 개선 유지 |
| [Slack: API 문서 공유 thread](https://group-workers-hub.slack.com/archives/C08P98ADE8Y/p1783989741850399) | MINI API 자료 공유 | 구현 메모 위키와 SLM -> MINI API migration 위키 공유 | 최종 API schema 정리 필요, `현재 확인 포인트` |
| [Slack: 디자인 일정 확인 thread](https://group-workers-hub.slack.com/archives/C08DKSGGEES/p1784022782970799?thread_ts=1777423744.546399&cid=C08DKSGGEES) | 디자인 guide 일정 | 2026-07-31 디자인 초안 공유, 2026년 8월 둘째 주 guide 전달 가능성 확인 | 개발 일정 협의 선행 조건, `상태 현황`, `다음 액션` |

## 지난주 수행 업무 / 이번주 해야 할 일

- 기준 주간: `2026-07-13 ~ 2026-07-17`
- 업데이트 시각: `2026-07-20 09:04 KST`

### 지난주 수행 업무
- `2026-07-14`: Phase 2 참고용 `MINI API` 관련 문서 위치 확인
- `2026-07-15`: `LIFF-890: Setup MINI search`, `SLM -> MINI API migration` 문서 수신
- `2026-07-16`: kick-off 반영본을 Search / QA / 디자인 / 서버 담당자에게 공유
- `2026-07-16`: 디자인 초안 7월 말, 디자인 가이드 8월 둘째 주 목표와 server sync-up 흐름 정리

### 이번주 해야 할 일
- 공유받은 MINI API 문서와 Phase 2 요구사항 연결 확인
- UTM Parameter 범위를 Bokyung님과 정리 후 Universal Search 측 후속 필요 여부 회신
- API spec 수신 후 server 일정과 target version 산정

### 주간 근거 파일
- [daily-wrap-up-2026-07-14-1800-kst_wrap_up.md](/Users/user/aiwork/md/daily/26-07-14/daily-wrap-up-2026-07-14-1800-kst_wrap_up.md)
- [daily-wrap-up-2026-07-15-1006-kst_wrap_up.md](/Users/user/aiwork/md/daily/26-07-15/daily-wrap-up-2026-07-15-1006-kst_wrap_up.md)
- [daily-wrap-up-2026-07-16-1826-kst_wrap_up.md](/Users/user/aiwork/md/daily/26-07-16/daily-wrap-up-2026-07-16-1826-kst_wrap_up.md)

## 메모

- 이 문서는 Search 위키 원문을 그대로 복사하는 문서가 아니라, 다음에 상태와 사양 변경 이유를 빠르게 다시 보기 위한 로컬 기준 문서
- 2026-06-08의 API / UI 분리안은 과거 의사결정 이력으로 보관하고, 현재 실행 기준은 2026-06-16 회의와 2026-07-15 wiki update 기준
- Entry Page 추천 MINI와 신규 UTS는 과거 `TBD`가 아니라 현재 `Spec Out` 기준
- 원문에 없는 API schema, 디자인 상세값은 추정하지 않고 `TBD` 또는 `확인 필요`로 유지
