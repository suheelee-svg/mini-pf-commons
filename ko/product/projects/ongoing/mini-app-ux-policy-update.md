---
title: MINI UX Policy & Roadmap
owner: Jean.sjkim
last_updated: 2026-07-16
status: IN PROGRESS
domain: UX
target: TBD
startDate: 2026-05-20
---

# MINI UX Policy & Roadmap Spec & Status

- Local alias: `MINI UX Policy & Roadmap`
- Year: `2026`
- PIC: `김소정`
- Document Category: `정책 기획 / 상태 추적 / 히스토리 기준 문서`
- Target Reader: `기획 / MUX / 개발 / CBD 운영 / Dev Doc Writers`
- Primary Source: [LINE MINI PF - MINI PF Usability Improvement PRD](https://wiki.workers-hub.com/pages/viewpage.action?pageId=3575455329) (`pageId=3575455329`, `v27`)
- Execution Source: [MINI PF_MINI Common UX Policy - Project Task](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4250409480) (`pageId=4250409480`, `v5`)
- Checklist Source: [MINI PF_MINI App UX Policy_Header Guideline Content Checklist (TBD)](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4164182847) (`pageId=4164182847`, `v18`)
- Direction Source: [[Request Review] Publishing UX Policy & Guideline](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4161509972) (`pageId=4161509972`, `v52`)
- Jira: [MINIPF-190 MINI Common UX Policy & Guideline](https://jira.workers-hub.com/browse/MINIPF-190) (`In Progress`)
- Source Updated At: `2026-07-15 Project Task / Header Checklist / Direction wiki / Jira 재확인`
- 작성 일자: `260520`

## 한눈에 보기

| 항목 | 내용 |
| --- | --- |
| 상태 | `IN PROGRESS` |
| 타겟 버전 | `TBD` |
| 기획서 상태 | `PRD v27 유지`, `Project Task v5 반영`, `Header Checklist v18 반영`, `Direction wiki v52 반영` |
| 관련 티켓 | `MINIPF-190`, `In Progress`, Assignee `Lee Seul Ah` |
| 현재 단계 | `MINI Common UX Policy & Guideline` 구조로 재정렬, Header Guideline을 1차 공개 범위로 실행 준비 |
| 핵심 변화 | Project Task 제목이 `MINI App UX Policy`에서 `MINI Common UX Policy`로 확장됨 |
| 선행 확인 | LIFF PM Tech Review, Developer Console 검증 항목, LDS 게시 위치, Developer Site 작성 범위 |
| 다음 액션 | Tech Review 범위 확정, Developer Site / Console / LDS 반영 범위 분리, 게시 전 리뷰 구조 정리 |

## 현재 요약

- 이 프로젝트는 `Header` 단일 가이드가 아니라 `MINI Common UX Policy & Guideline` 전체 구조를 만들기 위한 안건이다.
- 1차 실행 범위는 `Header Guideline`이다. `Entry Point`, `Common UI`, `Service Behavior`는 후속 단계로 나눈다.
- 최신 Project Task는 실행 단위를 `Scope`, `Tech Review`, `Content`, `Review`, `Publish`, `Follow-up`으로 정리한다.
- Header Checklist v18 기준으로 `Developer Site`, `Developer Console`, `Family Service(LDS)`를 분리해서 관리한다.
- Jira 기준 공식 티켓은 `MINIPF-190`이며, 상태는 `In Progress`다.

## 문서 목적

- 오래된 상위 PRD와 최근 실행 위키, checklist, Slack 논의를 하나의 기준 문서로 연결한다.
- 정책 작성, 기술 검토, 게시 채널, 남은 미정 사항을 한눈에 볼 수 있게 정리한다.
- daily, wrap-up, scrum, 기획서 히스토리 최신화 시 참고할 상태 기준을 남긴다.

## 적용 범위 / 비대상

| 구분 | 내용 |
| --- | --- |
| In Scope | MINI App과 Family Service에 공통으로 적용할 수 있는 UX policy / guideline 구조 정리 |
| In Scope | Header, Entry Point, Common UI, Service Behavior의 단계별 공개 구조 정리 |
| In Scope | Developer Site, Developer Console, LDS에 각각 어떤 내용을 둘지 분리 |
| Out of Scope | 개별 기능의 상세 구현 일정 확정 |
| Out of Scope | 모든 UX policy 항목의 즉시 외부 공개 |
| Out of Scope | 각 프로젝트별 화면 상세 사양 작성 |

## 핵심 정책 구조

| Layer | 범위 | 현재 연결 |
| --- | --- | --- |
| `L1. Platform Surface UX Policy` | 진입, 재진입, 추천/노출, 신뢰정보 패턴 | Header 이후 Entry Point, 추천/노출, metadata와 연결 |
| `L2. MINI App Design Guidelines` | Header, 공통 컴포넌트, 공통 인터랙션 | 이번 1차 범위인 Header Guideline과 직접 연결 |
| `L3. Service Behavior UX Policy` | 동일 브랜드 내 복수 MINI App 허용 기준, 업종별 동작 기준 | MINI App 운영 정책 리서치 결과와 연결 가능 |

## 진행 현황

| 일자 | 상태 | 의미 |
| --- | --- | --- |
| `2026-05-20` | UX/UI sync에서 공통 정책 프로젝트 재추진 결정 | Full-Flex View 정책 혼선이 직접 계기 |
| `2026-05-20` | `Header`를 1차 범위로 우선 진행 결정 | Entry Point / Common UI는 후속 분리 |
| `2026-06-04` | UX 실무자와 Developer Console / Developer Site 분리 표기 협의 | 문서 채널과 기능 설정 채널을 분리 |
| `2026-06-04` | Header Guideline Content Checklist 리뷰 완료 | 제안 방향에 큰 이견 없음 |
| `2026-06-17` | 프로젝트 방향성 위키 확인 | `MINI Common UX Policy & Guideline` L1 / L2 / L3 구조 반영 |
| `2026-06-24` | `MINIPF-190` 생성 | Jira 기준 상태 `In Progress` |
| `2026-07-15` | Project Task v5, Header Checklist v18, Direction wiki v52 확인 | 최신 버전 기준으로 로컬 문서 정리 |

## 실행 구조

| Phase | 현재 기준 | 확인 필요 |
| --- | --- | --- |
| Scope | MUX가 UX/UI 가이드라인 정책 범위 정의 | 사내/외 공개 범위, 개발 체크 항목 확정 |
| Tech Review | LIFF PM이 기술 영향도 검토 주도 | Full-Flex View default, Dark Translucent logic, Left Button Area |
| Content - LDS | LDS 내 정책 반영 위치 협의 | LDS IA 구조, 콘텐츠 작성 owner |
| Content - Developer Site | Dev Doc Writers / CBD와 게시 위치와 작성 범위 협의 | Developer Site 목차, 초안 작성, MUX 피드백 |
| Review | 사내용 / 사외 공개용 리뷰 분리 | PR Reviewer, 외부 공개 문구, 링크 확인 |
| Publish | LDS, Developer Site, Developer Console 반영 | 게시 일정, Console 업데이트 필요 여부 |
| Follow-up | 게시 후 반영 상태 확인 | LDS / Developer Site / Console 반영 상태 공유 |

## Header Checklist 최신 기준

| 대상 | 포함해야 할 내용 | 줄이거나 제외할 내용 | 현재 확인 포인트 |
| --- | --- | --- | --- |
| Developer Site | Header type, Anatomy, 영역별 허용 타입, 강제/금지 규칙, More 메뉴, Shrink Header | Family Service 내부 맥락, 내부 운영 메모, 내부 링크 | 외부 개발자가 바로 적용할 수 있는 규칙 중심으로 재구성 필요 |
| Developer Console | Header Type 검증 기준, Left / Right Button Area, Module_Mode Feature Flag, View Type 허용 범위 검증 | 가이드 설명, 디자인 상세 규칙, Do/Don't 예시 | CP 설정값이 policy 위반인지 판단할 수 있는 기준 필요 |
| Family Service(LDS) | 공통 Header 규칙, Family Service 전환 체크리스트, 내부 예외와 운영 맥락, Do/Don't 예시 | 외부 공개용 설명 톤, 불필요한 개발 링크 | 내부 서비스가 MINI App 규칙으로 넘어올 때 바뀌는 점 중심 |

## 현재 확인 포인트

| 항목 | 현재 상태 | 다음 판단 |
| --- | --- | --- |
| 상위 개념 | `Header`보다 넓은 `MINI Common UX Policy & Guideline`으로 설명 | 문서 제목과 stakeholder 설명도 이 기준으로 맞춤 |
| 1차 공개 범위 | Header 우선 | Entry Point / Common UI는 후속 단계로 관리 |
| Developer Site / Console 구분 | Checklist v18에 분리 기준 반영 | 문서 채널과 시스템 검증 항목을 계속 분리 |
| Tech Review | LIFF PM 주도, MUX / PM supporter | Full-Flex View, Dark Translucent, Left Button Area 확인 |
| LDS | Family Service용 내부 기준 관리 필요 | LDS 게시 위치와 IA 구조 협의 |
| Developer Site | CBD / Dev Doc Writers 정렬 필요 | 목차, 초안 작성, MUX review 흐름 확정 |
| 운영 정책 리서치 | 동일 브랜드 내 복수 MINI App 허용 기준과 연결 가능 | L3 Service Behavior UX Policy 후보로 관리 |

## 미확정 사항

| 항목 | 상태 | 필요한 확인 |
| --- | --- | --- |
| Target Version | `TBD` | 게시 일정과 개발 영향 범위 확정 후 업데이트 |
| Header 이후 범위 | `TBD` | Entry Point / Common UI / Service Behavior 순서 결정 |
| Developer Site 목차 | 미정 | CBD / Dev Doc Writers와 작성 범위 협의 |
| Developer Console 업데이트 | 일부 미정 | Left Button Area, Feature Flag, View Type 검증 로직 확인 |
| LDS 게시 위치 | 미정 | LDS PM과 IA 구조 협의 |
| 사외 공개 리뷰 절차 | 미정 | PR Reviewer와 외부 공개 문구 확인 방식 정리 |

## KPI / Expected Impact

| 지표 | 가설 / 목표 | 기준 |
| --- | --- | --- |
| `Close 관련 CS` | 버튼 역할과 종료 규칙을 더 분명하게 정리하면 혼선 감소 가능 | 현재 참고치 `연 4~8회`, 이후 감소 추적 |
| `Verified MINI App 전환 수` | 공통 UX 정책과 Verified 기준을 더 분명하게 보여주면 전환 설득력 상승 가능 | `TBD` |
| `정책 적용 범위` | 공통 원본과 대상별 가이드를 나누면 운영/개발 문의 대응 단순화 가능 | `Header 우선`, 이후 `Entry Point / Common UI` 확장 |

## 의사결정 히스토리

| 일자 | 내용 | 반영 위치 |
| --- | --- | --- |
| `2026-05-20` | UX/UI sync에서 공통 정책 프로젝트 재추진 결정 | 진행 현황 |
| `2026-05-20` | Header를 1차 범위로 우선 진행하기로 정리 | 적용 범위 / 현재 확인 포인트 |
| `2026-06-04` | UX 실무자와 Developer Console / Developer Site 분리 표기 협의 완료 | Header Checklist 최신 기준 |
| `2026-06-04` | Header Checklist 리뷰 완료, 제안 방향에 큰 이견 없음 | 진행 현황 |
| `2026-06-17` | Direction wiki에서 L1 / L2 / L3 정책 구조 확인 | 핵심 정책 구조 |
| `2026-06-24` | Jira `MINIPF-190` 생성, 상태 `In Progress` | 한눈에 보기 |
| `2026-07-15` | Project Task v5, Header Checklist v18, Direction wiki v52 최신화 | Source Updated At / Source of Truth |

## 다음 액션

| 우선순위 | 액션 | 목적 |
| --- | --- | --- |
| `P0` | LIFF PM과 Tech Review 범위 확정 | Full-Flex View, Dark Translucent, Left Button Area 영향도 확인 |
| `P0` | Developer Site / Developer Console / LDS 반영 범위 표 확정 | 문서 채널과 시스템 설정 항목 분리 |
| `P0` | CBD / Dev Doc Writers와 Developer Site 목차와 작성 방식 협의 | 외부 공개용 콘텐츠 작성 시작 |
| `P1` | LDS PM과 LDS 게시 위치 및 IA 구조 협의 | Family Service 내부 기준 게시 준비 |
| `P1` | MINI App 운영 정책 리서치 결과 확인 | L3 Service Behavior UX Policy 후보 정리 |
| `P1` | 게시 전 리뷰 절차 정리 | 사내용 / 사외 공개용 리뷰 기준 분리 |

## Source of Truth / Sync Basis

| 구분 | 링크 | 이 문서에 반영한 내용 |
| --- | --- | --- |
| 상위 PRD | [LINE MINI PF - MINI PF Usability Improvement PRD](https://wiki.workers-hub.com/pages/viewpage.action?pageId=3575455329) | 기존 UX policy 문제의식과 상위 목표 |
| 실행 위키 | [MINI PF_MINI Common UX Policy - Project Task](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4250409480) | 실행 phase, R&R, Tech Review / Content / Publish 구조 |
| Header Checklist | [MINI PF_MINI App UX Policy_Header Guideline Content Checklist (TBD)](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4164182847) | Developer Site / Console / LDS 분리 기준 |
| Direction wiki | [[Request Review] Publishing UX Policy & Guideline](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4161509972) | MINI Common UX Policy & Guideline 구조, roadmap, process |
| Jira | [MINIPF-190 MINI Common UX Policy & Guideline](https://jira.workers-hub.com/browse/MINIPF-190) | 공식 티켓 상태, assignee, wiki 연결 |
| Local supplement | [ongoing.md](/Users/user/aiwork/md/me/ongoing.md) | daily / wrap-up / scrum에서 참조할 local active 상태 |

## Related Documents

| 문서 | 핵심 내용 | 반영 위치 |
| --- | --- | --- |
| [UX/UI sync meeting note](/Users/user/aiwork/md/2026/UX_UI%20Bi-Weekly/LINE%20MINI%20PF%20-%20UX_UI%20Bi%20Weekly_Meeting%20Note_260520.md) | 2026-05-20 공통 정책 프로젝트 재추진 배경 | 진행 현황 |
| [meeting note wiki](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4152328039) | UX/UI sync 논의의 Confluence 기준 문서 | 진행 현황 |
| [MINI App 운영 유저 리서치 설문 문항](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4243908582) | 동일 브랜드 내 복수 MINI App 운영 기준 검토 | 현재 확인 포인트 |

## Communication Channels

| 채널 / 링크 | 핵심 내용 | 결론 / 미정 | 반영 위치 |
| --- | --- | --- | --- |
| [Slack coordination thread](https://group-workers-hub.slack.com/archives/C08DKSGGEES/p1779184424435819) | Header 단일 안건보다 상위 UX policy/guideline으로 설명해야 한다는 논의 | 프로젝트 framing을 `MINI Common UX Policy & Guideline`으로 정리 | 현재 요약 |
| [UX practitioner alignment thread](https://group-workers-hub.slack.com/archives/C08DKSGGEES/p1780388531446959) | UX 실무자와 Developer Site / Console 분리 및 추진 방향 협의 | 1차 alignment 완료, Tech Review 필요 | 진행 현황 / 실행 구조 |
| [Checklist review thread](https://group-workers-hub.slack.com/archives/C08DKSGGEES/p1780550989086619?thread_ts=1780276640.565509&cid=C08DKSGGEES) | Header Checklist 리뷰와 Developer Site / Console 분리 보완 | 제안 방향에 큰 이견 없음, 일부 LIFF PM 확인 필요 | Header Checklist 최신 기준 |
| [MINI App Operating Policy research thread](https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1781658404809679) | 동일 브랜드 내 복수 MINI App 운영 기준 관련 유저 리서치 논의 | 리서치 결과를 L3 Service Behavior UX Policy 후보로 연결 | 현재 확인 포인트 |

## 메모

- 이 문서의 최신 기준은 `MINI App UX Policy`가 아니라 `MINI Common UX Policy & Guideline`이다.
- `Developer Site`는 외부 개발자가 읽는 가이드 문서이고, `Developer Console`은 CP 설정값과 검증 결과를 확인하는 화면이다. 두 항목을 섞지 않는다.
- Slack 링크를 추가할 때는 링크만 남기지 않고 `무슨 논의였는지`, `결론 또는 미정`, `문서의 어느 섹션에 반영했는지`를 함께 적는다.
