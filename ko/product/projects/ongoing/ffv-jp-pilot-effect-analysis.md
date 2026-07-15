---
name: "FFV JP 파일럿 확대"
status: "IN PROGRESS"
target: "26.13.0"
startDate: "2026-06-24"
endDate: "2026-08-14"
pic: "김소정"
domain: "UX"
expectedImpact: "JP 게임 카테고리 대상 FFV 효과를 더 큰 표본으로 재검증"
wikiUrl: "https://wiki.workers-hub.com/display/CommunicationCompany/LINE+MINI+PF+-+Full-Flex+View+in+MINI+App"
milestones:
  devStart: "2026-07-20"
  devEnd: "2026-08-14"
  qaStart: "2026-07-13"
  qaEnd: "2026-07-17"
owner: Jean.sjkim
last_updated: 2026-07-15
---

# FFV JP 파일럿 확대

## Project Information

| 항목 | 내용 |
| --- | --- |
| Status | `IN PROGRESS` |
| Target Version | `26.13.0` |
| PIC | `김소정` |
| Analysis Mode | `stage4_effect_analysis` |
| Source Project | `Full-Flex View (Pilot)` |
| Source Project Status | `RELEASE` |
| Target Region | `JP` |
| Target Category | `Game` |
| Pilot Target CP | `TBD` |
| P FFV 파일럿 테스트 QA 기간 | `2026-07-13 ~ 2026-07-17 (1주)` |
| JP FFV 파일럿 테스트 | `2026-07-20 ~ 2026-08-07 (3주)` |
| JP FFV 파일럿 테스트 효과 분석 | `2026-08-03 ~ 2026-08-14 (2주)` |
| Created At | `2026-06-24 15:18 KST` |

## 한 줄 문제 정의

TW 파일럿에서 FFV에 대한 UX 평가는 긍정적이었지만, 표본 수가 작아 실제 지표 개선 여부를 판단하기 어려웠음. 따라서 JP 게임 카테고리에서 더 큰 표본을 확보해 FFV가 게임 MINI App의 체류와 재방문에 영향을 주는지 다시 검증 필요.

## Background

FFV는 게임 MINI App에서 네이티브 헤더가 콘텐츠 몰입을 방해하는 문제를 줄이기 위해 적용한 UI 형식이다.

TW 파일럿에서는 UX 관점에서 긍정적인 평가를 받았고, CS나 주요 이용 지표에서 뚜렷한 부정 신호도 확인되지 않았다. 다만 분석 가능한 표본 수가 작아 평균 세션 시간, 유저당 이용 시간, 7일 이탈률의 변화가 FFV 적용 효과인지 자연 변동인지 구분하기 어려웠다.

이로 인해 현재 TW 결과만으로는 FFV 확대 여부를 데이터로 설득하기 어렵다. JP는 게임 카테고리 이용 규모와 후보 CP 확보 가능성이 더 크기 때문에, JP 파일럿을 통해 표본 수를 늘리고 효과 분석을 다시 수행하려는 목적이 있다.

## Problem

### 1. TW 파일럿 결과만으로는 효과를 판단하기 어려움

- TW 파일럿은 UX 평가와 운영 안정성 측면에서는 긍정적 신호가 있었음
- 하지만 분석 가능한 유저와 세션 수가 적어 통계적으로 의미 있는 전후 비교가 어려웠음
- 평균 세션 시간, 유저당 이용 시간, 7일 이탈률 모두 일관된 개선 추세를 확인하기 어려웠음

### 2. 정량 근거가 부족하면 FFV 확대 의사결정이 약해짐

- FFV는 Developer Site 공식 허용과 CP 확대 안내까지 연결될 수 있는 정책성 변경임
- 단순히 UX 평가가 좋다는 이유만으로 전체 CP 확대를 결정하기에는 근거가 부족함
- 확대 판단에는 더 큰 표본과 명확한 분석 기간이 필요함

### 3. JP 파일럿 조건을 먼저 고정하지 않으면 분석 품질이 흔들림

- 대상 CP, Real/BETA LIFF 정보, 적용일, QA 기간이 확정되어야 분석 기준을 고정할 수 있음
- campaign, 기능 release, 외부 유입 변화가 겹치면 FFV 효과와 외부 요인을 분리하기 어려움
- 적용 전후 비교 기간과 제외 조건을 사전에 정리해야 함

## Goal

- JP 게임 카테고리 파일럿을 통해 TW보다 큰 표본을 확보
- FFV 적용 전후의 이용 지표 변화를 확인
- 긍정적 UX 평가가 실제 행동 지표에서도 확인되는지 검증
- FFV를 Developer Site에서 공식 허용할 수 있는지 판단할 근거 확보
- 게임 카테고리 이후 동영상 카테고리 확대 여부 판단

## Solution

JP 게임 카테고리에서 파일럿 대상 CP를 선정하고, Real/BETA 환경을 분리해 사전 QA 후 Real 환경에 FFV를 적용한다.

분석은 적용 전후 비교로 진행한다. 단, 단순 전후 비교만으로 효과를 단정하지 않고 campaign, 기능 release, 유입 변화 같은 외부 요인을 함께 확인한다.

| 구분 | 내용 |
| --- | --- |
| Pilot Scope | JP 게임 카테고리 대상 CP |
| 사전 준비 | Real/BETA `LIFF ID`, `LIFF Name`, `LIFF URL` 수신 |
| QA | P FFV 파일럿 테스트 QA 기간 `2026-07-13 ~ 2026-07-17 (1주)` |
| Real 적용 | `2026-07-20` Real 환경 FFV 파일럿 테스트 시작 |
| 관찰 기간 | JP FFV 파일럿 테스트 `2026-07-20 ~ 2026-08-07 (3주)` |
| 효과 분석 기간 | JP FFV 파일럿 테스트 효과 분석 `2026-08-03 ~ 2026-08-14 (2주)` |
| Rollback | 기술 이슈 발생 시 Feature Flag로 기존 UI 즉시 전환 |
| 후속 판단 | 결과가 긍정적이면 Developer Site 공식 허용 업데이트 요청 |

## Analysis Design

| 항목 | 내용 |
| --- | --- |
| 분석 질문 | FFV 적용 후 JP 게임 MINI App의 체류, 반복 이용, 이탈 지표가 좋아지는가 |
| 비교 기준 | 적용 전 3주 vs 적용 후 3주 |
| 분석 단위 | App / CP / 일자 / 유저 / 세션 |
| 분석 대상 | JP 게임 카테고리 pilot 대상 CP |
| 제외 조건 | campaign, 대규모 기능 release, 장애, 비정상 유입이 겹친 기간은 별도 표시 |
| 해석 기준 | 표본 수가 충분한지 먼저 확인한 뒤 KPI 변화 해석 |

## KPI

| KPI | 가설 / 확인 목적 | 비교 방법 | 우선순위 |
| --- | --- | --- | --- |
| Average Session Time | FFV 적용 후 콘텐츠 몰입도가 높아지는지 확인 | 적용 전후 평균 세션 시간 비교 | P0 |
| Session Time per User | 유저 1인당 이용 시간이 늘어나는지 확인 | 적용 전후 유저당 누적 세션 시간 비교 | P0 |
| Sessions per User | 같은 유저가 더 자주 재진입하는지 확인 | 적용 전후 유저당 세션 수 비교 | P0 |
| 7-Day Churn | 단기 이탈률이 낮아지는지 확인 | 적용 전후 7일 이탈률 비교 | P1 |
| Action Menu Click | FFV 내 탐색 행동이 늘어나는지 확인 | Action Menu click count / exposed user 비교 | P1 |
| Close / Cancel Click | UI 변경으로 종료 행동이 늘지 않는지 확인 | Close 또는 Cancel click count 비교 | Guardrail |
| CS / VOC | 파일럿 UI 관련 부정 문의가 늘지 않는지 확인 | 파일럿 기간 문의 여부 확인 | Guardrail |

## Data Conditions

| 항목 | 현재 상태 | 확인 필요 |
| --- | --- | --- |
| Target CP | `TBD` | Nakamura-san 측 대상 CP 확정 필요 |
| Real LIFF 정보 | `TBD` | `LIFF ID`, `LIFF Name`, `LIFF URL` 수신 필요 |
| BETA LIFF 정보 | `TBD` | BETA 환경 조성을 위한 정보 수신 필요 |
| 적용일 | `2026-07-20` | JP FFV 파일럿 테스트 시작일 기준 |
| 분석 기간 | `2026-08-03 ~ 2026-08-14 (2주)` | 고정 일정 기준으로 효과 분석 진행 |
| 로그 테이블 | `TBD` | 세션, 유저, Action Menu, Close/Cancel 로그 위치 확인 필요 |
| 외부 요인 | `TBD` | campaign, 기능 release, 장애 여부 확인 필요 |

## Expected Output

| 산출물 | 내용 | 시점 |
| --- | --- | --- |
| Analysis Setup Note | 대상 CP, 적용일, 비교 기간, KPI 정의 고정 | `2026-07-13` 이전 |
| 1-week QA / Early Check | BETA QA 결과와 Real 적용 직후 guardrail 확인 | `2026-07-13 ~ 2026-07-17` |
| 2-week Effect Analysis | 주요 KPI 전후 비교와 해석 정리 | `2026-08-03 ~ 2026-08-14` |
| Developer Site Update Recommendation | FFV 공식 허용 여부와 조건 정리 | 효과 분석 완료 후 |

## Open Questions

| # | 질문 | Owner / Next Action |
| --- | --- | --- |
| 1 | JP pilot 대상 CP는 어떤 서비스인가 | Nakamura-san 측 후보 확정 대기 |
| 2 | 대상 CP의 Real/BETA LIFF 정보는 무엇인가 | CP 정보 수신 후 소정님이 BETA 환경 조성 |
| 3 | 적용 전후 비교 기간을 정확히 어떻게 잡을 것인가 | Real 반영일 확정 후 분석 기간 업데이트 |
| 4 | campaign이나 기능 release 같은 외부 요인이 있는가 | CP / JP business 측 확인 필요 |
| 5 | Action Menu, Close/Cancel, 세션 로그를 어느 테이블에서 볼 것인가 | DA 또는 데이터 담당자와 확인 필요 |

## Next Action

1. JP 게임 카테고리 pilot 대상 CP 확정 여부 확인
2. 대상 CP의 Real/BETA `LIFF ID`, `LIFF Name`, `LIFF URL` 수신
3. BETA 환경 조성 후 `2026-07-13 ~ 2026-07-17` QA 진행
4. `2026-07-20 ~ 2026-08-07` JP FFV 파일럿 테스트 진행
5. 분석 가능 로그와 테이블 확인
6. `2026-08-03 ~ 2026-08-14` 기간 효과 분석 수행

## Related References

- Source Project: [spec_status.md](</Users/user/aiwork/md/2026/DONE/Support for Full-Flex View in Game Category/spec_status.md>)
- TW Pilot KPI Analysis Wiki: `https://wiki.workers-hub.com/pages/viewpage.action?pageId=4306331710`
- JP Pilot Slack: `C08G6L1FFUJ / 1782109064.089829`
- Family Service FFV Guidance Slack: `C0761H8T62J / 1782100516.328609`
