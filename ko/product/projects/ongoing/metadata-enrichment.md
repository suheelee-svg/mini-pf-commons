---
name: "Metadata Enrichment"
status: "DEV REVIEW"
target: "26.15.0 (TBD)"
startDate: "2026-05-01"
endDate: "2026-07-21"
pic: "김소정"
domain: "PLATFORM"
expectedImpact: "Active MINI App Backfill 완료율 80%+"
wikiUrl: "https://wiki.workers-hub.com/display/CommunicationCompany/LINE+MINI+PF+-+Data+Platform+-+Metadata+Enrichment"
milestones:
  devStart: ""
  devEnd: ""
  qaStart: ""
  qaEnd: ""
owner: Jean.sjkim
last_updated: 2026-07-15
---

# Metadata Enrichment Spec & Status

- Local alias: `Metadata Enrichment`
- Year: `2026`
- PIC: `김소정`
- Document Category: `기획 사양 / 상태 추적 / 히스토리 기준 문서`
- Target Reader: `기획 / 개발 / QA / CBD 운영`
- Primary Source: `LINE MINI PF - Data Platform - Metadata Enrichment` (`pageId=3854116559`, `v40`)
- Related Docs: [pia-legal-slack.md](/Users/user/aiwork/md/2026/Metadata%20Enrichment/pia-legal-slack.md), [jira-tracking.md](/Users/user/aiwork/md/2026/Metadata%20Enrichment/jira-tracking.md), `PIA Request Summary (pageId=4099362335)`, `Developer Console research wiki`, `Research Result - Metadata Survey` (`pageId=4194710994`, `v102`), `Channel Description Methodology` (`pageId=4134140714`, `v13`), `Category data migration Slack` (`2026-06-17`), `Category rule review Slack` (`C08G6L1FFUJ / 1781744601.153999`), `Platform approach Slack` (`C08G6L1FFUJ / 1782279692.279919`), `Category display order Slack` (`C08G6L1FFUJ / 1775721596.760729`), `GENAICONTACT-2306`
- Status Supplements: `Confluence v40 final wiki`, [ongoing.md](/Users/user/aiwork/md/me/ongoing.md), direct Jira checks (`2026-07-03`), `Product 2-A Scrum - FY26.4~26.6 (pageId=3929819931)`, `Channel Description Methodology` (`pageId=4134140714`, `v13`), `Slack thread C08G6L1FFUJ / 1781744601.153999`, `PIA re-check Slack C060CRYGM0V / 1782274344.478749`, `PIA re-check completed Slack C060CRYGM0V / 1782279510.111309`, `Platform approach Slack C08G6L1FFUJ / 1782279692.279919`, `Category display order Slack C08G6L1FFUJ / 1775721596.760729`
- Source Updated At: `2026-07-10 Slack 기준 Category display order 논의 반영, AI Category 신규 값 미생성 및 Trending Now 기존 Category 매핑 원칙 확인`
- 스킬 실행 일자: `260710`

## 스킬 실행 시 업데이트 1줄 요약

- `v40 최종 위키 기준 DEV REVIEW 상태 유지`
- `260703 Updated 기준 Migration Targets 명확화 항목 반영`
- `260702 Updated 기준 신규 데이터 필드 추가, AI/User 운영 워크플로우 정의, 롤백 정책 명시, Category migration verification completed 항목 유지`
- `이번 Data Migration scope는 Description / Category 중심이며, Text Badge는 마이그레이션 대상에서 제외`
- `Description은 pageId=4134140714 v13 방법론 기준으로 21자 이내 description2 생성`
- `Category는 사전 정의된 methodology에 따라 분류하되, 판단 불가 데이터는 임의 분류하지 않고 null 유지`
- `AI Category는 신규 Category 값을 만들지 않고 Trending Now 기존 Category 값으로 매핑`
- `Category 내 MINI App 표시 순서는 미정이며, 현재 LIFF Admin은 사람이 순서를 지정하는 사양`
- `표시 순서는 PM 내부에서 MAU/DAU 기반 정렬, Universal Search Phase 2 정렬 로직 재사용, 내부 처리 순서 유지 중 검토 예정`
- `릴리즈는 전체 일괄 반영보다 단계적 롤아웃 방향이며, 단계 기준은 Server / Data 담당 제안 필요`
- `변경된 데이터 활용 위치는 취급 정보 변경이 없어 LYPIA 재실행 불필요로 법무 재검토 완료`
- `플랫폼 방식은 프로덕션 환경 실행 전제이며, 사전 검증과 동일한 AI 모델 확인 후 Gen AI review 진행 필요`
- `롤백은 별도 UI / 자동 복구보다 batch_id / 백업 / 로그 기반 수동 복구 방향으로 PM 내부 검토 예정`

## 한눈에 보기

| 항목 | 내용 |
| --- | --- |
| 기획서 상태 | `DEV REVIEW` |
| 상태 현황 | `DEV REVIEW`, `DD Reopened`, `260703 Updated 반영`, `Migration Targets 명확화`, `260702 Updated 반영`, `신규 데이터 필드 추가`, `AI/User 운영 워크플로우 정의`, `Category migration verification completed`, `Category display order 논의 중`, `Text Badge scope 제외`, `LYPIA 재실행 불필요 확인`, `프로덕션 실행 전제` |
| 타겟 버전 | `26.15.0 (TBD)` |
| 타겟 일정 메모 | `Feasibility Check in Progress` |
| 관련 티켓 | `LINEPLAN-82441`, `CONSULTINGDD-248`, `PRIVACY-3666`, `GENAICONTACT-2306` |
| 관련 승인/체크 | `DD: Reopened (CONSULTINGDD-248)`, `LY PIA: Done / 재실행 불필요`, `AI: Closed / PoC Approved / 실서비스 방식 확정 후 추가 review`, `Release Checklist: TBD` |
| 핵심 변화 축 | `Description / Category 마이그레이션`, `공통 데이터 필드`, `추가 배치 업데이트`, `기존 값 보호`, `Category 표시 순서`, `롤백 / 이력 관리`, `단계적 롤아웃` |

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
- 추천 알고리즘 고도화 자체와 `Phase 2` 신규 메타데이터 확장은 직접 구현 밖 후속 범위
- `Target Version`은 `26.15.0 (TBD)`로 업데이트됐고, 단계별 반영 기준과 일부 `DEV CHECK / TBD` 값은 미확정 상태

## 상태 현황

- 위키 문서 자체 상태 `DEV REVIEW`
- 로컬 추적 기준 현재 프로젝트 상태 `DEV REVIEW`, 타겟 버전 `26.15.0 (TBD)`
- `2026-07-03` 기준 최종 위키 버전은 `v40`
- `260624 Updated` History 기준 `Data Migration approach`, `platform outcomes`, `release rollout strategy` 초안이 반영된 상태
- `260702 Updated` History 기준 신규 데이터 필드 추가, `AI/User` 운영 워크플로우 정의, 롤백 정책 명시, Category migration verification completed 반영 상태
- `260703 Updated` History 기준 Migration Targets 명확화 항목 반영 상태
- `260624 Updated` History 기준 Text Badge item은 이번 마이그레이션 scope에서 제외된 상태
- direct Jira 기준 `CONSULTINGDD-248`은 `Reopened`, `PRIVACY-3666`은 `Done`, `GENAICONTACT-2306`은 `Closed` 상태
- `GENAICONTACT-2306` 기준 내부 PoC 범위의 진행 승인은 완료됐고, 실제 서비스 반영 시에는 기존 티켓의 `sub-task` 형태로 추가 AI 상담이 필요한 상태
- 변경된 데이터 활용 위치는 취급 정보 변경이 없어 LYPIA 재실행 불필요로 법무 재검토 완료
- AI 사용 모델과 MINI PF 연동 방식이 구체화되면 Gen AI review를 추가 진행해야 하는 상태
- roadmap / scrum supplement에는 이전 표현이 남아 있을 수 있으나, review 상태는 direct Jira 최신 결과를 우선 반영한 상태
- `2026-04-07` PIA / Legal 사전 상담 thread 시작 후 `CONSULTINGDD-248` 생성, `2026-05-07` 기준 `PRIVACY-3666` 생성 및 PIA 정리 위키 재공유 완료
- `2026-05-08` 기준 `GENAICONTACT-2306` 생성 후 `2026-05-15` 기준 PoC 승인과 후속 상담 조건 정리까지 완료된 상태
- `2026-05-29` 유저 자문단 리서치 선공유와 `Research Result - Metadata Survey` (`pageId=4194710994`) 기준 `Description`, 혜택형 문구, `리뷰 / 별점` 같은 신뢰 신호가 사용 의사에 영향을 준다는 근거를 확보한 상태
- `Phase 2` 메타데이터 항목 우선순위는 해당 리서치 결과를 바탕으로 `CBD / DS` 협의가 필요한 상태
- `2026-06-01` wrap-up 기준 Category / Text Badge 진행 현황 확인 요청을 진행했고, OA category mapping의 실현 가능성은 아직 불확실한 상태
- `2026-06-24` 기준 Channel Description 방법론은 별도 위키(`pageId=4134140714`, `v13`)로 확정된 상태
  - 데이터 소스는 `chgw.channel`의 `channel_id`, `name`, `description`
  - 생성 방식은 추출 테이블을 Gemini Gem에 업로드한 뒤 row 단위로 `description2`를 생성하는 배치 방식
  - 출력 기준은 `description` 옆에 `description2` 컬럼을 추가하고, 각 설명을 21자 이내로 요약하는 방식
  - 품질 확인 기준은 `description2` 생성 여부와 과도하게 일반적인 설명문 대량 생성 여부 확인
- `2026-06-17` 기준 Developer Console 업데이트 일정과 검토 현황을 담당자에게 문의한 상태
  - 마이그레이션 이후에도 Developer Console 업데이트가 적용되지 않으면 신규/수정 서비스에서 누락 메타데이터가 계속 생길 수 있음
  - 중복 보완 작업을 줄이려면 메타데이터 마이그레이션 전에 Developer Console 업데이트 반영 가능 여부와 일정을 확인해야 함
- `2026-06-17` 기준 Category 데이터 마이그레이션 흐름을 별도 정리한 상태
  - 목적은 `LIFF Admin`에 등록할 MINI App Category 정보 생성
  - 추천 MINI App 영역의 노출 카테고리 기준은 `Restaurants`, `Games`, `Promotions`, `Entertainment`, `Shopping`, `Lifestyle`, `HealthCare`
  - 1차로 `oa_industry_category_name`과 `LIFF Admin Category`를 매칭하고, 1:1 매칭이 어려운 경우 `LIFF Description`을 참고해 최종 Category 확정
  - OA Category 정보만으로도 재분류가 가능할지 상세 추출 기반으로 테스트 진행 예정
- `2026-06-18` 기준 Category review file `mini_metadata_processed.xlsx` 공유 후 `Other` category 불일치 확인, `mini_metadata_output_revised.xlsx` 재공유 완료
- `2026-06-18` 기준 Developer Console 경로가 아직 구체화되지 않아, 신규 MINI App 메타데이터 공백 방지를 위한 정기 추가 방식 검토 필요 상태
- OA `bot_mid` 기반 Category 매칭은 MINI 정보와 연결성이 낮아 대안 또는 불가 리스크 정리가 필요한 상태
- `2026-06-22` 기준 Category 분류는 AI 자동 분류 방식에서 OA Category 값 기반 mapping rule 방식으로 전환
  - 배경: AI가 적절하게 분류하기 어려운 케이스와 검토 대상 과다
  - 기준: MINI App이 보유한 OA Category 값(C열)을 기준으로 MINI Category(B열)를 매핑
  - 예외: OA Category가 없는 경우 `Other`로 임시 분류하고, 향후 DDP 업데이트 또는 category 정보 수정 시 반영해 관리하는 안 제안
  - 현재 상태: `oa_category_rule.xlsx` 기반 검증을 거쳐 `260702 Updated` 기준 category migration verification completed 반영 완료
  - 최신 리뷰 코멘트: 숙박 시설은 `Entertainment`보다 `Lifestyle` 적합, `Promotions`는 `oa_industry_category_name`만으로 구분 어려움
  - 소정 follow-up: MINI Category 7개 외 추가 category 사용 여부와 Promotions 세부 분류 가이드 후속 정리 필요
- `2026-06-24` 기준 플랫폼 요구사항은 공통 필드 구성, Description / Category migration, 추가 배치 업데이트, 대상 추출, backfill, 기존 값 보호, 롤백, 이력 관리, 요청 권한/절차로 정리된 상태
- `2026-06-30` 주간회의 결과를 반영해 `260702 Updated` 항목이 문서에 반영된 상태
- `2026-07-03` 기준 latest history `260703 Updated`의 Migration Targets 명확화 항목이 문서에 반영된 상태
- `2026-07-10` Slack 기준 AI Category는 신규 Category 값을 만들지 않고, 기존 Trending Now Category 값으로 매핑한다는 인식 확인 완료
- `2026-07-10` Slack 기준 Category 내 MINI App 표시 순서는 미정이며, 현재 LIFF Admin은 사람이 순서를 지정하는 사양임을 확인한 상태
- Category 표시 순서는 PM 내부 논의 후 `2026-07-13(월)`까지 답변 예정이며, MAU/DAU 기반 정렬 또는 Universal Search Phase 2 정렬 로직 재사용이 후보안으로 올라온 상태
- `2026-06-24` 기준 플랫폼 차원의 AI 연동 리스크는 구체적인 문제라기보다 리스크 논의이며, 현재는 프로덕션 환경에서 실행하는 전제로 진행 가능하다는 답변 수신
- `2026-06-24` 기준 사전 검증과 동일한 정확도를 기대하려면 동일한 AI 모델 사용이 필요하므로, 실제 사용 모델 확인 요청 중

## 2026-07-10 Category 표시 순서 논의

| 구분 | 내용 |
| --- | --- |
| 확인된 원칙 | AI Category는 신규 Category 값을 만들지 않고, 현재 Trending Now에 표시되는 기존 Category 값으로 매핑 |
| 기대 효과 | 기존 Trending Now Category 값이 데이터로 생성되면 해당 Category에 표시 가능한 MINI App 수 증가 |
| 새로 확인된 제약 | 현재 LIFF Admin은 사람이 MINI App 표시 순서를 지정하는 사양 |
| 논의 포인트 | Category 내 표시 가능한 MINI App 수가 늘어날 때 어떤 순서로 보여줄지 미정 |
| 후보안 | `MAU / DAU` 기반 사용량 높은 서비스 우선 정렬, MINI x Universal Search Phase 2 정렬 로직 재사용, 별도 제어 없이 내부 처리 순서 유지 |
| 판단 기준 | First view 아래 리스트 조회 빈도, 구현/운영 비용, 자주 쓰이거나 품질이 높은 앱을 상단에 보여줄 필요성 |
| 다음 액션 | PM 내부 논의 후 `2026-07-13(월)`까지 Onoue-san에게 답변 |

## Jira 협업 현황 요약

| Ticket | 역할 | 상태 | 담당 | 현재 확인 포인트 | 현재 액션 |
| --- | --- | --- | --- | --- | --- |
| `CONSULTINGDD-248` | DD 리뷰 | `Reopened (To Do)` | `Kang Hyelim` | `Migration Targets 명확화 이후 DD 추가 확인 진행`, `기존 Self-PIA 승인 이력 유지` | `변경된 타겟 범위 기준 DD 확인 후 close 조건 재정리` |
| `PRIVACY-3666` | LY PIA 리뷰 | `Done` | `Seko Shuhei` | `취급 정보 변경 없음`, `LYPIA 재실행 불필요` 재확인 완료 | `Slack 내용을 티켓 히스토리로 남김` |
| `GENAICONTACT-2306` | GenAI 활용 적정성 리뷰 | `Closed` | `Lee Addison （이정아）` | `PoC 진행 승인`, `실서비스 반영 시 sub-task 기반 신규 상담 필요`, `Gemini for Workspace와 API 기반 활용 경로 구분` 정리 완료 | `사용 AI 모델과 MINI PF 연동 방식 구체화 후 review 진행` |

- `Metadata Enrichment`의 Jira 협업은 `LY PIA + GenAI Contact`은 종료 상태이고, `DD`는 direct Jira 기준 `Reopened` 상태
- Jira comment 상세 타임라인과 해석 기준은 [jira-tracking.md](/Users/user/aiwork/md/2026/Metadata%20Enrichment/jira-tracking.md) 우선 참고 원칙
- 티켓 상태 또는 comment 변화 발생 시 `jira-tracking.md`와 `spec_status.md` 동시 갱신 원칙

## PIA / Legal Slack 이력

- root thread: `[사전 상담 문의] MINI PF에서의 메타 데이터 마이그레이션`
- root date: `2026-04-07 15:31 KST`
- 초기 문의 포인트:
  - `Channel Description`과 `LIFF Admin (CMS)` 운영 데이터를 활용한 메타데이터 migration
  - `Self-PIA / Expert PIA` 중 어느 흐름인지 사전 확인
  - feasibility 단계부터 PIA를 진행해도 되는지 확인
- 초기 PIA 답변 포인트:
  - `mini App 메타데이터(3rd Party)`가 `제3자 AI(OpenAI / Google)`로 전달되는 구조인지가 핵심 검토 포인트
  - 데이터가 `통비/Secret`에 해당하지 않으면 `self PIA` 가능성은 있으나 당시 확정은 어려움
- 후속 진행:
  - `DD CONSULTINGDD-248` 생성
  - 최신 데이터 활용 방식과 정리 위키 재공유
  - `LY PIA PRIVACY-3666` 생성
  - 변경된 데이터 활용 위치에 따른 PIA 재검토 필요 여부 Slack 재문의
  - 취급 정보 변경이 없어 LYPIA 재실행 불필요하다는 법무 재검토 완료
- 상세 타임라인: [pia-legal-slack.md](/Users/user/aiwork/md/2026/Metadata%20Enrichment/pia-legal-slack.md)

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
- Category 내 MINI App 표시 순서는 아직 미정
  - 현재 LIFF Admin은 사람이 표시 순서를 지정하는 사양
  - 후보안은 `MAU / DAU` 기반 정렬, Universal Search Phase 2 정렬 로직 재사용, 별도 제어 없이 내부 처리 순서 유지
- `Text Badge`는 데이터 정합성 검토 결과와 최신 scope 기준 이번 마이그레이션 대상에서 제외

#### Channel Description 생성 방법론 확정 기준

- 기준 위키: `202605 MINI - MINI Metadata Enrichment (Channel Description)` (`pageId=4134140714`, `v13`)
- 목적: 기존 `Channel Description`을 추천 영역에서 바로 읽을 수 있는 21자 이내 짧은 설명으로 변환
- 입력 데이터: `chgw.channel`에서 추출한 `channel_id`, `name`, `description` 테이블
- 파일 형식: `csv`도 가능하나, 검증 과정에서는 `tsv`가 중간 중단이 적어 더 안정적이었던 상태
- 실행 도구: 생성 전용 Gemini Gem (`https://gemini.google.com/gem/85ad668b7723`)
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
- 단계별 반영 후 추천 로직 영향과 시스템 부하 가능성 확인 필요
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
| 추천 활용 | Trending Now 중심 | 추천 / 탐색 / 검색 결과 노출 품질에 공통 활용 |

#### 운영 메모

- `Phase 2`의 유저 리서치 결과 기반 추가 메타데이터 항목 확장 검토
- CP 직접 입력 난이도 높은 정보의 플랫폼 지원 구조 별도 설계 방향 제안 상태

## 영향 범위 / 의존성

- `CBD Developer Console`, `MINI PF Server`, `CMS`, `LIFF Admin`, `AOA / OA` data source 영향 범위
- AI 기반 Description 생성, Category 분류, `CBD` 수동 검수 프로세스 의존성
- 추가 배치 업데이트, 백업 테이블, batch_id 기반 이력 관리와 복구 방식 의존성
- 추천 로직 반영 시점과 단계적 롤아웃 기준에 대한 Server / Data 담당자 검토 의존성
- `CONSULTINGDD-248`, `PRIVACY-3666`, `GENAICONTACT-2306`, `Data Source for PIA Review` 후속 합의 의존성
- Gen AI review 진행을 위한 AI 모델, MINI PF 연동 방식, 데이터 전송 범위 확인 의존성

## 현재 확인 포인트

- 타겟 버전 `26.15.0 (TBD)`, `Feasibility Check in Progress` 상태의 후속 검토 진행 중
- `LY PIA / GenAI Contact`은 종료됐고, `DD`는 `Reopened` 상태로 추가 확인이 필요한 상태
- `GENAICONTACT-2306` 기준 내부 PoC는 진행 가능하고, 실제 서비스 반영 시에는 기존 티켓 `sub-task`로 AI governance 후속 상담 필요
- `2026-05-29` 유저 리서치 선공유 결과 기준 `리뷰 / 별점` 같은 신뢰 신호를 추가 메타데이터 후보로 검토하기 시작한 상태
- 리서치 결과를 근거로 `CBD / DS` 우선순위 협의가 필요한 상태
- `Description` 방향의 긍정적 반응과 `No Issue` 확인 완료
- `Text Badge`는 `260624 Updated` 기준 이번 Data Migration scope에서 제외
- Category 매칭은 OA `bot_mid` 기반 연결성이 낮아, 최신 기준으로는 AI 추론보다 `OA Category -> MINI Category` rule mapping 중심으로 관리 필요
- Category 데이터 마이그레이션은 `LIFF Admin Category` 생성 용도임을 별도 표시 필요
  - 확인 thread 1: https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1781591529652589?thread_ts=1777510893.737409&cid=C08G6L1FFUJ
  - 확인 thread 2: https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1781595989950519?thread_ts=1777510893.737409&cid=C08G6L1FFUJ
  - 확인할 내용: LIFF Admin에서 실제 관리 중인 Category 목록, OA Category 기반 재분류 결과, 생성 데이터 리뷰 일정
- `Other` category 불일치 이슈는 revised file 재검토와 category migration verification 반영으로 1차 정리 완료
- OA Category 기반 mapping rule 검증은 `260702 Updated` 기준 반영 완료
  - 확인 thread: https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1781827204240799?thread_ts=1781744601.153999&cid=C08G6L1FFUJ
  - 후속 정리 항목: 운영 단계의 7개 Category 외 확장 여부와 Promotions 세부 분류 가이드 명시 필요
- Category 표시 순서 정책은 `2026-07-10` Slack 기준 미정
  - 확인 thread: https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1775721596760729
  - 확인된 내용: AI Category 신규 값 미생성, 기존 Trending Now Category 값 매핑, LIFF Admin 수동 정렬 사양
  - 후속 정리 항목: MAU/DAU 기반 정렬, Universal Search Phase 2 정렬 로직 재사용, 내부 처리 순서 유지 중 PM 내부 판단 필요
- Channel Description 방법론은 `pageId=4134140714 v13` 기준 확정 완료
  - 확정 범위: `chgw.channel` 추출 파일 기반 21자 이내 `description2` 생성 방식
  - 남은 확인: 실제 운영 적용 범위, 생성 결과 파일 검수 주체, 검수 큐 연결 방식
- 단계적 롤아웃 기준은 Server / Data 담당자 제안 필요
  - 확인할 내용: DAU 기준, 추천 영역 영향도 기준, 데이터 처리량 기준, 서버 부하 가능성 기준
  - 확인할 이유: 추천 로직에 활용될 수 있는 값이 대량 반영되는 작업이므로 전체 일괄 반영 리스크 검토 필요
- 변경된 데이터 활용 위치에 따른 PIA 재검토는 완료
  - 확인 thread: https://group-workers-hub.slack.com/archives/C060CRYGM0V/p1782274344478749?thread_ts=1775543476.397369&cid=C060CRYGM0V
  - 결과 thread: https://group-workers-hub.slack.com/archives/C060CRYGM0V/p1782279510111309?thread_ts=1775543476.397369&cid=C060CRYGM0V
  - 확인 결과: AI 추론을 시스템 mapping으로 바꾸는 변경이며 취급 정보에는 변동이 없어 LYPIA 재실행 불필요
- 플랫폼 실행 방식은 프로덕션 환경에서 진행하는 전제로 정리
  - 확인 thread: https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1782277480639799?thread_ts=1775721596.760729&cid=C08G6L1FFUJ
  - 후속 답변 thread: https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1782279692279919?thread_ts=1775721596.760729&cid=C08G6L1FFUJ
  - 현재 결론: 플랫폼 연동 또는 AI review 관련 이슈는 구체적인 문제라기보다 리스크 논의이며, 리스크가 현실화되면 수용하는 전제로 프로덕션 환경 실행 가능
  - 남은 확인: 사전 검증과 동일한 정확도 확보를 위해 실제 사용 AI 모델 확인 필요
- 롤백 / 재처리 방식은 PM 내부 논의 후 확정 예정
  - 현재 방향: LIAM-hub 또는 MINI PF에 별도 롤백 UI / 자동 복구 기능을 만들기보다, 운영 담당자가 기존 값과 변경 값을 조회하고 수동 수정할 수 있는 수준의 데이터 제공
  - 필요한 정보: batch_id, 업데이트 전 값, 업데이트 후 값, 대상 데이터 식별 정보, 실행 시점
- 본격적인 프로젝트 추진 방식과 일정은 `2026-06-30` 주간회의 결과를 반영해 정리 진행 상태
  - 연락 thread: https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1782273218289989?thread_ts=1775721596.760729&cid=C08G6L1FFUJ
  - 후속 정리 내용: 단계적 롤아웃 기준, 실행 일정, Server / Data / CBD 협업 방식
- 추가 배치 업데이트 운영 방식 확인 필요
  - 확인할 내용: 추가 업데이트 가능 횟수, 요청 주체, 실행 승인 절차, batch_id / 백업 테이블 관리 방식
- Developer Console 업데이트 일정과 검토 현황 확인 필요
  - 확인 thread: https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1781669193695739?thread_ts=1781669058.508069&cid=C08G6L1FFUJ
  - 확인 이유: 마이그레이션 이후에도 생성/수정 경로가 업데이트되지 않으면 누락 메타데이터가 다시 쌓일 수 있음
  - 확인할 내용: 일정, 검토 상태, 마이그레이션 전 선반영 가능 여부
- Developer Console 반영이 늦어질 경우, 개발 담당자와 정기 메타데이터 추가 방식 검토 필요
- `Release Checklist`, `Error Code`, `CMS 동기화 시점`, `Patch 방식`, `Audit Log` 등의 위키 `TBD` 또는 `DEV CHECK` 잔존 상태
- Scope 표 존재, region / LIFF type / channel type support 값 공란으로 인한 정식 지원 범위 문서 미완성 상태

## 지원 범위 / 롤아웃 조건

- 생성 시점 수집 체계의 `Login Channel`과 `MINI App Channel` Create / Update API 포함 방향
- 프로젝트 도입 이전 생성분 포함과 값 공란 허용 후 편집 채움 구조의 기존 서비스 정책
- 신규 생성 서비스 적용 `NEW` 자동 부여 정책과 유지 기간 `N일`의 `TBD` 상태
- region / LIFF type / channel type 별 support matrix 존재와 실제 지원 값 공란 상태

## 현재 기준으로 알아둬야 할 미확정 사항

- `Target Version` `26.15.0 (TBD)`
- `Release Checklist` `TBD`
- `NEW` 자동 해제 기간 `N일` `TBD`
- `CMS 동기화 시점`, `Patch 방식`, `Audit Log`, `Category 반영 캐시 정책` 등 여러 구현 세부의 `DEV CHECK` 상태
- 단계적 롤아웃 기준 미확정
  - DAU 기준으로 나눌지, 추천 영역 영향도 기준으로 나눌지 Server / Data 담당자 제안 필요
  - 1차 반영 규모와 다음 단계 확대 조건 확인 필요
- 추가 배치 업데이트 운영 방식 미확정
  - 초기 마이그레이션 이후 1~2회 수준의 추가 batch 가능 여부 확인 필요
  - 요청 기반 실행 절차와 PM / PO / CBD sync-up 기준 확인 필요
- 롤백 / 재처리 운영 범위 미확정
  - MINI PF 또는 LIAM-hub의 별도 롤백 UI / 자동 복구 기능은 1차 범위에서 제외하는 방향
  - 운영 담당자가 기존 값과 변경 값을 조회하고 수동 수정할 수 있는 정보 제공 수준으로 충분한지 PM 내부 논의 필요
  - 업데이트 이력에 포함할 필드 범위 확인 필요
- Gen AI review 후속 범위 미확정
  - 실제 사용할 AI 모델과 MINI PF 연동 방식 확인 필요
  - 개발 측 framework 공유 후 Gen AI review 진행 필요
- 본격 추진 방식과 일정 일부 미확정
  - `2026-06-30` 주간회의 결과 반영 후 단계적 롤아웃 실행 시점과 협업 일정 세부 확정 필요
- LIFF Admin 추천 Category 실제 목록 미확정
  - 현재 Slack에서 확인된 화면 기준 후보는 `Restaurants`, `Games`, `Promotions`, `Entertainment`, `Shopping`, `Lifestyle`, `HealthCare`
  - 운영/관리용 Category 값과 화면 노출 Category 값의 차이 확인 필요
  - 생성된 recategorization 데이터 수신 후 리뷰 필요
  - `Other` category 제외 후 재분류된 revised file 기준 검토 필요
- Category 내 MINI App 표시 순서 정책 미확정
  - 현재 LIFF Admin은 사람이 표시 순서를 지정하는 사양
  - PM 내부 논의 후 `2026-07-13(월)`까지 답변 예정
  - 후보안은 `MAU / DAU` 기반 정렬, Universal Search Phase 2 정렬 로직 재사용, 내부 처리 순서 유지
- OA Category 기반 MINI Category mapping rule 운영 가이드 일부 미확정
  - 현재 사용 가능한 MINI Category가 7개로 고정인지, 추가 category를 둘 수 있는지 확인 필요
  - `Promotions` 세부 분류 기준과 Lifestyle 이동 기준 명시 필요
  - OA Category가 없는 `Other` 임시 분류 항목의 DDP / category 정보 업데이트 관리 방식 확인 필요
- Developer Console 업데이트 일정과 검토 현황 미확정
  - 메타데이터 마이그레이션 전 반영 가능 여부 확인 필요
  - 반영 지연 시 누락 메타데이터 보완 작업 재발 가능성 존재
  - 단기 대안으로 정기 메타데이터 추가 방식 검토 필요
- XLT 문구, Placeholder, Tip, Error Code 등 Developer Console UI 문구/세부값 미확정 상태
- region / service type / channel type support matrix 값 공란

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

### 현재 추적 메모

- 현재 확인 페이지 버전 `v40`, latest marked history는 `2026-07-03` 기준 `260703 Updated` 상태
- 문서 표기 `DEV REVIEW`, 운영 추적 상태 `DEV REVIEW`, review gate는 `DD Reopened` 포함 상태
- `CONSULTINGDD-248`은 `2026-07-03` 기준 `Reopened`, `PRIVACY-3666 Done`, `GENAICONTACT-2306 Closed` 확인 상태
- direct Jira 결과 기준 내부 PoC는 진행 승인 상태이며, 실제 서비스 반영 시 `GENAICONTACT-2306`의 `sub-task` 기반 추가 상담 필요 상태
- `2026-05-07` 위키 History 기준 `Data Source for PIA Review` 업데이트 반영 후 PIA 확인 지속 진행 상태
- `2026-05-29` `Research Result - Metadata Survey` 선공유 수신 기준 `리뷰 / 별점` 같은 신뢰 신호를 `Phase 2` 후보 메타데이터로 검토 시작한 상태
- `2026-06-01` wrap-up 기준 Category / Text Badge 진행 현황 확인 요청과 OA category mapping feasibility 불확실성이 추가 확인된 상태
- `2026-06-15` 기준 Description prompt 위키 작성 완료 상태
- `2026-06-17` 기준 Developer Console 업데이트 일정과 검토 현황 확인 요청 Slack thread 추가
- `2026-06-17` 기준 Category 데이터 마이그레이션 흐름을 Description 생성 흐름과 분리해 추적
  - LIFF Admin 추천 Category 생성을 목표로 OA Category와 LIFF Description 기반 분류 방향 정리
  - OA Category만으로 재분류 가능한지 상세 추출 기반 테스트 예정
  - 생성된 Category 데이터 공유 후 리뷰 예정
- `2026-06-18` 기준 Category review file 공유 후 `Other` category 불일치 확인, revised file 재공유 완료
- `2026-06-18` 기준 Developer Console 미준비 시 정기 메타데이터 추가 방식 검토 필요성 추가
- `2026-06-22` 기준 Category 분류는 AI 자동 분류가 아니라 OA Category 값 기반 MINI Category mapping rule로 전환
- `2026-06-22` Slack thread `C08G6L1FFUJ / 1781744601.153999`에서 `oa_category_rule.xlsx` 리뷰 요청 완료
- `2026-06-22` Hamamoto-san 리뷰 기준, 숙박 시설은 `Lifestyle` 적합, `Promotions`는 `oa_industry_category_name`만으로 분류 어려움
- `2026-07-02` final wiki 기준 Category migration verification completed 반영 완료
- `2026-07-03` final wiki 기준 Migration Targets 명확화 항목 반영 완료
- `2026-07-10` Slack thread `C08G6L1FFUJ / 1775721596.760729` 기준 AI Category는 신규 Category 값을 만들지 않고 Trending Now 기존 Category 값으로 매핑한다는 인식 확인 완료
- `2026-07-10` Slack 기준 Category 내 표시 가능한 MINI App 수가 늘어날 때의 표시 순서 정책이 신규 논의 항목으로 추가
- `2026-07-10` Slack 기준 현재 LIFF Admin은 사람이 표시 순서를 지정하는 사양이며, PM 내부에서 MAU/DAU 기반 정렬 또는 Universal Search Phase 2 정렬 로직 재사용 여부를 검토 후 답변 예정
- `2026-06-24` 기준 Channel Description 방법론 pageId=4134140714 v13 확인 완료
- `2026-06-24` 기준 Description 생성 방식은 `chgw.channel`의 `channel_id`, `name`, `description` 추출 테이블을 Gemini Gem에 업로드해 21자 이내 `description2`를 생성하는 방식으로 정리
- `2026-06-24` 기준 프롬프트는 많은 규칙을 넣기보다 짧고 단순하게 유지하는 방향으로 확정
- `2026-06-24` 기준 품질 검수는 `description2` 생성 여부와 일반적인 설명문 대량 생성 여부를 확인하는 방식으로 정리
- `2026-06-24` 기준 Text Badge는 Data Migration scope에서 제외
- `2026-06-24` 기준 Description / Category 공통 필드 구성과 추가 배치 업데이트 지원이 플랫폼 요구사항으로 정리
- `2026-06-24` 기준 잘못 반영된 batch 복구를 위한 백업 테이블 또는 batch_id 기준 복구 방식 필요성이 추가
- `2026-06-24` 기준 전체 일괄 반영보다 단계적 롤아웃을 우선 검토하고, 단계 기준은 Server / Data 담당자 제안이 필요한 상태
- `2026-06-24` 기준 변경된 데이터 활용 위치에 따른 PIA 재검토 필요 여부 Slack 재문의
- `2026-06-30` 주간회의 결과를 반영해 `260702 Updated`로 사양 업데이트 완료
- `2026-06-24` 기준 변경된 데이터 활용 위치는 취급 정보 변경이 없어 LYPIA 재실행 불필요로 법무 재검토 완료
- `2026-06-24` 기준 플랫폼 실행 방식은 프로덕션 환경 실행 전제로 정리
- `2026-06-24` 기준 사전 검증과 동일한 AI 모델 사용 필요성이 제기되어 실제 사용 모델 확인 요청 중
- `2026-06-24` 기준 롤백은 별도 UI / 자동 복구보다 batch_id / 백업 / 로그 기반 수동 복구 방향으로 PM 내부 검토 예정

## 이번주 수행 업무 / 다음주 해야 할 일

- 기준 주간: `2026-07-06 ~ 2026-07-10`
- 업데이트 시각: `2026-07-10 17:48 KST`

### 이번주 수행 업무

- `2026-07-10`: AI Category가 신규 Category 값을 만들지 않고 Trending Now 기존 Category 값으로 매핑된다는 인식 확인
- `2026-07-10`: Category 값 생성으로 해당 Category에 표시 가능한 MINI App 수가 늘어나는 구조 확인
- `2026-07-10`: 현재 LIFF Admin은 사람이 표시 순서를 지정하는 사양임을 확인
- `2026-07-10`: Category 내 MINI App 표시 순서 정책을 PM 내부 논의 항목으로 등록
- `2026-07-10`: 후보안으로 MAU/DAU 기반 정렬, Universal Search Phase 2 정렬 로직 재사용, 내부 처리 순서 유지 정리

### 다음주 해야 할 일

- Category 내 MINI App 표시 순서 정책 PM 내부 논의 후 Onoue-san에게 답변 필요
- MAU/DAU 기반 정렬을 적용할 경우 필요한 데이터 소스와 갱신 주기 확인 필요
- Universal Search Phase 2 정렬 로직 재사용 가능 여부를 Suchino-san 또는 담당 개발자와 확인 필요
- First view 아래 리스트 조회 빈도 확인 가능 여부 검토 필요
- Server / Data / CBD 협업 방식과 R&R 정리 필요
- 실제 사용 AI 모델과 MINI PF 연동 방식 확인 필요
- batch_id / 백업 / 로그 기반 롤백과 재처리 운영 기준 확정 필요
- 운영 단계 Category 세부 분류 가이드와 Promotions 분류 기준 명시 필요

### 주간 근거 파일

- Primary wiki `pageId=3854116559` (`v40`)
- Scrum wiki `pageId=3929819931`
- Jira `CONSULTINGDD-248`, `PRIVACY-3666`, `GENAICONTACT-2306`
- Slack thread `C08G6L1FFUJ / 1775721596.760729`

## 참고 링크

- 📄 Primary Wiki: https://wiki.workers-hub.com/pages/viewpage.action?pageId=3854116559
- 📄 Related Wiki: https://wiki.workers-hub.com/pages/viewpage.action?pageId=3965273073#tab-Developer+Console+%EB%A6%AC%EC%84%9C%EC%B9%98
- 📄 PIA Request Summary: https://wiki.workers-hub.com/pages/viewpage.action?pageId=4099362335
- 📄 Description Prompt: https://wiki.workers-hub.com/pages/viewpage.action?pageId=4134140714
- 📄 Developer Console Update Follow-up Slack: https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1781669193695739?thread_ts=1781669058.508069&cid=C08G6L1FFUJ
- 📄 Category Migration Slack 1: https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1781591529652589?thread_ts=1777510893.737409&cid=C08G6L1FFUJ
- 📄 Category Migration Slack 2: https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1781595989950519?thread_ts=1777510893.737409&cid=C08G6L1FFUJ
- 📄 Category Rule Review Slack: https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1781827204240799?thread_ts=1781744601.153999&cid=C08G6L1FFUJ
- 📄 Category Display Order Slack: https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1775721596760729
- 📄 PIA Re-check Slack: https://group-workers-hub.slack.com/archives/C060CRYGM0V/p1782274344478749?thread_ts=1775543476.397369&cid=C060CRYGM0V
- 📄 PIA Re-check Result Slack: https://group-workers-hub.slack.com/archives/C060CRYGM0V/p1782279510111309?thread_ts=1775543476.397369&cid=C060CRYGM0V
- 📄 Project Schedule Weekly Meeting Slack: https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1782273218289989?thread_ts=1775721596.760729&cid=C08G6L1FFUJ
- 📄 Platform Approach Slack: https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1782277480639799?thread_ts=1775721596.760729&cid=C08G6L1FFUJ
- 📄 Platform Follow-up Slack: https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1782279692279919?thread_ts=1775721596.760729&cid=C08G6L1FFUJ
- 📄 Local PIA / Legal Slack History: [pia-legal-slack.md](/Users/user/aiwork/md/2026/Metadata%20Enrichment/pia-legal-slack.md)
- 📄 Local Jira Tracking: [jira-tracking.md](/Users/user/aiwork/md/2026/Metadata%20Enrichment/jira-tracking.md)
- 📄 Status Supplement: [ongoing.md](/Users/user/aiwork/md/me/ongoing.md)
- 🎫 Plan Ticket: https://jira.workers-hub.com/browse/LINEPLAN-82441
- 🎫 DD Ticket: https://jira.workers-hub.com/browse/CONSULTINGDD-248
- 🎫 LY PIA Ticket: https://jira.workers-hub.com/browse/PRIVACY-3666
- 🎫 GenAI Contact Ticket: https://jira.workers-hub.com/browse/GENAICONTACT-2306

## 메모

- 이후 `사양 질문` 우선 참고 섹션 `사양`, `현재 확인 포인트`, `미확정 사항`
- 이후 `현재 상태 질문` 우선 참고 섹션 `스킬 실행 시 업데이트 1줄 요약`, `상태 현황`, `사양변경사항`
- 원문 미기재 값 비추정 원칙, 정량 KPI 세부 수치 위키 기재 범위 한정 정리
- 원문과 보강 추적 정보 충돌 시 `Primary Wiki`, `jira-tracking.md`, `pia-legal-slack.md`, `Status Supplement` 순 재확인 기준
