---
title: Metadata Enrichment
owner: Jean.sjkim
last_updated: 2026-07-20
status: DEV REVIEW
domain: PLATFORM
target: 2026/08/M
startDate: 2026-07-15
endDate: 2026-08-26
---


# Metadata Enrichment Spec & Status

- Local alias: `Metadata Enrichment`
- Year: `2026`
- PIC: `김소정`
- Document Category: `기획 사양 / 상태 추적 / 히스토리 기준 문서`
- Target Reader: `기획 / 개발 / QA / CBD 운영`
- Primary Source: [LINE MINI PF - Data Platform - Metadata Enrichment](https://wiki.workers-hub.com/pages/viewpage.action?pageId=3854116559) (`pageId=3854116559`, `v46`)
- Source Updated At: `2026-07-20 KST 확인 기준: primary wiki v46 / 260720 Updated 누락 사양 반영`
- 스킬 실행 일자: `260720`

## 스킬 실행 시 업데이트 1줄 요약

- 현재 상태는 `DEV REVIEW`이며 target은 `2026/08/M`, 릴리즈 배포는 `2026-08-26` 기준으로 관리
- primary wiki v46 기준 7월 7일 논의 후 누락됐던 사양이 `260720 Updated`로 반영
- 남은 판단 포인트는 단계적 rollout 기준, 실제 AI model, 신규 MINI App 정기 보완 방식, batch_id 기반 복구 기준

## 한눈에 보기

| 항목 | 내용 |
| --- | --- |
| 현재 상태 | `DEV REVIEW` |
| 타겟 | `2026/08/M` |
| 개발 일정 | `2026-07-15 시작`, `2026-08-13 종료` |
| QA 일정 | `2026-08-14 시작`, `2026-08-25 종료` |
| 릴리즈 배포일 | `2026-08-26` |
| 이번 범위 | `Description / Category migration`, `기존 Active MINI App backfill`, `추천 pool 확대` |
| 제외 / 분리 | `Text Badge migration 제외`, `Trending Now 추천 로직 / 자동 정렬 별도 프로젝트 분리` |
| 프로젝트 티켓 | `LINEPLAN-82441`, `LIFF-1552` |
| QA 담당 | `Confluence QA 담당자 지정 완료`, `userkey: 8ab27ef4963eaf21019863cac18b019a` |
| 리뷰 상태 | `DD Closed`, `LY PIA Done`, `GenAI PoC Approved / 실서비스 후속 review 필요` |
| 최신 결정 | `AI Category는 기존 Trending Now Category 값으로 매핑하고, 노출 방식은 LIFF Admin 수동 정렬 유지` |
| 최신 위키 이력 | `260720 Updated`: `2026-07-07` 논의 후 누락됐던 사양 반영 |
| 남은 확인 | `rollout 기준`, `실제 AI model`, `정기 보완 batch`, `복구/이력 관리 기준` |

## 문서 목적

- 메타데이터 migration, Developer Console 수집 체계, PIA 쟁점을 한 번에 추적하기 위한 기준 문서
- 추천 고도화 이전에 필요한 데이터 기반과 운영 정책을 개발 / 운영 관점에서 재확인하기 위한 참조 문서

## 이 문서로 바로 답할 수 있는 질문

- `Description / Category` migration 정책과 Text Badge 제외 기준
- `Developer Console` 필수 입력과 `NEW` 자동 부여 정책
- `PIA / DD / AI review`에서 무엇이 완료됐고 무엇이 후속 과제인지
- `DD / LY PIA / GenAI Contact` 중 어느 Jira 경로에서 어떤 결론이 나왔는지

## 적용 범위 / 비대상

- 기존 `Active MINI App` 대상 `Description / Category` migration과 단계적 backfill 범위
- JP / TW / TH에서 공통으로 쓸 수 있는 `Description / Category` 데이터 필드 구성 범위
- Developer Console 정식 메타데이터 관리 기능 출시 전까지의 추가 배치 업데이트 운영 범위
- Text Badge migration은 `260624 Updated` 기준 이번 scope에서 제외
- 이번 프로젝트의 추천 관련 직접 범위는 `추천 대상 pool 확대`까지로 제한
- Trending Now 추천 로직, 자동 정렬, 순위 결정 방식은 별도 프로젝트로 분리
- `Phase 2` 신규 메타데이터 확장은 직접 구현 밖 후속 범위
- `Target Version`은 primary wiki 기준 `2026/08/M`로 업데이트됐고, 단계별 반영 기준과 일부 `DEV CHECK / TBD` 값은 미확정 상태

## 상태 현황

- 위키 문서 상태와 로컬 추적 상태 모두 `DEV REVIEW`
- 최종 확인 기준은 `2026-07-20`, primary wiki는 `v46`
- `2026-07-16` WIKI v43 기준 Project Information의 PLAN JIRA TICKET에 `LIFF-1552` 추가 완료
- `2026-07-16` WIKI v43 기준 PIC 표에 QA 담당자 추가 완료
- `2026-07-20` WIKI v46 기준 History에 `260720 Updated` 추가, 7월 7일 논의 후 누락됐던 사양 반영 완료
- 일정 관리 기준은 개발 `2026-07-15~2026-08-13`, QA `2026-08-14~2026-08-25`, 릴리즈 배포 `2026-08-26`
- 개발 종료일은 QA 시작 전 `2026-08-13`로 두되, QA 기간 중 유지보수성 대응 가능성은 별도 follow-up으로 관리
- `260702 Updated` 기준 신규 데이터 필드, AI/User 운영 워크플로우, 롤백 정책, Category migration verification completed 반영 완료
- `260703 Updated` 기준 Migration Targets 명확화 반영 완료
- Data Migration scope는 `Description / Category` 중심이며, `Text Badge`는 이번 migration scope에서 제외
- Category는 신규 Category 값을 만들지 않고 기존 Trending Now Category 값으로 매핑
- Category 생성으로 추천 pool은 확대하지만, 노출 방식은 기존 `LIFF Admin` 수동 정렬 유지
- Trending Now 추천 로직과 자동 정렬은 별도 프로젝트로 분리
- DD / LY PIA / GenAI review는 direct Jira 기준 종료 상태
- 실제 서비스 반영 전에는 AI model과 MINI PF 연동 방식 확정 후 GenAI 후속 review 필요

## 2026-07-10~2026-07-13 Category / 추천 로직 의사결정

| 구분 | 내용 |
| --- | --- |
| 확인된 원칙 | AI Category는 신규 Category 값을 만들지 않고, 현재 Trending Now에 표시되는 기존 Category 값으로 매핑 |
| 기대 효과 | 기존 Trending Now Category 값이 데이터로 생성되면 해당 Category에 표시 가능한 MINI App 수 증가 |
| 새로 확인된 제약 | 현재 LIFF Admin은 사람이 MINI App 표시 순서를 지정하는 사양 |
| 1차 논의 포인트 | Category 내 표시 가능한 MINI App 수가 늘어날 때 어떤 순서로 보여줄지 검토 필요 |
| 검토된 후보안 | `MAU / DAU` 기반 사용량 높은 서비스 우선 정렬, MINI x Universal Search Phase 2 정렬 로직 재사용, 별도 제어 없이 내부 처리 순서 유지 |
| 추가 제약 | Universal Search 로직 재사용 시 AI 생성 데이터를 Search DB에 넣어야 하며, Universal Search 검색 품질에 영향을 줄 수 있어 별도 방식 검토와 비용 산정 필요 |
| 최종 정리 | Category 생성은 이번 범위에서 진행하되, Trending Now 추천 로직과 자동 정렬은 별도 프로젝트로 분리 |
| 현재 노출 방식 | AI로 Category 데이터를 생성해 pool은 확대하지만, 노출 방식은 기존과 동일하게 LIFF Admin 수동 정렬 및 노출 방식 유지 |
| 후속 방향 | 추천 로직은 메타데이터 마이그레이션 완료 후 별도 프로젝트로 추진하고, 사전 준비만 병행 |

## Jira 협업 현황 요약

| Ticket | 역할 | 상태 | 담당 | 현재 확인 포인트 | 현재 액션 |
| --- | --- | --- | --- | --- | --- |
| `CONSULTINGDD-248` | DD 리뷰 | `Closed` | `Kang Hyelim` | `Migration Targets 명확화 이후 direct Jira 기준 close 확인`, `기존 Self-PIA 승인 이력 유지` | `추가 scope 변경 시 재확인` |
| `PRIVACY-3666` | LY PIA 리뷰 | `Done` | `Seko Shuhei` | `취급 정보 변경 없음`, `LYPIA 재실행 불필요` 재확인 완료 | `Slack 내용을 티켓 히스토리로 남김` |
| `GENAICONTACT-2306` | GenAI 활용 적정성 리뷰 | `Closed` | `Lee Addison （이정아）` | `PoC 진행 승인`, `실서비스 반영 시 sub-task 기반 신규 상담 필요`, `Gemini for Workspace와 API 기반 활용 경로 구분` 정리 완료 | `사용 AI 모델과 MINI PF 연동 방식 구체화 후 review 진행` |
| `LIFF-1552` | LIFF Epic / Server 구현 추적 | `In Progress` | `김소정` | `WIKI v46 기준 Project Information에 추가`, `Jira summary: [LINE MINI PF] Metadata Enrichment` | `개발 / QA 협업 추적 기준으로 사용` |

- `Metadata Enrichment`의 Jira 협업은 `DD + LY PIA + GenAI Contact` 모두 direct Jira 기준 종료 상태
- Jira comment 상세 타임라인과 해석 기준은 [jira-tracking.md](/Users/user/aiwork/md/2026/Metadata%20Enrichment/jira-tracking.md) 우선 참고 원칙
- 티켓 상태 또는 comment 변화 발생 시 `jira-tracking.md`와 `spec_status.md` 동시 갱신 원칙

## PIA / Legal Slack 이력

| 구분 | 내용 |
| --- | --- |
| Root thread | `[사전 상담 문의] MINI PF에서의 메타 데이터 마이그레이션`, `2026-04-07 15:31 KST` |
| 초기 문의 | `Channel Description`과 `LIFF Admin (CMS)` 운영 데이터를 활용한 metadata migration이 `Self-PIA / Expert PIA` 중 어느 흐름인지 확인 |
| 초기 답변 | `mini App 메타데이터(3rd Party)`가 `제3자 AI(OpenAI / Google)`로 전달되는 구조인지가 핵심 검토 포인트 |
| 후속 Jira | `CONSULTINGDD-248`, `PRIVACY-3666`, `GENAICONTACT-2306` 생성 후 direct Jira 기준 review 종료 |
| 최신 결론 | 변경된 데이터 활용 위치는 취급 정보 변경이 없어 LYPIA 재실행 불필요 |
| 상세 근거 | [pia-legal-slack.md](/Users/user/aiwork/md/2026/Metadata%20Enrichment/pia-legal-slack.md), `Communication Channels`, `Jira 협업 현황 요약` |

## 배경

- 필수 메타데이터 부재 MINI App의 추천 영역 노출 어려움과 다수 서비스 발견 기회 제한
- 메타데이터 부족의 추천 고도화와 탐색 경험 개선 동시 저해 요인 인식
- CBD 운영팀의 CMS 기반 수기 메타데이터 관리 구조와 높은 운영 비용, 최신성 유지 어려움
- 장기적 Provider 직접 입력·수정 기반 Self-Serve 구조 필요

## 문제점

### 1. 메타데이터 누락이 추천과 탐색 노출을 제한함

- 필수 메타데이터 부재 시 추천 영역 제외 구조에 따른 실제 사용량 무관 노출 기회 축소
- Active MINI App 약 16,000개 중 상위 40개가 전체 DAU의 83%를 차지하는 구조와 롱테일 앱 불리 구도
- 구조화된 메타데이터 부족에 따른 추천 후보군 확대와 정교화 어려움

### 2. 운영 방식이 수작업 중심이라 확장성이 낮음

- CP 직접 관리 부재에 따른 CBD 운영팀의 공식 홈페이지 확인 기반 수기 등록·수정 구조
- 신규 MINI App 지속 생성 상황에서 기존 운영 방식의 데이터 품질·최신성 유지 비용 증가
- Category / Description / Text Badge 기준 시스템화 부재에 따른 탐색/추천 정책 확장 지연

### 3. 마이그레이션과 수집 체계가 동시에 정렬되어야 함

- 기존 앱 대상 migration/backfill 필요와 신규 앱 생성 시점 수집 체계 필요
- AOA Category, OA Category, Channel Description 간 해석 우선순위 불일치 시 오분류 위험
- 일부 상세 사양의 `DEV CHECK` 또는 `TBD` 잔존 상태

## 목표

- 메타데이터 수집·관리 구조를 자동화해 추천 및 탐색 품질을 제고
- 기존 Active MINI App 대상 migration/backfill 기반 데이터 풀 확대
- 신규 서비스 생성·편집 시점부터 필수 메타데이터 직접 입력 구조 구축
- 운영팀의 수동 관리 비용을 줄이고, Provider Self-Serve 방향으로 전환

## KPI / Expected Impact

| 지표 | 가설 / 목표 | 목표치 / 기준치 |
| --- | --- | --- |
| `기존 Active MINI App Backfill 완료율` | 마이그레이션으로 추천/탐색에 활용 가능한 데이터 풀을 확장 | `80% 이상` |
| `Top 100 MINI App 메타데이터 수집률` | 상위 앱의 메타데이터 누락을 줄여 추천 품질 개선 기반 확보 | `N% 이상` |
| `신규 MINI App 메타데이터 수집률` | 생성 시 필수 입력으로 신규 서비스 데이터 공백 제거 | `100%` |
| `정량 세부 수치` | OASIS 권한 확보 후 보강 예정 | `위키상 추가 수치 TBD` |

### Expected Impact

- 추천 및 탐색 고도화용 기반 데이터의 안정적 확보 효과
- 상위 앱 외 다양한 MINI App 발견 기회 확대 효과
- 운영팀의 수기 입력·수정 리소스 축소와 데이터 최신성 유지 부담 완화 효과
- 향후 Universal Search 결과 노출과 MINI Tab 탐색 공통 활용 가능 구조화 데이터 기반 확보

### 유저 리서치 결과 요약

- 위키 링크: [Research Result - Metadata Survey](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4194710994)
- 조사 목적: 추천/탐색 화면에서 `Description`, `Badge` 같은 metadata가 앱 이해도와 클릭 의향에 주는 영향 확인
- 조사 방식: `Online Survey (Formine) + OpenChat 자문단`
- 응답자 수: 총 `149명`
- 응답자 구성: `Heavy User 30명`, `Existing User 75명`, `Non-User 44명`

| 항목 | 결과 | 해석 |
| --- | --- | --- |
| Metadata 유무 | 클릭 의향 `28.2% → 60.4%`, `+32.2%p` | 앱 이름과 아이콘만 보여줄 때보다 metadata를 함께 보여줄 때 클릭 의향이 크게 상승 |
| 여성 반응 | `27.3% → 66.2%`, `+38.29%p` | 여성 유저가 설명 정보에 더 크게 반응 |
| Existing / Non-User 반응 | Existing User `+33.3%p`, Non-User `+31.8%p` | MINI App 사용 경험이 적은 유저일수록 설명 정보가 진입 장벽을 낮추는 역할 |
| 문구 길이 선호 | 짧은 문구 `49%`, 긴 문구 `31.5%` | 길게 설명하는 문장보다 짧고 바로 이해되는 문구가 더 효과적 |
| 메시지 유형 선호 | 게임 예시 `혜택형 53.7%`, 레스토랑 예시 `혜택형 67.8%` | 가치 설명이나 기능 설명보다 `포인트`, `할인`, `쿠폰` 같은 즉시 혜택 문구가 더 강함 |
| 처음 보는 앱 선택 기준 | `서비스 설명 문구 36.3%`, `리뷰/별점 21.4%`, `사용자 수/인기도 15.7%`, `사용 맥락 14.1%` | 설명 정보가 1순위이고, 신뢰 신호와 인기도 정보도 같이 중요 |
| MINI Tab 탐색 시 필요 정보 | `혜택 정보 23.8%`, `앱 설명 23.0%`, `리뷰/평점/이용자 수/랭킹 13.7%` | 탐색 단계에서도 설명과 혜택 정보가 핵심이고, 신뢰 지표는 후순위지만 의미 있음 |

- `Description`은 `Phase 1` 필수 수집 항목으로 유지할 근거가 충분한 상태
- `Text Badge`는 일반 태그보다 `할인`, `포인트`, `쿠폰`, `첫 이용 혜택`처럼 바로 이득이 보이는 문구 방향이 더 적합한 상태
- `리뷰 / 별점 / 사용자 수 / 인기도`는 `Phase 2` 추가 메타데이터 후보로 우선 검토할 가치가 있는 상태
- `Heavy User`는 신뢰 신호와 인기도를, `Existing User / Non-User`는 앱 설명을 더 중요하게 보는 차이가 있어 추후 탐색 화면 우선순위 설계에도 참고 가능

## 사양

### 1. 데이터 마이그레이션과 단계적 Backfill

| 항목 | As-Is | To-Be |
| --- | --- | --- |
| 기존 서비스 데이터 | 수기 운영값 중심, 누락 많음 | 기존 운영 데이터 + AI/룰 기반 migration으로 단계적 보강 |
| Description | 운영팀이 직접 작성 | `Channel Description` 활용, Gemini Gem 배치 생성으로 21자 이내 `description2` 보완 |
| Category | 일관된 구조 부족 | `OA Category + LIFF Description`을 참고해 LIFF Admin 추천 Category로 분류 |
| Text Badge | 운영 기준 의존 | `260624 Updated` 기준 이번 Data Migration scope에서 제외 |

#### 마이그레이션 방향

- `Phase 1`의 기존 추천 영역 필수 메타데이터 중 `Description / Category` migration/backfill 집중 방향
- `Description`의 정확도 우선, 비어 있는 앱 중심 적용과 부적절 케이스 수동 검수 큐 이관 원칙
- 기존 위키 기준 Category는 `Description + AOA Category + OA Category` 신호 조합으로 추론하는 방향이었으나, `2026-06-17` Slack 기준으로는 LIFF Admin 추천 Category 생성 흐름을 별도 우선 추적
- `2026-06-17` Slack follow-up 기준 Category 마이그레이션은 LIFF Admin 추천 영역의 카테고리값을 생성하는 용도로 분리
  - 화면 기준 후보: `Restaurants`, `Games`, `Promotions`, `Entertainment`, `Shopping`, `Lifestyle`, `HealthCare`
  - 예시 1: `oa_industry_category_name = 飲食店・レストラン`이면 `Restaurants`로 1:1 매칭 후 MINI App Category로 등록
  - 예시 2: `oa_industry_category_name = 美容・サロン`이면 직접 매칭이 어려우므로 `Lifestyle` 후보로 두고 `LIFF Description`을 참고해 확정
  - LIFF Admin에서 실제 관리 중인 Category 목록은 별도 확인 후 Excel로 수신 필요
- `2026-07-10` Slack 기준 AI Category는 신규 Category 값을 만들지 않고, 현재 Trending Now에 표시되는 기존 Category 값으로 매핑하는 방식으로 확인
- Category 값이 생성되면 해당 Category에 표시 가능한 MINI App 수가 늘어나는 구조로 이해
- Category 내 MINI App 표시 순서는 이번 프로젝트에서 새로 정의하지 않음
  - 현재 LIFF Admin은 사람이 표시 순서를 지정하는 사양
  - AI Category 생성으로 pool은 확대하되, 노출 방식은 기존 LIFF Admin 수동 정렬 및 노출 방식 유지
  - Trending Now 추천 로직과 자동 정렬은 별도 프로젝트로 분리
- `Text Badge`는 데이터 정합성 검토 결과와 최신 scope 기준 이번 마이그레이션 대상에서 제외

#### Channel Description 생성 방법론 확정 기준

- 기준 위키: `202605 MINI - MINI Metadata Enrichment (Channel Description)` (`pageId=4134140714`, `v13`)
- 목적: 기존 `Channel Description`을 추천 영역에서 바로 읽을 수 있는 21자 이내 짧은 설명으로 변환
- 입력 데이터: `chgw.channel`에서 추출한 `channel_id`, `name`, `description` 테이블
- 파일 형식: `csv`도 가능하나, 검증 과정에서는 `tsv`가 중간 중단이 적어 더 안정적이었던 상태
- 실행 도구: [생성 전용 Gemini Gem](https://gemini.google.com/gem/85ad668b7723)
- 실행 방식: 테이블 파일 업로드 후 `description`을 row 단위로 요약 생성
- 출력 방식: `description` 옆에 `description2` 컬럼 추가 후 테이블 파일로 출력
- 길이 기준: 각 `description2`는 21자 이내
- 브랜드명 기준: 필요한 경우 브랜드명 사용 가능, 단 `WANDA`, `SABON`처럼 원문 브랜드 표기는 임의 변환하지 않는 기준
- 입력 검증: 테이블 미업로드 또는 `channel_id`, `name`, `description` 3개 컬럼 미충족 시 적절한 테이블 파일 업로드 요청
- 품질 검수: `description2` 생성 여부 확인, 일반적이고 특징 없는 설명문이 대량 생성되면 실패로 판단
- 프롬프트 운영 원칙: 규칙을 많이 넣은 UX copywriter형 프롬프트보다 짧고 단순한 프롬프트가 앱별 특징을 더 잘 반영한 결과
- 재현성 메모: 생성 결과는 매번 완전히 동일하지 않을 수 있으므로, 최종 사용 전 파일 단위 검수 필요

#### 플랫폼 요구사항

| No | Description | History |
| --- | --- | --- |
| `001` | **Description / Category 공통 필드 구성**<br>JP / TW / TH에서 공통으로 사용할 수 있는 Description 및 Category 필드 구성 필요<br>현재 TW / TH에서는 해당 데이터를 활용하지 않더라도, 향후 국가별 확장 시 동일한 필드 구조를 사용할 수 있어야 함 |  |
| `002` | **Description Migration**<br>사전에 정의된 Methodology에 따라 Description 데이터를 생성하고, 생성 결과를 Description 필드에 반영할 수 있어야 함 |  |
| `003-1` | **Category Migration**<br>사전에 정의된 Methodology에 따라 Category 데이터를 분류하고, 분류 결과를 Category 필드에 반영할 수 있어야 함 |  |
| `003-2` | **분류 불가 Category 처리**<br>Category를 판단할 수 없는 데이터는 임의 분류하지 않고 null 값으로 유지해야 함<br>null 값은 추천 로직 대상에서 제외될 수 있어야 함<br>CBD 담당자와 협의된 기준을 따름 | `ref. Slack` |
| `004-1` | **추가 일괄 업데이트 지원**<br>Developer Console의 메타데이터 관리 기능이 출시되기 전까지, 누락되거나 변경된 메타데이터를 추가 배치로 업데이트할 수 있어야 함<br>초기 마이그레이션 이후에도 1~2회 수준의 추가 배치 업데이트를 수행할 수 있어야 함<br>추가 배치는 요청 기반으로 수행할 수 있어야 함 |  |
| `004-2` | **업데이트 대상 데이터 추출**<br>Description 또는 Category 값이 비어있는 MINI App을 추출할 수 있어야 함<br>신규 등록된 MINI App을 기준으로 업데이트 대상을 선별할 수 있어야 함 |  |
| `004-3` | **재생성 / Backfill 지원**<br>기존 생성 로직 및 프롬프트를 활용하여 Description과 Category를 재생성할 수 있어야 함<br>재생성 결과를 기존 데이터 필드값에 반영할 수 있어야 함 |  |
| `005` | **기존 값 보호 정책**<br>기존에 Description 또는 Category 값이 이미 존재하는 경우, 기본적으로 기존 운영값을 유지해야 함<br>초기 마이그레이션 및 추가 배치 업데이트는 빈 값 보완을 기본 원칙으로 해야 함 |  |
| `006` | **롤백 / 재처리 기준**<br>잘못된 배치 결과가 반영된 경우 이전 값으로 복구할 수 있어야 함<br>이를 위해 업데이트 전 백업 테이블 또는 batch_id 기준 복구 방식을 제공해야 함 |  |
| `007` | **업데이트 이력 관리**<br>Description / Category 배치 업데이트의 실행 시점, 대상 범위, 생성 방식, 반영 결과를 이력으로 저장해야 함<br>데이터 문의나 재처리 시 어떤 배치에서 생성·반영된 값인지 확인할 수 있어야 함<br>예: 실행 일시, 대상 국가, 전체 대상 건수, 반영 완료 건수, 미반영 건수, batch_id 등 |  |
| `008` | **데이터 업데이트 요청 권한 및 절차**<br>Developer Console 출시 전 추가 데이터 업데이트 요청은 PM이 수행할 수 있어야 함<br>배치 수행 전 PO 및 CBD 담당자와 대상 범위와 실행 일정을 협의할 수 있어야 함 |  |
| `009` | **단계적 마이그레이션 / 롤아웃 기준 제안**<br>Description / Category 마이그레이션은 전체 데이터를 한 번에 반영하지 않고, 단계적으로 반영할 수 있어야 함<br>단계 기준은 DAU, 추천 영역 영향도, 데이터 처리량, 추천 로직 반영 시 서버 부하 가능성을 고려해 Server / Data 담당자가 제안해야 함<br>각 단계별 반영 후 데이터 품질, 추천 로직 영향, 시스템 부하 가능성을 확인한 뒤 다음 단계로 확대 |  |

#### 단계적 롤아웃 방향

- 전체 일괄 반영보다 단계적 롤아웃을 우선 검토
- 초기 대상은 DAU 또는 추천 영역 영향도가 높은 MINI App부터 선별하는 방향
- 단계 기준은 PM이 고정하지 않고 Server / Data 담당자에게 제안 요청 필요
- 단계별 반영 후 데이터 품질과 시스템 부하 가능성 확인 필요
- 추천 로직 영향은 이번 프로젝트에서 직접 해결하지 않고 별도 추천 로직 프로젝트의 검토 항목으로 분리
- 다음 단계 확대 전 batch 이력과 반영 결과 확인 필요

### 2. Developer Console 수집 체계와 신규 서비스 정책

| 항목 | As-Is | To-Be |
| --- | --- | --- |
| 생성 시 입력 | 메타데이터 구조적 수집 부재 | Create API에서 `Description`, `Category` 입력 체계 우선 검토 |
| 편집 시 입력 | 기존 서비스는 값이 비어 있을 수 있음 | Update API로 직접 편집 가능, 필수값 미입력 시 업데이트 제한 |
| Category | 별도 필드 체계 미흡 | 단일 선택값, CMS 카테고리 목록 기반 |
| Text Badge | 운영 정의 중심 | 이번 Data Migration scope에서는 제외, Developer Console 장기 수집 항목은 별도 검토 |
| New 상태 | 수동 운영 | 신규 생성 서비스에 `NEW` 자동 부여 후 N일 뒤 자동 해제 방향 |

#### 주요 규칙

- `Description` 최대 21자 권장, 특수문자와 입력 규칙 제한
- `Description` 생성 prompt는 별도 위키(`pageId=4134140714`) 기준으로 관리
- `Category` 단일 선택만 허용
- `Text Badge`는 이번 Data Migration scope 제외, 향후 Developer Console 입력 항목으로 별도 검토 가능
- 기존 서비스 메타데이터 공란 허용과 편집 진입 시 null 상태 반환 가능 구조
- CMS 동기화 시점, Patch 방식, Audit Log 필드 등의 일부 `DEV CHECK` 잔존 상태

### 3. 향후 확장 방향

| 항목 | 현재 | 향후 방향 |
| --- | --- | --- |
| Self-Serve | 운영팀 개입 비중 큼 | CP 직접 입력·수정 구조 확대 |
| 수집 항목 | Category / Description / Text Badge 중심 | 유저 리서치 결과에 따라 신규 메타데이터 항목 추가 |
| 추천 활용 | Trending Now의 표시 대상 pool 확대 중심 | 추천 로직과 자동 정렬은 별도 프로젝트에서 검토 |

#### 운영 메모

- `Phase 2`의 유저 리서치 결과 기반 추가 메타데이터 항목 확장 검토
- CP 직접 입력 난이도 높은 정보의 플랫폼 지원 구조 별도 설계 방향 제안 상태

## 영향 범위 / 의존성

- `CBD Developer Console`, `MINI PF Server`, `CMS`, `LIFF Admin`, `AOA / OA` data source 영향 범위
- AI 기반 Description 생성, Category 분류, `CBD` 수동 검수 프로세스 의존성
- 추가 배치 업데이트, 백업 테이블, batch_id 기반 이력 관리와 복구 방식 의존성
- 추천 pool 확대에 따른 기존 LIFF Admin 수동 정렬 운영 방식 확인 필요성
- Trending Now 추천 로직과 자동 정렬은 별도 프로젝트로 분리되므로, 본 프로젝트에서는 직접 구현 의존성에서 제외
- `CONSULTINGDD-248`, `PRIVACY-3666`, `GENAICONTACT-2306`, `Data Source for PIA Review` 후속 합의 의존성
- Gen AI review 진행을 위한 AI 모델, MINI PF 연동 방식, 데이터 전송 범위 확인 의존성

## 현재 확인 포인트

핵심은 `리뷰 종료`, `Category 범위 정리`, `rollout / 운영 방식 미확정`으로 나뉨

| 영역 | 현재 확인된 내용 | 남은 확인 / 액션 | 근거 |
| --- | --- | --- | --- |
| Target / 일정 | `2026/08/M`, 개발 `2026-07-15~2026-08-13`, QA `2026-08-14~2026-08-25`, 릴리즈 배포 `2026-08-26` | release checklist 작성, release checklist 확정 | `한눈에 보기`, `Source of Truth / Sync Basis`, `의사결정 히스토리` |
| Review gate | `DD / LY PIA / GenAI Contact` direct Jira 기준 종료 | scope 변경 시 DD / PIA / GenAI 재확인 | `Jira 협업 현황 요약` |
| GenAI 후속 | 내부 PoC 진행 가능, 실서비스 반영 시 `GENAICONTACT-2306` sub-task 기반 후속 상담 필요 | 실제 AI model, MINI PF 연동 방식, 데이터 전송 범위 정리 | `Jira 협업 현황 요약`, [플랫폼 실행 방식 thread](https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1782279692279919?thread_ts=1775721596.760729&cid=C08G6L1FFUJ) |
| Description | [Channel Description Methodology](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4134140714) `v13` 기준 21자 이내 `description2` 생성 방식 확정 | 실제 운영 적용 범위, 생성 결과 검수 주체, 검수 큐 연결 방식 확인 | `사양 > Channel Description 생성 방법론 확정 기준` |
| Category | 신규 Category 값을 만들지 않고 기존 Trending Now Category 값으로 매핑 | 실제 LIFF Admin Category 목록, 7개 Category 외 확장 여부, Promotions 세부 분류 가이드 정리 | [Description / Category thread](https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1777510893737409), [Category data review thread](https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1781744601153999) |
| Text Badge | `260624 Updated` 기준 이번 Data Migration scope에서 제외 | Developer Console 장기 수집 항목 포함 여부 별도 검토 | `적용 범위 / 비대상`, `사양` |
| 추천 노출 방식 | Category 생성으로 추천 pool은 늘리되, 노출 방식은 기존 LIFF Admin 수동 정렬 유지 | 추천 로직, 자동 정렬, MAU/DAU 기반 정렬은 별도 프로젝트 후보로 정리 | [Trending Now 추천 앱 운영 방식 thread](https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1783904938775139), `의사결정 히스토리` |
| 단계적 rollout | 전체 일괄 반영보다 단계적 rollout 우선 검토 | DAU, 추천 영역 영향도, 데이터 처리량, 서버 부하 기준을 Server / Data 담당자에게 제안 요청 | `사양 > 단계적 롤아웃 방향` |
| Developer Console | Console 수집 체계가 아직 구체화되지 않아 신규 MINI App metadata 공백 가능성 존재 | Console update 일정, 마이그레이션 전 선반영 가능 여부, 지연 시 정기 보완 방식 확인 | [Developer Console schedule thread](https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1782963960411519) |
| 추가 batch / 복구 | 초기 migration 이후 추가 batch와 batch_id 기반 수동 복구 방향 | 추가 batch 가능 횟수, 요청 주체, 승인 절차, backup / log 필드 범위 확정 | `사양 > 플랫폼 요구사항` |
| Support matrix / UI detail | region / LIFF type / channel type support matrix와 UI 세부값 일부 공란 | `Release Checklist`, `Error Code`, `CMS 동기화 시점`, `Patch 방식`, `Audit Log`, XLT 문구 보강 | `지원 범위 / 롤아웃 조건` |

## 지원 범위 / 롤아웃 조건

- 생성 시점 수집 체계의 `Login Channel`과 `MINI App Channel` Create / Update API 포함 방향
- 프로젝트 도입 이전 생성분 포함과 값 공란 허용 후 편집 채움 구조의 기존 서비스 정책
- 신규 생성 서비스 적용 `NEW` 자동 부여 정책과 유지 기간 `N일`의 `TBD` 상태
- region / LIFF type / channel type 별 support matrix 존재와 실제 지원 값 공란 상태

## 현재 기준으로 알아둬야 할 미확정 사항

| 우선순위 | 미확정 항목 | 왜 중요한지 | 필요한 결정 / 확인 |
| --- | --- | --- | --- |
| P0 | Release checklist | release 판단 기준 | `2026-08-26` 릴리즈 배포 기준 checklist 작성, `2026/08/M` 기준 확정 |
| P0 | 단계적 rollout 기준 | 대량 반영 리스크와 서버 부하 판단 | DAU, 추천 영향도, 처리량, 다음 단계 확대 조건 |
| P0 | 실제 AI model / MINI PF 연동 방식 | GenAI 실서비스 후속 review 필요 조건 | 개발 framework 공유, GenAI sub-task 진행 여부 |
| P0 | 추가 batch 운영 방식 | 신규 MINI App metadata 공백 방지 | 추가 batch 가능 횟수, 요청 주체, 승인 절차 |
| P1 | Rollback / 재처리 범위 | 잘못 반영된 metadata 복구 필요 | batch_id, backup table, log 필드, 수동 복구 기준 |
| P1 | Developer Console 일정 | 장기 수집 체계와 중복 보완 작업 영향 | 10월 이후 계획, 마이그레이션 전 선반영 가능 여부 |
| P1 | Category 운영 가이드 | 오분류와 운영 Category 불일치 방지 | 7개 Category 고정 여부, Promotions / Lifestyle 세부 기준 |
| P1 | LIFF Admin Category 실제 목록 | migration 결과가 운영 목록과 맞는지 확인 필요 | 운영/노출 Category 차이, revised file 리뷰 |
| P2 | `NEW` 자동 해제 기간 | 신규 서비스 노출 정책 완성 필요 | `N일` 값 확정 |
| P2 | UI / API 세부값 | QA와 개발 구현 기준 완성 필요 | XLT, Placeholder, Tip, Error Code, CMS 동기화 시점, Patch 방식, Audit Log |
| P2 | Support matrix | 적용 범위 문서 완성 필요 | region / service type / channel type 값 채움 |

## 의사결정 히스토리

### 2026-07-02~2026-07-03 Marked 사양 업데이트 근거

| 일자 | Slack 근거 | 의사결정 / 사양 반영 | 히스토리 메모 |
| --- | --- | --- | --- |
| `2026-07-02` | `C08G6L1FFUJ / 1782963551.575789`, `C08G6L1FFUJ / 1783086780.615319` | `AI 생성 데이터`와 `User 입력 데이터`를 구분해 관리하고, 롤백 기능은 별도 제공하지 않으며, 데이터 수정은 LIFF Admin 운영 방식으로 처리 | 위키 History의 `260702 Updated`에 반영된 신규 데이터 필드, AI/User 운영 워크플로우, 롤백 정책의 직접 근거. `1783086780.615319`는 KST 기준 2026-07-03 follow-up이나 260702 업데이트 배경으로 함께 보관 |
| `2026-07-02` | `C08G6L1FFUJ / 1782963551.575789` | Category 마이그레이션 최종안과 데이터 생성 테스트 완료 내용을 기획 위키에 반영 | 위키 History의 `Category migration verification completed` 근거 |
| `2026-07-03` | `C08G6L1FFUJ / 1783038600.281419`, `C08G6L1FFUJ / 1783086780.615319` | 메타데이터 생성은 비정기적으로 여러 번 실행할 수 있어야 하며, 단계적 롤아웃, TW/TH 확장, Developer Console 일정 불일치 대응을 고려 | 위키 History의 `260703 Updated / Clearly Define Migration Targets` 근거 |
| `2026-07-03` | `C08G6L1FFUJ / 1783038600.281419`, `C08G6L1FFUJ / 1783086780.615319` | 현재 생성 대상은 `Category`와 `Description`이며, 두 값이 모두 없는 MINI App을 1차 대상으로 보되 향후 각 데이터가 없는 경우 해당 데이터를 생성할 수 있는 전제 필요 | Migration Targets 명확화와 추가 batch / backfill 전제의 근거 |
| `2026-07-07` | `C08G6L1FFUJ / 1783409177.664789` | `User Desc > AI Desc` 우선순위 적용, User Desc가 없고 AI Desc가 있으면 AI Desc를 Description 값으로 사용, CP가 직접 수정한 경우 User Desc로 저장 | AI/User Description 운영 워크플로우 상세화 근거 |
| `2026-07-07` | `C08G6L1FFUJ / 1783409177.664789` | AI Category는 현재 Trending Now에서 쓰는 추천 Category 값으로 매핑하고, 기존 Category와 같은 성격의 데이터로 활용해 추천 pool을 확대 | AI Category 운영 정책과 추천 pool 확대 목적의 근거 |
| `2026-07-07` | `C08G6L1FFUJ / 1783409177.664789` | AI Category를 별도 Category로 추가하거나 기존 Category 리스트 끝에 새 항목으로 만들 필요는 없고, 기존 Category 운영 사양을 따르는 방향 | 신규 Category 값 미생성과 기존 Category 매핑 원칙의 근거 |
| `2026-07-20` | Primary wiki `v46 / 260720 Updated` | 7월 7일 논의 후 누락됐던 사양을 위키 본문에 추가 반영 | 누락 사양이 primary wiki에 반영된 상태이므로 이후 sync 기준은 v46 |

### 2026-07-09~2026-07-13 추천 로직 분리 결정

| 일자 | Slack 근거 | 의사결정 / 사양 반영 | 히스토리 메모 |
| --- | --- | --- | --- |
| `2026-07-09` | `C08G6L1FFUJ / 1783597592.996209` | AI로 보완된 Category가 추천 영역 리스트에 표시되는지, 별도 제어가 필요한지 확인 필요 | Category pool 확대가 실제 노출 리스트와 표시 순서 논의로 이어진 출발점 |
| `2026-07-10` | `C08G6L1FFUJ / 1783671990.003499`, `C08G6L1FFUJ / 1783672539.374909` | 현재 LIFF Admin은 사람이 표시 순서를 지정하는 사양이며, PM은 표시 순서 로직이 별도로 있을 것으로 오해한 상태였음 | 기존 운영 사양 확인과 PM 내부 판단 필요성이 드러난 지점 |
| `2026-07-10` | `C08G6L1FFUJ / 1783673558.041229` | Universal Search 정렬 로직 재사용은 Search DB 반영과 검색 품질 영향 가능성이 있어 별도 방식 검토와 비용 산정 필요 | 추천 로직을 현재 프로젝트에 넣기 어려운 기술/운영 제약 근거 |
| `2026-07-13` | `C08G6L1FFUJ / 1783905532.780079` | 본 프로젝트는 메타데이터 확보를 통해 추천 대상 MINI App pool을 확대하는 데 집중하고, Trending Now 추천 로직은 별도 프로젝트로 분리 | 추천 로직 한계를 감안하고 현재 프로젝트는 pool 확대까지만 진행한다는 최종 방향 |
| `2026-07-13` | `C08G6L1FFUJ / 1783915728.561359` | Category 생성은 이번 범위에서 진행하되, 노출 방식은 기존과 동일하게 LIFF Admin 수동 정렬 및 노출 방식을 유지 | Category 데이터 생성과 추천 로직 개발을 분리한 최종 사양 |
| `2026-07-13` | `C08G6L1FFUJ / 1783915910.355989` | Onoue-san이 위 분리 방향을 확인 | 추천 로직 분리 결정의 협업 확인 근거 |
| `2026-07-14` | `C08G6L1FFUJ / 1784019450.359519` | 개발은 `2026-07-15`부터 시작하고, `2026-08-26` LIFF server release 일정에 맞춰 배포 목표를 잡음 | 개발 기간과 배포 목표를 로컬 추적 일정에 반영한 직접 근거 |
| `2026-07-16` | `사용자 직접 업데이트` | 개발 종료일은 `2026-08-13`, QA 기간은 `2026-08-14~2026-08-25`, 릴리즈 배포일은 `2026-08-26`로 관리 | QA 시작 전 개발 종료 기준과 릴리즈 배포일을 로컬 추적 일정에 반영 |

- 이번 프로젝트의 추천 관련 목적은 `메타데이터 확보 → 기존 Trending Now Category에 매핑 가능한 MINI App 수 증가 → 추천 pool 확대`까지로 정리
- `어떤 앱을 어떤 순서로 자동 추천/정렬할지`는 본 프로젝트의 직접 범위가 아니라 별도 추천 로직 프로젝트의 검토 범위
- 단기 노출 방식은 기존 LIFF Admin 수동 정렬 및 노출 방식을 유지
- Universal Search Phase 2 로직 재사용은 후보로 언급됐지만, Search DB 반영과 검색 품질 영향 가능성 때문에 본 프로젝트의 즉시 적용 범위에서는 제외

## 사양변경사항

### 위키에 명시된 변경 이력

| 일자 | 내용 | 비고 |
| --- | --- | --- |
| `2026-03-12` | `Create a WIKI` | 최초 생성 |
| `2026-04-06` | `UX research update`, `Data migration checklist update`, `CBD Developer Console requirements summary` | 일반 업데이트 |
| `2026-04-09` | `Updated requirements for data migration`, `Updated requirements for the Category data field` | `260409 Updated` |
| `2026-04-30` | `Updated a Detailed Feasibility Check` | `260430 Updated` |
| `2026-05-07` | `Updated Data Source for PIA Review` | `260507 Updated` |
| `2026-06-24` | `Update the data migration approach and platform outcomes based on the data consistency validation results`, `Draft the release rollout strategy`, `Exclude the Text Badge item from the scope` | `260624 Updated` |
| `2026-07-02` | `Update the specifications based on the outcomes of the June 30 meeting`, `Add new data fields and define the operational workflow (AI/User) and rollback policy`, `Category migration verification completed` | `260702 Updated` |
| `2026-07-03` | `Clearly Define Migration Targets` | `260703 Updated` |
| `2026-07-20` | `Updated the WIKI to include the specifications discussed on July 7 that were accidentally omitted` | `260720 Updated` |

### 보조 추적 기준

- 현재 확인 페이지 버전은 `v46`, latest marked history는 `2026-07-20 / 260720 Updated` 기준
- `2026-07-16` WIKI v43 이후 `LIFF-1552`와 QA 담당자 추가 상태 유지
- 리뷰 gate는 `2026-07-15` direct Jira 기준 `CONSULTINGDD-248 Closed`, `PRIVACY-3666 Done`, `GENAICONTACT-2306 Closed` 상태
- Slack 기반 결정 근거는 `Communication Channels`와 `의사결정 히스토리` 우선 확인
- 링크 기준 문서는 `Related Documents`, Slack 기준 thread는 `Communication Channels` 우선 확인

## 다음 액션

| 우선순위 | Action | 확인 대상 | 근거 |
| --- | --- | --- | --- |
| P0 | Target version과 release checklist 확정 | PM / Server / Data | `현재 기준으로 알아둬야 할 미확정 사항` |
| P0 | 실제 AI model과 MINI PF 연동 방식 정리 | Server / Data / GenAI review 담당 | `Jira 협업 현황 요약`, `현재 확인 포인트` |
| P0 | 단계적 rollout 기준 제안 수신 | Server / Data | `사양 > 단계적 롤아웃 방향` |
| P1 | 추가 batch 운영 기준 확정 | PM / PO / CBD / Server | `사양 > 플랫폼 요구사항` |
| P1 | batch_id / backup / log 기반 복구 기준 확정 | Server / 운영 담당 | `현재 확인 포인트` |
| P1 | Category 운영 가이드 보강 | PM / CBD / Data | `현재 기준으로 알아둬야 할 미확정 사항` |
| P1 | 추천 로직 별도 프로젝트 사전 검토 항목 정리 | PM / Search 또는 추천 담당 | `2026-07-10~2026-07-13 Category / 추천 로직 의사결정` |

## Source of Truth / Sync Basis

| Source | Current Basis | When It Wins | Last Checked |
| --- | --- | --- | --- |
| Primary Wiki | [pageId=3854116559 / v46](https://wiki.workers-hub.com/pages/viewpage.action?pageId=3854116559) | `최신 사양 본문, History Marked, scope 기준` | `2026-07-20` |
| Direct Jira | [LINEPLAN-82441](https://jira.workers-hub.com/browse/LINEPLAN-82441), [LIFF-1552](https://jira.workers-hub.com/browse/LIFF-1552), [CONSULTINGDD-248](https://jira.workers-hub.com/browse/CONSULTINGDD-248), [PRIVACY-3666](https://jira.workers-hub.com/browse/PRIVACY-3666), [GENAICONTACT-2306](https://jira.workers-hub.com/browse/GENAICONTACT-2306) | `리뷰 상태, 담당, 티켓 종료 여부 기준` | `2026-07-16` |
| Slack / Meeting | `Communication Channels`에 정리된 주요 thread | `위키에 아직 반영되지 않은 최신 결정과 협업 맥락 기준` | `2026-07-15` |
| Roadmap / Scrum | [Roadmap](https://wiki.workers-hub.com/pages/viewpage.action?pageId=3699295481), `pageId=3929819931`, [ongoing.md](/Users/user/aiwork/md/me/ongoing.md) | `active project 상태와 주간 진행 상황 보조 기준` | `2026-07-20` |
| Figma / Design | `확인 필요` | `화면 UI 기준이 별도 확정된 경우 화면 상세 기준` | `확인 필요` |
| Local Notes | `jira-tracking.md`, `pia-legal-slack.md`, `recommendation-logic-concept.md` | `Jira / Slack 상세 히스토리와 해석 보조 기준` | `2026-07-15` |

## Related Documents

| Type | Document | Role | Latest Basis |
| --- | --- | --- | --- |
| Project Wiki | [Metadata Enrichment Wiki](https://wiki.workers-hub.com/pages/viewpage.action?pageId=3854116559) | `기획/사양 기준` | `v46 / 260720 Updated 누락 사양 반영` |
| Roadmap | [1. On-going Projects & Roadmap](https://wiki.workers-hub.com/pages/viewpage.action?pageId=3699295481) | `PIC active project 상태 보조 기준` | `v152 / Metadata DEV REVIEW, target TBD` |
| Figma / Design | `확인 필요` | `디자인/화면 기준 존재 여부 확인` | `확인 필요` |
| Jira | [LINEPLAN-82441](https://jira.workers-hub.com/browse/LINEPLAN-82441) | `Plan ticket / 프로젝트 추적` | `In Progress / 2026-04-13 updated` |
| Jira | [LIFF-1552](https://jira.workers-hub.com/browse/LIFF-1552) | `LIFF Epic / Server 구현 추적` | `In Progress / 2026-07-16 created` |
| Jira | [CONSULTINGDD-248](https://jira.workers-hub.com/browse/CONSULTINGDD-248) | `DD 리뷰` | `Closed / 2026-07-07 updated` |
| Jira | [PRIVACY-3666](https://jira.workers-hub.com/browse/PRIVACY-3666) | `LY PIA 리뷰` | `Done / 2026-06-24 updated` |
| Jira | [GENAICONTACT-2306](https://jira.workers-hub.com/browse/GENAICONTACT-2306) | `GenAI 활용 리뷰` | `Closed / 2026-05-18 updated` |
| Related Wiki | [메타 데이터 관리 자동화 Reference Research](https://wiki.workers-hub.com/pages/viewpage.action?pageId=3965273073) | `Developer Console / 경쟁사 리서치 근거` | `위키 링크 기준` |
| Related Wiki | [PIA Request Summary](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4099362335) | `PIA 데이터 소스 설명 기준` | `Jira comment에서 최신 기준으로 참조` |
| Related Wiki | [Channel Description Methodology](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4134140714) | `Description 생성 방법론` | `v13 / 21자 description2 생성 방식` |
| Related Wiki | [Research Result - Metadata Survey](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4194710994) | `유저 리서치 근거` | `v102 / metadata 클릭 의향 근거` |
| Local Note | [jira-tracking.md](/Users/user/aiwork/md/2026/Metadata%20Enrichment/jira-tracking.md) | `Jira 협업 히스토리` | `direct Jira 재확인 필요` |
| Local Note | [pia-legal-slack.md](/Users/user/aiwork/md/2026/Metadata%20Enrichment/pia-legal-slack.md) | `PIA / Legal Slack 히스토리` | `Slack thread 보조 기준` |

## Communication Channels

| Thread | Topic | 핵심 요약 | 현재 결론 / 반영 위치 |
| --- | --- | --- | --- |
| [C08G6L1FFUJ / 1777428290](https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1777428290572859) | `PIA / GenAI review 정보 요청` | `PIA 검토에 필요한 데이터 취득 방식, 원천 시스템, 저장 위치, 연계 방식, AI 처리 방식 정리 요청` | `PIA와 GenAI review 분리 진행 / PIA 이력, Jira 요약, 의사결정 히스토리 반영` |
| [C08G6L1FFUJ / 1777428894](https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1777428893954749) | `Text Badge with AOA Category` | `AOA Category와 메시지 이력을 Text Badge 매칭에 쓸 수 있는지 확인` | `AOA 메시지만으로 안정적 매핑 어려움 / 확인 포인트와 히스토리 반영` |
| [C08G6L1FFUJ / 1777510894](https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1777510893737409) | `Description / Category 생성 방식` | `Channel Description 기반 Description 생성과 OA Category 기반 재분류 논의` | `Description은 21자 이내 생성, Category는 7개 추천 Category에 rule-based 매핑 / 사양 반영` |
| [C08G6L1FFUJ / 1780275191](https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1780275191236329) | `Metadata project status inquiry` | `리서치 이후 Category / Text Badge 진행 상태와 Description 연결 현황 확인` | `Description 임시 생성 준비, OA bot_mid 연결성 낮음 / 상태와 확인 포인트 반영` |
| [C08G6L1FFUJ / 1781669059](https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1781669058508069) | `Developer Console metadata collection` | `신규 MINI App 메타데이터 공백 방지를 위한 Console 일정과 정기 보완 필요성 확인` | `Console 수집 체계 구체화 전까지 정기 추가 프로세스 검토 필요 / 확인 포인트 반영` |
| [C08G6L1FFUJ / 1781744601](https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1781744601153999) | `Category data review` | `AI 생성 Category 리뷰, Other 제외, 운영 Category 재분류 기준 정리` | `Other 제외 후 운영 Category로 재분류 / 사양과 히스토리 반영` |
| [C08G6L1FFUJ / 1782963960](https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1782963960411519) | `Developer Console schedule alignment` | `Console update 일정, 1MM 공수, 8~9월 가능성, 정책 검토 부담 확인` | `10월 착수 가능성, 단기 LY-side 관리와 정기 보완 검토 / 확인 포인트 반영` |
| [C08G6L1FFUJ / 1783042018](https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1783042017777439) | `AI-generated data usage / CP notification` | `AI 생성 데이터 활용, CP 사전 안내, Developer Site News, 계약 리스크 논의` | `사전 안내와 UX/UI guideline 전제 검토, 사업 판단 필요 / 히스토리 반영` |
| [C08G6L1FFUJ / 1783904939](https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1783904938775139) | `Trending Now 추천 앱 운영 방식` | `LIFF Admin 추천 MINI App 표시 순서와 자동화 가능성 확인` | `현재는 수동 선정, 자동화는 별도 정렬 로직 필요 / 추천 로직 분리 결정 반영` |
| [C060CRYGM0V / 1782279510](https://group-workers-hub.slack.com/archives/C060CRYGM0V/p1782279510111309?thread_ts=1775543476.397369&cid=C060CRYGM0V) | `LY PIA 재실행 필요 여부` | `변경된 데이터 활용 위치가 기존 취급 정보 범위 안인지 재확인` | `취급 정보 변경이 없어 LYPIA 재실행 불필요 / Jira 요약과 히스토리 반영` |
| [C08G6L1FFUJ / 1782279692](https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1782279692279919?thread_ts=1775721596.760729&cid=C08G6L1FFUJ) | `플랫폼 실행 방식 / AI 모델` | `AI 연동을 프로덕션 환경에서 실행 가능한지와 동일 AI 모델 사용 여부 확인` | `프로덕션 실행 전제 가능, 실제 AI 모델 확인 필요 / 확인 포인트와 미확정 사항 반영` |

## 지난주 수행 업무 / 이번주 해야 할 일

- 기준 주간: `2026-07-13 ~ 2026-07-17`
- 업데이트 시각: `2026-07-20 09:04 KST`

### 지난주 수행 업무
- `2026-07-13`: Trending Now category 수동 순서 구조와 추천 로직 별도 프로젝트 분리 필요성 확인
- `2026-07-14`: Developer Console 수집 일정 한계와 단기 LY-side 관리안 검토
- `2026-07-15`: primary wiki, direct Jira 상태, 추천 로직 분리 기준을 로컬 문서에 반영
- `2026-07-16`: QA 담당자와 QA 기간 확인, `LIFF-1552` 공유 및 QA 담당자 follow-up 완료

### 이번주 해야 할 일
- Scout 회의 일정 arrange 및 QA 담당자에게 updated spec 공유
- 단기 표시 정보를 LY-side 관리로 둘지, Console 수집을 계속 추진할지 답변 정리
- 추천 로직 프로젝트 분리 범위와 DD/PIA 필요성 정리

### 주간 근거 파일
- [daily-wrap-up-2026-07-13-1800-kst_wrap_up.md](/Users/user/aiwork/md/daily/26-07-13/daily-wrap-up-2026-07-13-1800-kst_wrap_up.md)
- [daily-wrap-up-2026-07-14-1800-kst_wrap_up.md](/Users/user/aiwork/md/daily/26-07-14/daily-wrap-up-2026-07-14-1800-kst_wrap_up.md)
- [daily-wrap-up-2026-07-15-1006-kst_wrap_up.md](/Users/user/aiwork/md/daily/26-07-15/daily-wrap-up-2026-07-15-1006-kst_wrap_up.md)
- [daily-wrap-up-2026-07-16-1826-kst_wrap_up.md](/Users/user/aiwork/md/daily/26-07-16/daily-wrap-up-2026-07-16-1826-kst_wrap_up.md)

## 메모

- 사양 질문은 `사양`, `현재 확인 포인트`, `현재 기준으로 알아둬야 할 미확정 사항` 우선 참고
- 상태 질문은 `스킬 실행 시 업데이트 1줄 요약`, `한눈에 보기`, `상태 현황`, `다음 액션` 우선 참고
- 근거 링크는 `Related Documents`, `Communication Channels`, `Source of Truth / Sync Basis` 우선 참고
- 원문 미기재 값은 추정하지 않고 `TBD` 또는 `확인 필요` 유지
