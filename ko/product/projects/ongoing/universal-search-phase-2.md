---
title: Universal Search (Phase 2)
owner: Jean.sjkim
last_updated: 2026-07-16
status: DESIGN
domain: PLATFORM
target: 26.19.0 (TBD)
startDate: 2026-04-28
---

# Universal Search (Phase 2) Spec & Status

- Local alias: `Universal Search (Phase 2)`
- Year: `2026`
- PIC: `김소정`
- Document Category: `기획 사양 / 상태 추적 / 히스토리 기준 문서`
- Target Reader: `기획 / 개발 / QA / 검색 운영 / MINI PF Server / Universal Search`
- Primary Source: [MINI PF - Universal Search (Phase2)_MINI Search Enhancement](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4062650936) (`pageId=4062650936`, `v46`)
- Source Updated At: `2026-07-16 KST 확인 기준: primary wiki v46 / 7월 회의·Slack 근거 반영`
- 스킬 실행 일자: `260716`

## 스킬 실행 시 업데이트 1줄 요약

- `v46 기준 Phase 2는 MINI와 Universal Search를 분리하지 않고 공통 구조에서 진행하되, 7/15 변경으로 Entry Page 추천 MINI 표시와 신규 UTS는 Spec Out, target version은 26.19.0 후보이나 아직 TBD 상태`

## 한눈에 보기

| 항목 | 내용 |
| --- | --- |
| 기획서 상태 | `DESIGN` |
| 프로젝트 상태 | `DESIGN`, 디자인 가이드 준비 중 |
| 타겟 버전 | `26.19.0 (TBD)` |
| 타겟 일정 메모 | `2026-07-31 디자인 초안 공유 목표`, `2026년 8월 둘째 주 디자인 가이드 전달 목표`, 개발 target version은 `26.19.0` 후보로 협의 |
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
- `26.19.0` target 확정 전에 API와 디자인에서 무엇이 준비되어야 하는지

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

- Primary wiki는 `v46` 기준으로 `Red0715 Updated` 이력이 추가된 상태
- Wiki Status는 `DESIGN`으로 관리
- `ongoing.md`의 active project status는 아직 `DEV`지만, project-specific primary wiki와 최신 요청 기준 이 문서에서는 `DESIGN`으로 관리
- target version은 `26.19.0 (TBD)` 상태
- 2026-07-14 회의에서 `17.x` 또는 `18.0` 가능성을 문의했으나, Universal Search 측은 API 인터페이스와 디자인 가이드가 나온 뒤 일정 검토가 가능하다고 답변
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

- Universal Search 측 target version은 API 인터페이스와 디자인 가이드 확인 후 검토 가능한 상태
- API 공유 스레드 기준 구현 메모는 있으나 최종 스키마와 프로토콜 정리가 추가로 필요한 상태
- 디자인 가이드가 아직 나오지 않아 client 개발 공수와 target version 협의가 어려운 상태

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

### 1. MINI API 기반 검색 구조 전환

| 항목 | As-Is | To-Be |
| --- | --- | --- |
| 검색 결과 소스 | `SLM` | `MINI API` |
| backend 구조 | SLM 데이터 기반 검색 결과 제공 | LIFF / MINI PF Server가 Universal Search 요청을 받아 OpenSearch 기반 검색 결과 반환 |
| 검색 대상 | MINI App과 일부 Family Service | MINI App과 Family Service 유지 |
| 데이터 동기화 | SLM 기준 관리 | SLM data를 LIFF server DB로 daily batch 동기화하고 MINI data와 함께 사용 |
| SLM 구현 | Universal Search용 search engine 유지 | SLM은 Universal Search용 search engine 유지 부담 축소 |

#### MINI API에서 필요한 데이터

- `Status`: SLM의 `searchable` 기준으로 검색 결과 노출 여부 판단
- `MINI App Name`: Channel Name 기반 다국어 표시
- `MINI App Icon`: Channel Icon 사용, 값이 없으면 default 이미지 사용
- `MINI App URL`: MINI App 선택 시 이동할 URL
- `Search Country`: LINE 계정 국가 기준
- `Search Keyword`: SLM search keyword 값 마이그레이션
- `Description`: LIFF Admin 등록값 활용, Metadata Migration project와 연결
- `Category`: LIFF Admin 등록값 활용, Metadata Migration project와 연결
- `Text Badge`: LIFF Admin 등록값 활용, Metadata Migration project와 연결

#### 하위 버전 대응

| 항목 | 현재 기준 |
| --- | --- |
| 기본 인식 | 현재 구조에서는 하위 버전까지 일관 변경하는 데 큰 문제는 없어 보이는 상태 |
| 확정 조건 | 실제 API 스키마와 개발 과정에서 client 영향 확인 필요 |
| 이슈 발생 시 | client update version별로 기존 API와 MINI API를 분기 관리 |
| 현재 결론 | target version과 하위 버전 일원화 여부 모두 `TBD` |

### 2. 검색 결과 정렬 변경

| 항목 | As-Is | To-Be |
| --- | --- | --- |
| 정렬 기준 | 최신순, SLM serviceID 증가 순 | 사용 유저 수가 많은 MINI App 순 |
| 계산 방식 | 확인 필요 | `(similarity score) + {(DAU) + (MAU / 30)} / (constant value)` |
| 데이터 갱신 | 확인 필요 | 1일 1회 업데이트 초안 |
| 표시 기준 | Universal Search 서버 결과 순서 표시 | MINI API에서 반환한 순서대로 표시 |

### 3. Result Page 메타데이터 표시

| 항목 | Server | Client 표시 |
| --- | --- | --- |
| `Category` | 보유 데이터 전달 | API 값이 있으면 표시, 없으면 미표시 |
| `Description` | 보유 데이터 전달 | API 값이 있으면 1줄 표시, 없으면 미표시 |
| `Text Badge` | MINI App당 0~2개 전달 | API 제공 순서대로 0~2개 표시 |

#### 표시 규칙

- Category는 XLT가 아니라 API에 포함된 값을 사용
- Description 말줄임 기준은 `TBD`
- Description은 최대 1줄 표시
- Text Badge 순서는 API 제공 순서 준수
- Metadata Migration이 완료되지 않은 MINI App은 일부 값이 없을 수 있음
- 값이 없는 항목은 빈 영역을 만들지 않고 미표시

### 4. 추천 MINI 검색 결과 변경: Result Page

| 항목 | As-Is | To-Be |
| --- | --- | --- |
| 추천 결과 소스 | SLM에 특정 검색어 `おすすめミニアプリ`를 설정해 결과 제공 | MINI API에서 MINI Tab Daily Top Trends의 Ranking 정보 제공 |
| 표시 개수 | SLM 결과 기준 | Ranking category 기준 총 50개 표시 |
| client 작업 | 검색어 기반 기존 결과 표시 | 큰 신규 UI 작업 없이 API 결과 표시 중심으로 정리 |
| 호출 성공 시 | 기존 SLM 결과 표시 | 추천 MINI 검색 결과 데이터 표시 |
| 호출 실패 시 | Universal Search 기존 사양 | Universal Search 기존 사양 준수 |
| GreenDot | 없음 또는 기존 기준 | 업데이트 완료 시 최초 1회 ON, 추천 MINI 영역 선택 시 OFF |

### 5. UTM Parameter

| 파라미터 | 값 | 용도 | 제공 주체 |
| --- | --- | --- | --- |
| `liff.utm_source` | `line` | LINE 유입 source 식별 | MINI PF API |
| `liff.utm_medium` | `universal_search` | Universal Search에서 MINI App / LIFF로 진입한 유입 경로 측정 | MINI PF API |
| `liff.utm_medium` | `mini_tab_search` | MINI Tab 검색에서 MINI App / LIFF로 진입한 유입 경로 측정 | MINI PF API |
| `liff.utm_team` | `mini` | MINI team 유입 식별 | MINI PF API |

### 6. Spec Out: Entry Page 추천 MINI App 표시

| 항목 | 이전 검토안 | 최신 기준 |
| --- | --- | --- |
| 기능 | MINI Tab Search Entry Page에 추천 MINI App 최대 10개 표시 | 이번 MVP scope에서 제외 |
| 제외 배경 | Universal Search 화면에서 MINI API 기반 추천 UI를 직접 관리해야 하는 구조 | Universal Search와 MINI PF 양쪽 모두 운영·책임 경계 우려 존재 |
| Universal Search 우려 | MINI PF API를 Universal Search에서 직접 저장·관리하는 구조 부담 | Search module 책임 범위를 넘길 가능성 |
| MINI PF 우려 | LIFF 기반이 아닌 타 프로덕트 코드에 의존하는 개발 구조 | MINI PF 유지보수 책임이 불명확해질 가능성 |
| 후속 처리 | Phase 3 또는 별도 구조 검토 후보 | MVP에서는 1~4번 솔루션 중심 진행 |

### 7. Spec Out: 신규 UTS

| 항목 | 이전 검토안 | 최신 기준 |
| --- | --- | --- |
| 추천 MINI App Click Event | Entry Page 추천 MINI 노출 클릭 측정 | Entry Page 기능 제외로 신규 UTS 불필요 |
| 추천 MINI App Impression Event | Entry Page 추천 MINI 노출 규모 측정 | Entry Page 기능 제외로 신규 UTS 불필요 |
| 제외 배경 | #5 Entry Page 추천 MINI 표시 제외 | #5 제외에 따라 #7도 함께 제외 |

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
| target version | `26.19.0 (TBD)` | API 인터페이스와 디자인 가이드 확인 후 Universal Search와 최종 확정 | [2026-07-14 회의록](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4390089637) |
| API 문서 | 구현 메모 위키 공유 완료 | 최종 API schema / protocol 정리 필요 | [API 공유 Slack](https://group-workers-hub.slack.com/archives/C08P98ADE8Y/p1783989741850399) |
| 디자인 일정 | 2026-07-31 디자인 초안, 2026년 8월 둘째 주 guide 목표 | 디자인 guide 공유 후 client 공수 산정 필요 | [디자인 일정 Slack](https://group-workers-hub.slack.com/archives/C08DKSGGEES/p1784022782970799?thread_ts=1777423744.546399&cid=C08DKSGGEES) |
| 하위 버전 대응 | 일괄 변경 가능성이 있으나 미확정 | API 개발 중 issue 확인 후 version 분기 여부 결정 | [2026-07-14 회의록](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4390089637) |
| 정렬 계산식 | `DAU + MAU / 30` 반영 초안 | `constant value`, 배치 source, 갱신 주기 확정 필요 | Primary wiki `Specification` |
| Description / Text Badge | API 값이 있으면 표시, 없으면 미표시 | 말줄임 기준과 디자인 상세 확정 필요 | Primary wiki `Result Page: 메타 데이터 정보 표시` |
| GreenDot | 업데이트 완료 후 최초 1회 ON 초안 | 기존 Universal Search green dot 규칙과 충돌 여부 확인 필요 | Primary wiki `추천 MINI APP 검색 결과 변경` |
| Release Checklist | 아직 미기재 | 배포 전 checklist 작성 필요 | Primary wiki `Project Information` |

## 지원 범위 / 롤아웃 조건

| 항목 | 현재 기준 |
| --- | --- |
| Region | JP 중심, `Others`는 현재 위키 기준 SLM 유지 |
| App Version | `26.19.0` 후보, 하위 버전 대응은 `TBD` |
| Search Service | Universal Search와 MINI Tab 검색에 같은 방향으로 반영 |
| Search Collection | MINI 결과와 추천 MINI 결과 중심 |
| Supported Service Type | MINI App, Family Service 유지 |
| Metadata 표시 | API에 값이 있는 항목만 표시 |
| Entry Page 추천 MINI | 이번 MVP 비대상 |
| 신규 UTS | 이번 MVP 비대상 |

## 현재 기준으로 알아둬야 할 미확정 사항

| 우선순위 | 미확정 항목 | 왜 중요한지 | 필요한 결정 / 확인 |
| --- | --- | --- | --- |
| P0 | target version | Universal Search는 target 확정 후 변경 기준이 높은 편이라 선확정 리스크 존재 | `26.19.0` 후보 기준으로 API / 디자인 준비 후 최종 확정 |
| P0 | API schema / protocol | client와 server 공수 산정의 선행 조건 | MINI PF Server / Universal Search Server 인터페이스 확정 |
| P0 | 디자인 guide | client 개발 검토와 target version 협의의 선행 조건 | 2026-07-31 초안, 2026년 8월 둘째 주 guide 일정 추적 |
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
| 2026-07-14 | [Slack: 디자인 일정 확인 thread](https://group-workers-hub.slack.com/archives/C08DKSGGEES/p1784022782970799?thread_ts=1777423744.546399&cid=C08DKSGGEES) | 2026-07-31 디자인 초안 공유, 2026년 8월 둘째 주 guide 전달 목표 확인 | target version은 디자인 guide 일정 기반으로 임시 협의 예정 |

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
| P0 | target version 후보 재협의 | Universal Search PM / DEV / QA | 7/14 회의록 |
| P1 | 하위 버전 일괄 적용 가능 여부 확인 | Universal Search Client / Server | 7/14 회의록 |
| P1 | GreenDot, 말줄임, XLT 상세 확정 | UI / Client | Primary wiki |
| P1 | Release Checklist 작성 | PM / QA | Primary wiki |

## Source of Truth / Sync Basis

| Source | Current Basis | When It Wins | Last Checked |
| --- | --- | --- | --- |
| Primary Wiki | [pageId=4062650936](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4062650936), `v46` | 최신 사양 본문과 History 기준 | 2026-07-16 |
| Meeting Notes | 2026-06-08, 2026-06-16, 2026-07-14 회의록 | 방향 변경 배경과 회의 결정 기준 | 2026-07-16 |
| Slack | API 공유, 디자인 일정, Search proposal thread | 위키에 아직 반영되지 않은 schedule / owner / follow-up 기준 | 2026-07-16 |
| Jira | [LINEPLAN-82463](https://jira.workers-hub.com/browse/LINEPLAN-82463), [MINIPF-103](https://jira.workers-hub.com/browse/MINIPF-103), [CONSULTINGDD-339](https://jira.workers-hub.com/browse/CONSULTINGDD-339) | 티켓 상태, 담당, review tracking 기준 | 2026-07-16 |
| Roadmap / ongoing | [ongoing.md](/Users/user/aiwork/md/me/ongoing.md) | active project list와 보조 상태 기준 | 2026-07-16 |
| 충돌 처리 원칙 | Primary wiki v46과 7/14 회의록 우선 | 과거 6/8 분리안, 기존 Entry Page 추천 MINI TBD 메모, 과거 UTS 검토 메모와 충돌할 때 | 현재 적용 중 |

## Related Documents

| Type | Document | Role | Latest Basis |
| --- | --- | --- | --- |
| Project Wiki | [MINI PF - Universal Search (Phase2)_MINI Search Enhancement](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4062650936) | 기획 / 사양 기준 | `v46` |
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
| [Slack: 디자인 일정 확인 thread](https://group-workers-hub.slack.com/archives/C08DKSGGEES/p1784022782970799?thread_ts=1777423744.546399&cid=C08DKSGGEES) | 디자인 guide 일정 | 2026-07-31 디자인 초안 공유, 2026년 8월 둘째 주 guide 전달 가능성 확인 | target version 협의 선행 조건, `상태 현황`, `다음 액션` |

## 메모

- 이 문서는 Search 위키 원문을 그대로 복사하는 문서가 아니라, 다음에 상태와 사양 변경 이유를 빠르게 다시 보기 위한 로컬 기준 문서
- 2026-06-08의 API / UI 분리안은 과거 의사결정 이력으로 보관하고, 현재 실행 기준은 2026-06-16 회의와 2026-07-15 wiki update 기준
- Entry Page 추천 MINI와 신규 UTS는 과거 `TBD`가 아니라 현재 `Spec Out` 기준
- 원문에 없는 target version, API schema, 디자인 상세값은 추정하지 않고 `TBD` 또는 `확인 필요`로 유지
