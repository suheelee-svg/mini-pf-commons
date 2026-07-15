---
name: "Universal Search (Phase 2)"
status: "IN PROGRESS"
target: "TBD"
startDate: "2026-04-28"
endDate: "2026-07-07"
pic: "김소정"
domain: "PLATFORM"
expectedImpact: "SLM 의존 축소와 MINI API 기반 검색·추천 운영 일원화, 정렬·메타데이터 개선을 통한 MINI 탐색 효율·유입 강화"
wikiUrl: "https://wiki.workers-hub.com/pages/viewpage.action?pageId=4062650936"
milestones:
  devStart: ""
  devEnd: ""
  qaStart: ""
  qaEnd: ""
owner: Jean.sjkim
last_updated: 2026-07-15
---

# Universal Search (Phase 2) Spec & Status

- Local alias: `Universal Search (Phase 2)`
- Year: `2026`
- PIC: `김소정`
- Document Category: `기획 사양 / 상태 추적 / 히스토리 기준 문서`
- Target Reader: `기획 / 개발 / QA / 검색 운영`
- Primary Source: `MINI PF - Universal Search (Phase2)_MINI Search Enhancement` (`pageId=4062650936`, `v44`)
- Related Docs: `Universal Search Phase1 analysis wiki`, `0527 Universal Search`, `MINI x Universal Search (Phase 2)_Sync_Up_Meeting Note_260608`, `MINI Cross-functional - FY26 1H MINI Tab Action Item Progress`, `LINEPLAN-82463`, `MINIPF-103`, `Slack thread C08P98ADE8Y / 1782107057.023599`
- Status Supplements: [ongoing.md](/Users/user/aiwork/md/me/ongoing.md), `Slack thread C08P98ADE8Y / 1779770757.653439`, `Slack thread C08P98ADE8Y / 1782107057.023599`, `last-week wrap-up files` (`2026-06-22 ~ 2026-06-23`)
- Source Updated At: `2026-06-29 확인 기준 v44, visible History는 Blue0622 scope 유지, Search PM / DEV 답변 대기 유지`
- 스킬 실행 일자: `260629`

## 스킬 실행 시 업데이트 1줄 요약

- `v44 기준 Phase 2는 Universal Search와 MINI Tab 검색을 같이 적용하는 방향 유지, target version은 TBD 유지, Entry Page 추천 MINI App UI를 개발할 경우 Universal Search UTS 지원 필요`

## 한눈에 보기

| 항목 | 내용 |
| --- | --- |
| 기획서 상태 | `GreyPLAN` |
| 상태 현황 | `IN PROGRESS`, `Phase 2 scope 재정리 중`, `Universal Search와 MINI Tab 검색 함께 적용하는 방향으로 재정리`, `Search PM/DEV 의견 대기` |
| 타겟 버전 | `TBD` |
| 타겟 일정 메모 | `Phase 1.5 사전 준비 작업 Dev ~ 2026-05-01`, `Phase 2 TBD`, `2026-06-16 주간회의에서 검색 PM / DEV와 MINI PF PM / DEV Phase 2 인식 정렬 예정` |
| 관련 티켓 | `LINEPLAN-82463`, `MINIPF-103` |
| 관련 승인/체크 | `LY PIA API DONE`, `IU External Use DONE`, `Solution DONE`, `UTS / UTM DD Review 필요`, `Accessibility TBD`, `Release Checklist 미기재` |
| 핵심 변화 축 | `Blue0622 scope 통합`, `Universal Search + MINI Tab 검색 동시 적용`, `MINI API 전환`, `검색 결과 정렬 기준`, `추천 MINI App 표시`, `검색 클릭 데이터 기반 기회`, `메타데이터 표시`, `하이라이팅 제외`, `Entry Page 추천 MINI App UI 개발 시 UTS 지원 필요`, `Search PM/DEV scope 및 feasibility 답변 tracking` |

## 문서 목적

- Universal Search Phase 2의 최신 검색 사양과 상태를 빠르게 확인하기 위한 기준 문서
- Universal Search와 MINI Tab 검색을 함께 적용하는 최신 scope, 적용 화면, 미확정 항목을 추적하기 위한 참조 문서

## 이 문서로 바로 답할 수 있는 질문

- Universal Search와 MINI Tab 검색을 함께 적용하는 최신 scope가 무엇인지
- MINI API 전환 후 검색 결과 소스와 정렬 기준이 어떻게 바뀌는지
- Universal Search와 MINI Tab 검색에서 추천 MINI와 메타데이터가 어떻게 제안됐는지
- UTM / UTS에서 어떤 이벤트와 유입 경로를 측정해야 하는지
- 아직 확정되지 않은 target version, XLT, log source, API wiki가 무엇인지

## 적용 범위 / 비대상

- 적용 범위: Universal Search와 MINI Tab 검색을 함께 MINI API 기반 검색 구조로 전환
- 적용 범위: `JP + target version 이상`의 MINI 검색 결과 API 전환, 검색 결과 정렬 변경, Universal Search / MINI Tab 유입 UTM 정의
- 적용 범위: 검색 전 추천 MINI App 정보 표시, 검색 결과 정렬, Category, Description, Text Badge 표시
- 조건부 적용 범위: `추천 MINI APP 정보 표시: Entry Page - MINI Tab으로부터의 검색 Only`를 개발할 경우 Universal Search UTS 지원 필요
- 조건부 비대상 범위: 위 Entry Page UI를 개발하지 않을 경우 해당 UTS 업무 요청 scope out 예정
- 비대상 범위: `HomeTab UTM`, `SLM 고정 UTM`, `HomeTab entry 구분` 논의는 Universal Search와 연관은 있으나 소정님 담당 프로젝트로 분류하지 않음
- 후속 검토 범위: Phase 3의 개인화 추천, 유저 맥락 반영, 검색 범위 확장, 메타데이터 활용 고도화
- 미확정 범위: target version, API wiki, 추천 MINI log source, Click / Impression UTS source, 일부 XLT와 말줄임 기준

## 상태 현황

- 위키 문서 상태 `GreyPLAN`
- `ongoing.md` 기준 현재 project status `IN PROGRESS`, target `TBD`, schedule `Phase 1.5 Dev ~ 2026-05-01 / Phase 2 TBD`
- 위키 `v37` 기준 `2026-06-11` History에 Search PM 논의 기반 Phase 2 분리 내용 추가
- 위키 `v44` 기준 `Blue0622 Updated`로 Universal Search와 MINI Tab 검색을 같이 적용하는 방향 유지
- 위키 `v44` 기준 추천 MINI App 표시 근거로 MINI Tab 내 Search 클릭 데이터 유지
- `LY PIA`, `IU External Use`, `Solution`은 위키 기준 `DONE`
- `2026-06-11`의 API / UI 시책 분리안은 최신 source of truth가 아니라 과거 이력으로 유지
- `Blue0622 Updated` 기준 Phase 2는 Universal Search와 MINI Tab 검색을 함께 적용하는 방향으로 정리
- Title Match 하이라이팅은 현재 scope에서 제외된 상태
- `Release Checklist`는 아직 미기재 상태
- `2026-06-22` 신규 Slack thread에서 Search PM / DEV에게 Phase 2 방향, 적용 솔루션 범위, 개발 검토 항목 의견을 요청
- 해당 thread는 Search PM / DEV 답변 tracking 대상이며, 현재는 `let-me-check`와 확인 reaction만 있고 구체 답변은 아직 없음
- 답변 수신 시 scope 합의, API 하위 버전 일원화, UTM Parameter 소유 범위, Entry Page 추천 MINI App 노출 feasibility를 각각 분리해 반영 필요

## 배경

- Universal Search Phase 1 분석 결과, MINI를 더 앞에 노출하는 것만으로는 전체 검색 성과 개선에 한계 확인
- Search/SLM 중심 구조에서는 MINI 요구사항을 유연하게 반영하기 어렵고, 검색 결과 정보와 추천 운영을 MINI 관점에서 조정하기 어려운 상태
- MINI Tab 추천과 Universal Search 검색 결과가 서로 다른 데이터·운영 기준으로 움직이면 discovery 경험이 분리되는 문제 존재
- Metadata Survey 기준, 앱 이름과 아이콘만 있을 때보다 Description / Badge 등 정보가 있을 때 MINI App 클릭 의향 상승
- Search PM 논의 후 `2026-06-11`에는 API 구조 전환과 UI 표시 개선을 분리하는 안이 제안됐으나, `Blue0622 Updated` 기준 Universal Search와 MINI Tab 검색을 함께 적용하는 방향으로 재정리

## 문제점

### 1. 기존 검색 결과 운영 구조의 한계

- SLM 중심 구조라 MINI 요구사항을 반영할 때 MINI PF와 Universal Search 양쪽 작업 필요
- 검색 결과 표시 정보, 추천 결과, 정렬 기준을 MINI가 직접 조정하기 어려운 구조
- 최신순 중심 결과라 유저가 실제로 많이 쓰는 MINI를 빠르게 찾기 어려운 구조

### 2. MINI 검색 결과 이해도 부족

- 검색 결과에 Category, Description, Text Badge 등 판단 정보가 부족한 상태
- 유저가 해당 결과가 왜 노출됐는지 바로 이해하기 어려운 구조
- 추천 MINI App이 검색 진입 전 탐색 행동을 충분히 만들지 못하는 상태

### 3. 측정 기준 미정

- 추천 MINI App의 Click / Impression source가 아직 `TBD`
- UTS Log Design이 아직 `TBD`
- 실제 유입 검색어를 수집·전달할 수 있는지 확인 필요

## 목표

- Search/SLM 의존도를 줄이고 MINI API 기반 검색 구조로 전환
- 사용 유저 수가 많은 MINI App을 더 빠르게 찾을 수 있도록 검색 결과 정렬 기준 변경
- Universal Search와 MINI Tab 검색에서 추천 MINI App 정보를 표시해 신규 MINI 발견 기회 확대
- Universal Search와 MINI Tab 검색 결과에서 Category, Description, Text Badge를 표시해 검색 결과 선택 근거 보강
- Title Match 하이라이팅은 현재 scope에서 제외하고, 추천 MINI App과 메타데이터 표시 중심으로 검색 결과 선택 근거 보강
- Universal Search / MINI Tab 유입과 조건부 추천 영역 클릭·노출을 측정할 수 있는 UTM / UTS 기반 마련

## KPI / Expected Impact

| 지표 | 가설 / 목표 | 목표치 / 기준치 |
| --- | --- | --- |
| `MINI Search Click UU` | MINI API 기반 전환과 정렬 개선으로 검색을 통한 MINI 유입 기여도 확대 | `Search MINI inflow ratio + N%`, `TBD` |
| `MINI 검색 결과 CTR` | 사용 유저 수 기반 정렬로 상위 결과 클릭률 상승 | `CTR +5%`, `Top Result CTR + N%`, 데이터 분석 가능 여부 협의 필요 |
| `추천 MINI App CTR` | 추천 MINI App 노출로 신규 MINI 발견 기회 확대 | `추천 MINI App CTR N%`, `MINI App Session + N%`, `TBD` |

### 현재 기획서상 데이터 근거

| 근거 데이터 | 현재 수치 / 상태 | 해석 |
| --- | --- | --- |
| 최근 MINI 검색어 클릭 | `Chat tab 일평균 1,950명`, `Home tab 일평균 982명` | 검색 진입 규모 대비 추천 MINI 또는 최근 MINI 검색어 선택 행동은 제한적 |
| 최근 MINI 검색어 CTR | `Chat tab 0.03%`, `Home tab 0.1%` | 단순 노출이나 고정 추천만으로는 유저 선택을 충분히 만들기 어려운 상태 |
| MINI 검색 결과 클릭 유저 | 일평균 `4,137명`, `Chat tab 2,786명`, `Home tab 1,351명` | 검색 결과 페이지 진입 후 결과 선택 행동이 존재하므로 결과 정보와 정렬 개선의 검증 대상 존재 |
| MINI 검색 결과 CTR | `Chat tab 10.8%`, `Home tab 7.9%` | 결과 정보와 정렬 개선의 효과를 볼 수 있는 기준치 |
| MINI Tab Search 클릭 | 26.05 월 누적 `1.3M` (`1,347,965`) | MINI Tab 안에서 Search는 Featured MINI `1.5M`, Trending Now `1.3M`과 비슷한 큰 접점이라 추천 MINI App 노출 기회 존재 |
| MINI Tab 주요 모듈 클릭 | `MyMINI 90.5M`, `Featured MINI 1.5M`, `Search 1.3M`, `Trending Now 1.3M`, `BannerCarouselTop 1.1M`, `Game 0.8M`, `Ongoing Campaign 0.2M` | AI 추출 기반 수치라 절대값보다 경향 참고, Search 영역의 이용 규모가 큰 편이라는 근거 |
| Metadata Survey | 클릭 의향 `28.2% -> 60.4%`, `+32.2%p`, 응답자 `149명` | Description / Badge 등 설명 정보가 앱 이해와 클릭 의향에 도움 |
| MINI PF Dashboard | `2026-06-09` 기준 Daily Session `5M` | 추천 MINI App 노출 후 Session 변화 확인 필요 |

### Expected Impact

- SLM 의존 구조 축소와 MINI API 기반 검색 운영 제어권 확보
- 사용 유저 수 기반 정렬로 실제 이용도가 높은 MINI App의 발견성 강화
- 추천 MINI App 표시로 검색 전 단계의 신규 MINI 발견 기회 확대
- MINI Tab Search는 26.05 월 누적 클릭 수가 1.3M 수준으로 높아, 추천 MINI App을 붙였을 때 신규 유입을 만들 수 있는 기회 영역
- Category, Description, Text Badge 표시로 검색 결과 이해도와 선택 근거 강화
- Click / Impression / UTM 측정을 통한 검색 유입과 추천 영역 성과 확인 기반 확보

## 사양

### 1. MINI 전용 API 기반 검색 구조 전환

| 항목 | As-Is | To-Be |
| --- | --- | --- |
| 검색 결과 소스 | `SLM` | `MINI API` |
| 검색 대상 | `MINI`, `Family Service`, `App type`, `Web URL` | 동일 범위 유지 |
| JP target version 이상 | `SLM` 중심 | `MINI API` |
| JP target version 미만 | `SLM` | `SLM` 유지 |
| Others | `SLM` | `SLM` 유지 |

#### MINI API에서 필요한 데이터

- `Status`: SLM의 `searchable` 필드를 기준으로 검색 결과 표시 여부 판단
- `MINI App Name`: Channel Name 기반 표시, LINE 설정 언어에 따른 다국어 표시
- `MINI App Icon`: Channel Icon 사용, 값이 없으면 default 이미지 적용
- `MINI App URL`: MINI App 선택 시 이동할 URL
- `Search Country`: LINE 계정 국가 기준, SLM category country 정보 마이그레이션
- `Search Keyword`: SLM Search keyword 값 마이그레이션
- `Description`: LIFF Admin 등록값 활용, Metadata Migration project와 연동
- `Category`: LIFF Admin 등록값 활용, Metadata Migration project와 연동
- `Text Badge`: LIFF Admin 등록값 활용, Metadata Migration project와 연동
- `Back-End Dev Comment`: JP MINI App 검색 노출 여부는 Channel Status가 아니라 SLM `searchable` 기준 판단

### 2. 검색 결과 정렬

| 항목 | As-Is | To-Be |
| --- | --- | --- |
| 정렬 기준 | 최신순, SLM serviceID 증가 순 | 사용 유저 수가 많은 MINI App 순 |
| 계산 방식 | 확인 필요 | `(similarity score) + {(DAU) + (MAU / 30)} / (constant value)` |
| 데이터 갱신 | 확인 필요 | 1일 1회 데이터 업데이트 |

#### 정렬 변경 배경

- 검색 결과 하단에 배치된 결과일수록 CTR이 낮은 문제 존재
- 오더링 순서 자체가 CTR에 영향을 준다는 기존 Search 분석 참고
- Tab UI 도입으로 하위 검색 결과 접근성이 좋아졌을 때 CTR이 개선된 사례 존재

### 3. UTM Parameter

| 파라미터 | 값 | 용도 |
| --- | --- | --- |
| `liff.utm_source` | `line` | LINE 유입 source 식별 |
| `liff.utm_medium` | `universal_search` | Universal Search에서 MINI App / LIFF로 진입한 유입 경로 측정 |
| `liff.utm_medium` | `mini_tab_search` | MINI Tab 검색에서 MINI App / LIFF로 진입한 유입 경로 측정 |
| `liff.utm_team` | `mini` | MINI team 유입 식별 |

### 4. 추천 MINI App 정보 표시: Result Page

| 항목 | 사양 |
| --- | --- |
| 표시 위치 | 추천 MINI 검색 결과 / Result Page |
| 추천 소스 | MINI Tab의 Daily Top Trends ranking only |
| 표시 개수 | 총 50개 표시 |
| 데이터 획득 | MINI API를 통해 추천 MINI App 정보 획득 |
| 표시 근거 | Universal Search 검색 결과 데이터 제공 방식 변경, MINI Tab Search 클릭이 26.05 월 누적 `1.3M` 수준이라 추천 MINI App 노출을 통한 유입 확대 기회 존재 |
| GreenDot | 업데이트 완료 시 최초 1회 ON, 추천 MINI 영역 선택 시 OFF, 그 외 OFF 조건 없음 |

#### 추천 MINI 검색 결과 동작

- 추천 MINI 영역 선택 시 MINI API 추천 검색 결과 호출
- 호출 성공 시 추천 MINI 검색 결과 데이터 표시
- 호출 실패 시 Universal Search 기존 사양 준수
- 추천 MINI 결과의 메타데이터 표시는 검색 결과 메타데이터 표시 사양과 동일

### 5. 추천 MINI App 정보 표시: Entry Page - MINI Tab으로부터의 검색 Only

| 항목 | 사양 |
| --- | --- |
| 표시 위치 | MINI Tab Search Entry Page |
| 개발 상태 | `TBD`, `RedSearch DEV Check` |
| 추천 소스 | MINI Tab의 Daily Top Trends ranking |
| 표시 개수 | 1순위부터 10순위까지 표시 |
| 데이터 획득 | MINI API를 통해 추천 MINI App 정보 획득 |
| Title XLT | iOS `TBD`, Android `TBD` |
| Icon | MINI App Icon 표시, 값이 없으면 default 이미지 표시 |
| Name | API에 내재된 다국어 정보 표시 |
| Name 말줄임 | `N자 TBD` 초과 시 말줄임 처리, 최대 2줄 표시, 3줄 처리 비허용 |

#### 추천 MINI 선택 시 동작

- 추천 MINI App 선택 시 해당 MINI App으로 이동
- 해당 MINI App Browser에서 `닫기` 선택 시 기존 Entry Page로 이동
- Search 영역의 월 누적 클릭 규모가 높기 때문에, Entry Page에서 추천 MINI App을 함께 보여주면 검색 의도가 있는 유저를 신규 MINI 탐색으로 연결할 수 있음
- `더보기` 선택 시 MINI Tab의 Daily Top Trends로 이동하는 안 제안
- Daily Top Trends 이동 시 해당 영역 anchor interaction 포함
- `더보기` 선택 시 검색 Entry Page 닫힘
- `더보기` 버튼명 XLT는 iOS / Android 모두 `TBD`
- 이 Entry Page UI를 개발할 경우 Universal Search UTS 지원 필요
- 이 Entry Page UI를 개발하지 않을 경우 UTS 업무 요청 scope out 예정

### 6. 메타데이터 정보 표시

| 항목 | Server | Client |
| --- | --- | --- |
| `Category` | 보유한 데이터 전달 | MINI API로 획득한 Category 표시, 데이터 없으면 미표시 |
| `Description` | 보유한 데이터 전달 | API 제공 정보 표시, 데이터 없으면 미표시 |
| `Text Badge` | MINI App당 최소 0개, 최대 2개 정보 전달 | 보유 수에 따라 0~2개 표시, API 제공 순서 준수 |

#### 표시 규칙

- Category는 XLT가 아니라 API에 내재된 정보 표시
- Description은 `N자 TBD` 초과 시 말줄임 처리
- Description은 최대 1줄 표시, 2줄 처리 비허용
- Text Badge 데이터 제공 순서는 Text Badge 등록순 전달
- Client는 API가 제공하는 Text Badge 순서 준수

### 7. 검색어 하이라이팅 제외

| 항목 | As-Is | To-Be |
| --- | --- | --- |
| Title Match | 매칭 키워드 하이라이트 없음 | 이번 scope에서 제외 |
| 매칭 기준 | 없음 | 미적용 |
| 최소 검색어 길이 | 없음 | 미적용 |

#### 현재 상태

- `2026-06-02` Kick-off에서는 Universal Search 사용성 일관성 관점에서 `SPEC OUT` 결정
- `2026-06-11` 업데이트 기준 MINI Tab 검색 한정 UI로 변경 예정이라는 과거 논의 존재
- 최신 사용자 업데이트 기준 하이라이팅 사양은 다시 제외
- 현재 Phase 2는 추천 MINI App, Category, Description, Text Badge, 조건부 UTS 정의 중심으로 유지

### 8. UTS

| 이벤트 | 목적 | Source |
| --- | --- | --- |
| 추천 MINI App Click Event | 추천 MINI App 관심도, 클릭 유도 효과, 실제 서비스 유입, 노출 대비 클릭 전환율 확인 | `TBD` |
| 추천 MINI App Impression Event | 추천 MINI App 노출 규모, 사용자 도달 현황, 탐색 대비 실제 서비스 진입 비율 확인 | `TBD` |

#### 현재 상태

- `추천 MINI APP 정보 표시: Entry Page - MINI Tab으로부터의 검색 Only`를 개발할 경우 Universal Search의 Click / Impression UTS 지원 필요
- 위 Entry Page UI를 개발하지 않을 경우 본 UTS 업무 요청 scope out 예정
- UTS source는 아직 `TBD`

## 영향 범위 / 의존성

- MINI PF Server: MINI API 제공, SLM searchable 기반 검색 노출 여부 판단, 메타데이터 전달
- Universal Search Client: MINI API 결과 표시, 검색 결과 정렬 반영, 추천 MINI App과 메타데이터 표시
- Universal Search / Search PM: Phase 2 통합 scope 확인, 조건부 Click / Impression UTS source 정의, Entry Page UI feasibility 확인
- MINI Tab: Daily Top Trends 추천 정보, MINI Tab Search Entry / Result Page UI 영향
- Metadata Migration: Description, Category, Text Badge 데이터 품질과 등록 상태 의존
- DD Review: UTS / UTM Parameter 설계 검토 필요
- LY PIA / IU External Use / Solution: 위키 기준 완료

## 현재 확인 포인트

- target version 확정 필요
- API wiki 확정 필요
- Universal Search와 MINI Tab 검색 동시 적용 기준의 실행 순서와 target 확인 필요
- `JP >= 15.16.0` 표기와 `target version 이상` 표기의 기준 정합성 확인 필요
- SLM `searchable` 기준과 Channel Status 미참조 정책의 최종 개발 합의 확인 필요
- DAU / MAU 기반 정렬 계산식의 `constant value` 확정 필요
- DAU / MAU 데이터 1일 1회 업데이트 방식의 source와 배치 기준 확인 필요
- 추천 MINI App Title / 더보기 버튼 XLT 확정 필요
- MINI App Name / Description 말줄임 기준 `N자` 확정 필요
- Entry Page 추천 MINI App UI 개발 여부 확인 필요
- 추천 MINI App Click / Impression UTS source 확정 필요
- Release Checklist 작성 필요
- Search PM / DEV가 Phase 2 방향성에 이견이 있는지 확인 필요
- API 하위 버전 일원화가 Service → MINI Collection 전환 시점부터 가능한지 확인 필요
- UTM Parameter를 Universal Search가 아니라 MINI PF API에서 직접 제공하는 방식에 이견이 없는지 확인 필요
- MINI Tab Search Entry Page 추천 MINI App 노출의 코드 / 운영 부담과 개발 가능 여부 확인 필요
- Search PM / DEV 답변 후 위키 scope, API wiki, UTS / UTM DD 리뷰 대상 업데이트 필요

## 지원 범위 / 롤아웃 조건

- Region: `JP` 중심, `TW / TH / Others`는 SLM 유지
- App Version: `JP >= 15.16.0` 또는 target version 이상은 MINI API, 하위 버전은 SLM 유지
- Search Collection: `All`, `MINI`, `Others` 축 확인 필요
- Supported Search Service: Universal Search와 MINI Tab 검색 함께 적용 기준
- Conditional Search Service: `MINI Tab Search Entry Page` 추천 MINI App UI는 `TBD`, 개발 시 UTS 지원 필요
- Search Result Page: 추천 MINI 검색 결과는 MINI Tab Daily Top Trends ranking 기준 총 50개 표시
- Supported LIFF: `LIFF` 지원, `non-LIFF (IAB)` 비지원
- Supported MINI LIFF Service Type: `MINI App 3rd party Verified`, `MINI App 3rd party Unverified`, `Legacy MINI App`, `Family Service 1&2nd party` 지원
- Unsupported MINI LIFF Service Type: `Other 3rd Party LIFF`

## 현재 기준으로 알아둬야 할 미확정 사항

- `Target Version` `TBD`
- `API Wiki` `TBD`
- `Design` `TBD`
- `Accessibility` `TBD`
- `Release Checklist` 미기재
- 추천 MINI App Title XLT `TBD`
- `더보기` 버튼명 XLT `TBD`
- MINI App Name 말줄임 기준 `N자 TBD`
- Description 말줄임 기준 `N자 TBD`
- 신규 Click / Impression UTS source `TBD`
- Entry Page 추천 MINI App UI 개발 여부 `TBD`
- UTS / UTM Parameter DD 리뷰 결과 확인 필요

## 사양변경사항

### 위키에 명시된 변경 이력

| 일자 | 내용 | 비고 |
| --- | --- | --- |
| `2026-04-29` | 위키 생성 | `Create a WIKI` |
| `2026-06-02` | 누락 사양 업데이트 | `UTS`, `API Response`, `0602 Updated` |
| `2026-06-05` | `2026-06-02` kick-off meeting 논의 포인트 업데이트 | `0605 Updated` |
| `2026-06-11` | Search PM 논의 기반 Phase 2를 API update와 UI update로 분리 | `0611 Updated`, `MINI x Universal Search (Phase 2)_Sync_Up_Meeting Note_260608` 참고 |
| `2026-06-11` | Title Match 하이라이팅 사양 다시 제외 | 사용자 업데이트 기준 로컬 반영 |
| `2026-06-22` | Universal Search와 MINI Tab 검색을 같이 적용하는 방향으로 반영 | `Blue0622 Updated`, `v42` |

### 현재 추적 메모

- 현재 확인 페이지 버전 `v44`
- 로컬 추적 문서 기준 `v42 -> v44` 갱신 관측
- `v44` 기준 History section 표에는 `2026-06-22` 이후 추가 visible history 행이 없고, 본문 `Blue0622 Updated` 마커로 최신 scope 유지 확인
- `2026-06-11` API / UI 분리안은 취소선 처리되어 과거 이력으로 유지
- 추천 MINI App 표시 근거로 MINI Tab Search 클릭 데이터 추가 내용 유지
- 최신 Phase 2는 MINI API 전환, 사용 유저 수 기반 정렬, Universal Search / MINI Tab Search UTM 정의 중심
- 추천 MINI App과 메타데이터 표시는 Universal Search와 MINI Tab 검색을 함께 적용하는 방향으로 정리
- Entry Page 추천 MINI App UI는 MINI Tab으로부터의 검색 Only이며 개발 여부 `TBD`
- 기존 `검색어 하이라이터 SPEC OUT` 이력은 최신 사용자 업데이트 기준 다시 유지되는 상태
- 하이라이팅 재제안 관련 로컬 메모는 제외 상태로 정리 완료
- 위키 metadata의 updated timestamp는 blank라 History section 기준으로 변경일 확인
- `2026-06-22` Slack thread `C08P98ADE8Y / 1782107057.023599`에서 Search PM / DEV에게 검토 의뢰 완료
- 해당 thread의 요청 대상은 `Phase 2 방향성 인식 정렬`, `적용 솔루션 범위 확인`, `API 하위 버전 일원화`, `UTM Parameter 소유 범위 변경`, `MINI Tab Search Entry Page 추천 MINI App 노출 feasibility`
- `2026-06-23` 확인 기준 구체 답변은 아직 없고, Tanaka-san `let-me-check`, DEV / PM 확인 reaction 상태
- 답변 수신 전까지 이 항목은 daily / wrap-up에서 `Universal Search Phase2` Action Queue 후보로 유지

## 지난주 수행 업무 / 이번주 해야 할 일

- 기준 주간: `2026-06-22 ~ 2026-06-26`
- 업데이트 시각: `2026-06-29 16:56 KST`

### 지난주 수행 업무

- `2026-06-22`: v42 기준 Phase 2 방향, 적용 솔루션 범위, 개발 검토 포인트를 검색 담당자에게 공유
- `2026-06-22`: Universal Search와 MINI Tab 검색 동시 적용 방향 정리
- `2026-06-22`: 검색어 하이라이팅과 Category Sub-tab 제외, MINI API 전환과 추천 MINI App 표시 검토 포인트 유지
- `2026-06-23`: 신규 Slack thread에서 Search PM / DEV 의견 요청 진행
- `2026-06-23`: API 하위 버전 일원화, UTM Parameter 제공 주체 변경, Entry Page 추천 MINI App 노출 feasibility 확인 항목 추가

### 이번주 해야 할 일

- Search PM / DEV 답변 확인
- Phase 2 scope 이견 여부 확인
- API 하위 버전 일원화 가능 여부 확인
- UTM Parameter 제공 주체 변경 합의 여부 확인
- Entry Page 추천 MINI App 노출 개발 가능 여부 확인
- 답변 결과에 따라 위키 scope, API wiki, UTS / UTM DD 리뷰 대상 업데이트

### 주간 근거 파일

- [daily-wrap-up-2026-06-22-1918-kst_wrap_up.md](/Users/user/aiwork/md/daily/26-06-22/daily-wrap-up-2026-06-22-1918-kst_wrap_up.md)
- [daily-wrap-up-2026-06-23-1851-kst_wrap_up.md](/Users/user/aiwork/md/daily/26-06-23/daily-wrap-up-2026-06-23-1851-kst_wrap_up.md)

## 참고 링크

- Primary Wiki: https://wiki.workers-hub.com/pages/viewpage.action?pageId=4062650936
- Related Wiki: https://wiki.workers-hub.com/display/DataI/%5B2025-12%5D%5BApp+Update%5D+MINI+%7C+Universal+Search+Phase1
- Related Note: `MINI x Universal Search (Phase 2)_Sync_Up_Meeting Note_260608`
- Related Note: `MINI Cross-functional - FY26 1H MINI Tab Action Item Progress`
- Jira: https://jira.workers-hub.com/browse/LINEPLAN-82463
- MINI PF Jira: https://jira.workers-hub.com/browse/MINIPF-103
- OPERA: https://opera.linecorp.com/projects/E0002115400

## 메모

- 이후 이 프로젝트의 사양 질문은 `사양`, `지원 범위 / 롤아웃 조건`, `현재 기준으로 알아둬야 할 미확정 사항` 우선 참고
- 이후 이 프로젝트의 상태 질문은 `상태 현황`, `사양변경사항` 우선 참고
- 원문에 없는 값은 추정하지 않고 `TBD` 또는 `확인 필요`로 유지
- 원문과 로컬 보강 정보가 충돌하면 `Primary Wiki`, `ongoing.md`, Slack thread 순으로 재확인
