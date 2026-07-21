---
title: MINI Activity
owner: bokyung-park
last_updated: 2026-07-21
status: DESIGN
domain: PLATFORM
target: "26.15.0 (TBD)"
startDate: "2026-05-13"
endDate: ""
---

## 관련 문서

- **Main Docu (검토 현황 총정리)**: https://wiki.workers-hub.com/pages/viewpage.action?pageId=4230290705
- PB Wiki: https://wiki.workers-hub.com/display/CommunicationCompany/Product+Brief%3A+MINI+Notification+Hub
- UX Review Wiki: https://wiki.workers-hub.com/display/CommunicationCompany/Notification+Hub+UX+Review
- AOA Message Template 데이터: https://wiki.workers-hub.com/display/CommunicationCompany/UX+Reference_AOA+Message+Template
- PM Internal Review Wiki: https://wiki.workers-hub.com/display/CommunicationCompany/PM+Internal+Review
- Field Research Wiki: https://wiki.workers-hub.com/display/CommunicationCompany/Field+Research
- UX Demo: https://p2a-notification-hub.website.line-apps.com/

---

## 1. 배경 및 목적

MINI Tab 내 알림 허브를 추가하여 예약/주문/멤버십 알림을 한 곳에서 확인 가능하게 함.

**핵심 문제 정의 (6/11 내부 MTG 확정):**
- AOA는 문제없이 작동 중. Chat AOA와는 별개로, **유저가 서비스 이용 중 중요한 상태 변화를 놓치지 않고 확인할 수 있는 UX가 없다**
- DAU 25%인 AOA 수신 유저(471k)가 Chat Tab 메시지 과부하(64건/일, 5~6개 채팅방)로 실시간 서비스 상태를 제때 확인하지 못하는 구조적 공백 존재
- 스타벅스 사례: 파트너가 이름을 불러주고 전광판도 있는데도 Dynamic Island/Floating Button 넣은 것 — "불편해서"가 아니라 "유저가 신경 쓰지 않아도 되는 상태를 만들기 위한 기능"

## 2. 기능 요구사항

### 2.1 Phase 구조 (2026-06-26 UX/PM MTG 확정)

기획이 계속 흔들렸던 이유 — 서로 다른 3가지 문제를 한 기능으로 해결하려 했기 때문. 3문제로 분리해 각각 다른 솔루션으로 대응.

| # | 문제 | 솔루션 | Phase |
|---|---|---|---|
| ① | 예약 리마인더를 놓친다 (배치성) | MINI Tab 배너 (D-day 상주) | Phase 1 |
| ② | 대기/주문 실시간 현황을 앱 밖에서 확인할 수 없다 | Live Activity / Dynamic Island + MINI Tab 배너 | Phase 2 |
| ③ | 과거 이용 내역을 한 곳에서 못 찾는다 | 통합 History 페이지 | Phase 1 (기본) → Phase 2 (고도화) |

| Phase | 내용 | 전제 조건 |
|---|---|---|
| **Phase 1-A** | 예약 리마인더 배너 (MINI Tab) — AOA 파싱 기반 | CP 개발 불필요, 내부 개발만 |
| **Phase 1-B** | History 페이지 — AOA 파싱 기반, 이력 모아보기 (실시간 상태 bar 미포함) | CP 개발 불필요 |
| **Phase 2** | 실시간 상태 (Live Activity + MINI Tab 배너) + History 페이지 고도화 | CP 개발 + Backend API + DPP 메뉴 — **Okamoto-san 확인 필요** |

> **Phase 2 바로 안 가는 이유**: 효과 불확실 상태에서 CP 개발·Backend·DPP 세 군데 동시 공수 투입 시 매몰 비용 리스크

### 2.2 UX Demo

Phase 1 검토 후보 3개 안을 인터랙티브 시안으로 구현. 별도 repo(`bk-lp-deploy-`)로 관리, LandPress Deploy로 배포 중.

| Option | 설명 |
|--------|------|
| Option A | MINI Tab Top Banner |
| Option B | Full-Tab Overlay Banner |
| Option C | Home Tab Recent Apps Badge |

각 안의 UX 관점 및 Dev. 비용/이슈: [UX Review Wiki](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4144679995)

### 2.3 Data 연동 후보

| # | 구분 | 후보 | 비고 |
|---|---|---|---|
| 1 | **1st Party** | LINE Reservation (LINEで注文) | AOA 이용 예정, 연동 메리트 명확 |
| 1 | **1st Party** | LINE Beauty | 현재 AOA 미사용 — Reminder가 신규 알림 채널이 되는 구조 |
| 2 | **3rd Party** | AOA Top 30 중 PoC 선별 (예: スシロー, 공차) | Top 30 AOA Traffic의 약 20% 커버 |

### 2.4 Field Research 계획 (2026-07 JP 출장)

- **목적**: AOA 상위 30개 MINI App의 실제 알림 메시지 template 구조를 직접 수신·확인하여 공통 template 설계 완성
- **커버리지**: Top 30 AOA 발송 트래픽 기준 약 **90%** 커버
- KR에서 확인 완료: 2개 (공차, 스타벅스) — 약 12%
- KR에서 일부만 확인: 3개 (스시로, 코메다, 하우스퀘스트) — 약 26%
- **JP 현지 방문 필수: 17개 이상 — 약 62%**

**Team 분류 (아카사카 오피스 기준, 3명 x 4팀)**

| 팀 | 서비스 |
|---|---|
| Team 1 — スシロー팀 | スシロー (현장 키오스크), コメダ커피, ChargeSPOT |
| Team 2 — matoca팀 | matoca, JINS, マルイノアニメ |
| Team 3 — スタバ팀 | スタバ, 요시노야, Qol 약국 |
| Team 4 — PAL CLOSET팀 | PAL CLOSET, Agu 미용실, アルペン |

#### Phase 2 설득 근거 확보 — 주목 포인트 (2026-06-26 추가)

**핵심 목적**: "미니앱마다 들어가면 이미 볼 수 있는데 드라마틱한 개선이냐?" 챌린지를 현장 실측으로 반박하거나 인정하는 것. 여기서 나온 결과가 Phase 2 진행 여부의 판단 기준.

**① Phase 2 설득 근거 — 앱마다 정보가 다르다는 것을 실측으로 증명**

| 확인 항목 | 이유 |
|---|---|
| 각 미니앱에서 실시간 정보를 어느 수준으로 보여주는가 (대기 인원 수 / 예상 시간 / 진행 상태 — 셋 중 뭘 보여주고 뭘 안 보여주는가) | "앱마다 다르다"는 PF 규격화 논리의 실측 근거 |
| 스타벅스 JP 미니앱에 실시간 주문 현황이 있는지 | "없는 것 같다"는 추측을 현장 확인 |
| 유저가 실제로 앱 열어서 확인하는지, 그냥 현장 대기하는지 | 불편함의 강도 — Phase 2 우선순위 판단에 직결 |

**② Phase 1 AOA 파싱 품질 확인**

| 확인 항목 | 이유 |
|---|---|
| 예약 관련 AOA 메시지에 D-day 계산에 필요한 날짜 정보가 포함돼 있는가 | 예약 배너 파싱 가능 여부 |
| 동일 예약에 대해 AOA가 몇 번 발송되는가 (완료 + 리마인더 등) | History 페이지에서 중복 처리 방식 결정 |
| 취소 / 변경 시 AOA 메시지가 오는가, 안 오는가 | History 상태 정합성 — 취소됐는데 예약 배너 계속 뜨는 케이스 방지 |

**③ Phase 2 CP 온보딩 가능성 탐문**

| 확인 항목 | 이유 |
|---|---|
| スシロー / スタバ 등이 자체 앱에서 실시간 데이터를 이미 갖고 있는가 | 있으면 백엔드 준비된 것 — CP 연동 공수 낮아짐 |
| 실시간 정보가 없는 미니앱은 왜 없는가 (기술 한계? 의도적 미제공?) | Phase 2 CP 설득 전략 판단 |

## 6. KPI / 성과 측정

- 주요 지표: MINI Tab DAU, MINI App Session (AOA 경유 vs Reminder 경유 비교)
- Phase 1 릴리즈 후 유저 반응 검증 → Phase 2 투자 여부 결정

## 7. 일정

- devStart / devEnd / qaStart / qaEnd: 미확정 (Phase 구조 확정 후 Dev. Feasibility 검토 예정)
- Okamoto-san Phase 2 진입 기준 확인: TBD

---

## 진행 로그

- **5/12(화)** UX측과 MTG 완료 — 전체 내용 확인 및 UX 검토안 1차 sync ([Slack](https://group-workers-hub.slack.com/archives/C08DKSGGEES/p1777275816763039?thread_ts=1774934117.853159&cid=C08DKSGGEES))
  - 기존 AOA 알림 메시지 유지 예정
  - Data 통합 우선순위: 1순위 AOA → 이후 OA 등 검토
- **5/20** AOA 발송 수 기준 Top 30개 MINI App 확인 완료. UX 안 중 Phase 1 적용 가능한 3개 안(Option A/B/C) LandPress 배포 완료
- **5/21** 2-depth Noti Hub List 페이지 바이브코딩 구현 완료 → [UX Demo](https://p2a-notification-hub.website.line-apps.com/)
- **5/28(수)** Shin-san 관심 확인 — Okamoto-san으로부터 **6/2까지 AOA UX 요약 slide 1장** 요청 ([Slack](https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1779932200764469)). UX팀(용욱님) 업데이트된 UX안 완성, 14:30 MTG 완료 ([MTG Log Wiki](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4144679995))
- **5/29(목)** Okamoto-san께 1차 자료 정리 wiki 공유 완료 ([Slack](https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1780038284089759?thread_ts=1779932200.764469&cid=C08G6L1FFUJ))
- **6/4** UX/PM MTG — 방향성 재검토 필요 결정 ([회의록 Wiki](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4258063183))
  - 주요 결론: Hub 위치 정의, 상태 vs 이력 구조 재검토, 3depth 불필요 (Option A 2depth 확정)
- **6/11** 내부 MTG — 제품 방향 전환 확정 (MINI Notification Hub → MINI Reminder 가칭)
  - Before/After: 알림 모아보기 Hub → ① Reminder (휘발성) + ② History 페이지 (이력)
- **6/16(화)** UX팀(슬아님)과 변경된 방향성 공유 및 Option 논의 MTG ([Slack](https://group-workers-hub.slack.com/archives/C08DKSGGEES/p1781604299324229?thread_ts=1781255097.717169&cid=C08DKSGGEES))
  - Option 1 (AOA 기반) / Option 2 (신규 플랫폼 API) 두 가지 방향 정리
- **6/19** 6/24 UX MTG 준비 완료. Top 30 서비스 발송 현황 표 정리, AOA 메시지 흐름 다이어그램 작성 완료
- **6/24** 문제 정의 재정립 진행 중. 경민님이 개발팀(Nakano-san) + CBD(Nakamura-san)에 1안/2안 검토 요청
- **6/25** 방향성 업데이트. UX 최종 방향: Dynamic Island / 잠금화면 등 OS단 UX 중심. Dev. 구조: 2안(신규 API) 방향으로 검토 진행
- **6/26** UX/PM MTG — Phase 구조 확정 (3문제 × 3솔루션 분리). 실시간 기능은 Phase 2로 분리 ([회의록 Wiki](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4144679995))
- **7/7~10 (JP 출장 中)** Field Research 진행 — 수집 내용 정리 후 Phase 1 대상 서비스 및 UX Flow 재검토 예정
  - 프로젝트명 **MINI Noti Hub → MINI Activity** 로 변경
  - 연동 데이터를 단계별로 분리: **Phase 1** (AOA 파싱 기반, 예약 리마인더·History) / **Phase 2** (실시간 상태, Live Activity + MINI Tab 배너) — Workshop에서 경민님 공유 기준으로 최종 확정
  - Field Research 결과 정리 완료 후 Phase 1 대상 서비스 범위 및 UX Flow 상세 재검토 예정
- **7/14** Family Service (LINE Beauty / LINE 주문) Phase 1 포함 여부 — Nakamura-san(CBD)에 Wiki 기준으로 SaaS측 확인 요청 완료 → SaaS측 응답 대기 중
- **7/20** Phase 1 상세 내용 정리 완료 — AOA 공통 template 필수 필드값, 연동 Scope, 배너 노출 로직, History 페이지 고려사항 포함. Wiki에 기재 완료 ([MINI Activity_Phase 1](https://wiki.workers-hub.com/display/CommunicationCompany/MINI+Activity_Phase+1))
  - UX 팀(슬아님)에 Phase 1 논의 요청 Slack 공유 완료
  - **7/22(수) 16시 UX MTG 예정** — MINI Tab Reminder 배너 및 History Page 필수 필드값 논의 후 Dev. Feasibility 리뷰 병렬 진행 예정

## 관련 Slack 논의

- UX 1차 sync: https://group-workers-hub.slack.com/archives/C08DKSGGEES/p1777275816763039?thread_ts=1774934117.853159&cid=C08DKSGGEES
- Shin-san 관심 확인: https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1779932200764469
- Okamoto-san 공유: https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1780038284089759?thread_ts=1779932200.764469&cid=C08G6L1FFUJ
- 6/16 UX MTG: https://group-workers-hub.slack.com/archives/C08DKSGGEES/p1781604299324229?thread_ts=1781255097.717169&cid=C08DKSGGEES
