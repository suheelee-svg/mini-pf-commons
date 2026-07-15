---
name: "추가 권한 동의 화면에서의 OA 친구 추가 개선"
status: "PLAN"
target: ""
startDate: "2026-06-05"
endDate: ""
pic: "김소정"
domain: "UX"
expectedImpact: "추가 권한 동의 화면에서 유저 이탈 감소, OA 친구추가율 상승, Simple Consent ON 확대 협상 지원"
wikiUrl: "https://wiki.workers-hub.com/display/CommunicationCompany/LINE+MINI+PF+-+OA+Friend+Add+UI+Improvement"
milestones:
  devStart: ""
  devEnd: ""
  qaStart: ""
  qaEnd: ""
owner: Jean.sjkim
last_updated: 2026-07-15
---

# 추가 권한 동의 화면에서의 OA 친구 추가 개선 Spec & Status

- Local alias: `추가 권한 동의 화면에서의 OA 친구 추가 개선`
- Year: `2026`
- PIC: `김소정`
- Document Category: `기획서 / UX 개선 / 사업 협상 지원`
- Target Reader: `기획 / UX / 개발 / PIA / 사업 협상 담당자`
- Project Wiki: https://wiki.workers-hub.com/display/CommunicationCompany/LINE+MINI+PF+-+OA+Friend+Add+UI+Improvement
- Project Wiki Page: https://wiki.workers-hub.com/pages/viewpage.action?pageId=4275667493
- Primary Source: `LINE MINI PF - OA Friend Add UI Improvement` (`pageId=4275667493`, `v19`)
- Related Docs: `アクセス許可画面の改修` (`pageId=4211309448`, `v5`), `Sally Campaign Result Analysis` (`pageId=4099874648`), `OA add related UI change A/B Test` (`pageId=2342273350`), `Skip the channel verification screen` (`pageId=192550064`)
- Local Reference: `2026-06-25-subwindow-exposure-problem-data.md`, `2026-06-25-oa-friend-add-ui-problem-definition-refresh.md`
- Source Updated At: `2026-06-29 확인`, Project Wiki `v19`
- OPERA: https://opera.linecorp.com/projects/E0002115400
- 작성 일자: `260608`
- 최신 반영 일자: `260629`

## 작성 시점 1줄 요약

- 본 프로젝트의 핵심은 Simple Consent로 전체 동의 노출 부담은 줄었지만, 추가 권한 동의가 필요한 Incremental Consent 구간에서 유저가 화면을 필수 진행 단계로 인지하지 못해 OA 친구추가 전환 손실이 발생하는 문제를 줄이는 것이다.

## 한눈에 보기

| 항목 | 내용 |
| --- | --- |
| 기획서 상태 | `BluePLAN`, Project Wiki `v19` 최종 기획서 기준 반영 |
| 상태 현황 | `PLAN`, 문제 정의 / KPI / 솔루션 방향 재정리 완료, 상세 사양 / 일정 / 산출물 링크는 TBD |
| 타겟 버전 | `TBD` |
| 관련 티켓 | [LINEPLAN-83291](https://jira.workers-hub.com/browse/LINEPLAN-83291) |
| 관련 위키 | `LINE MINI PF - OA Friend Add UI Improvement`, `pageId=4275667493`, `v19` |
| 핵심 정정 | half modal은 전체 MINI App 유저에게 항상 뜨는 As-Is 화면이 아니라, 포괄 동의 이후 추가 권한 동의가 필요한 경우에만 노출되는 Incremental Consent 화면 |
| 핵심 배경 | Simple Consent로 전체 유저의 약 `82%`는 추가 권한 동의 없이 MINI App에 진입하고, 추가 권한 동의 화면은 약 `18%`에서만 노출됨 |
| 핵심 문제 | Incremental Consent 화면이 서비스 이용에 필요한 필수 권한 동의 단계가 아니라, 닫아도 되는 이벤트·프로모션성 팝업으로 오인될 수 있음 |
| 전환 참고 지표 | PermissionConsent Full Screen 친구추가율 약 `40%`, IncrementalConsent Half Modal 친구추가율 약 `24~25%`; 주요 CP Garden Match 현재 `14%`, 목표 `19%` |
| 핵심 해결 방향 | 호출 타이밍 표준화, 콘텐츠 표시 지연 완화, half modal 정보 구조 조정, OA 친구추가 Benefit 전달, 거부 후 공통 UX 정책 마련 |
| 주요 의존성 | CP 구현 범위, LIFF JS SDK / SubWindow / Login Web FE 역할, 서버 API / 네트워크 지연, PIA / UXLT / Accessibility 확인, A/B 테스트 설계 |

## Project Overview

| # | Description |
| --- | --- |
| **Overview** | * 본 프로젝트는 포괄 동의 이후 추가 권한 동의가 필요한 MINI App에서 half modal로 노출되는 권한 동의 화면이 마케팅성 팝업처럼 인식되어, 유저가 최종 동의와 OA 친구추가까지 이어지지 않는 문제를 줄이기 위한 UX 개선안 |
| **Background** | * **Simple Consent는 전체 UX를 개선했으나, Incremental Consent Display 구간의 전환 경험은 추가 개선 필요**<br>+ 전체 유저의 약 `82%`는 추가 권한 동의 없이 MINI App에 진입하며, 추가 권한 동의 화면은 약 `18%`에서만 노출되어 전체 동의 노출 부담을 줄이는 데 효과가 있는 상황<br>+ 그러나 추가 권한 동의가 필요한 경우, OA 친구추가율이 기존 대비 감소하는 것을 확인<br>+ 이는 추가 권한 동의 half modal을 만나는 유저에게 OA 친구추가의 목적이 충분히 전달되지 못하고 있을 가능성을 시사함 |
| **Problem** | * **1) Incremental Consent 화면의 노출 타이밍 / 콘텐츠 호출 지연 / UI 형식으로 필수 동의 단계가 아닌 닫아도 되는 팝업으로 인식**<br>+ LINE 내 half modal 형식은 이벤트, 프로모션 등 안내성 팝업으로 자주 활용되어, 유저에게 가볍게 닫을 수 있는 화면이라는 사용 경험이 형성되어 있음<br>+ 이러한 맥락에서 MINI App 실행 후 노출되는 Incremental Consent 화면도 서비스 이용을 위한 필수 단계가 아닌 마케팅성 팝업으로 인식될 가능성이 높음<br>+ 실제로 주요 CP의 현재 OA 친구추가 동의율은 `14%` 수준으로 목표 대비 낮은 수준<br>+ 따라서 현재 전환 손실은 거부보다 해당 화면을 `진행해야 하는 단계`로 인지하지 못하는 UX 구조에서 비롯된 상황<br><br>* **2) Incremental Consent 화면 호출 타이밍의 CP 구현 의존으로 서비스 이용 맥락과 불일치**<br>+ 현재 본 화면의 노출 타이밍은 CP 구현에 따라 달라져 유저에게 일관된 추가 권한 동의 경험을 제공하지 못함<br>+ 서비스에 따라 MINI App 진입 직후가 아닌 콘텐츠 이용이나 게임 플레이 도중에 half modal이 노출될 수 있음<br>+ 이는 추가 권한 동의 화면을 필수 동의 단계보다 중간 안내 또는 마케팅성 팝업으로 인식하게 만드는 요인<br>+ 일반적인 서비스와 같이 권한 동의 화면은 서비스 이용 흐름에 맞춰 일관된 시점에 노출될 필요가 있음<br><br>* **3) Half Modal UI와 OA 친구추가 강조 화면 구성으로 추가 권한 동의 목적이 희석**<br>+ 유저는 이미 Simple Consent를 통해 권한 동의를 완료한 상태에서 Incremental Consent 화면을 다시 만나게 됨<br>+ 이때 화면에서 OA 친구추가가 우선적으로 인지되면, 추가 권한 동의보다 마케팅성 선택 화면으로 이해하게 만드는 요소가 됨<br>+ 결과적으로 유저는 해당 화면을 서비스 이용을 위해 반드시 진행해야 하는 권한 확인 단계로 인식하지 못할 수 있음<br>+ 따라서 현재 전환 손실은 OA 친구추가 자체에 대한 거부보다, 추가 권한 동의의 목적과 필요성이 충분히 전달되지 않는 화면 구성에서 발생한다고 판단 |
| **Business Context** | * **Simple Consent는 전체 권한 동의 경험을 개선했으나, Incremental Consent 구간의 전환 손실은 여전히 남아 있음**<br>+ Simple Consent는 반복적인 권한 동의 화면 노출을 줄여 MINI App 진입 경험을 단순화함<br>+ Sally 캠페인 분석에서도 적용 후 B->C 이탈률이 `25.87% -> 9.46%`로 감소하여, 권한 동의 경험 개선 효과 확인<br>+ 다만 포괄 동의 이후 추가 권한 동의가 필요한 경우에는 half modal이 별도로 노출되며, 이 구간에서 권한 동의 및 OA 친구추가 전환 손실이 발생함<br>+ 주요 CP는 `동의율 x 친구추가율`을 핵심 성과 지표로 보고 있어, 추가 권한 동의 이후의 전환 경험은 Simple Consent ON 확대 협상에도 영향을 미치는 요소 |
| **Goal** | * **추가 권한 동의 화면을 서비스 이용에 필요한 필수 단계로 인식하도록 UX 개선**<br>+ 추가 권한 동의 화면이 마케팅성 팝업이 아닌 서비스 이용에 필요한 단계로 인식되도록 개선<br>+ CP 구현에 따라 달라지는 권한 동의 호출 타이밍을 정리하여, 유저가 권한 요청을 만나는 맥락을 예측 가능하게 제공<br>+ 권한 동의 콘텐츠가 늦게 로드되더라도 화면의 목적을 먼저 이해할 수 있도록 표시 구조와 닫기 흐름 개선<br><br>* **권한 동의 목적과 OA 친구추가 Benefit을 모두 명확하게 전달하는 정보 구성**<br>+ 권한 요청의 목적을 우선 전달하여 서비스 이용에 필요한 절차임을 인식<br>+ OA 친구추가 시 제공되는 쿠폰, 이벤트, 혜택을 명확히 안내하여 친구추가 동기 강화<br>+ 권한 동의는 필수 절차, OA 친구추가는 선택에 따른 가치로 이해할 수 있는 정보 구조 제공 |
| **Proposed Solution** | * **권한 동의 호출 타이밍 표준화**<br>+ 서비스 이용 흐름에 맞는 추가 권한 동의 호출 기준 정의<br>+ CP 구현별 차이를 줄일 수 있는 공통 제어 범위 마련<br><br>* **권한 동의 화면 UI 개선**<br>+ Half modal 형식을 유지하면서도 서비스 이용에 필요한 권한 확인 단계로 인식할 수 있는 First View 구성<br>+ Title, Description, Button 등 정보 구조 및 시각적 우선순위 개선<br>+ Half modal이 마케팅·프로모션 팝업이 아닌 권한 동의 화면으로 인식되도록 UI 개선<br><br>* **권한 동의와 OA 친구추가 정보 가독성 향상**<br>+ 권한 요청의 목적을 우선 전달하여 필수 절차임을 명확히 인식<br>+ OA 친구추가에 대한 심리적 부담을 완화하고, Benefit은 선택 동기를 높이는 정보로 구성<br>+ 권한 동의와 Benefit의 목적을 구분하는 정보 우선순위 구성<br><br>* **추가 권한 동의 거부 후 공통 UX 정책 마련**<br>+ 서비스별로 일관된 거부 후 처리 정책 정의<br>+ 공통 안내, 종료 및 재시도 UX 일원화 |

## Background

### Problem: KPI

Simple Consent는 전체 권한 동의 노출 부담을 줄였지만, Incremental Consent가 실제로 표시되는 구간에서는 OA 친구추가 전환 손실이 남아 있다.

| 문제 | 핵심 문장 | Description |
| --- | --- | --- |
| **Simple Consent 확산 장애 요인 발견** | Simple Consent로 전체 동의 경험은 단순해졌지만, 추가 권한 동의 이후 친구추가 전환이 낮아 CP 설득 근거가 약해질 수 있음 | 전체 유저의 약 `82%`는 추가 권한 동의 없이 MINI App에 진입하고, 추가 권한 동의 화면은 약 `18%`에서만 노출됨. 이는 전체 동의 노출 부담이 줄었다는 의미가 있음. 다만 Incremental Consent 구간에서 친구추가 전환이 낮아지면, 주요 CP가 Simple Consent ON 확대를 수용하기 어려울 수 있음. |
| **OA 친구추가율 감소** | 간소화 권한 동의 적용 이후 친구추가율이 기존 Full Screen 대비 약 `15%p` 낮아짐 | PermissionConsent Full Screen 기준 친구추가율은 약 `40%` 수준이나, IncrementalConsent Half Modal 기준은 약 `24~25%` 수준으로 확인됨. 주요 CP Garden Match 기준 현재 친구추가율은 `14%` 수준으로 목표 `19%` 대비 `5%p` 부족함. |

#### Data Reference: 친구추가율

- 대상 기간: `2026-01-01 ~ 2026-06-09` 그래프 기준 추정
- 기준: Slack 데이터 분석 공유 기준
- Full Screen 기준은 `PermissionConsent + service_type = 'MINI'`이며, `LiffComprehensiveAgreement` 포괄 동의 기준은 아님

| 기준 | 친구추가율 |
| --- | --- |
| PermissionConsent (Full Screen) | View -> Add Friend 약 `40%` |
| IncrementalConsent (Half Modal) | View -> Add Friend 약 `24~25%` |

### Problem: UX

Incremental Consent 화면은 권한 확인 단계로 설계되었지만, 현재 구조에서는 유저가 서비스 이용 단계보다 이벤트·프로모션성 정보 전달 화면으로 오인할 가능성이 있다.

| # | 문제 축 | Description |
| --- | --- | --- |
| **1) 권한 동의 화면 호출 완료 전** | **호출 타이밍 분산으로 일관된 권한 동의 경험을 학습하기 어려움** | CP 구현에 따라 추가 권한 동의 화면의 노출 시점이 달라짐. 동일한 MINI App 경험에서도 권한 동의가 언제, 왜 노출되는지 예측하기 어려움. 유저는 서비스마다 서로 다른 권한 동의 경험을 하게 되어 호출 맥락을 학습하기 어려움. 결과적으로 일관된 학습 경로를 제공하지 못해 이벤트·프로모션 팝업으로 오인할 수 있음. |
| **1) 권한 동의 화면 호출 완료 전** | **콘텐츠 로딩 지연으로 화면의 목적보다 Half Modal UI가 먼저 인지됨** | `26.11.0` 이전에는 콘텐츠 로딩 완료 전부터 닫기 버튼이 먼저 고정 노출되는 화면 구성임. 유저는 화면의 목적을 확인하기 전에 닫을 수 있는 UI와 나갈 수 있는 Path를 먼저 인지함. 이로 인해 LINE에서 half modal을 이벤트·프로모션 화면으로 경험해온 사용 패턴에 따라, 마케팅성 팝업으로 판단하고 즉시 닫는 행동으로 이어질 수 있음. |
| **1) 권한 동의 화면 호출 완료 전** | **Half Modal UI 형식으로 서비스 이용 단계보다 마케팅·프로모션 팝업으로 인식** | 기존 권한 동의는 Full Screen으로 제공되는 반면, 추가 권한 동의는 half modal 형식으로 노출되어 동일한 권한 동의 경험으로 인지되기 어려움. LINE에서 half modal은 이벤트, 프로모션, 안내성 콘텐츠 등에 주로 활용되어 가볍게 확인하고 닫는 화면으로 학습됨. 또한 추가 권한 동의 화면은 모든 MINI App에서 일관되게 노출되지 않아, half modal을 서비스 이용에 필요한 절차로 학습할 기회가 부족함. |
| **2) 권한 동의 화면 호출 완료 후** | **권한 동의 및 OA 친구추가 가치 전달 부족** | 권한 허용이 필요한 이유보다 OA 친구추가가 먼저 인지되면, 유저는 화면을 서비스 이용에 필요한 권한 동의 단계로 이해하기 어렵다. 권한 동의와 친구추가 Benefit이 하나의 메시지로 혼재되어 화면 목적이 희석되고, 단순 마케팅성 팝업으로 오인할 가능성이 있음. |

#### 콘텐츠 호출 지연 원인

권한 동의 콘텐츠 호출 지연은 하나의 원인보다 WebView, SubWindow, 서버 호출, 초기 데이터 확정 과정이 함께 만든 결과로 본다.

| 원인 | Description |
| --- | --- |
| **WebView 기반 렌더링 구조** | 추가 권한 동의 화면은 Native가 아닌 WebView 기반으로 표시되어 초기 렌더링 지연 요인이 있음 |
| **중간 페이지(Spinner) 경유** | 추가 권한 동의 화면이 바로 표시되지 않고, spinner 화면을 거친 뒤 동의 화면이 표시됨 |
| **권한 정보 조회 과정** | SubWindow 진입 후 FE-Server 간 호출 / 응답을 통해 유저 및 요청 권한 정보를 조회한 후 화면 렌더링 |
| **네트워크 및 서버 응답 시간** | 서버 API 처리 및 모바일 네트워크 상태에 따라 콘텐츠 표시 시간이 추가 지연될 수 있음 |
| **초기 렌더링 시 데이터 미확정** | 초기 렌더링 시 필요한 정보가 확정되지 않아 최종 권한 동의 콘텐츠를 즉시 표시하기 어려움 |

### Business Context

| # | 문제 | Description |
| --- | --- | --- |
| **FY26 IAP GMV 목표 달성 리스크** | **간소화 권한 동의 확대 제한 / 핵심 CP 설득력 약화** | 대다수 주요 CP(e.g., Playco)는 동의 유저 수보다 `동의율 x 친구추가율`을 주요 성과 지표로 평가함. 친구추가율이 PermissionConsent Full Screen 약 `40%`에서 IncrementalConsent Half Modal 약 `24~25%`로 낮아진 상황이며, 현재 Simple Consent ON 비율은 MINI App 전체 약 `19%` 수준임. 사업 목표 달성에 필요한 기능임에도 현재 OFF 상태가 유지되고 있어 목표 달성 리스크로 작용할 수 있음. |

### 개발 구조 / 현재 확인한 내용

권한 동의 흐름은 하나의 공통 레이어에서 모두 제어되는 구조가 아니다. 이 때문에 콘텐츠 호출, 노출 타이밍, 거부 후 처리 방식이 서로 다른 레이어에 나뉘어 있다.

| 항목 | 현재 확인한 내용 | 의미 |
| --- | --- | --- |
| 권한 동의 필요성 판단 | `LIFF JS SDK`가 관리 | 어떤 유저에게 추가 권한 동의가 필요한지는 SDK 판단에 가까움 |
| 권한 동의 화면 노출 타이밍 | `CP web app contents`가 제어 | 화면이 MINI App 실행 직후가 아니라 CP 구현 흐름에 따라 달라질 수 있음 |
| 동의 결과 전달 | `SubWindow`를 통해 `LIFF JS SDK`가 관리 | 결과 전달은 공통 구조가 있으나, 유저가 화면을 만나는 맥락은 분리되어 있음 |
| 동의 거부 후 처리 | 현재 공통 정책 없음 | 동의하지 않았을 때 종료, 에러 안내, 재시도 안내가 CP별로 달라질 수 있음 |
| 콘텐츠 표시 속도 | WebView / SubWindow / spinner / FE-Server form POST 구조 영향 | 유저가 권한 설명보다 half modal UI와 닫기 Path를 먼저 인지할 수 있음 |

## KPI

목표 증가 수치는 임의 목표치다. 실제 target은 A/B 테스트 설계와 데이터팀 확인 후 확정한다.

| # | Metrics | Hypothesis & Goal | Ref. baseline / Caveat |
| --- | --- | --- | --- |
| **Primary KPI** | OA 친구추가율 | * [H1] 추가 권한 동의 화면의 호출 타이밍을 서비스 이용 맥락에 맞게 조정하면 OA 친구추가율이 상승할 것이다.<br>* [H2] 추가 권한 동의 화면 UI와 정보 구조를 바꿔 마케팅성 팝업이 아닌 서비스 이용 단계로 인식시키면 OA 친구추가율이 상승할 것이다.<br>* [H3] OA 친구추가 Benefit을 명확하게 전달하면 친구추가 전환율이 상승할 것이다.<br>* [G] OA 친구추가율 `+15%p` 증가 목표 | Simple Consent 이후 감소된 친구추가율 회복 목표<br>* PermissionConsent Full Screen: 약 `40%` (`2026-01 ~ 2026-06`)<br>* IncrementalConsent Half Modal: 약 `24~25%` (`2026-01 ~ 2026-06`) |
| **Secondary KPI** | 권한 동의율 | * [H1] 콘텐츠 로딩 지연으로 인한 초기 이탈을 줄이고 화면 목적을 먼저 전달하면 추가 권한 동의율이 상승할 것이다.<br>* [H2] Half modal UI를 권한 동의 화면으로 인식할 수 있도록 바꾸면 추가 권한 동의율이 상승할 것이다.<br>* [G] 권한 동의 화면 중 가장 높은 권한 동의율 달성, 약 `60%` 수준 목표 | 각 동의 화면별 전환율 현황<br>* PermissionConsent Full Screen: 약 `55%`<br>* LiffComprehensiveAgreement Full Screen: `N%` 확인 필요<br>* IncrementalConsent Half Modal: `49.41%` |
| **Secondary KPI** | 권한 동의율 x OA 친구추가율 | * [H] 추가 권한 동의율을 유지 또는 개선하면서 OA 친구추가율이 증가하면 Consent x Friend 전환이 개선될 것이다.<br>* [G] 추가 권한 동의율 x OA 친구추가율 `+N%p` 증가 | 기준 데이터 확인 필요 |
| **Secondary KPI** | MINI App Session 증가 | * [H] 추가 권한 동의 경험을 바꿔 이탈을 줄이면 MINI App 진입(Session)이 증가할 것이다.<br>* [G] MINI App Session 수 `+2~5%` 증가 | 기준<br>* Daily Session: `5.3M` (`5,315,162`)<br>* MTD Session: `84.6M` (`84,550,397`) |
| **Business KPI** | 간소화 포괄 동의 ON 현황 | * [H] 추가 권한 동의 및 OA 친구추가 성과 개선이 확인되면, CP 수용도가 높아져 간소화 포괄 동의 확대가 가능할 것이다.<br>* [G] 간소화 포괄 동의 ON 전환 비율 `+11%p` 상승, 약 `30%` 수준 달성 | `2026-06-21` 기준 Simple Consent ON MINI App 비율 약 `19%` |
| **Business KPI** | 주요 CP OA 친구추가율 | * [H] 추가 권한 동의 화면의 호출 타이밍, UI, 정보 구조를 개선하면 주요 CP의 OA 친구추가율이 상승할 것이다.<br>* [G] OA 친구추가율 `+5%p` 증가 목표 | Garden Match 기준 현재 OA 친구추가율 `14%`; CBD 목표 `19%`, `+5%p` 상승 |

## Proposed Solution

### Overview

본 프로젝트의 해결 방향은 Incremental Consent 화면을 단순 half modal 팝업이 아니라, 서비스 이용을 위해 진행해야 하는 권한 확인 단계로 인식시키는 것이다.

이를 위해 화면이 뜨는 시점, 콘텐츠가 표시되는 방식, 화면 안의 정보 구조를 함께 정리한다.

| Feature | Description |
| --- | --- |
| **콘텐츠 호출 속도 향상** | 추가 권한 동의 콘텐츠 표시 지연을 줄이고, 유저가 화면 목적을 먼저 이해할 수 있도록 초기 표시 구조를 정리 |
| **추가 권한 동의 호출 타이밍 & 종료 Flow** | CP별로 분산된 호출 타이밍을 플랫폼 관점에서 표준화하고, 거부 후 공통 종료 / 재진입 흐름을 정의 |
| **추가 동의 UI 화면 개선** | Half modal을 유지하되, 서비스 이용에 필요한 2-depth 권한 확인 화면으로 인식되도록 정보 구조와 버튼 표현을 조정 |

### Solution 1: 콘텐츠 호출 속도 향상

#### Spec Summary

추가 권한 동의 화면은 콘텐츠가 완성되기 전에 half modal UI와 닫기 Path가 먼저 인지되면, 유저가 화면 목적을 확인하기 전에 이탈할 수 있다.

따라서 콘텐츠 표시 속도 자체를 줄이는 것과 동시에, 지연이 발생하더라도 권한 동의 목적을 먼저 전달하는 구조가 필요하다.

| Feature | As-Is | To-Be |
| --- | --- | --- |
| **추가 권한 동의 콘텐츠 표시 지연 최소화** | WebView 기반 렌더링, spinner 경유, 권한 정보 조회, 네트워크 및 서버 응답, 초기 데이터 미확정 등 복합 요인으로 유저가 체감할 수 있는 콘텐츠 표시 지연 발생. 콘텐츠가 표시되기 전 half modal UI와 닫기 Path가 먼저 인지되어 마케팅성 팝업으로 보일 가능성이 있음. | 제어 가능한 영역을 중심으로 콘텐츠 표시 지연 완화. WebView 기반 렌더링 구조와 권한 정보 조회 / 초기 렌더링 과정을 검토하고, 초기 데이터가 확정되기 전에도 권한 동의 목적을 먼저 전달할 수 있는 First View 제공. |

#### Detailed Spec

| No | Spec | Description | 확인 필요 |
| --- | --- | --- | --- |
| **1-1** | **초기 로딩 구간에서 화면 목적 선노출** | Incremental Consent 콘텐츠가 완전히 렌더링되기 전에도, 유저가 이 화면을 권한 확인 단계로 이해할 수 있도록 title 또는 loading 문구에서 권한 동의 목적을 먼저 전달한다. 단, 요청 권한 정보가 확정되기 전에는 구체 권한명이나 CP별 혜택을 임의로 표시하지 않는다. | 초기 렌더링 시 표시 가능한 공통 문구 범위, PIA 문구 검토 |
| **1-2** | **Spinner 기본 노출 최소화** | Spinner는 서버 응답 완료 전 미완성 화면을 보여주지 않기 위한 장치로 유지한다. 다만 기본적으로 항상 노출하는 방식이 아니라, 콘텐츠 표시가 일정 시간 이상 지연되는 경우에만 제한적으로 노출하는 방향을 검토한다. | 지연 기준 시간, FE 구현 가능 여부 |
| **1-3** | **Spinner 구간에서 권한 동의 맥락 유지** | Spinner가 노출되는 경우에도 유저가 이벤트·프로모션 팝업으로 오인하지 않도록, 화면 상단 또는 로딩 영역에 권한 확인 단계임을 알 수 있는 문구를 제공한다. | Title 표시 가능 여부, 디자인 / 접근성 |
| **1-4** | **FE-Server 정보 조회 과정 최적화 검토** | 현재 SubWindow 진입 후 FE와 서버가 정보를 주고받고, 그 결과로 요청 권한 정보를 렌더링하는 구조다. 이 과정에서 form POST, 서버 API 호출, 페이지 전환이 필요한지 재검토한다. | FE 단일 페이지 렌더링 가능 여부, API 통합 가능 여부 |
| **1-5** | **초기 데이터 미확정 상태 처리** | 초기 렌더링 시 유저 및 요청 권한 정보가 확정되지 않으면 최종 동의 콘텐츠를 즉시 표시하지 않는다. 대신 권한 동의 목적을 먼저 알리는 공통 영역과 실제 권한 정보가 표시되는 영역을 분리한다. | 데이터 확정 전 표시 가능한 UI 범위 |
| **1-6** | **닫기 Path 선인지 완화** | 콘텐츠가 보이기 전 닫기 버튼 또는 닫기 가능 UI가 먼저 인지되면 유저가 팝업으로 판단할 수 있다. 따라서 콘텐츠 표시 전 닫기 Path의 노출 방식, 위치, 재확인 흐름을 함께 검토한다. | 26.11.0 이전/이후 close button 정책, UXLT |
| **1-7** | **측정 기준 정의** | 콘텐츠 표시 지연 효과를 확인하기 위해 `SubWindow View`, `Display`, `Display 미도달`, `time to Display`, `Close/Dimmed Close` 기준을 분리한다. 현재 수집 불가한 항목은 향후 로그 추가 대상으로 둔다. | `SubWindow View` 수집 시점, OASIS 대시보드 반영 |

#### Out of Scope / Caveat

| 항목 | 정리 |
| --- | --- |
| 네트워크 상태 | 모바일 네트워크 상태에 따른 지연은 서비스에서 직접 제어하기 어려움 |
| 서버 응답 시간 | 서버 처리 시간 자체를 줄이는 것은 개발 검토 대상이나, UX spec에서는 로딩 상태와 화면 목적 전달 기준을 우선 정의 |
| 임의 권한 정보 표시 | 요청 권한 정보가 확정되기 전에는 잘못된 권한명, 혜택, CP 정보를 표시하지 않음 |

#### UX 관점에서 유지 / 조정할 영역

| 항목 | 정책 |
| --- | --- |
| Spinner | 서버 응답 완료 전 미완성 권한 동의 화면이 노출되지 않도록 하는 UX 장치로 유지 |
| Spinner 노출 조건 | 기본 노출이 아니라 콘텐츠 표시가 일정 시간 이상 지연되는 경우에만 제한적으로 표시 |
| Spinner 구간 메시지 | 권한 동의 목적을 먼저 인지할 수 있는 Title 제공 여부 DEV 확인 필요 |
| 제어 어려운 영역 | 네트워크 및 서버 응답 시간은 유저 환경 영향을 받으므로 직접 제어하기 어려움. 로딩 상태와 화면 목적을 명확히 전달해 체감 대기 시간을 줄이는 방향으로 대응 |

### Solution 2: 추가 권한 동의 호출 타이밍 & 종료 Flow

#### Spec Summary

추가 권한 동의 화면의 노출 타이밍이 CP 구현에 따라 달라지면, 유저는 이 화면이 언제 왜 뜨는지 학습하기 어렵다.

따라서 Platform 관점에서 호출 시점을 표준화하고, 닫기 또는 거부 이후의 처리 흐름도 공통 UX로 정리한다.

| Feature | As-Is | To-Be |
| --- | --- | --- |
| **권한 획득 호출 시점 정책** | CP 구현에 따라 권한 동의 호출 타이밍 상이. MINI App 실행 직후, 메인 화면, 콘텐츠 이용 중, 기능 실행 전 등 서비스별로 다른 시점에 노출될 수 있음. | 추가 권한 동의는 MINI App 진입 직후 플랫폼에서 공통적으로 호출하여, 서비스 이용 전 필수 절차임을 일관되게 인지할 수 있도록 함. |
| **권한 획득 재확인 후 공통 종료 UX** | 거부 후 공통 UX 정책 없음. CP별로 에러 안내나 종료 흐름이 달라질 수 있음. | 닫기 -> 재확인 -> 최종 거부 -> 종료 -> 재진입 시 재노출 Flow 수립. 권한 동의를 닫을 경우 서비스 이용이 제한됨을 안내하고, 권한 동의를 종료할 것인지 재확인하는 팝업 제공. |

#### Detailed Spec

| No | Spec | Description | 확인 필요 |
| --- | --- | --- | --- |
| **2-1** | **Platform 공통 호출 시점 정의** | 추가 권한 동의가 필요한 유저는 MINI App 진입 후 서비스 이용 전에 Platform 공통 흐름에서 Incremental Consent를 만나도록 한다. 유저가 서비스마다 다른 시점에 권한 동의를 경험하는 상황을 줄이는 것이 목적이다. | Platform 공통 제어 가능 범위, SDK / FE / Native 역할 |
| **2-2** | **포괄 동의 완료 유저 Flow** | 이미 Simple Consent를 완료한 유저가 추가 권한이 필요한 MINI App에 진입하면, 서비스 이용 전 Incremental Consent를 노출한다. 이후 동의가 완료되면 MINI App 서비스 이용으로 이어진다. | 추가 권한 필요 여부 판단 시점 |
| **2-3** | **포괄 동의 미완료 유저 Flow** | 포괄 동의를 완료하지 않은 유저는 먼저 Platform의 포괄 동의 화면을 거친 뒤, 해당 MINI App에서 추가 권한이 필요하면 Incremental Consent를 이어서 노출한다. | 두 동의 화면 연속 노출 시 UX 피로도, 문구 구분 |
| **2-4** | **CP 임의 호출 타이밍 축소** | CP web app contents가 임의 시점에 권한 동의를 호출하는 구조를 줄이고, CP가 따라야 할 권장 호출 시점과 예외 조건을 가이드라인으로 제공한다. | CP 구현 변경 필요 여부, 기존 CP 영향 범위 |
| **2-5** | **닫기 시 재확인 팝업 제공** | 유저가 Incremental Consent 화면을 닫으려는 경우, 서비스 이용에 필요한 권한 확인 단계임을 안내하고 계속 진행할지 종료할지 재확인한다. | 재확인 팝업 문구, 버튼 순서, 접근성 |
| **2-6** | **최종 거부 후 종료 Flow** | 재확인 이후에도 유저가 권한 동의를 진행하지 않으면 MINI App을 종료하거나 서비스 이용 제한 상태로 이동한다. CP별 에러 화면에 맡기지 않고 Platform 공통 UX를 우선 검토한다. | 종료 방식, CP 예외 처리, OS별 동작 |
| **2-7** | **재진입 시 재노출 정책** | 유저가 권한 동의 없이 종료한 뒤 MINI App에 재진입하면 Incremental Consent를 다시 노출한다. 재노출 횟수, session 기준, 영구 거부 처리 여부는 별도 정의한다. | 재노출 횟수, session 기준, 피로도 |
| **2-8** | **거부 / 닫기 / 이탈 이벤트 구분** | 유저가 명시적으로 거부한 것인지, 닫기 버튼을 누른 것인지, 콘텐츠 표시 전 이탈했는지 구분해서 측정한다. 정책과 KPI 해석이 달라지므로 이벤트 정의를 분리한다. | `DenyPermission`, `Close`, `Dimmed Close`, `Display 미도달` 로그 |

#### 포괄 동의 진행 여부에 따른 서비스 Flow

| 유저 상태 | To-Be Flow |
| --- | --- |
| 포괄 동의 완료 유저 | MINI App 실행 -> 추가 권한 동의 (Platform 공통) -> 서비스 이용 |
| 포괄 동의 미완료 유저 | MINI App 실행 -> [Platform] 포괄 동의 -> [Platform] 추가 권한 동의 -> 서비스 이용 |

#### Policy Caveat

| 항목 | 정리 |
| --- | --- |
| 모든 권한의 즉시 호출 | 추가 권한 동의의 원래 목적은 필요한 권한을 필요한 시점에 요청하는 것이다. 다만 현재 프로젝트에서는 유저가 필수 절차로 인지하지 못하는 문제가 크므로, 서비스 이용 전 공통 호출 방향을 우선 검토한다. |
| CP별 예외 | 일부 서비스는 권한이 특정 기능 사용 시점에만 필요할 수 있다. 이 경우 공통 호출 대상에서 제외할지, 예외 정책으로 둘지 확인 필요 |
| 공통 종료 UX | 현재는 동의하지 않았을 때의 공통 처리 정책이 없다. 종료 / 재시도 / 제한 안내 중 어떤 방식을 Platform 표준으로 둘지 추가 결정 필요 |

### Solution 3: 추가 권한 동의 UI 화면 개선

#### Spec Summary

현재 Incremental Consent 화면은 권한 동의와 OA 친구추가 Benefit이 한 화면에 함께 있어, 유저가 화면의 목적을 마케팅성 선택 화면으로 이해할 수 있다.

따라서 권한 동의 목적을 먼저 전달하고, OA 친구추가 Benefit은 선택 이유를 설명하는 정보로 분리한다.

| Feature | Description | 확인 필요 |
| --- | --- | --- |
| **Half Modal 높이 확대** | 이벤트·프로모션 팝업이 아닌 서비스 이용을 위한 2-depth 화면으로 인식될 수 있도록 half modal 높이 증가. 권한 동의 필요성과 OA 친구추가 Benefit을 충분히 전달할 수 있는 정보 노출 영역 확보. | 디자인 / UXLT / Accessibility |
| **친구추가 문구 변경 (혜택 강조)** | 친구추가 시 얻을 수 있는 혜택과 가치를 명확히 안내하여 친구추가 목적을 직관적으로 전달. 친구추가 행위 자체보다 유저가 얻게 되는 Value Proposition을 강조하는 후킹 문구 적용. | 혜택 문구 사실성, 번역, PIA |
| **친구추가 버튼 UI 최소화** | 현재 UI는 `친구추가(Add Friend)` 액션 자체가 강조되어, 유저가 혜택보다 친구추가 행위에 먼저 집중할 수 있음. 친구추가 버튼 노출을 최소화하고, 유저가 얻게 되는 혜택과 가치를 중심으로 메시지를 구성. | 기존 LYP 약관 동의 내 친구추가 버튼 패턴 확인 |
| **친구추가 시 혜택 안내 팝업 제공** | OA 친구추가가 Default On 상태이나, 유저가 해제를 선택하는 경우 혜택을 충분히 인지하지 못한 채 이탈할 수 있음. 친구추가 해제 시 혜택 안내 팝업을 제공하여 받을 수 있는 혜택과 가치를 다시 전달. | 과도한 유도 표현 방지, UXLT, PIA |
| **무료 혜택 정보 표시 (TBD)** | MINI App 진입 전 / 권한 동의 단계에서 쿠폰, 포인트, 할인, 이벤트 등 유저가 받을 수 있는 혜택 정보를 노출하여 서비스 이용 가치를 전달. 유저 리서치에서 MINI Tab 탐색 시 필요 정보로 혜택 정보 `23.8%`가 확인됨. | MINI App별 혜택 정보 DB / 운영 체계 필요, DEV CHECK |

#### Detailed Spec

| No | Spec | Description | 확인 필요 |
| --- | --- | --- | --- |
| **3-1** | **Half Modal 높이 확대** | 권한 동의 화면이 이벤트·프로모션성 팝업이 아니라 서비스 이용을 위한 2-depth 화면으로 보이도록 half modal 높이를 확대한다. 권한 동의 목적, 요청 권한, OA 친구추가 Benefit을 단계적으로 보여줄 수 있는 정보 영역을 확보한다. | 높이 기준, small device 대응, landscape 대응 |
| **3-2** | **권한 동의 목적 우선 노출** | 화면 상단 title과 첫 description에서는 `서비스 이용에 필요한 권한 확인`임을 먼저 전달한다. OA 친구추가 문구보다 권한 요청 이유와 서비스 이용 필요성을 먼저 인지하도록 정보 순서를 정리한다. | PIA 문구, 번역, 접근성 label |
| **3-3** | **권한 동의와 OA 친구추가 Benefit 분리** | 권한 동의는 서비스 이용을 위한 필수 절차로, OA 친구추가는 선택 시 얻을 수 있는 혜택 정보로 분리해 전달한다. 두 메시지가 하나로 섞여 마케팅성 팝업처럼 보이지 않도록 시각 우선순위를 조정한다. | UI hierarchy, text length, XLT |
| **3-4** | **친구추가 문구를 Benefit 중심으로 변경** | `친구추가` 액션 자체보다 유저가 받을 수 있는 쿠폰, 이벤트, 혜택, 알림의 가치를 먼저 설명한다. 유저 리서치에서 혜택 정보 선호가 높게 확인된 점을 반영한다. | 실제 혜택 운영 가능 여부, 과장 표현 방지 |
| **3-5** | **친구추가 버튼 UI 최소화** | 친구추가 액션이 화면의 주목을 과도하게 가져가지 않도록 버튼 또는 선택 UI를 최소화한다. 기존 LYP 서비스 약관 동의에서 사용하는 원형 체크 패턴과의 정합성을 검토한다. | 버튼 형태, default on 정책, PIA |
| **3-6** | **친구추가 해제 시 혜택 안내 팝업** | OA 친구추가가 Default On인 상태에서 유저가 해제를 선택하면, 받을 수 있는 혜택을 한 번 더 안내한다. 유저가 혜택을 모른 채 해제하지 않도록 돕는 것이 목적이며, 강제 전환처럼 보이지 않도록 문구와 버튼을 조정한다. | 팝업 노출 횟수, 버튼 순서, UXLT |
| **3-7** | **무료 혜택 정보 표시 (T2 후보)** | 쿠폰, 포인트, 할인, 이벤트 등 MINI App별 혜택 정보를 권한 동의 단계에서 노출하는 방안을 T2 후보로 둔다. 다만 서비스별 혜택 DB와 운영 체계가 필요하므로 MVP 확정 전 개발 / 운영 검토가 필요하다. | 혜택 DB, 운영 주체, Abuse / PIA |
| **3-8** | **접근성 및 번역 대응** | 확대된 half modal, benefit 문구, 재확인 팝업은 화면 크기, 다국어 길이, VoiceOver / TalkBack, 색 대비를 기준으로 확인한다. | Accessibility, XLT, small device |

#### UI Information Priority

| 우선순위 | 정보 | 목적 |
| --- | --- | --- |
| **1** | 권한 동의 목적 | 유저가 이 화면을 서비스 이용에 필요한 권한 확인 단계로 인식 |
| **2** | 요청 권한 및 필요한 이유 | 왜 이 권한이 필요한지 이해 |
| **3** | OA 친구추가 Benefit | 친구추가 선택 시 받을 수 있는 가치 이해 |
| **4** | 동의 / 계속 진행 CTA | 서비스 이용을 계속하기 위한 다음 행동 제시 |
| **5** | 닫기 / 거부 / 해제 관련 안내 | 이탈 시 서비스 이용 제한 또는 혜택 미수신 가능성 안내 |

#### Guardrail

| 항목 | 정리 |
| --- | --- |
| 마케팅성 과장 방지 | 혜택 문구는 실제 제공 가능한 내용만 표시 |
| 강제 동의 오해 방지 | 권한 동의와 OA 친구추가의 필수 / 선택 성격을 구분 |
| 정보 과밀 방지 | half modal 높이를 키우더라도 첫 화면에 모든 내용을 넣지 않고 우선순위를 유지 |
| 접근성 | 버튼, 체크, 팝업, 스크롤 영역은 접근성 검토 필요 |

## Specification (TBD)

### Scope

| Scope | 항목 | 현재 상태 |
| --- | --- | --- |
| Supported Region | JP | 우선 검토 대상 |
| Supported Region | TW / TH | 현재 포괄 동의가 적용되어 있지는 않지만, 향후 PIA 검토에 따라 확장 시 동일 UI 적용 희망 |
| Supported Device | Android SP / iOS SP | 지원 여부 상세 확인 필요 |
| Supported Device | Android Secondary login / iPad Primary login / iPad Secondary login / DT | 지원 여부 상세 확인 필요 |
| Supported MINI LIFF Service Type | Verified MINI App (3rd party) | 지원 여부 상세 확인 필요 |
| Supported MINI LIFF Service Type | Unverified MINI App / Family Service / Other 3rd Party LIFF | DEV CHECK |
| Supported MINI LIFF Type | Full-Flex view / Full / Tall / Compact | 지원 여부 상세 확인 필요 |
| Native Supported Mode | Dark mode / Landscape mode / Liquid Glass / Theme / Accessibility | 지원 여부 상세 확인 필요 |

### ABT

#### ESC (TBD)

- BETA: `TBD`
- RC: `TBD`
- REAL: `TBD`

| Key ID | Purpose | Type | Value | Condition |
| --- | --- | --- | --- | --- |
| TBD | TBD | TBD | TBD | TBD |

#### Test Group

| Group | Description | 검증 목적 |
| --- | --- | --- |
| **C (Control)** | 기존 추가 권한 동의 화면 | 현재 기준선 확인 |
| **T1** | 추가 권한 동의 콘텐츠 호출 속도 향상, 추가 권한 동의 화면 호출 타이밍 & 종료 UX 정의, 추가 권한 동의 UI 화면 개선 | 권한 동의율 및 친구추가율 개선 효과 확인 |
| **T2 (TBD)** | T1 + 무료 혜택 정보 표시 (TBD) | 혜택 정보가 전체 funnel과 친구추가 전환에 미치는 영향 확인 |

## 기획 히스토리

| 일자 | 내용 | 링크 |
| --- | --- | --- |
| 2026-06-29 | PLAN Jira Epic 생성 및 기획 문서 연결 | [LINEPLAN-83291](https://jira.workers-hub.com/browse/LINEPLAN-83291) |

## Current Status

- 현재 단계는 Project Wiki `v19` 최종 기획서 기준으로 로컬 `spec_status.md`를 업데이트한 상태
- 위키 자체는 수정하지 않음
- 핵심 문제 정의를 `닫아도 되는 팝업으로 오인되는 Incremental Consent UX 구조`로 재정리함
- KPI는 `동의율`보다 `OA 친구추가율`을 Primary KPI로 두고, 감소 폭을 PermissionConsent Full Screen 대비 약 `15%p`로 정리함
- `Full Screen 대비 약 5% 감소`는 친구추가율이 아니라 권한 동의율 쪽 비교로 해석해야 함
- 콘텐츠 호출 지연 원인을 WebView / SubWindow / spinner / FE-Server form POST / 네트워크 / 초기 데이터 미확정으로 분리함
- 솔루션은 콘텐츠 표시 지연, 호출 타이밍 & 종료 Flow, UI 화면 개선의 3개 축으로 정리함
- 각 솔루션별 상세 spec 초안은 추가 완료
- target version, PIA / UXLT / Accessibility / Abuse RA / release checklist 및 최종 개발 확정 사양은 TBD

## Open Points

| 항목 | 현재 상태 | 확인 주체 / 다음 액션 |
| --- | --- | --- |
| target version | TBD | 개발 feasibility와 우선순위 확인 |
| PLAN JIRA Ticket | [LINEPLAN-83291](https://jira.workers-hub.com/browse/LINEPLAN-83291) | Epic 생성 완료, 상세 하위 티켓 분리 필요 |
| 호출 타이밍 표준화 | Platform 공통 호출 방향으로 제안됨 | CP 구현 영향, SDK / FE / Native 제어 가능 범위 확인 |
| 콘텐츠 표시 지연 | 원인 구조는 정리됨 | WebView / spinner / FE-Server form POST 개선 가능성 DEV 확인 |
| Spinner 정책 | 유지하되 제한적 노출 방향 | 노출 조건, title 문구, 로딩 지연 기준 확인 |
| Half modal 높이 확대 | To-Be 방향 정리 | MUX 디자인 / UXLT / Accessibility 확인 |
| 친구추가 문구 / 버튼 UI | Benefit 중심으로 재구성 | PIA, 번역, 과장 표현 여부 확인 |
| 혜택 안내 팝업 | 후보 솔루션 | UXLT / PIA / 전환 압박 여부 확인 |
| 무료 혜택 정보 표시 | T2 후보 / TBD | MINI App별 혜택 DB 및 운영 체계 필요 |
| 거부 후 공통 종료 UX | 재확인 후 종료 / 재진입 시 재노출 방향 | 종료 정책, 재노출 조건, CP 예외 확인 |
| ABT | C/T1/T2 방향만 정리 | ESC, 대상, 기간, sample, success criteria 확정 |

## 현재 해석 요약

- Simple Consent는 전체 유저의 동의 노출 부담을 줄이는 효과가 있다.
- 다만 Incremental Consent가 필요한 일부 유저에게는 half modal이 별도로 노출된다.
- 이 화면은 호출 타이밍 분산, 콘텐츠 표시 지연, half modal UI 형식 때문에 유저에게 필수 권한 동의 단계로 학습되기 어렵다.
- 따라서 현재 전환 손실은 OA 친구추가 자체에 대한 거부보다, 유저가 이 화면을 `진행해야 하는 단계`로 인지하지 못하는 UX 구조에서 발생한다고 본다.
- KPI는 이 문제를 보여주는 배경 지표다. 특히 친구추가율은 PermissionConsent Full Screen 약 `40%`에서 IncrementalConsent Half Modal 약 `24~25%`로 낮아진 상태다.
- 솔루션은 친구추가를 더 강하게 밀어붙이는 것이 아니라, 권한 동의 목적과 OA 친구추가 Benefit을 분리해서 전달하고, 화면이 서비스 이용에 필요한 절차로 보이도록 만드는 것이다.

## 참고 링크

- Project Wiki: https://wiki.workers-hub.com/display/CommunicationCompany/LINE+MINI+PF+-+OA+Friend+Add+UI+Improvement
- Project Wiki Page: https://wiki.workers-hub.com/pages/viewpage.action?pageId=4275667493
- Primary Source Wiki: https://wiki.workers-hub.com/pages/viewpage.action?pageId=4211309448
- Stage 1 Draft: [2026-06-05-1816-stage1-prd-oa-friend-add-ui-improvement.md](/Users/user/aiwork/md/2026/LINE%20MINI%20PF%20-%20OA%20Friend%20Add%20Improvement%20for%20Incremental%20Consent/planning/2026-06-05-1816-stage1-prd-oa-friend-add-ui-improvement.md)
- Problem Refresh: [2026-06-25-oa-friend-add-ui-problem-definition-refresh.md](/Users/user/aiwork/md/2026/LINE%20MINI%20PF%20-%20OA%20Friend%20Add%20Improvement%20for%20Incremental%20Consent/planning/2026-06-25-oa-friend-add-ui-problem-definition-refresh.md)
- Sub Window Data: [2026-06-25-subwindow-exposure-problem-data.md](/Users/user/aiwork/md/2026/LINE%20MINI%20PF%20-%20OA%20Friend%20Add%20Improvement%20for%20Incremental%20Consent/planning/2026-06-25-subwindow-exposure-problem-data.md)

## 메모

- 이후 `기획 방향 질문` 우선 참고 섹션: `Project Overview`, `Background`, `Problem: UX`
- 이후 `데이터 질문` 우선 참고 섹션: `Background > Problem: KPI`, `KPI`
- 이후 `사양 질문` 우선 참고 섹션: `Proposed Solution`, `Specification (TBD)`, `Open Points`
- 원본 위키와 로컬 메모에 없는 target version, Jira, 구체 일정은 추정하지 않음
