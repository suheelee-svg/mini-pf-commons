---
name: "MINI UX Policy & Roadmap"
status: "IN PROGRESS"
target: "TBD"
startDate: "2026-05-20"
endDate: ""
pic: "김소정"
domain: "UX"
expectedImpact: "MINI App 공통 정책 배포를 통한 MINI App 표준화 기준 마련"
wikiUrl: "https://wiki.workers-hub.com/pages/viewpage.action?pageId=4161509972&focusedCommentId=4330058160#comment-4330058160"
milestones:
  devStart: ""
  devEnd: "TBD"
  qaStart: ""
  qaEnd: "TBD"
owner: Jean.sjkim
last_updated: 2026-07-15
---

# MINI UX Policy & Roadmap Spec & Status

- Local alias: `MINI UX Policy & Roadmap`
- Year: `2026`
- PIC: `김소정`
- Document Category: `정책 기획 / 상태 추적 / 히스토리 기준 문서`
- Target Reader: `기획 / MUX / 개발 / CBD 운영`
- Primary Source: `LINE MINI PF - MINI PF Usability Improvement PRD` (`pageId=3575455329`, `v27`)
- Execution Source: `MINI PF_MINI App UX Policy - Project Task` (`pageId=4250409480`, `v4`)
- Related Docs: [UX/UI sync meeting note](/Users/user/aiwork/md/2026/UX_UI%20Bi-Weekly/LINE%20MINI%20PF%20-%20UX_UI%20Bi%20Weekly_Meeting%20Note_260520.md), [Slack coordination thread](https://group-workers-hub.slack.com/archives/C08DKSGGEES/p1779184424435819), [UX practitioner alignment thread](https://group-workers-hub.slack.com/archives/C08DKSGGEES/p1780388531446959), [Checklist review thread](https://group-workers-hub.slack.com/archives/C08DKSGGEES/p1780550989086619?thread_ts=1780276640.565509&cid=C08DKSGGEES), [MINI App Operating Policy research thread](https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1781658404809679), [meeting note wiki](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4152328039), [Project Task wiki](https://wiki.workers-hub.com/display/CommunicationCompany/MINI+PF_MINI+App+UX+Policy+-+Project+Task), [Header Guideline Content Checklist](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4164182847), [Project Direction wiki](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4161509972)
- Status Supplements: [ongoing.md](/Users/user/aiwork/md/me/ongoing.md)
- Source Updated At: `2026-06-24 Project Direction wiki Key Milestone tracking comment 반영`
- 작성 일자: `260520`

## 작성 시점 1줄 요약

- `Project Task v4와 2026-06-17 Slack / 방향성 위키 기준으로 Header Guideline 실행 구조를 정리하는 동시에, 동일 브랜드 내 복수 MINI App 운영 기준을 유저 리서치 후 정책 제안으로 연결하는 단계`

## 한눈에 보기

| 항목 | 내용 |
| --- | --- |
| 기획서 상태 | `PRD v27 유지`, `Project Task v4 반영` |
| 상태 현황 | `IN PROGRESS`, `UX 실무자 협의 완료`, `Tech Review 준비`, `MINI App 운영 정책 유저 리서치 진행 중` |
| 타겟 버전 | `TBD` |
| 타겟 일정 메모 | `2026-06-16 주간회의에서 R&R / 배경 / 목표 재공유 및 협의 예정`, `게시 일정 TBD` |
| 관련 티켓 | `MINIPF-190` |
| 관련 승인/체크 | `UX 실무자 alignment 완료`, `Header checklist 리뷰 완료`, `LIFF PM Tech Review 필요`, `LDS/CBD 게시 구조 협의 필요`, `운영 정책 유저 리서치 결과 확인 필요` |
| 핵심 변화 축 | `Header 정책`, `Checklist review`, `Tech Review`, `Developer Site / Console 구분`, `LDS / Developer Site 공개 구조`, `동일 브랜드 내 복수 MINI App 운영 기준` |

## 문서 목적

- MINI App UX policy 프로젝트의 현재 범위와 다음 액션을 한 번에 다시 보기 쉽게 정리하기 위한 기준 문서
- 오래전에 작성된 상위 PRD와 최근 회의/슬랙에서 다시 맞춘 방향을 하나의 문서로 연결해 두기 위한 로컬 참조 문서

## 이 문서로 바로 답할 수 있는 질문

- 왜 지금 `MINI UX Policy & Roadmap`을 다시 꺼냈는지
- 이번 라운드에서 무엇부터 먼저 열어야 하는지
- 누구와 어떤 채널을 맞춰야 실제 배포가 가능한지
- 아직 무엇이 미정인지

## 적용 범위 / 비대상

- `MINI App`과 `Family Service`에 공통으로 적용할 수 있는 UX policy/guideline 정리 범위
- `Header`, `Entry Point`, `Common UI`의 정책 정의와 공개 구조 정리 범위
- `Developer Site`, `LDS`, `Leaf guide` 등 문서 배포 채널 정리 범위
- 개별 기능의 상세 구현, 각 프로젝트별 개발 일정 확정, 모든 UI 요소의 즉시 외부 공개는 직접 범위 밖

## 상태 현황

- 상위 PRD는 이미 `v27`까지 존재하지만, 최근까지는 개별 프로젝트 중심으로만 움직여 공통 정책 프로젝트로는 다시 묶이지 못한 상태
- `2026-05-20` UX/UI sync에서 `Full-Flex View` 파일럿 중 발생한 정책 혼선을 계기로 공통 정책 프로젝트를 다시 추진하기로 정리한 상태
- 같은 날 Slack thread에서 `Header`만의 단일 안건보다 더 큰 상위 개념인 `UX policy/guideline`으로 설명하는 편이 맞다는 공감대 확인 상태
- 현재 1차 범위는 `Header` 가이드라인 우선 진행으로 정리됐고, `Entry Point`와 `Common UI`는 후속 단계로 분리한 상태
- 타겟 버전은 아직 정해지지 않았고, 현재는 문서 공개 구조와 검토 주체 정리가 더 먼저 필요한 상태
- `2026-06-04` Project Task wiki가 `v4`로 업데이트됐고, 실행 단위가 `Scope / Tech Review / Content / Review / Publish / Follow-up`으로 정리된 상태
- `2026-06-04` Slack thread에서 UX 실무자와 Developer Console / Developer Site 분리 표기 및 추진 방향 협의 완료 상태
- `2026-06-04 14:29 KST` Slack thread에서 `Header Guideline Content Checklist` 리뷰 완료 및 제안 방향에 큰 이견 없음 확인 상태
- 같은 thread에서 `Developer Site / Developer Console` 분리 내용을 checklist에 추가 보완했고, 업데이트 항목은 위키에서 파란색 폰트로 표기한 상태
- `Full-Flex Translucent`처럼 Console 업데이트가 필요한 항목은 Tech Review에 포함하고, LIFF PM이 주도하되 MUX와 PM이 Supporter로 대응하는 방향에 이견 없음
- `Left Button Area`는 Console 업데이트 필요 여부와 Feature Flag 제어 가능성을 LIFF PM과 추가 확인하기로 한 상태
- `2026-06-17` Slack 기준, 동일 브랜드 내 주문 / 쿠폰 / 멤버십 등 복수 MINI App이 분리 운영되는 구조에 대해 유저 리서치를 진행하고 있다.
- 리서치 결과를 바탕으로 동일 브랜드 내 복수 MINI App 허용 기준과 운영 방식에 대한 정책 업데이트를 제안할 예정이다.
- 관련 리서치 설문 문항 위키는 `pageId=4243908582`이며, 금주부터 유저 리서치가 진행 중이다.
- 프로젝트 방향성 위키는 `MINI Common UX Policy & Guideline`을 `L1. Platform Surface UX Policy`, `L2. MINI App Design Guidelines`, `L3. Service Behavior UX Policy`로 나누어 단계적으로 발행하는 구조를 제안하고 있다.
- `2026-06-24` 기준, 방향성 위키의 `Key Milestone` tracking comment에 현재 상태와 다음 액션을 기록했다. 본문은 이미지와 Confluence 매크로가 많아 레이아웃 보존을 위해 직접 덮어쓰지 않고 comment로 업데이트했다.

## 배경

- 현재 MINI App 전반에는 외부에 공개 가능한 공통 UX/UI 가이드라인이 충분히 정리돼 있지 않음
- 그 결과 서비스마다 `Close`, `Minimize`, `Swipe Action`, `Back`, `Title` 같은 핵심 동작이 다르게 보이고 있음
- 특히 `Full-Flex View` 파일럿에서는 예외 허용 정책이 공식 가이드에 없어서 개발과 QA가 판단하기 어려운 상황이 드러난 상태
- MINI App과 Family Service를 하나의 `MINI` 서비스군처럼 느끼게 하는 공통 UX 기준도 아직 약한 상태
- 따라서 개별 시책을 계속 늘리기 전에, 상위 정책과 공개 기준을 먼저 정리할 필요가 커진 상태

## 문제점

### 1. 공통 정책은 있었지만 공식 가이드로 열리지 못한 상태

- `Header`, `Entry Point` 관련 초안은 있었지만 외부 공개용 공식 문서로는 연결되지 못한 상태
- 그 결과 개발팀, QA, 운영 담당자가 같은 기준으로 판단하기 어려운 상태
- 유저 입장에서도 서비스마다 다른 버튼 동작과 화면 구조로 혼란이 이어질 가능성 존재

### 2. 공개 대상별로 어떤 내용을 보여줄지 아직 나뉘지 않은 상태

- 미니 개발팀, Family Service, 3rd party CP가 모두 같은 정보를 그대로 볼 필요는 없는 상태
- 그런데 현재는 공통 원본과 대상별 발췌 구조가 정리되지 않아 실제 배포 단계로 넘어가기 어려운 상태
- 게시 전에 어떤 내용이 어느 채널에 들어가야 하는지도 같이 정리해야 하는 상태

### 3. 정책 작성과 게시 실행의 담당 축이 나뉘어 있는 상태

- UX/UI 팀은 정책과 디자인 기준을 정리할 수 있지만, 개발 가이드와 실제 게시 구조는 다른 담당 축의 확인이 필요한 상태
- `Leaf` 개발 가이드 쪽은 `Maro-San` 같은 개발 담당자 정렬이 필요하고, `Developer Site`는 `CBD` 정렬이 필요한 상태
- 즉 문서만 있다고 바로 배포되는 구조가 아니라, 검토 흐름 자체를 먼저 만들어야 하는 상태

## 목표

- MINI App 전반에 공통으로 적용할 수 있는 UX policy의 상위 기준을 다시 정리
- 개발팀, QA, 운영팀이 같은 기준으로 판단할 수 있도록 공식 가이드 구조를 마련
- `Header`를 첫 범위로 삼아 실제 배포 가능한 정책 단위를 먼저 정착
- 이후 `Entry Point`, `Common UI`, 외부 공개 문서까지 순서대로 확장할 수 있는 기준점을 확보
- 동일 브랜드 내 복수 MINI App 운영 기준처럼 유저 혼란 가능성이 있는 서비스 운영 규칙을 리서치 결과와 연결해 정책 제안으로 정리

## KPI / Expected Impact

| 지표 | 가설 / 목표 | 목표치 / 기준치 |
| --- | --- | --- |
| `Close 관련 CS` | 버튼 역할과 종료 규칙을 더 분명하게 정리하면 혼선이 줄어들 가능성 | 현재 참고치 `연 4~8회`, 이후 감소 추적 |
| `Verified MINI App 전환 수` | 공통 UX 정책과 Verified 기준을 더 또렷하게 보여주면 전환 설득력이 높아질 가능성 | `TBD` |
| `정책 적용 범위` | 공통 원본과 대상별 가이드가 나뉘면 운영/개발 문의 대응이 쉬워질 가능성 | `Header 우선`, 이후 `Entry Point / Common UI` 순차 확장 |

### Expected Impact

- 서비스마다 다른 핵심 인터랙션 규칙으로 생기던 혼선을 줄일 수 있는 기반 확보
- MINI App과 Family Service를 하나의 서비스군처럼 느끼게 하는 공통 UX 기준 확보
- 개발 문의, 운영 판단, 공개 문서 업데이트를 더 일관되게 할 수 있는 기준 마련

## 사양

### 1. 문서 구조와 공개 방식

| 항목 | As-Is | To-Be |
| --- | --- | --- |
| 상위 문서 | 오래된 PRD는 있으나 최근 실행 흐름과 바로 연결되기 어려움 | 공통 원본 역할을 하는 상위 정책 문서 + 최근 실행 메모를 함께 관리 |
| 공개 방식 | 문서 초안이 있어도 대상별 발췌 기준 부재 | 공통 원본을 만들고 대상별로 필요한 범위만 발췌 |
| 게시 채널 | 어디에 어떤 내용을 올릴지 명확하지 않음 | `Developer Site`, `LDS`, `Leaf guide`별로 맞는 범위만 배포 |
| 검토 주체 | UX/UI팀 중심 논의 | `MUX + 개발 담당 + CBD`가 함께 보는 구조로 전환 |

#### 운영 메모

- 같은 내용을 모든 대상에게 그대로 공개하는 방식은 이번 프로젝트에 맞지 않는 상태
- 공통 원본 한 벌과 대상별 발췌본으로 나누는 방식이 현재 회의 결론과 가장 맞는 상태

### 2. 1차 범위는 Header 정책 우선

| 항목 | 현재 상태 | 이번 라운드 결론 |
| --- | --- | --- |
| Header | 초안 존재, 비교적 먼저 열 수 있는 상태 | 1차 공개 범위로 우선 진행 |
| Entry Point | `Favorite Nudge`, `Redirect to MINI`, metadata 등 영향 요인 다수 | 후속 단계로 분리 |
| Common UI | `Loading`, `Bottom Sheet`, `Bridge Screen` 등 추가 정리 필요 | 별도 정책 묶음으로 후속 정리 |
| Full-Flex 확장 | 인증 MINI 전체 확대 의견 존재 | 이번 정책 배포 범위에는 일단 포함하지 않음 |

#### 범위 판단 메모

- 이번 프로젝트는 모든 정책을 한 번에 여는 방식보다, 먼저 공개 가능한 단위부터 정착시키는 방식이 더 안전한 상태
- 그래서 `Header`를 첫 단계로 두고, 나머지는 같은 상위 정책 아래에서 순서대로 이어가는 구조가 현재 기준에 맞는 상태

### 3. 추진 순서와 협업 방식

| 단계 | 해야 할 일 | 목적 |
| --- | --- | --- |
| Step 1 | UX/UI 가이드라인 정책 업데이트 범위 정의 | 방향성, 요구사항, 사내/외 범위, 개발 체크 항목 정리 |
| Step 2 | LIFF PM 중심 Tech Review 진행 | Developer Console / Feature Flag / 개발 가이드 영향도 확인 |
| Step 3 | LDS와 Developer Site 게시 위치 협의 | 사내용 / 사외 공개용 콘텐츠 구조 결정 |
| Step 4 | 콘텐츠 작성 및 리뷰 | LDS용 / Developer Site용 문서 초안 작성 후 MUX 리뷰 |
| Step 5 | LDS / Developer Site / Developer Console 반영 | 게시 완료 후 반영 상태 공유 |

#### 협업 메모

- `Developer Site`는 가이드라인을 업로드하는 공개 문서 채널로 분리
- `Developer Console`은 실제 기능이나 시스템 설정이 바뀌는 항목으로 분리
- `Full-Flex Translucent`처럼 Console 업데이트가 필요한 항목은 Tech Review에서 LIFF PM과 확인 필요
- `Left Button Area`는 Feature Flag 제어 가능성과 Console 개선 필요 여부를 함께 확인 필요

## 후속 업무 R&R 협의 자료

- Source: [MINI PF_MINI App UX Policy - Project Task](https://wiki.workers-hub.com/display/CommunicationCompany/MINI+PF_MINI+App+UX+Policy+-+Project+Task) (`pageId=4250409480`, `v4`)
- Checklist Source: [MINI PF_MINI App UX Policy_Header Guideline Content Checklist (TBD)](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4164182847) (`pageId=4164182847`, `v12`)
- Slack: [MINI App UX/UI Policy: Guideline 프로젝트 추진 방향 및 업무 협의](https://group-workers-hub.slack.com/archives/C08DKSGGEES/p1780388531446959)
- Checklist Review Slack: [2026-06-04 checklist review thread](https://group-workers-hub.slack.com/archives/C08DKSGGEES/p1780550989086619?thread_ts=1780276640.565509&cid=C08DKSGGEES)
- 목적: UX/UI 가이드라인 정책 업데이트를 실행 단계로 넘기기 전에, 각 담당자가 맡을 범위와 완료 기준을 먼저 맞추기 위한 협의 자료
- 현재 기준: `MUX`가 정책 범위를 정의하고, `LIFF PM / LIFF Dev / Native Dev / LDS PM / CBD / Dev Doc Writers`가 실행 범위별 Owner 또는 Supporter로 붙는 구조
- 협의 상태: UX 실무자와는 `Developer Console / Developer Site 분리`, `Tech Review 추진 방향`, `LIFF PM과 추가 논의 필요 항목`에 대한 1차 협의 완료
- Checklist 리뷰 상태: UX 실무자 인라인 코멘트 확인 완료, 제안 방향에 큰 이견 없음. `Developer Site / Developer Console` 분리 내용은 checklist에 추가 보완 완료

## 프로젝트 방향성 위키 요약

- Source: [[Request Review] Publishing UX Policy & Guideline](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4161509972) (`pageId=4161509972`, `v51`, comment `4330058160`)
- 이 위키는 `Header` 단일 가이드가 아니라 `MINI Common UX Policy & Guideline` 전체 구조를 제안하는 문서다.
- 핵심 목표는 MINI Platform / Tab 성장에 필요한 공통 UX 구조를 만들고, 정책 작성 → 구현 → 검증 → 업데이트 흐름으로 계속 개선하는 것이다.

| 구분 | 요약 |
| --- | --- |
| 배경 | Header 및 Entry Point UX 정책 / 가이드라인 초안은 작년에 있었지만, 실제 개선 과제가 먼저 진행되면서 공식 공개가 늦어진 상태 |
| 목표 | 사용자 저변, 사용 종류, 사용 빈도 확대를 위해 공통 사용자 경험 구조를 구축 |
| 기대 효과 | 실험 속도 향상, 팀 간 재논의 감소, MINI App 품질과 UX 일관성 확보, KPI 책임 명확화, CP 온보딩 속도 향상 |
| 지금 필요한 이유 | MINI 생태계가 커지는 상황에서 외부 공개 가이드가 없으면 온보딩, 리뷰, 커뮤니케이션이 사람 의존적으로 반복될 수 있음 |
| 정책 구조 | `L1. Platform Surface UX Policy`, `L2. MINI App Design Guidelines`, `L3. Service Behavior UX Policy`로 나누어 관리 |
| 운영 방식 | 한 번 발행하고 끝내지 않고, 정책 정의 → 서비스 적용 → 사용자 지표 / 리서치 검증 → 정책 업데이트 순서로 운영 |
| 로드맵 | P0 원칙 합의, P1 Platform Surface UX Policy / Header Guideline, P1.5 MINI App Design Guideline 작성, P2 Service Behavior UX Policy 작성, P3 Service Behavior UX Policy 발행 |

### 방향성 위키에서 현재 프로젝트와 연결되는 부분

- 현재 로컬 문서의 `Header` 우선 진행은 방향성 위키의 `P1` 단계와 연결된다.
- Developer Site 이미지 변경과 IA 개선도 `P1` 단계에서 함께 검토해야 하는 항목으로 정리돼 있다.
- 동일 브랜드 내 복수 MINI App 허용 기준과 운영 방식은 `L3. Service Behavior UX Policy`의 `3-A 공통 동작 기준`에 들어갈 수 있는 정책 주제다.
- 따라서 금주 유저 리서치 결과는 Header Guideline과 별개로, 후속 Service Behavior UX Policy 작성의 근거로 사용할 수 있다.

## MINI App 운영 정책 리서치 업데이트

| 항목 | 현재 상태 |
| --- | --- |
| 관련 Slack | [MINI App Operating Policy research thread](https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1781658404809679) |
| 관련 설문 위키 | [MINI App 운영 유저 리서치 설문 문항](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4243908582) |
| 확인 주제 | 동일 브랜드 안에서 주문, 쿠폰, 멤버십 등이 각각 별도 MINI App으로 운영되는 구조를 유저가 자연스럽게 이해하는지 확인 |
| 현재 상태 | 금주부터 유저 리서치 진행 중 |
| 정책 제안 방향 | 리서치 결과를 바탕으로 동일 브랜드 내 복수 MINI App 허용 기준과 운영 방식 업데이트 제안 |
| 정책 연결 위치 | `L3. Service Behavior UX Policy` 중 `공통 동작 기준` 후보 |

### 협의에서 먼저 맞출 항목

| 협의 항목 | 확인할 내용 | 결정 결과물 |
| --- | --- | --- |
| UX/UI 가이드라인 정책 업데이트 방향성 협의 | 이번 업데이트에서 어떤 정책을 우선 수정할지 확인 | UX/UI 가이드라인 정책 업데이트 항목 |
| UX/UI 가이드라인 업데이트 요구사항 반영 | 기존 회의, Slack, 개발 질의에서 나온 요구사항을 정책 항목으로 반영할지 확인 | 반영 대상 요구사항 목록 |
| 사내/외 범위 구분 | LDS와 Developer Site에 각각 어디까지 공개할지 구분 | 사내용 / 사외 공개용 범위 기준 |
| Developer Site / Console 구분 | 문서 게시 항목과 실제 Console 기능 변경 항목 분리 | Developer Site 반영 항목 / Console 업데이트 항목 |
| 개발 가이드 업데이트 항목 체크 | Feature Flag On/Off, Value 값 변경, UI 구성 요소 디폴트값 변경 가능 여부 확인 | Dev Guide 업데이트 필요사항 |
| Left Button Area 검토 | Feature Flag 제어만으로 가능한지, Console 개선이 필요한지 확인 | LIFF PM 논의 결과 |

### R&R 최신 기준

| Role | 주요 책임 | 협의 필요 사항 |
| --- | --- | --- |
| MUX | UX/UI 가이드라인 정책 범위 정의, 콘텐츠 구조 결정, 정책 방향 관리 | LDS / Developer Site에 반영할 정책 범위 확정 |
| PM | 전체 일정 관리, 의사결정 정리, stakeholder sync, wiki / Slack 관리 | 각 Task의 Owner / Supporter / 완료 기준 정리 |
| LIFF PM | Tech Review 리딩, Developer Console 및 Feature Flag 영향도 확인 | `Full-Flex Translucent`, `Left Button Area` 등 개발 영향 범위 확정 |
| LIFF Dev / Native Dev | UI 구성 요소 디폴트값 변경 가능 여부, Feature Flag / Value 값 변경 영향도 확인 | 실제 개발 대응 가능 범위와 리스크 공유 |
| LDS PM | LDS 내 게시 위치, IA 구조, 콘텐츠 구성 협의 | LDS에 들어갈 정책 범위와 게시 방식 확정 |
| CBD | Developer Site 게시 위치 및 게시 프로세스 조율, Console 업데이트 필요 시 대응 | 외부 공개용 문서 목차, 작성 범위, 게시 일정 확인 |
| Dev Doc Writers | Developer Site용 콘텐츠 초안 작성 및 리뷰 대응 | 작성 담당자, 초안 일정, CC 범위 확인 |
| PR Reviewer | 사내 / 사외 공개 전 콘텐츠 리뷰 | 사내용 리뷰와 사외 공개용 리뷰 기준 분리 |

### Task별 실행 기준

| Phase | Task | Owner | Supporter / Reviewer | Output | 완료 기준 |
| --- | --- | --- | --- | --- | --- |
| Scope | UX/UI 가이드라인 정책 업데이트 범위 정의 | MUX | PM | UX/UI 가이드라인 정책 항목 | 방향성, 요구사항, 사내/외 범위, 개발 체크 항목 정리 완료 |
| Tech Review | UX/UI 정책 변경에 따른 기술 영향도 검토 | LIFF PM | MUX, LIFF Dev, Native Dev, PM | 기술 영향도 검토 결과 / Developer Console 및 Feature Flag 업데이트 항목 | UI 구성 요소 디폴트값 변경, Feature Flag, Console 업데이트 필요 범위 정리 완료 |
| Tech Review | Dev 개발 가이드 업데이트 필요 범위 확인 | LIFF Dev / Native Dev | PM | Dev Guide 업데이트 필요사항 | Developer Site 및 LUI 가이드 반영 항목 정리 완료 |
| Content - LDS | LDS 내 정책 반영 위치 협의 | MUX / LDS PM | LDS PM | LDS 반영 위치 후보 및 최종 위치 | LDS IA 구조와 콘텐츠 구성 결정 |
| Content - LDS | LDS용 콘텐츠 작성 | LDS PM | MUX | LDS용 콘텐츠 | LDS Writer 의뢰 또는 MUX 주도 작성 완료 |
| Content - Developer Site | Developer Site 내 정책 반영 위치 협의 | Dev Doc Writers | CBD | Developer Site 반영 위치 후보 및 최종 위치 | 외부 공개용 목차와 작성 범위 확정 |
| Content - Developer Site | Developer Site용 콘텐츠 작성 | CBD / MUX | Dev Doc Writers | Developer Site용 콘텐츠 | Dev Doc Writers 초안 작성 후 MUX 리뷰 완료 |
| Review | 콘텐츠 게시 전 사내 리뷰 | MUX | PR Reviewer | 사내 내부용 콘텐츠 PR 리뷰 코멘트 | 정책 범위, 개발 영향도, 게시 위치 확인 완료 |
| Review | 콘텐츠 게시 전 사외 공개용 리뷰 | MUX | PR Reviewer | 사외 공개용 콘텐츠 리뷰 코멘트 | 외부 공개 문구, 표현, 링크, 정책 범위 확인 완료 |
| Publish | LDS 콘텐츠 게시 | LDS PM | MUX | LDS 업데이트 완료 | 확정된 위치에 LDS 콘텐츠 게시 완료 |
| Publish | Developer Site 콘텐츠 게시 | CBD | MUX | Developer Site 업데이트 완료 | 게시 요청일에 맞춰 콘텐츠 업데이트 완료 |
| Publish | Developer Console 업데이트 | CBD | LIFF PM, PM | Developer Console 업데이트 완료 | UX/UI 정책 가이드라인에 따른 Console 업데이트 완료 |
| Follow-up | 게시 후 반영 상태 확인 및 공유 | MUX | - | 후속 이슈 목록 | LDS / Developer Site / Developer Console 반영 상태 공유 완료 |

## 영향 범위 / 의존성

- `MUX`가 관리하는 UX 원칙과 기존 `Header Guideline` 초안 영향 범위
- `LIFF PM / LIFF Dev / Native Dev`의 기술 영향도 검토 결과 의존성
- `Feature Flag`와 `Developer Console`에서 실제 제어 가능한 항목 확인 의존성
- `CBD`의 `Developer Site` 게시 구조, 레이아웃, 이미지 반영 방향 의존성
- `LDS PM`의 LDS 내 게시 위치와 IA 구조 결정 의존성
- `Full-Flex View`, `Redirect to MINI`, metadata, common UI 관련 후속 프로젝트와의 정합성 의존성

## 현재 확인 포인트

- 상위 개념은 `Header 정책`만이 아니라 더 넓은 `UX policy/guideline`으로 설명하는 편이 맞다는 합의가 이미 생긴 상태
- 이번 라운드의 실질적인 첫 공개 범위는 `Header`로 정리된 상태
- UX 실무자와는 Project Task wiki 업데이트 방향과 추진 방식에 대한 1차 협의 완료
- `Header Guideline Content Checklist`는 UX 실무자 리뷰 완료 상태이며, 제안 방향에 큰 이견 없음
- `Developer Site / Developer Console / Family Service(LDS)`별 포함 범위를 나누는 기준표는 `Checklist v12`에 반영된 상태
- `Developer Site`는 가이드라인을 올리는 문서 채널이고, `Developer Console`은 실제 기능 변경이 필요한 항목으로 분리하기로 정리 완료
- `Full-Flex Translucent`처럼 Console 업데이트가 필요한 항목은 Tech Review에 포함하고, LIFF PM이 주도하되 MUX와 PM이 Supporter로 대응하는 방향에 이견 없음
- `Left Button Area`는 Console 개선이 필요한지, Feature Flag 제어만으로 충분한지 LIFF PM과 추가 논의 필요
- `MINI App 운영 정책`은 유저 리서치 결과를 바탕으로 동일 브랜드 내 복수 MINI App 허용 기준과 운영 방식 업데이트를 제안하는 흐름으로 정리
- 이 운영 정책은 방향성 위키 기준 `L3. Service Behavior UX Policy`의 후속 정책 항목으로 연결 가능
- `Entry Point`는 ongoing task 영향이 많아 지금 바로 같이 열기엔 무거운 상태
- `Common UI`는 별도 묶음으로 나눠야 할 정도로 남은 항목이 많은 상태
- `Developer Site` 반영은 문서 품질만으로 해결되지 않고 `CBD / Dev Doc Writers` 정렬이 필요한 상태
- LDS 반영은 `LDS PM`과 게시 위치 및 IA 구조를 먼저 맞춰야 하는 상태

## 공개 대상 / 롤아웃 조건

- `미니 개발팀`: 정책 + 개발 시 참고해야 할 범위 중심 공개
- `Family Service`: 적용 가능한 UX 규칙과 예외 기준 중심 공개
- `3rd party CP`: 외부 공개 가능한 최소 정책과 사용 규칙 중심 공개
- 외부 게시 전에는 대상별 발췌 기준, 검토 주체, 게시 채널이 먼저 정리돼야 하는 상태

## 현재 기준으로 알아둬야 할 미확정 사항

- `Target Version` `TBD`
- `Header` 이후 `Entry Point / Common UI`를 언제 이어서 열지 `TBD`
- 대상별 공개 범위 checklist는 리뷰 완료. 실제 게시용 목차와 문서 포맷은 후속 정리 필요
- `Developer Site` 반영 레이아웃과 이미지 정책 `CBD` 정렬 필요
- `Developer Console` 업데이트 대상 중 `Left Button Area` 포함 여부 `TBD`
- `Feature Flag`로 제어 가능한 범위 `LIFF PM` 확인 필요
- 게시 전 추가 리뷰 절차 필요 여부 확인 필요

## 사양변경사항

### 현재 추적 메모

| 일자 | 내용 | 비고 |
| --- | --- | --- |
| `2026-05-20` | UX/UI sync에서 공통 정책 프로젝트 재추진 결정 | `Full-Flex View` 정책 혼선이 직접 계기 |
| `2026-05-20` | `Header`를 1차 범위로 우선 진행 결정 | `Entry Point / Common UI`는 후속 분리 |
| `2026-05-20` | Slack thread에서 `Header`보다 상위 개념인 `UX policy/guideline` framing 필요 의견 정리 | 프로젝트 설명 축 수정 |
| `2026-05-20` | `2026-05-22` weekly mtg, `2026-05-26` detailed discussion agenda slot 확보 | kick-off 준비 단계 |
| `2026-06-04` | Project Task wiki `v4` 반영 | `Scope / Tech Review / Content / Review / Publish / Follow-up` 실행 단계 정리 |
| `2026-06-04` | UX 실무자와 Developer Console / Developer Site 분리 표기 협의 완료 | [Slack](https://group-workers-hub.slack.com/archives/C08DKSGGEES/p1780388531446959) |
| `2026-06-04` | `Header Guideline Content Checklist` 리뷰 완료 | UX 실무자 제안 방향에 큰 이견 없음. Developer Site / Console 분리 내용 보완 완료 |
| `2026-06-04` | Tech Review는 LIFF PM 주도, MUX와 PM Supporter 방향으로 정리 | `Full-Flex Translucent` 등 Console 업데이트 항목 포함 |
| `2026-06-04` | `Left Button Area`는 LIFF PM과 추가 논의 필요 항목으로 유지 | Feature Flag 제어 가능 여부 확인 필요 |
| `2026-06-17` | 프로젝트 방향성 위키 확인 및 요약 반영 | `MINI Common UX Policy & Guideline`을 L1 / L2 / L3 구조로 관리 |
| `2026-06-17` | MINI App 운영 정책 유저 리서치 진행 및 정책 제안 흐름 반영 | 동일 브랜드 내 복수 MINI App 허용 기준 / 운영 방식 업데이트 후보 |
| `2026-06-24` | Project Direction wiki `Key Milestone` tracking comment 업데이트 | `IN PROGRESS`, target `TBD`, Tech Review / LDS / CBD next action 기록 |

## 다음 단계

- `2026-06-16` 주간회의에서 프로젝트 추진을 위한 R&R, 배경, 목표 재공유 및 협의
- MINI App 운영 정책 유저 리서치 진행 상황과 결과 확인
- 동일 브랜드 내 복수 MINI App 허용 기준과 운영 방식 정책 제안 초안 준비
- `LIFF PM`과 Tech Review 범위 확인
- `Full-Flex Translucent` Console 업데이트 필요 범위 확인
- `Left Button Area`의 Console 개선 필요 여부와 Feature Flag 제어 가능 범위 확인
- `LDS PM`과 LDS 게시 위치 및 IA 구조 협의
- `CBD / Dev Doc Writers`와 Developer Site 목차, 작성 범위, 게시 일정 협의
- 체크리스트 기준으로 UX/UI 가이드라인 업데이트 요구사항을 정책 항목, 사내용 범위, 사외 공개용 범위로 분리
