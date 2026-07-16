---
title: LINE MINI PF - OA Friend Add Improvement for Incremental Consent
owner: Jean.sjkim
last_updated: 2026-07-16
status: DESIGN
domain: UX
target: TBD
startDate: 2026-06-05
---

# LINE MINI PF - OA Friend Add Improvement for Incremental Consent Spec & Status

- Local alias: `LINE MINI PF - OA Friend Add Improvement for Incremental Consent`
- Year: `2026`
- PIC: `김소정`
- Document Category: `기획 사양 / 상태 추적 / 의사결정 배경 보관 문서`
- Target Reader: `기획 / UX / 개발 / PIA / CBD / 의사결정자`
- Primary Source: [LINE MINI PF - OA Friend Add Improvement for Incremental Consent](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4275667493) (`pageId=4275667493`, `v27`)
- Source Updated At: `2026-07-16 기준 Project Wiki v27, User Research 결과, 2026-07-15 Confluence 회의록 함께 반영`
- 스킬 실행 일자: `260716`

## 스킬 실행 시 업데이트 1줄 요약

- Incremental Consent 문제를 `친구추가 자체 거부`보다 `필수 단계로 인지되지 않는 구조`로 다시 확인했고, 2026-07-15 유저 리서치와 회의 인사이트까지 반영해 문제·솔루션 매칭 근거를 보강한 상태

## 한눈에 보기

| 항목 | 내용 |
| --- | --- |
| 기획서 상태 | `BluePLAN` |
| 프로젝트 상태 | `DESIGN` |
| 타겟 버전 | `TBD` |
| 현재 기억할 포인트 | Simple Consent 자체 효과는 확인됐지만, Incremental Consent 구간의 OA 친구추가율 하락은 여전히 별도 개선 필요 |
| 핵심 문제 | Half modal이 서비스 이용 전 필수 권한 단계보다 닫아도 되는 안내성 팝업처럼 인지되는 문제 |
| 핵심 해결 방향 | 호출 속도 보정, 호출 타이밍 정리, 정보 구조 재배치, 친구추가 Benefit 전달 방식 정리, 거부 후 공통 UX 정의 |
| 이번 업데이트 포인트 | 유저 리서치 결과 요약 추가, 기획 문제·솔루션과의 매칭 표 추가, 2026-07-15 회의 의사결정 반영, `spec_status` 조회형 구조로 리터칭 |

## 문서 목적

- Incremental Consent 개선안의 최신 문제 정의, 가설, 사양, 미확정 사항을 한 문서에서 다시 확인하기 위한 기준 문서
- 위키, 리서치, 회의록, Slack 데이터 메모가 엇갈릴 때 무엇을 현재 해석 기준으로 봐야 하는지 남기는 문서

## 이 문서로 바로 답할 수 있는 질문

- 지금 이 프로젝트가 해결하려는 핵심 문제가 `친구추가 거부`인지 `필수 단계 인지 실패`인지에 대한 질문
- 유저 리서치 결과가 현재 기획의 문제 정의와 실제로 얼마나 맞는지에 대한 질문
- 현재 솔루션 3축이 어떤 근거로 유지되고 있는지에 대한 질문
- 아직 확정되지 않은 버전, 정책, A/B 테스트 조건이 무엇인지에 대한 질문

## 적용 범위 / 비대상

| 구분 | 내용 |
| --- | --- |
| 적용 범위 | Simple Consent 이후 추가 권한 동의가 필요한 `Incremental Consent` 화면 UX |
| 적용 범위 | 호출 속도, 호출 타이밍, 종료 흐름, 정보 구조, OA 친구추가 Benefit 전달 방식 |
| 적용 범위 | JP 기준 우선 검토, 이후 타 국가 확장 가능성 검토 |
| 비대상 | Simple Consent 전체 구조 자체를 이번 문서에서 새로 재설계하는 작업 |
| 비대상 | 실제 MINI App별 혜택 DB 구축과 운영 체계 구축 |
| 후속 범위 | 무료 혜택 정보 표시, 국가 확장, 플랫폼 강제 표준화 범위 확정 |

## 상태 현황

- Project Wiki `v27` 기준 Problem, Goal, KPI, Proposed Solution은 정리 완료 상태
- 2026-07-15 회의에서 유저 리서치 결과와 현재 기획 방향이 대체로 맞다는 내부 정렬 완료 상태
- 다만 `타겟 버전`, `Platform 공통 제어 가능 범위`, `PIA / UXLT / 접근성`, `A/B 테스트 상세 조건`은 여전히 미확정 상태
- `무료 혜택 정보 표시`는 이번 범위에서는 개발 부담이 커서 우선 제외하고 T2 후보로만 관리하는 상태

## Project Overview

| 항목 | 내용 |
| --- | --- |
| Overview | 포괄 동의 이후 half modal로 노출되는 Incremental Consent 화면이 마케팅성 팝업처럼 인지되어, 유저가 최종 동의와 OA 친구추가까지 이어지지 않는 문제를 줄이기 위한 UX 개선안 |
| Background | 포괄 동의는 개별 동의 절차 감소 효과가 확인됐지만, Incremental Consent 구간에서는 OA 친구추가 전환 손실이 남아 있는 상태 |
| Problem | 유저가 이 화면을 `서비스 이용을 위해 진행해야 하는 단계`보다 `닫아도 되는 중간 팝업`으로 받아들이는 구조 |
| Goal | 추가 권한 동의 화면을 서비스 이용 전 필수 단계로 인식시키고, 권한 요청 목적과 OA 친구추가 Benefit을 분리해 더 분명하게 전달하는 것 |
| Proposed Solution | `호출 속도 개선`, `호출 타이밍 및 종료 Flow 정리`, `정보 구조와 UI hierarchy 개선` 3축 유지 |
| Expected Result | OA 친구추가율 회복, 추가 권한 동의율 유지 또는 개선, Simple Consent ON 확대 설득력 확보 |

## 배경

### Problem: KPI

Simple Consent는 전체 권한 동의 노출 부담을 줄였지만, Incremental Consent가 실제로 표시되는 구간에서는 OA 친구추가 전환 손실이 남아 있다.

| 문제 | 핵심 문장 | Description |
| --- | --- | --- |
| **Simple Consent 확산 장애 요인 발견** | 포괄 동의는 개별 동의 절차를 줄였지만, Incremental Consent 구간의 전환 품질은 별도 개선 필요 | 포괄 동의 완료 유저의 `83%`는 첫 노출에서, `92%`는 두 번째 노출 이내에 동의를 완료함. 포괄 동의 유저의 `15~25%`는 30일 내 개별 동의 없이 신규 채널을 이용했고, 유저 1인당 평균 `0.2~0.6`개 개별 동의 절차가 생략됨 |
| **OA 친구추가율 감소** | 간소화 권한 동의 적용 이후 친구추가율이 Full Screen 대비 약 `15%p` 낮아짐 | PermissionConsent Full Screen 약 `40%`, IncrementalConsent Half Modal 약 `24~25%`. 주요 CP Garden Match 기준 현재 `14%`, 목표 `19%` |

#### Data Reference: 친구추가율

| 기준 | 친구추가율 |
| --- | --- |
| PermissionConsent (Full Screen) | View -> Add Friend 약 `40%` |
| IncrementalConsent (Half Modal) | View -> Add Friend 약 `24~25%` |

### Problem: UX

Incremental Consent 화면은 권한 확인 단계로 설계되었지만, 현재 구조에서는 유저가 서비스 이용 단계보다 이벤트·프로모션성 정보 전달 화면으로 오인할 가능성이 있다.

| 문제 축 | Description |
| --- | --- |
| **호출 타이밍 분산** | CP 구현에 따라 추가 권한 동의 화면의 노출 시점이 달라져, 유저가 언제 왜 권한 요청이 뜨는지 학습하기 어려운 구조 |
| **콘텐츠 로딩 지연** | 화면 목적을 읽기 전에 half modal UI와 닫기 Path가 먼저 인지되어, 마케팅성 팝업처럼 닫히기 쉬운 구조 |
| **Half modal 형식 자체의 오인 가능성** | Full Screen 권한 동의와 달리 half modal은 LINE 내에서 가볍게 닫는 안내성 팝업 경험이 누적된 형식 |
| **권한 동의와 친구추가 메시지 혼재** | 권한 요청 목적보다 OA 친구추가가 먼저 읽히면, 서비스 이용을 위한 단계보다 선택형 마케팅 화면처럼 보일 수 있는 구조 |

### 유저 리서치 결과 요약

2026-07-07부터 2026-07-10까지 127명을 대상으로 진행한 `Research Results - MINI App Consent Flow` 기준 핵심은 `문구 이해도 부족`보다 `목적과 필요성 납득 부족`이다.

| 항목 | 결과 | 해석 |
| --- | --- | --- |
| 전반 만족도 | Top2 `87.4%` | 프로토타입 기준 전반 반응은 긍정적 |
| 실제 이용 의향 | Top2 `86.6%` | MINI App 사용 의향 자체가 낮은 상태는 아님 |
| 정보 이해도 | Top2 `90.6%` | 문구가 너무 어려워서 실패한 화면은 아님 |
| 부담 포인트 1 | `친구 추가가 필수인 것처럼 느껴져 부담` `28.3%` | 친구추가의 위치와 표현 방식이 심리적 압박으로 읽힐 수 있는 상태 |
| 부담 포인트 2 | `친구 추가의 혜택이나 이유를 이해하기 어려움` `25.0%` | 혜택 전달 방식과 목적 설명 부족 상태 |
| 부담 포인트 3 | `원하지 않는 권한까지 요청하는 것 같아 불편` `20.0%` | 요청 권한과 이용 목적 설명 부족 상태 |
| 부담 포인트 4 | `반드시 해야 하는 단계인지 불분명` `20.0%` | 필수 단계 인지 실패 가설과 직접 연결 상태 |
| 이탈 충동 시점 | `권한 동의 화면이 처음 나왔을 때` `17.3%` | 첫 화면 인식과 초기 노출 구조가 핵심 상태 |
| View 선호 | Full view `63.8%`, Half modal `23.6%` | Half modal보다 Full view가 `신뢰감`과 `명확성`에서 우세한 상태 |
| 개선 요구 | `권한·개인정보 이용 목적 명확화` `40.7%`, `한눈에 보이는 간결한 화면·문구` `39.0%`, `안심감 주는 보호·안정성 고지` `25.4%` | 정보 양보다 정보 구조와 전달 방식이 더 중요한 상태 |

### 유저 리서치와 기획 매칭

| 리서치 / 회의 인사이트 | 현재 기획 반영 지점 | 의미 |
| --- | --- | --- |
| `이 과정이 반드시 해야 하는 단계인지 불분명` | `Problem 1`, `Goal`, `Solution 1`, `Solution 2` | 핵심 문제를 `필수 단계 인지 실패`로 잡은 방향과 직접 일치 |
| `권한 동의 화면이 처음 나왔을 때` 이탈 충동 최대 | `Problem: UX`, `Solution 1` | 첫 노출 순간에 목적을 먼저 보여줘야 한다는 가설 지지 |
| `친구 추가가 필수처럼 느껴짐`, `혜택·이유 이해 어려움` | `Problem 3`, `Solution 3` | 친구추가 자체보다 메시지 구조와 Benefit 설명 부족 문제를 지지 |
| Full view가 더 `신뢰 가능`, `이유 명확` | `Problem 1`, `Problem 3`, `Solution 3` | Half modal의 신뢰감 한계를 보완하는 UI hierarchy 조정 필요성 지지 |
| QR 진입 중 갑작스러운 팝업 노출 거부감 | `Problem 2`, `Solution 2` | 서비스 이용 맥락과 맞는 호출 타이밍 정리 필요성 지지 |
| 프로토타입 만족도는 높지만 실제 동의율과 차이 가능성 존재 | `Solution 1`, `ABT`, `의사결정 히스토리` | 실제 환경의 로딩 지연과 맥락 차이를 별도 검증해야 한다는 의미 |
| 무료 혜택 정보 표시는 아이디어로 유효하지만 개발 부담 큼 | `Solution 3-7`, `미확정 사항`, `의사결정 히스토리` | 이번 MVP 범위보다 후속 실험 후보로 두는 해석이 적절한 상태 |

### 개발 구조 / 현재 확인한 내용

권한 동의 흐름은 하나의 공통 레이어에서 모두 제어되는 구조가 아니다. 이 때문에 콘텐츠 호출, 노출 타이밍, 거부 후 처리 방식이 서로 다른 레이어에 나뉘어 있다.

| 항목 | 현재 확인한 내용 | 의미 |
| --- | --- | --- |
| 권한 동의 필요성 판단 | `LIFF JS SDK`가 관리 | 어떤 유저에게 추가 권한 동의가 필요한지는 SDK 판단에 가까운 구조 |
| 권한 동의 화면 노출 타이밍 | `CP web app contents`가 제어 | 서비스 이용 전이 아니라 CP 구현 흐름에 따라 달라질 수 있는 구조 |
| 동의 결과 전달 | `SubWindow`를 통해 `LIFF JS SDK`가 관리 | 결과 전달은 공통 구조이나, 유저가 만나는 맥락은 분리된 구조 |
| 동의 거부 후 처리 | 현재 공통 정책 없음 | 종료, 에러 안내, 재시도 안내가 CP별로 달라질 수 있는 구조 |
| 콘텐츠 표시 속도 | WebView / SubWindow / spinner / FE-Server form POST 구조 영향 | 유저가 권한 설명보다 닫기 가능한 UI를 먼저 인지할 수 있는 구조 |

## 문제점

### 1. 필수 단계로 인식되지 않는 첫 화면 구조

- Half modal 형식과 초기 로딩 구조 때문에 유저가 이 화면을 `서비스 이용에 필요한 단계`보다 `중간 안내 팝업`으로 받아들이는 문제
- 실제 리서치에서도 `반드시 해야 하는 단계인지 불분명` 응답과 `첫 화면 노출 시 이탈 충동`이 같이 확인된 상태

### 2. 서비스 이용 맥락과 맞지 않는 호출 타이밍

- 권한 요청 시점이 서비스마다 달라 유저가 언제 왜 권한을 요청받는지 예측하기 어려운 문제
- 회의에서도 QR 기반 진입 중 갑자기 뜨는 팝업이 거부감을 만든다는 현장 인사이트 확인 상태

### 3. 권한 동의 목적과 친구추가 Benefit이 섞여 읽히는 정보 구조

- 유저가 `왜 이 권한이 필요한지`보다 `왜 친구추가를 해야 하는지`를 먼저 고민하게 되는 문제
- 리서치상 친구추가 부담은 높았지만, 핵심은 `친구추가의 목적과 혜택을 이해하기 어려움`에 가까운 상태

## 목표

- 추가 권한 동의 화면을 `서비스 이용 전에 진행해야 하는 단계`로 더 분명하게 인식시키는 것
- 권한 요청 이유와 개인정보 이용 목적을 먼저 이해시키고, OA 친구추가 Benefit은 별도 선택 가치로 읽히게 만드는 것
- 실제 환경의 지연과 맥락 문제를 반영해, 프로토타입 만족도와 실서비스 전환 차이를 줄이는 것

## KPI / Expected Impact

| 지표 | 가설 / 목표 | 기준치 / 비고 |
| --- | --- | --- |
| `Primary KPI` OA 친구추가율 | 호출 타이밍, UI 구조, Benefit 전달 방식 개선 시 OA 친구추가율 상승 가설 | Full Screen 약 `40%`, Half Modal 약 `24~25%` |
| `Secondary KPI` 권한 동의율 | 초기 이탈 감소와 목적 전달 강화 시 추가 권한 동의율 상승 가설 | IncrementalConsent 약 `49.41%` |
| `Secondary KPI` 동의율 x 친구추가율 | 동의율을 유지 또는 개선하면서 친구추가율 상승 시 전체 전환 개선 가설 | 기준 데이터 추가 확인 필요 |
| `Business KPI` Simple Consent ON 확대 | 전환 품질 개선 시 CP 설득력 상승 가설 | 2026-06-21 기준 ON 비율 약 `19%` |
| `Business KPI` 주요 CP OA 친구추가율 | Garden Match 기준 `14% -> 19%` 회복 가설 | `+5%p` 목표 |

## 사양

### Solution 1: 콘텐츠 호출 속도 향상

#### Spec Summary

추가 권한 동의 화면은 콘텐츠가 완성되기 전에 half modal UI와 닫기 Path가 먼저 인지되면, 유저가 화면 목적을 확인하기 전에 이탈할 수 있다.

따라서 콘텐츠 표시 속도 자체를 줄이는 것과 동시에, 지연이 발생하더라도 권한 동의 목적을 먼저 전달하는 구조가 필요하다.

| Feature | As-Is | To-Be |
| --- | --- | --- |
| **추가 권한 동의 콘텐츠 표시 지연 최소화** | WebView 기반 렌더링, spinner 경유, 권한 정보 조회, 네트워크 및 서버 응답, 초기 데이터 미확정 등 복합 요인으로 체감 지연 발생 | 제어 가능한 영역 중심으로 지연 완화, 초기 데이터 확정 전에도 `권한 확인 단계`임을 먼저 알리는 First View 제공 |

#### Detailed Spec

| No | Spec | Description | 확인 필요 |
| --- | --- | --- | --- |
| **1-1** | **초기 로딩 구간에서 화면 목적 선노출** | 권한 동의 목적을 title 또는 loading 문구에서 먼저 전달 | 초기 렌더링 시 표시 가능한 공통 문구 범위, PIA 문구 |
| **1-2** | **Spinner 기본 노출 최소화** | 항상 노출하는 방식이 아니라 일정 시간 이상 지연 시 제한적으로 노출 | 지연 기준 시간, FE 구현 가능 여부 |
| **1-3** | **Spinner 구간에서 권한 동의 맥락 유지** | spinner 상태에서도 이벤트 팝업으로 오인하지 않도록 title 또는 안내 문구 유지 | title 표시 가능 여부, 접근성 |
| **1-4** | **FE-Server 정보 조회 과정 최적화 검토** | form POST, API 호출, 페이지 전환 구조 재검토 | FE 단일 페이지 렌더링 가능 여부, API 통합 가능 여부 |
| **1-5** | **초기 데이터 미확정 상태 처리** | 목적 안내 영역과 실제 권한 정보 영역 분리 | 데이터 확정 전 표시 가능 UI 범위 |
| **1-6** | **닫기 Path 선인지 완화** | 콘텐츠 표시 전 닫기 버튼만 먼저 보이지 않도록 구조 검토 | 26.11.0 이후 close button 정책, UXLT |
| **1-7** | **측정 기준 정의** | `SubWindow View`, `Display`, `Display 미도달`, `time to Display`, `Close` 계열 이벤트 분리 | 로그 정의, 대시보드 반영 |

### Solution 2: 추가 권한 동의 호출 타이밍 & 종료 Flow

#### Spec Summary

추가 권한 동의 화면의 노출 타이밍이 CP 구현에 따라 달라지면, 유저는 이 화면이 언제 왜 뜨는지 학습하기 어렵다.

따라서 Platform 관점에서 호출 시점을 정리하고, 닫기 또는 거부 이후의 처리 흐름도 공통 UX로 정리한다.

| Feature | As-Is | To-Be |
| --- | --- | --- |
| **권한 획득 호출 시점 정책** | MINI App 실행 직후, 메인 화면, 콘텐츠 이용 중 등 서비스별로 시점이 다름 | MINI App 진입 후 서비스 이용 전에 공통적으로 노출하는 방향 우선 검토 |
| **권한 획득 재확인 후 공통 종료 UX** | 거부 후 공통 정책 없음 | 닫기 -> 재확인 -> 최종 거부 -> 종료 또는 제한 -> 재진입 시 재노출 Flow 검토 |

#### Detailed Spec

| No | Spec | Description | 확인 필요 |
| --- | --- | --- | --- |
| **2-1** | **Platform 공통 호출 시점 정의** | 추가 권한 동의가 필요한 유저는 MINI App 진입 후 서비스 이용 전에 Incremental Consent를 만나도록 유도 | Platform 공통 제어 가능 범위, SDK / FE / Native 역할 |
| **2-2** | **포괄 동의 완료 유저 Flow** | 포괄 동의 완료 유저는 서비스 이용 전 Incremental Consent 노출 후 이용 진행 | 추가 권한 필요 여부 판단 시점 |
| **2-3** | **포괄 동의 미완료 유저 Flow** | 포괄 동의 후 Incremental Consent를 이어서 노출 | 연속 동의 UX 피로도, 문구 구분 |
| **2-4** | **CP 임의 호출 타이밍 축소** | CP 임의 호출 구조를 줄이고 권장 시점과 예외 조건 가이드 제공 | 기존 CP 영향 범위 |
| **2-5** | **닫기 시 재확인 팝업 제공** | 서비스 이용에 필요한 단계임을 알리고 계속 진행 또는 종료 재확인 | 재확인 팝업 문구, 접근성 |
| **2-6** | **최종 거부 후 종료 Flow** | 최종 거부 시 종료 또는 이용 제한 상태로 이동 | 종료 방식, CP 예외 처리 |
| **2-7** | **재진입 시 재노출 정책** | 동의 없이 종료 후 재진입 시 다시 노출 | 재노출 횟수, session 기준 |
| **2-8** | **거부 / 닫기 / 이탈 이벤트 구분** | 명시 거부와 초기 이탈을 구분 측정 | 로그 분리 기준 |

### Solution 3: 추가 권한 동의 UI 화면 개선

#### Spec Summary

현재 Incremental Consent 화면은 권한 동의와 OA 친구추가 Benefit이 한 화면에 함께 있어, 유저가 화면의 목적을 마케팅성 선택 화면으로 이해할 수 있다.

따라서 권한 동의 목적을 먼저 전달하고, OA 친구추가 Benefit은 선택 이유를 설명하는 정보로 분리한다.

| Feature | Description | 확인 필요 |
| --- | --- | --- |
| **Half Modal 높이 확대** | 이벤트·프로모션 팝업이 아닌 서비스 이용용 2-depth 화면처럼 보이도록 정보 영역 확보 | 디자인 / UXLT / Accessibility |
| **권한 동의 목적 우선 노출** | title과 첫 description에서 `서비스 이용에 필요한 권한 확인`임을 먼저 전달 | PIA 문구, 번역, 접근성 |
| **권한 동의와 OA 친구추가 Benefit 분리** | 필수 절차와 선택 가치의 메시지 목적을 분리 | UI hierarchy, XLT |
| **친구추가 문구 변경** | 친구추가 행위보다 유저가 받는 혜택과 이유를 먼저 설명 | 실제 혜택 운영 가능 여부 |
| **친구추가 버튼 UI 최소화** | 액션 자체의 과한 주목도를 줄이고 Benefit 중심으로 재배치 | default on 정책, PIA |
| **친구추가 해제 시 혜택 안내 팝업** | 혜택을 모른 채 해제하지 않도록 1회 보조 설명 제공 | 과도한 유도 표현 방지 |
| **무료 혜택 정보 표시** | T2 후보로만 유지, MVP 범위에서는 우선 제외 | 혜택 DB, 운영 체계, Abuse / PIA |

#### UI Information Priority

| 우선순위 | 정보 | 목적 |
| --- | --- | --- |
| **1** | 권한 동의 목적 | 이 화면을 필수 권한 확인 단계로 인식 |
| **2** | 요청 권한 및 필요한 이유 | 왜 이 권한이 필요한지 이해 |
| **3** | OA 친구추가 Benefit | 친구추가 선택 시 어떤 가치가 있는지 이해 |
| **4** | 동의 / 계속 진행 CTA | 다음 행동 명확화 |
| **5** | 닫기 / 거부 관련 안내 | 이탈 시 제한 또는 혜택 미수신 가능성 이해 |

## 영향 범위 / 의존성

| 항목 | 내용 |
| --- | --- |
| Client Surface | MINI App 실행 후 Incremental Consent SubWindow / half modal |
| 구현 레이어 | LIFF JS SDK, CP web app, SubWindow, Login Web FE, Native |
| Server / API | 권한 정보 조회, 초기 데이터 확정, 응답 속도 |
| Review Dependency | PIA, UXLT, Accessibility, 번역, 디자인 |
| 운영 Dependency | CP별 구현 차이, 혜택 운영 가능 여부, 로그 정의, A/B 테스트 운영 |

## 지원 범위 / 롤아웃 조건

| 구분 | 항목 | 현재 기준 |
| --- | --- | --- |
| Region | JP | 우선 검토 대상 |
| Region | TW / TH | 향후 포괄 동의 확장 시 동일 UX 적용 희망, 현재 확정 전 |
| Device | Android SP / iOS SP | 상세 지원 범위 확인 필요 |
| Device | iPad / Secondary login / DT | 확인 필요 |
| Service Type | Verified MINI App (3rd party) | 우선 검토 대상 |
| Service Type | Unverified MINI App / Family Service / Other 3rd Party LIFF | DEV CHECK |
| LIFF Type | Full-Flex / Full / Tall / Compact | 확인 필요 |
| UI Mode | Dark mode / Landscape / Liquid Glass / Theme / Accessibility | 확인 필요 |
| Rollout | Control / T1 / T2 A/B 테스트 | ESC, 기간, 대상, 표본, success criteria 미정 |

## 현재 확인 포인트

| 항목 | 현재 해석 | 의미 |
| --- | --- | --- |
| 유저 리서치 결론 | `문구가 어려워서`보다 `목적과 필요성 납득 부족`이 더 큰 문제 | 메시지 구조와 첫 화면 인지가 핵심 |
| 프로토타입 만족도 | 높게 나왔지만 실제 환경과 차이 가능성 존재 | 로딩 지연과 실제 사용 맥락 검증 필요 |
| View 선호 | Full view 신뢰도 우세 | Half modal 유지 시 신뢰감 보완 필요 |
| 호출 타이밍 | 서비스 이용 직전 또는 중간 노출이 거부감 요인 | 공통 시점 가이드 또는 플랫폼 제어 검토 필요 |
| 혜택 정보 | 아이디어는 유효하나 MVP 범위는 아님 | 후속 실험 항목으로 관리 필요 |

## 현재 기준으로 알아둬야 할 미확정 사항

| 항목 | 현재 상태 | 확인 주체 / 다음 액션 |
| --- | --- | --- |
| target version | `TBD` | 개발 feasibility와 우선순위 확인 후 확정 |
| Platform 공통 호출 가능 범위 | 미확정 | SDK / FE / Native 역할 재확인 |
| Spinner 정책 | 유지하되 제한적 노출 방향 | 지연 기준 시간, title 문구 확정 |
| close / 거부 후 정책 | 방향만 존재 | 종료 방식, 재노출 조건, CP 예외 확정 |
| Half modal 높이 및 hierarchy | 방향만 존재 | MUX 디자인, UXLT, Accessibility 확인 |
| Benefit 문구 / 버튼 구조 | 방향만 존재 | PIA, 번역, 과장 표현 여부 확인 |
| 무료 혜택 정보 표시 | T2 후보 | 혜택 DB와 운영 구조 확인 후 별도 판단 |
| ABT 설계 | C / T1 / T2 초안만 존재 | ESC, 대상, 기간, sample, success criteria 확정 |

## 의사결정 히스토리

| 일자 | 근거 | 결정 내용 | 제외 / 한계 | 후속 액션 |
| --- | --- | --- | --- | --- |
| 2026-07-15 | [LINE MINI PF - Incremental Consent_260715](https://wiki.workers-hub.com/display/CommunicationCompany/LINE+MINI+PF+-+Incremental+Consent_260715) | 유저 리서치와 현재 문제 정의가 대체로 맞다는 인식 정렬 | 프로토타입 만족도만으로 실서비스 전환 문제를 설명하기 어려운 한계 | 실제 환경 기준 A/B 테스트 검토 |
| 2026-07-15 | 같은 회의록 | Full screen 원복보다 half modal 유지 + 정보 구조 보완 방향 우선 | Full view 선호가 높지만 기존 구조와 구현 부담 고려 필요 | trust / clarity 보완형 UI 검토 |
| 2026-07-15 | 같은 회의록 | `무료 혜택 정보 표시`는 이번 프로젝트 범위에서 우선 제외 | 혜택 DB와 운영 체계 부재, 개발 부담 존재 | T2 후보 또는 후속 과제로 관리 |
| 2026-07-15 | 같은 회의록 | 호출 타이밍 표준화는 `완전 강제`보다 `공통 기준 + 권장 정책` 가능성까지 열어두고 검토 | 이미 구현된 CP별 구조 차이 존재 | 개발 feasibility 기준으로 범위 재조정 |
| 2026-07-03 | [Project Wiki](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4275667493) `v27` | 문제를 `OA 친구추가 UI 문제`에서 `Incremental Consent의 필수 단계 인지 실패` 중심으로 재정리 | 타겟 버전과 세부 정책은 여전히 미정 | 로컬 기준 문서와 하위 기획 메모 동기화 |

## 사양변경사항

| 일자 | 내용 | 반영 범위 |
| --- | --- | --- |
| 2026-07-16 | 유저 리서치 결과 요약, 기획과의 매칭 표, 2026-07-15 회의 인사이트 반영 | `배경`, `문제점`, `의사결정 히스토리`, `미확정 사항` |
| 2026-07-16 | 최신 `spec_status` 조회형 구조로 리터칭 | `문서 목적`, `질문`, `적용 범위`, `Source of Truth`, `Related Documents`, `Communication Channels` |
| 2026-07-03 | Project Wiki `v27` 기준 Problem / Goal / KPI / Solution 동기화 | 로컬 `spec_status` |
| 2026-06-29 | PLAN Jira Epic 생성 반영 | 상태 추적 정보 |

## 다음 액션

| 우선순위 | 액션 | 목적 | 비고 |
| --- | --- | --- | --- |
| `P1` | Platform 공통 호출 가능 범위 확인 | 호출 타이밍 표준화 실현 가능 범위 확인 | SDK / FE / Native 역할 확인 필요 |
| `P1` | UI hierarchy와 문구안 디자인 검토 | 필수 단계 인지 강화와 신뢰감 보완 | Half modal 유지 전제 검토 |
| `P1` | Spinner / 로딩 구간 노출 정책 확정 | 초기 이탈 감소와 목적 선노출 | 지연 기준 시간 정의 필요 |
| `P1` | A/B 테스트 상세안 확정 | 실제 환경 기준 효과 검증 | C / T1 / T2 조건 구체화 필요 |
| `P2` | PIA / UXLT / 접근성 검토 | 문구와 구조의 정책 적합성 확인 | Benefit 문구, 재확인 팝업 포함 |
| `P2` | 무료 혜택 정보 표시 feasibility 분리 검토 | 후속 실험 후보 여부 확인 | MVP 범위 외 관리 |

## Source of Truth / Sync Basis

| 항목 | 우선 기준 | 보조 기준 |
| --- | --- | --- |
| 문제 정의 / Goal / Solution 기본 사양 | [Project Wiki `v27`](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4275667493) | 로컬 planning 메모 |
| 유저 인식과 화면 해석 근거 | [Research Results - MINI App Consent Flow](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4448683162) | [LINE MINI PF - Incremental Consent_260715](https://wiki.workers-hub.com/display/CommunicationCompany/LINE+MINI+PF+-+Incremental+Consent_260715) |
| 회의 후 범위 조정과 우선순위 판단 | [LINE MINI PF - Incremental Consent_260715](https://wiki.workers-hub.com/display/CommunicationCompany/LINE+MINI+PF+-+Incremental+Consent_260715) | 로컬 `spec_status.md` |
| 현재 로컬 해석 기준 | 이 `spec_status.md` | 관련 planning 문서 |
| 상태 / 대표 status 추적 | 이 문서 상단 YAML | [ongoing.md](/Users/user/aiwork/md/me/ongoing.md) |

## Related Documents

| Type | Document | Role | Latest Basis |
| --- | --- | --- | --- |
| Primary Wiki | [LINE MINI PF - OA Friend Add Improvement for Incremental Consent](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4275667493) | 문제 정의, Goal, KPI, Solution 기준 문서 | `v27` |
| Research | [Research Results - MINI App Consent Flow](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4448683162) | 유저 인식, 부담 포인트, view 선호도 근거 | `v38` |
| Meeting Note | [LINE MINI PF - Incremental Consent_260715](https://wiki.workers-hub.com/display/CommunicationCompany/LINE+MINI+PF+-+Incremental+Consent_260715) | 리서치 공유 후 내부 정렬, 범위 조정, 후속 액션 근거 | 2026-07-15 |
| Raw Note | [2026-07-15 Google Docs 회의 메모](https://docs.google.com/document/d/1jp_fdulET4tf6R6_WOE5ggwHAZfJzGpkZiy93NB1V8M/edit?tab=t.71073ils9dv6) | Confluence 회의록 작성에 사용한 원본 메모 | 2026-07-15 |
| Related Wiki | [アクセス許可画面の改修](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4211309448) | 추가 권한 동의 관련 선행 사양 | `v5` |
| Local Draft | [2026-06-05-1816-stage1-prd-oa-friend-add-ui-improvement.md](/Users/user/aiwork/md/2026/LINE%20MINI%20PF%20-%20OA%20Friend%20Add%20Improvement%20for%20Incremental%20Consent/planning/2026-06-05-1816-stage1-prd-oa-friend-add-ui-improvement.md) | Stage 1 초안 | 로컬 최신본 |
| Local Note | [2026-06-25-oa-friend-add-ui-problem-definition-refresh.md](/Users/user/aiwork/md/2026/LINE%20MINI%20PF%20-%20OA%20Friend%20Add%20Improvement%20for%20Incremental%20Consent/planning/2026-06-25-oa-friend-add-ui-problem-definition-refresh.md) | 문제 정의 전환 메모 | 로컬 최신본 |
| Local Note | [2026-06-25-subwindow-exposure-problem-data.md](/Users/user/aiwork/md/2026/LINE%20MINI%20PF%20-%20OA%20Friend%20Add%20Improvement%20for%20Incremental%20Consent/planning/2026-06-25-subwindow-exposure-problem-data.md) | 로딩 / 노출 구조 관련 데이터 메모 | 로컬 최신본 |
| Local Note | [2026-07-03-1349-data-problem-consent-friend-add-background.md](/Users/user/aiwork/md/2026/LINE%20MINI%20PF%20-%20OA%20Friend%20Add%20Improvement%20for%20Incremental%20Consent/planning/2026-07-03-1349-data-problem-consent-friend-add-background.md) | 배경 데이터 정리 | 로컬 최신본 |

## Communication Channels

| Channel / Thread | Discussion Summary | Current Conclusion | Reflected Section |
| --- | --- | --- | --- |
| [Slack thread 1](https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1781771439423059?thread_ts=1780991833.486529&cid=C08G6L1FFUJ) | PermissionConsent Full Screen과 IncrementalConsent Half Modal의 친구추가율 비교 데이터 공유 | Full Screen 약 `40%`, Half Modal 약 `24~25%` 기준선으로 활용 | `배경 > Problem: KPI`, `KPI / Expected Impact` |
| [Slack thread 2](https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1781771316037329?thread_ts=1780991833.486529&cid=C08G6L1FFUJ) | 주요 CP 기준 친구추가율 하락 사례와 전환 문제 맥락 공유 | 주요 CP 목표 대비 부족 상태를 Business Context와 KPI 근거로 활용 | `배경 > Problem: KPI`, `한눈에 보기` |

## 메모

- 이후 `문제 정의 질문` 우선 참고 섹션: `배경`, `문제점`, `유저 리서치와 기획 매칭`
- 이후 `사양 질문` 우선 참고 섹션: `사양`, `영향 범위 / 의존성`, `현재 기준으로 알아둬야 할 미확정 사항`
- 이후 `왜 이 방향으로 정리됐는지` 질문 우선 참고 섹션: `의사결정 히스토리`
- 원본 위키와 로컬 메모에 없는 타겟 버전, 세부 일정, 확정 정책은 추정하지 않는 원칙
