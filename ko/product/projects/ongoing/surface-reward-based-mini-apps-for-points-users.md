---
title: 포인트 유저 대상 혜택 미니앱 추천
owner: Jean.sjkim
last_updated: 2026-07-16
status: PLAN
domain: PLATFORM
target: TBD
startDate: 2026-06-05
---

# 포인트 유저 대상 혜택 미니앱 추천 Spec & Status

- Local alias: `Surface Reward-Based MINI Apps for Points Users`
- Year: `2026`
- PIC: `김소정`
- Document Category: `백로그 전환 / 기획 초안 / 상태 추적`
- Target Reader: `기획 / UX / 개발 / 데이터 분석 / CBD`
- Primary Source: [SoJeong mirror project doc](/Users/user/mini-pm-docs/sojeong/projects/surface-reward-based-mini-apps-for-points-users.md)
- Supplemental Source: [Surface Reward-Based MINI Apps (AI ポイ活 Agent)](/Users/user/mini-pm-docs/bokyung/projects/tbd-surface-reward-based-mini-apps.md)
- Source Updated At: `2026-07-15 로컬 문서 / 팀 scrum / 보완 concept 재확인`

## 한눈에 보기

| 항목 | 내용 |
| --- | --- |
| 상태 | `PLAN` |
| 타겟 버전 | `TBD` |
| 현재 단계 | `기획중`, `대상 유저 / 노출 위치 / 데이터 소스 확정 필요` |
| 기대효과 | `+25K~50K DAU` |
| 핵심 가설 | 혜택 탐색 니즈가 있는 포인트 유저에게 보상형 MINI App을 명확하게 추천하면 MINI App 재방문과 실행을 늘릴 수 있음 |
| 최신 보완점 | 단순 추천 영역뿐 아니라 `AI 포이카츠 Agent / 오늘의 플랜 / LIFF 앱` 방식도 검토 후보로 추가 |
| 다음 액션 | 포인트 유저 정의, 혜택 앱 후보군, 노출 위치, 데이터 소스, KPI 산출 기준 확정 |

## 현재 요약

- 이 기획은 포인트나 혜택에 관심이 있는 JP 유저가 혜택형 MINI App을 더 쉽게 발견하도록 만드는 안건이다.
- 현재 scrum 기준으로는 `기획중`이며, 최근 주차에는 큰 업데이트가 없었다.
- 남은 핵심 판단은 `누구에게`, `어디에`, `어떤 혜택 정보를`, `어떤 데이터로` 보여줄지 확정하는 것이다.
- 보완 concept으로는 MINI Tab 추천 영역 외에, LIFF 앱에서 오늘 실행할 혜택 앱을 순서대로 안내하는 `오늘의 플랜` 방식이 확인됐다.

## 배경

- 프로모션, 포이카츠, 미션형 게임처럼 혜택을 찾는 유저가 있지만, 현재 MINI App 탐색 구조에서는 관련 앱을 빠르게 찾기 어렵다.
- 혜택에 민감한 JP 유저는 약 50만 명으로 추정되지만, 포인트 유저와 MINI App 유저의 교집합은 약 18% 수준으로 낮게 언급됐다.
- CBD는 ポイ活 게임 특집을 Featured MINI에서 수동 큐레이션하고 있다. 이 흐름은 혜택형 앱 수요가 있다는 근거이면서, 자동화나 개인화 여지가 있다는 신호다.

## 문제

### 1. 혜택형 MINI App을 발견하기 어려움

- 유저가 포인트, 미션, 쿠폰, 캠페인 혜택을 찾고 있어도 MINI Tab 안에서 관련 MINI App을 바로 발견하기 어렵다.
- 일반 추천 목록에서는 혜택형 앱의 클릭 이유가 다른 앱과 충분히 구분되지 않는다.

### 2. 행동을 시작할 이유가 약함

- `N개 보상 대기 중`, `오늘 받을 수 있는 포인트`처럼 바로 눌러볼 이유를 주는 정보가 부족하다.
- 혜택을 확인하거나 완료하고 싶어 하는 유저에게 명확한 클릭 트리거를 만들지 못하고 있다.

### 3. 포인트 유저와 MINI App 사용 흐름이 약하게 연결됨

- 포인트/혜택 관심 유저 풀은 크지만, 이 유저가 MINI App 사용으로 넘어가는 구조가 약하다.
- 혜택형 MINI App을 별도 추천 단위나 플랜 단위로 묶지 않으면 DAU와 Session 견인 가능성이 낮다.

## 목표

- 포인트/혜택 관심 유저에게 보상형 MINI App을 더 명확하게 노출
- 혜택 기반의 클릭 이유를 만들어 MINI App 실행과 재방문 증가
- 혜택형 MINI App 후보를 운영 또는 자동 추천 단위로 묶어 탐색 흐름 단축
- 가능하면 1회 진입에서 여러 앱을 순서대로 실행하는 session chaining 구조까지 검토

## 제안 방향

### 1. MINI Tab 내 포이카츠 추천 영역

| 항목 | 방향 |
| --- | --- |
| 노출 대상 | 포인트/혜택 탐색 성향이 있는 유저 |
| 노출 콘텐츠 | 포이카츠, 미션형, 활동 보상형 MINI App |
| 화면 맥락 | MINI Tab 추천 또는 탐색 지면 후보 |
| 목적 | 혜택 목적 유저를 관련 MINI App으로 빠르게 연결 |

### 2. 보상 상태 기반 배지/문구

| 후보 표현 | 목적 |
| --- | --- |
| `N개 보상 대기 중` | 즉시 확인할 이유 제공 |
| `오늘 받을 수 있는 포인트` | 일 단위 행동 유도 |
| `미션 진행 중` | 재방문과 완료 행동 유도 |
| `혜택 앱 추천` | 영역 성격 명확화 |

### 3. AI 포이카츠 Agent / 오늘의 플랜

| 항목 | 방향 |
| --- | --- |
| Concept | AI가 오늘 실행할 혜택 앱 3개를 순서대로 제안 |
| Entry | MINI Tab의 AI Agent 카드 또는 혜택 추천 진입점 |
| Experience | LIFF 앱에서 플랜 확인 후 각 Step을 눌러 MINI App 실행 |
| MVP | AI 없이 룰 기반으로 혜택 앱 3개 큐레이션 가능 |
| 확장 | 방문 이력, 완료율, LINE Point 연계 후 개인화와 re-engagement 검토 |

## 구현 방식 검토

| 방식 | 장점 | 한계 | 현재 판단 |
| --- | --- | --- | --- |
| MINI Tab 모듈 | 개발 범위가 상대적으로 작고 탐색 지면에 바로 붙일 수 있음 | 여러 앱을 순서대로 실행하는 흐름과 진행률 관리가 약함 | 1차 노출 영역 후보 |
| 별도 LIFF 앱 | 오늘의 플랜, 진행률, 개인화 문구, session chaining을 만들기 쉬움 | 신규 LIFF와 경량 API, 복귀 감지 방식 검토 필요 | KPI 기여를 크게 보려면 검토 가치 높음 |

## KPI 후보

| 구분 | 지표 | 목적 |
| --- | --- | --- |
| Primary | 혜택 추천 영역 CTR | 추천 영역이 실제 클릭 트리거로 작동하는지 확인 |
| Primary | 혜택형 MINI App 실행 수 / Session | 클릭 이후 MINI App 사용으로 이어지는지 확인 |
| Primary | 플랜 내 Step 완료 수 | LIFF 방식 적용 시 여러 앱 연속 실행이 만들어지는지 확인 |
| Secondary | 포인트 유저 중 MINI App 실행 전환율 | 포인트 유저와 MINI App 유저 간 교집합 확대 확인 |
| Secondary | 추천 노출 후 재방문율 | 혜택형 앱이 반복 사용을 만드는지 확인 |
| Guardrail | 일반 추천 영역 CTR 변화 | 신규 영역이 기존 추천 영역을 과도하게 잠식하지 않는지 확인 |

## 현재 확인 포인트

| 항목 | 현재 상태 | 확인 필요 |
| --- | --- | --- |
| 대상 유저 | 포인트/혜택 탐색 성향 유저로 가정 | 세그먼트 정의, 규모, 최신 데이터 확인 |
| 수치 근거 | 약 50만 명, 교집합 18% 언급 | 산출 기준과 최신성 확인 |
| 후보 앱 | 조지아, de懸賞 시리즈, ソリティア/ナンプレ 등 언급 | 운영 후보군과 제외 기준 정리 |
| 데이터 소스 | 혜택 앱 리스트, 보상 상태, 방문 이력 후보 | LandPress, CBD 운영 데이터, MINI BE API 가능 여부 확인 |
| 노출 위치 | MINI Tab 추천/탐색 지면 후보 | 기존 추천 영역과의 우선순위 확정 |
| 구현 방식 | 모듈 또는 LIFF 앱 후보 | 복귀 감지, 진행 상태 저장, API 범위 검토 |
| 일정 | `TBD` | 26년 내 타겟 버전과 개발/QA 일정 확인 |

## 의사결정 히스토리

| 일자 | 내용 | 반영 위치 |
| --- | --- | --- |
| `2026-06-05` | 백로그에서 김소정 담당 프로젝트로 전환 | 초기 `spec_status.md` 생성 |
| `2026-W24` | 대상 유저 정의, 추천 영역 노출 위치, 보상 배지/문구 정책, KPI 측정 방식이 필요 항목으로 정리 | 확인 포인트 / 다음 액션 |
| `2026-W26~W27` | scrum 기준 업데이트 없음. 대상 유저, 노출 위치, 데이터 소스 확정 필요 상태 유지 | 한눈에 보기 / 현재 확인 포인트 |
| `2026-07-15` | AI 포이카츠 Agent / 오늘의 플랜 / LIFF 앱 방식 보완 concept 확인 | 제안 방향 / 구현 방식 검토 |

## 다음 액션

| 우선순위 | 액션 | 목적 |
| --- | --- | --- |
| `P0` | 포인트/혜택 유저 세그먼트와 규모 재확인 | 타겟 정의와 기대효과 검증 |
| `P0` | 혜택형 MINI App 후보군과 운영 기준 정리 | 추천 후보 관리 방식 확정 |
| `P0` | MINI Tab 노출 위치와 기존 추천 영역 우선순위 확인 | 실제 노출 지면 결정 |
| `P0` | 보상 상태, 미션 상태, 방문 이력 데이터 소스 확인 | 배지/문구와 개인화 가능 범위 판단 |
| `P1` | LIFF 앱 방식 feasibility 확인 | 오늘의 플랜, 진행률, session chaining 가능성 검토 |
| `P1` | KPI 측정 방식과 로그 정의 | DAU / Session 기여를 측정할 기준 마련 |

## Source of Truth / Sync Basis

| 구분 | 링크 | 이 문서에 반영한 내용 |
| --- | --- | --- |
| Local spec | [현재 spec_status.md](/Users/user/aiwork/md/2026/Surface%20Reward-Based%20MINI%20Apps%20for%20Points%20Users/spec_status.md) | 김소정 담당 상태 추적 기준 |
| SoJeong mirror | [surface-reward-based-mini-apps-for-points-users.md](/Users/user/mini-pm-docs/sojeong/projects/surface-reward-based-mini-apps-for-points-users.md) | 초기 문제/가설/기대효과 기준 |
| Supplemental concept | [tbd-surface-reward-based-mini-apps.md](/Users/user/mini-pm-docs/bokyung/projects/tbd-surface-reward-based-mini-apps.md) | AI 포이카츠 Agent, 오늘의 플랜, LIFF 방식 |
| Team scrum | [2026-W24](/Users/user/mini-pm-docs/팀공통/scrum/2026-W24.md), [2026-W26](/Users/user/mini-pm-docs/팀공통/scrum/2026-W26.md), [2026-W27](/Users/user/mini-pm-docs/팀공통/scrum/2026-W27.md) | 기획중 상태와 미확정 항목 |
| Legacy backlog | `mini-pm-docs/팀공통/backlog/platform/surface-reward-based-mini-apps-for-points-users.md` | 현재 로컬에서 파일 미확인. 과거 원본으로만 기록 |

## Related Documents

| 문서 | 핵심 내용 | 반영 위치 |
| --- | --- | --- |
| [FY26 MINI App - CBD Project (WIP)](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4172955661) | CBD FY26 전략, MINI Tab 추천/콘텐츠 맥락 | 배경 / 제안 방향 |
| [FY2026 1H MINI PF × CBD Sync MTG](https://wiki.workers-hub.com/pages/viewpage.action?pageId=3970196290) | MINI PF와 CBD의 session 목표, 포인트/게임 카테고리 가능성 | 배경 / KPI 후보 |
| [5/28公開 Featured MINI 企画 / ポイ活ゲーム特集](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4022257971) | ポイ活 게임 특집과 후보 앱 목록 | 후보 앱 / Related context |

## Communication Channels

| 채널 / 링크 | 핵심 내용 | 결론 / 미정 | 반영 위치 |
| --- | --- | --- | --- |
| 전용 Slack thread 미확인 | 현재 확인한 기준에서는 이 프로젝트 전용 Slack thread가 별도 정리되지 않음 | Slack thread가 생기면 링크만 남기지 말고 어떤 논의인지 1줄 요약 필요 | 메모 |
| Team scrum notes | W24~W27 scrum에서 프로젝트 상태와 미확정 항목 관리 | 대상 유저, 노출 위치, 데이터 소스 확정 필요 | 한눈에 보기 / 다음 액션 |

## 메모

- 이 문서는 아직 정식 PRD가 아니라 `기획 초안 + 상태 추적` 기준 문서다.
- 현재는 `추천 영역`과 `오늘의 플랜 LIFF`를 모두 후보로 둔다. 둘 중 하나를 확정하려면 KPI 기여 구조와 개발 범위를 같이 비교해야 한다.
- 보상/포인트 표현은 실제 LINE Point 정책과 연결될 수 있어, CBD 정책 확인 전에는 확정 문구로 쓰지 않는다.
