---
title: "Full-Flex View (Pilot)"
owner: Jean.sjkim
last_updated: 2026-06-17
name: "Full-Flex View (Pilot)"
status: "release"
category: "mini-app-browser"
wikiurl: "https://wiki.workers-hub.com/display/CommunicationCompany/LINE+MINI+PF+-+Full-Flex+View+in+MINI+App"
---

# Full-Flex View (Pilot)

## 0. Quick Reference

| 항목 | 내용 |
| --- | --- |
| Source Project File | [full-flex-view-mini-app.md](/Users/user/mini-pm-docs/팀공통/projects/done/full-flex-view-mini-app.md) |
| Category Hub | [README.md](README.md) |
| Category | `mini-app-browser` |
| Related Core Spec | - |
| Target / Release | `26.8.0` |
| Date Range | `2026-05-25 ~ 2026-07-07` |
| Primary Link | `https://wiki.workers-hub.com/display/CommunicationCompany/LINE+MINI+PF+-+Full-Flex+View+in+MINI+App` |
| Release Analysis | - |
| Expected Impact | Game MINI App DAU 1M 추가 확보 |
| Keywords | `full-flex view`, `floating view`, `pilot test`, `game mini app`, `game session analysis`, `category session`, `DarkTranslucent`, `MODULE_MODE OFF`, `session time` |

## 1. Scenario Scope

| 항목 | 내용 |
| --- | --- |
| 시나리오 / 기능 | Game MINI App Full-Flex View pilot rollout |
| 목적 | Pilot Test와 정식 launch 판단 전에 필요한 사양, 리스크, KPI baseline을 보관하기 위한 기준 문서 |
| 관련 페이지 / Surface | Full-Flex View / Floating View / Action Menu / Developer Console |
| 관련 범위 | Game 카테고리 중심의 인증된 MINI App pilot test와 Full-Flex / floating 정책 정리 범위 / TW pilot test 대상과 JP / TW / TH 지원 가능성 검토 범위 |
| 상태 | `RELEASE` / target `26.8.0` / done backfill note |

## 2. Spec Index

| Path | Page / Surface | Spec No | 항목 | 비고 |
| --- | --- | --- | --- | --- |
| Source Section | Full-Flex View / Floating View / Action Menu / Developer Console | `001` | 도입 방식과 릴리즈 플랜 | 적용 방식 / MINI App 공통 헤더 구조 / 게임 중심 몰입형 Full-Flex 운영 |
| Source Section | Full-Flex View / Floating View / Action Menu / Developer Console | `002` | Feasibility Check / 구현 정책 | Native 개발 / 신규 view type처럼 보이지만 별도 개발 필요 가능성 검토 / 기존 Full-Flex MenuStyl… |
| Source Section | Full-Flex View / Floating View / Action Menu / Developer Console | `003` | Floating View 사양 차이 | Menu Style / LightIcon, DarkIcon / DarkTranslucent |
| Source Section | Full-Flex View / Floating View / Action Menu / Developer Console | `004` | Developer Console 제약 | Size option / full, floating |
| Source Section | Full-Flex View / Floating View / Action Menu / Developer Console | `005` | 지원 범위 / 롤아웃 조건 | 정책상 floating view의 Game 카테고리 한정 허용 |
| Source Section | Full-Flex View / Floating View / Action Menu / Developer Console | `006` | 현재 확인 포인트 | 현재 추적 기준 상태는 RELEASE이고, PILOT TEST는 보조 상태로만 유지 |
| Source Section | Full-Flex View / Floating View / Action Menu / Developer Console | `007` | 현재 기준으로 알아둬야 할 미확정 사항 | Release Checklist TBD |
| Source Section | Full-Flex View / Floating View / Action Menu / Developer Console | `008` | 적용 범위 / 비대상 | Game 카테고리 중심의 인증된 MINI App pilot test와 Full-Flex / floating 정책 정리 범위 |
| Source Section | Full-Flex View / Floating View / Action Menu / Developer Console | `009` | 문제점 | 서비스 유형과 무관한 일괄적 브라우저형 네이티브 헤더 사용 |
| Source Section | KPI / Category Session Analysis | `010` | 카테고리별 세션 baseline | Game은 campaign 제외 기준 1인당 세션 수 2.12, 30초 이상 세션 평균 20.1분 |

## 3. Detailed Specs

### Spec 001. 도입 방식과 릴리즈 플랜

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Full-Flex View / Floating View / Action Menu / Developer Console |
| 유저 액션 / 트리거 | 배포 시점, rollout 조건, 후속 운영 이력을 확인할 때 |
| 기본 동작 | 적용 방식 / MINI App 공통 헤더 구조 / 게임 중심 몰입형 Full-Flex 운영 |
| 정책 | 초기 적용 범위 / 전체 공통 UI / 선정된 상위 서비스 Pilot Test 후 점진 확장 / Launch 방식 / 기존 view type 유지 / 성공 시 floating view type 옵션 정식 운영 |
| 예외 / 에러 | 없음 |
| XLT / Message | 없음 |
| 비고 / History | target `26.8.0` |

#### Source Highlights

| 항목 | As-Is | To-Be |
| --- | --- | --- |
| 적용 방식 | MINI App 공통 헤더 구조 | 게임 중심 몰입형 Full-Flex 운영 |
| 초기 적용 범위 | 전체 공통 UI | 선정된 상위 서비스 Pilot Test 후 점진 확장 |
| Launch 방식 | 기존 view type 유지 | 성공 시 `floating` view type 옵션 정식 운영 |

#### 릴리즈 플랜

- `Step 1`: 선정된 게임 서비스 대상으로 Pilot Test
- `Step 2`: 테스트 성공 시 `floating` view type 공식 launch
- `Step 3`: 정책 변경에 맞춰 CP 전환 유도
- KPI 하락 또는 critical issue 발생 시 Pilot Test 중단 및 원인 분석/재배포 기준 운영

### Spec 002. Feasibility Check / 구현 정책

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Full-Flex View / Floating View / Action Menu / Developer Console |
| 유저 액션 / 트리거 | 해당 기능의 동작 규칙이나 운영 정책을 설계·검토할 때 |
| 기본 동작 | Native 개발 / 신규 view type처럼 보이지만 별도 개발 필요 가능성 검토 / 기존 Full-Flex MenuStyle 재사용, native 개발 없이 server-side control |
| 정책 | Action Menu / 기존 Full-Flex에서는 optional / pilot QA 기준 Action button visible 유지, MODULE_MODE OFF 기준 보강 / UTS Log / 신규 view type면 추가 로그 가능성 / … |
| 예외 / 에러 | Back 버튼의 native 구현 제외와 CP 측 LUI 대응 정리 |
| XLT / Message | 없음 |
| 비고 / History | target `26.8.0` |

#### Source Highlights

| 항목 | As-Is | To-Be |
| --- | --- | --- |
| Native 개발 | 신규 view type처럼 보이지만 별도 개발 필요 가능성 검토 | 기존 Full-Flex MenuStyle 재사용, native 개발 없이 server-side control |
| Action Menu | 기존 Full-Flex에서는 optional | pilot QA 기준 `Action button visible` 유지, `MODULE_MODE OFF` 기준 보강 |
| UTS Log | 신규 view type면 추가 로그 가능성 | 신규 view type 개발이 아니므로 변경 없음 |
| PIA / 데이터 사용 | 확인 필요 | Pilot Test UI 전환은 데이터 기반 전환이 아니므로 PIA 대상 아님 |

#### Feasibility Check Result

- `DarkTranslucent` menu style 기반 기존 Full-Flex View 활용
- latest available snapshot 기준 `Full-Flex View sub-option` 항목 추가
- `Action button visible` 유지 기준 `MODULE_MODE OFF` 운영 방향 정리
- native client 변경 없는 server response 기준 UI 구현 방향
- `Back` 버튼의 native 구현 제외와 CP 측 LUI 대응 정리
- Legacy MINI의 전용 server-side control 기반 view type 전환 지원 검토

### Spec 003. Floating View 사양 차이

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Full-Flex View / Floating View / Action Menu / Developer Console |
| 유저 액션 / 트리거 | 해당 기능의 동작 규칙이나 운영 정책을 설계·검토할 때 |
| 기본 동작 | Menu Style / LightIcon, DarkIcon / DarkTranslucent |
| 정책 | Action Menu / Optional / Mandatory / Cancel / Mandatory / Mandatory |
| 예외 / 에러 | 없음 |
| XLT / Message | 없음 |
| 비고 / History | target `26.8.0` |

#### Source Highlights

| 항목 | 기존 Full-Flex View | Floating View 방향 |
| --- | --- | --- |
| Menu Style | `LightIcon`, `DarkIcon` | `DarkTranslucent` |
| Action Menu | Optional | Mandatory |
| Cancel | Mandatory | Mandatory |
| Back | Optional | 초기엔 mandatory 검토, 이후 `Spec Out` |
| Header Background Color | Optional | `N/A` |

#### 주요 UI 규칙

- `Action Menu`의 page depth 무관 상시 표시
- `Action Menu` 선택 시 기존 Full View와 동일한 Action Sheet 사양 사용
- `Cancel` 상시 표시와 선택 시 앱 종료 정책
- `Back`의 초기 필수화 검토 후 `2026-04-08` 기준 spec out 전환
- Family Service 대비 낮은 레이아웃 유연성에 따른 `Action Menu`의 확장·탐색 핵심 entry 역할

### Spec 004. Developer Console 제약

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Full-Flex View / Floating View / Action Menu / Developer Console |
| 유저 액션 / 트리거 | Game MINI App Full-Flex View pilot rollout 범위 기능을 정리하거나 확인할 때 |
| 기본 동작 | Size option / full, floating |
| 정책 | Game category / floating 선택 가능 / Non-Game category / floating 선택 불가 |
| 예외 / 에러 | Non-Game category / floating 선택 불가 |
| XLT / Message | 없음 |
| 비고 / History | target `26.8.0` |

#### Source Highlights

| 항목 | 규칙 |
| --- | --- |
| Size option | `full`, `floating` |
| Game category | `floating` 선택 가능 |
| Non-Game category | `floating` 선택 불가 |
| Review validation | Game 외 카테고리에서 `floating` 선택 시 reject |

#### 운영 메모

- Developer Console 측 구현 주체 `CBD`, 확정 상태 `TBD`
- metadata enrichment 연동 기반 category 값 검증 연결 방향 제안 상태

### Spec 005. 지원 범위 / 롤아웃 조건

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Full-Flex View / Floating View / Action Menu / Developer Console |
| 유저 액션 / 트리거 | 배포 시점, rollout 조건, 후속 운영 이력을 확인할 때 |
| 기본 동작 | 정책상 floating view의 Game 카테고리 한정 허용 |
| 정책 | 초기 pilot의 선정된 상위 Game 서비스 한정 적용 / Pilot Test 관련 메모상 TH는 참여 의사가 없는 것으로 기재 상태 |
| 예외 / 에러 | JP, TW, TH와 device/mode별 matrix 존재, 실제 support 칸 공란으로 인한 세부 지원 범위 미확정 상태 |
| XLT / Message | 없음 |
| 비고 / History | target `26.8.0` |

#### Source Highlights

- 정책상 `floating` view의 `Game` 카테고리 한정 허용
- 초기 pilot의 `선정된 상위 Game 서비스` 한정 적용
- Pilot Test 관련 메모상 `TH`는 참여 의사가 없는 것으로 기재 상태
- `TW` pilot target은 Gamesofa, Xforce, Funplay가 명시 상태
- `JP`, `TW`, `TH`와 device/mode별 matrix 존재, 실제 support 칸 공란으로 인한 세부 지원 범위 미확정 상태
- LIFF type 관점의 Verified MINI App, Legacy MINI, Family Service 검토와 실제 초기 목표의 Game 중심 정렬

### Spec 006. 현재 확인 포인트

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Full-Flex View / Floating View / Action Menu / Developer Console |
| 유저 액션 / 트리거 | Game MINI App Full-Flex View pilot rollout 범위 기능을 정리하거나 확인할 때 |
| 기본 동작 | 현재 추적 기준 상태는 RELEASE이고, PILOT TEST는 보조 상태로만 유지 |
| 정책 | JP pilot target은 아직 TBD고, TW 대상 서비스만 명시 상태 / Release Checklist, Data Analysis, Pilot Test Result Report 모두 TBD |
| 예외 / 에러 | JP pilot target은 아직 TBD고, TW 대상 서비스만 명시 상태 |
| XLT / Message | 없음 |
| 비고 / History | target `26.8.0` |

#### Source Highlights

- 현재 추적 기준 상태는 `RELEASE`이고, `PILOT TEST`는 보조 상태로만 유지
- `JP` pilot target은 아직 `TBD`고, `TW` 대상 서비스만 명시 상태
- `Release Checklist`, `Data Analysis`, `Pilot Test Result Report` 모두 `TBD`
- KPI 측면에서 `Churn`과 기존 planning wiki의 `Exit Rate` 정의 정합성 확인이 필요
- `Session Time Per User`와 `sessions/user` 단위 해석 분리 필요 메모
- `Back` 버튼의 초기 mandatory 검토 후 spec out 전환, 이후 category 확장 시 재논의 가능성
- release 이후에는 `Pilot Test` 운영 영향과 결과 확인이 남아 있는 상태
- scope 표의 region/device/mode별 support 칸 다수 공란, 완전한 지원 범위 확정 문서로 보기 어려운 상태

### Spec 007. 현재 기준으로 알아둬야 할 미확정 사항

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Full-Flex View / Floating View / Action Menu / Developer Console |
| 유저 액션 / 트리거 | Game MINI App Full-Flex View pilot rollout 범위 기능을 정리하거나 확인할 때 |
| 기본 동작 | Release Checklist TBD |
| 정책 | JP Pilot Test 대상 서비스 TBD / Data Analysis, Pilot Test Result Report TBD |
| 예외 / 에러 | Release Checklist TBD |
| XLT / Message | 없음 |
| 비고 / History | target `26.8.0` |

#### Source Highlights

- `Release Checklist` `TBD`
- `JP` Pilot Test 대상 서비스 `TBD`
- `Data Analysis`, `Pilot Test Result Report` `TBD`
- region/device/mode support matrix 구체 값 공란
- `Developer Console`의 size option / validation 구현 `CBD` 주도 `TBD` 상태
- Game 외 카테고리 확장 시 `Back` 버튼과 view type 정책 재정의 가능성

### Spec 008. 적용 범위 / 비대상

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Full-Flex View / Floating View / Action Menu / Developer Console |
| 유저 액션 / 트리거 | Game MINI App Full-Flex View pilot rollout 범위 기능을 정리하거나 확인할 때 |
| 기본 동작 | Game 카테고리 중심의 인증된 MINI App pilot test와 Full-Flex / floating 정책 정리 범위 |
| 정책 | TW pilot test 대상과 JP / TW / TH 지원 가능성 검토 범위 / 비게임 카테고리 전면 확대와 전 서비스 즉시 launch는 직접 구현 밖 단계적 검토 범위 |
| 예외 / 에러 | 지원 matrix 공란은 남아 있으나 개인 관리 기준 타겟 버전은 26.8.0으로 고정한 상태 |
| XLT / Message | 없음 |
| 비고 / History | target `26.8.0` |

#### Source Highlights

- `Game` 카테고리 중심의 인증된 MINI App pilot test와 `Full-Flex / floating` 정책 정리 범위
- `TW` pilot test 대상과 `JP / TW / TH` 지원 가능성 검토 범위
- 비게임 카테고리 전면 확대와 전 서비스 즉시 launch는 직접 구현 밖 단계적 검토 범위
- 지원 matrix 공란은 남아 있으나 개인 관리 기준 타겟 버전은 `26.8.0`으로 고정한 상태

### Spec 009. 문제점

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Full-Flex View / Floating View / Action Menu / Developer Console |
| 유저 액션 / 트리거 | 기존 동작의 pain point나 제약을 검토할 때 |
| 기본 동작 | 서비스 유형과 무관한 일괄적 브라우저형 네이티브 헤더 사용 |
| 정책 | 그 결과 게임 콘텐츠가 차지할 수 있는 시각적 영역이 축소 / 콘텐츠보다 헤더가 우선 보여 몰입형 경험을 제공하기 어려움 |
| 예외 / 에러 | 배경의 고정 헤더 뒤 잔존 구조에 따른 콘텐츠 확장감 제한 가능성 |
| XLT / Message | 없음 |
| 비고 / History | target `26.8.0` |

#### Source Highlights

### 1. 게임 콘텐츠에 최적화되지 않은 공통 헤더 구조

- 서비스 유형과 무관한 일괄적 브라우저형 네이티브 헤더 사용
- 그 결과 게임 콘텐츠가 차지할 수 있는 시각적 영역이 축소
- 콘텐츠보다 헤더가 우선 보여 몰입형 경험을 제공하기 어려움

### 2. 몰입 저하가 성과 지표 약화로 이어질 가능성

- 유저 집중도 저하에 따른 평균 세션 길이 단축 가능성
- 재방문율과 리텐션이 저하 가능성
- 게임 콘텐츠 특성 대응 UI 최적화 부족과 engagement 개선 여지

### 3. 현재 Full-Flex를 그대로 적용하기 어려운 구조

- 기존 Full-Flex View의 게임용 `Action Menu` 중심 탐색 구조 보장 부재
- 배경의 고정 헤더 뒤 잔존 구조에 따른 콘텐츠 확장감 제한 가능성
- 카테고리 확장 시 `Back` 버튼 정책과 개발 주체 재정리 이슈

### Spec 010. 카테고리별 세션 baseline

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | KPI baseline / Game category / Full-Flex pilot rationale |
| 유저 액션 / 트리거 | Full-Flex View pilot의 대상 카테고리와 몰입형 UI 필요성을 검토할 때 |
| 기본 동작 | `Game` 카테고리는 campaign 유입 제외 기준 평균 세션 시간 `11.2분`, 세션 수 `1,411,534`, UU `664,618`, 1인당 세션 수 `2.12`로 해석 |
| 정책 | `Game > 30s` 기준은 평균 세션 시간 `20.1분`, 세션 수 `518,546`, UU `226,717`, 1인당 세션 수 `2.29`로 초기 이탈을 제외한 몰입 이용 참고값으로 사용 |
| 예외 / 에러 | `Mobile Order`의 점내주문은 식사 중 메뉴 확인과 추가 주문 맥락이 반영되므로 Game과 동일한 목적형 사용으로 직접 비교하지 않음 |
| XLT / Message | 없음 |
| 비고 / History | `20260521 - Session time analysis by app category` (`pageId=4185832289`, `v88`) 기준, JP `1/1~4/8` daily average |

#### Source Highlights

| 카테고리 | 평균 세션 시간 | 세션 수 | UU | 1인당 세션 수 |
| --- | --- | --- | --- | --- |
| `Game` (campaign 제외) | `11.2분` | `1,411,534` | `664,618` | `2.12` |
| `Game > 30s` | `20.1분` | `518,546` | `226,717` | `2.29` |
| `My Card` | `3.74분` | `460,830` | `389,042` | `1.18` |
| `Waiting` | `7.79분` | `87,258` | `70,411` | `1.24` |
| `Mobile Order (All)` | `13.92분` | `158,829` | `128,868` | `1.23` |
| `Take-out` | `5.86분` | `83,286` | `73,957` | `1.13` |
| `점내주문` | `23.00분` | `50,583` | `37,593` | `1.35` |
| `Hair Salon` | `4.84분` | `14,700` | `11,748` | `1.25` |

#### Interpretation

- `Game`은 모든 카테고리 중 절대 최장 체류는 아니지만, `My Card`, `Hair Salon`, `Waiting`보다 체류가 길고 `1인당 세션 수`는 가장 높음
- `Game`의 `30초 이상` 세션은 평균 `20.1분`, 중앙값 `13.0분`으로, 초기 이탈을 제외하면 실제 몰입 이용도는 더 높게 보임
- 따라서 FFV pilot 근거는 `모든 카테고리 중 최장 체류`가 아니라, `짧게 여러 번 재진입하는 게임 이용 패턴`과 `몰입형 UI 필요성`으로 해석

## 4. Related Notes

- category hub: [README.md](README.md)
- source project: [full-flex-view-mini-app.md](/Users/user/mini-pm-docs/팀공통/projects/done/full-flex-view-mini-app.md)
- related core spec: -
- primary wiki: `https://wiki.workers-hub.com/display/CommunicationCompany/LINE+MINI+PF+-+Full-Flex+View+in+MINI+App`
- release analysis: -
- release summary: -
- jira: -
---

## 日本語訳

> 多国籍チームで参照しやすいように追加した日本語訳です。仕様判断では、上部の原文と最新の担当チーム確認を優先してください。

#Full-Flex View (Pilot)

## 0. Quick Reference

|アイテム|コンテンツ|
| --- | --- |
| Source Project File | [full-flex-view-mini-app.md](/Users/user/mini-pm-docs/팀공통/projects/done/full-flex-view-mini-app.md)|
| Category Hub | [README.md]（README.md）|
|カテゴリ| `mini-app-browser` |
| Related Core Spec | - |
|ターゲット/リリース| `26.8.0` |
| Date Range | 「2026-05-25〜2026-07-07」
| Primary Link | `https://wiki.workers-hub.com/display/CommunicationCompany/LINE+MINI+PF+-+Full-Flex+View+in+MINI+App` |
| Release Analysis | - |
| Expected Impact | Game MINI App DAU 1M追加獲得|
|キーワード`full-flex view`、`floating view`、`pilot test`、`game mini app`、`game session analysis`、`category session`、`DarkTranslucent`、`MODULE_MODE OFF`、`session time` |

## 1. Scenario Scope

|アイテム|コンテンツ|
| --- | --- |
|シナリオ/機能| Game MINI App Full-Flex View pilot rollout |マウサー
|目的| Pilot Testと正式なランチ判断の前に必要な仕様、リスク、KPIベースラインを保管するための基準文書
|関連ページ/ Surface | Full-Flex View / Floating View / Action Menu / Developer Console |
|関連範囲| Gameカテゴリを中心とした認証済みMINI App pilot testとFull-Flex / floatingポリシークリーンアップ範囲/ TW pilot testターゲットとJP / TW / THサポート可能性レビュー範囲
|状態`RELEASE`/target `26.8.0`/done backfill note |

## 2. Spec Index| Path | Page / Surface | Spec No |アイテム|備考
| --- | --- | --- | --- | --- |
|ソースセクション| Full-Flex View / Floating View / Action Menu / Developer Console | `001` |導入方式とリリースプラン|適用方法 / MINI App共通ヘッダ構造 / ゲーム中心の没入型Full-Flex運営
|ソースセクション| Full-Flex View / Floating View / Action Menu / Developer Console | `002` | Feasibility Check /実装ポリシー|ネイティブ開発/新規ビュータイプのように見えますが、別途開発必要性の見直し/既存のFull-Flex MenuStyl… |
|ソースセクション| Full-Flex View / Floating View / Action Menu / Developer Console | `003` |フローティングビュー仕様の違いMenu Style / LightIcon、DarkIcon / DarkTranslucent |マウサー
|ソースセクション| Full-Flex View / Floating View / Action Menu / Developer Console | `004` |開発者コンソールの制約サイズオプション/フル、フローティング|
|ソースセクション| Full-Flex View / Floating View / Action Menu / Developer Console | `005` |サポート範囲/ロールアウト条件|ポリシー上、floating viewのGameカテゴリ限定許可|
|ソースセクション| Full-Flex View / Floating View / Action Menu / Developer Console | `006` |現在の確認ポイント現在のトレース基準状態はRELEASEであり、PILOT TESTは補助状態にのみ保持されます。
|ソースセクション| Full-Flex View / Floating View / Action Menu / Developer Console | `007` |現在の基準として知っておくべき未確定事項Release Checklist TBD |
|ソースセクション| Full-Flex View / Floating View / Action Menu / Developer Console | `008` |適用範囲/非対象| Gameカテゴリ中心の認証済みMINI App pilot testとFull-Flex / floatingポリシーの整理範囲
|ソースセクション| Full-Flex View / Floating View / Action Menu / Developer Console | `009` |問題サービスタイプとは無関係の一括ブラウザ型ネイティブヘッダーの使用
|ソースセクション| KPI /カテゴリセッション分析| `010` |カテゴリ別セッションベースライン| Gameはcampaign除外基準で1人あたりのセッション数2.12、30秒以上のセッション平均20.1分

## 3. Detailed Specs

### Spec 001. 導入方式とリリースプラン|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | Full-Flex View / Floating View / Action Menu / Developer Console |
|ユーザーアクション/トリガー配布時点、ロールアウト条件、その後の運用履歴を確認するとき
|基本動作適用方法 / MINI App共通ヘッダ構造 / ゲーム中心の没入型Full-Flex運営
|ポリシー|初期カバレッジ/フル共通UI/選択された親サービスPilot Test後の段階的な拡張/Launchスキーム/既存のビュータイプの維持/成功時にfloating view typeオプション
|例外/エラー|なし
| XLT /メッセージ|なし
|備考/歴史target `26.8.0` |

#### Source Highlights

|アイテム| As-Is | To-Be |
| --- | --- | --- |
|適用方法MINI App共通ヘッダ構造ゲーム中心の没入型Full-Flexオペレーション
|初期適用範囲完全な共通UI |選択された親サービスPilot Testの後に徐々に拡張
| Launch方式|既存のビュータイプを維持|成功した場合のfloating view typeオプションの正式な操作

#### リリースプラン

- 「Step 1」：選ばれたゲームサービスの対象としてPilot Test
- `Step 2`: テスト成功時 `floating` view type 公式launch
- 「Step 3」：ポリシー変更に合わせてCP移行を誘導
- KPIの低下または重要な問題が発生した場合のPilot Testの中断と原因分析/再配布基準の運用

### Spec 002. Feasibility Check/実装ポリシー

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | Full-Flex View / Floating View / Action Menu / Developer Console |
|ユーザーアクション/トリガー該当機能の動作規則や運営方針を設計・検討するとき
|基本動作ネイティブ開発/新規ビュータイプのように見えますが、別途開発が必要である可能性を検討/既存のFull-Flex MenuStyleを再利用、ネイティブ開発なしでserver-side control
|ポリシー| Action Menu / 既存 Full-Flex では optional / pilot QA 基準 Action button visible 維持、MODULE_MODE OFF 基準補強 / UTS Log / 新規 view type 面追加ログ可能性 / … |
|例外/エラー| Backボタンのネイティブ実装除外とCP側LUI対応クリーンアップ
| XLT /メッセージ|なし
|備考/歴史target `26.8.0` |

#### Source Highlights|アイテム| As-Is | To-Be |
| --- | --- | --- |
|ネイティブ開発|新しいビュータイプのように見えますが、別途開発が必要になる可能性を確認してください。既存のFull-Flex MenuStyleの再利用、ネイティブ開発なしのサーバーサイドコントロール
|アクションメニュー|既存のFull-Flexではoptional | pilot QA基準 `Action button visible` 維持、 `MODULE_MODE OFF` 基準補強
| UTSログ|新規ビュータイプの場合、追加ログの可能性新規ビュータイプの開発ではないため変更なし|
| PIA /データ使用|確認が必要Pilot Test UIコンバージョンはデータ駆動型コンバージョンではないため、PIAターゲットではありません。

#### Feasibility Check Result

- `DarkTranslucent` menu styleベースの既存のFull-Flex Viewを活用
- latest available snapshot ベース `Full-Flex View sub-option` エントリを追加
- `Action button visible` 維持基準 `MODULE_MODE OFF` 操作方向の整理
- native client 変更のない server response 基準 UI 実装方向
- `Back`ボタンのネイティブ実装除外とCP側LUI対応整理
- Legacy MINIの専用server-side controlベースのビュータイプ遷移サポートのレビュー

### Spec 003. Floating View 仕様の違い

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | Full-Flex View / Floating View / Action Menu / Developer Console |
|ユーザーアクション/トリガー該当機能の動作規則や運営方針を設計・検討するとき
|基本動作Menu Style / LightIcon、DarkIcon / DarkTranslucent |マウサー
|ポリシー| Action Menu / Optional / Mandatory / Cancel / Mandatory / Mandatory |
|例外/エラー|なし
| XLT /メッセージ|なし
|備考/歴史target `26.8.0` |

#### Source Highlights

|アイテム|既存のFull-Flex View |フローティングビューの方向|
| --- | --- | --- |
|メニュースタイル| 「LightIcon」、「DarkIcon」| `DarkTranslucent` |
|アクションメニュー|オプション| Mandatory |
| Cancel | Mandatory | Mandatory |
| Back |オプション|最初は mandatory レビュー、以後 `Spec Out` |
| Header Background Color |オプション| 「N / A」|

####主なUIルール

- 「Action Menu」のpage depth無関係常時表示
- 「Action Menu」を選択するときに既存のFull Viewと同じAction Sheet仕様を使用する
- 「キャンセル」の常時表示と選択時のアプリ終了ポリシー
- `Back`の初期必須化レビュー後`2026-04-08`基準spec out切替
- ファミリーサービスに比べて低いレイアウト柔軟性に応じた「Action Menu」の拡張・探索コアエントリー役割### Spec 004. Developer Consoleの制約

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | Full-Flex View / Floating View / Action Menu / Developer Console |
|ユーザーアクション/トリガーGame MINI App Full-Flex View pilot rolloutスコープ機能を整理または確認するとき|
|基本動作サイズオプション/フル、フローティング|
|ポリシー| Game category / floating 選択可能 / Non-Game category / floating 選択不可
|例外/エラー| Non-Game category / floating 選択不可 | REVOLVE
| XLT /メッセージ|なし
|備考/歴史target `26.8.0` |

#### Source Highlights

|アイテム|ルール|
| --- | --- |
|サイズオプション| `full`、`floating` |
|ゲームカテゴリ| `floating`選択可能|
|ノンゲームカテゴリ| `floating`選択不可|
| Review validation | Game以外のカテゴリで `floating`を選択した場合

####操作ノート

- Developer Console側実装主体 `CBD`、確定状態 `TBD`
- metadata enrichment 連動ベースのカテゴリ値検証接続方向提案状態

### Spec 005. サポート範囲/ロールアウト条件

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | Full-Flex View / Floating View / Action Menu / Developer Console |
|ユーザーアクション/トリガー配布時点、ロールアウト条件、その後の運用履歴を確認するとき
|基本動作ポリシー上、floating viewのGameカテゴリ限定許可|
|ポリシー|初期 pilot の選定された親 Game サービス限定適用 / Pilot Test 関連メモ賞 TH は参加意思がないと記載状態
|例外/エラー| JP、TW、TH、およびデバイス/モード別のマトリックスの存在、実際のサポートのスペース空白による詳細なサポート範囲未確認ステータス
| XLT /メッセージ|なし
|備考/歴史target `26.8.0` |

#### Source Highlights

- ポリシー上、`floating` viewの`Game`カテゴリ限定を許可
- 初期 pilotの「選定された上位ゲームサービス」限定適用
- Pilot Test関連のメモ賞「TH」は参加意思がないものと記載状態
- `TW` pilot targetはGamesofa、Xforce、Funplayが明示状態
- `JP`、`TW`、`TH`とdevice/mode別のマトリックス存在
- LIFFタイプの視点でのVerified MINIアプリ、レガシーMINI、ファミリーサービスのレビューと実際の初期目標のゲーム中心のソート

### Spec 006. 現在の確認ポイント|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | Full-Flex View / Floating View / Action Menu / Developer Console |
|ユーザーアクション/トリガーGame MINI App Full-Flex View pilot rolloutスコープ機能を整理または確認するとき|
|基本動作現在のトレース基準状態はRELEASEであり、PILOT TESTは補助状態にのみ保持されます。
|ポリシー| JP pilot target はまだ TBD で、TW 対象サービスのみ明示状態 / Release Checklist, Data Analysis, Pilot Test Result Report
|例外/エラー| JP pilot targetはまだTBDであり、TW対象サービスのみを明示しています。
| XLT /メッセージ|なし
|備考/歴史target `26.8.0` |

#### Source Highlights

- 現在のトレース基準状態は `RELEASE` であり、 `PILOT TEST` は補助状態にだけ維持
- `JP` pilot targetはまだ`TBD`で、`TW`ターゲットサービスのみ明示状態
- `Release Checklist`, `Data Analysis`, `Pilot Test Result Report` すべて `TBD`
- KPIの観点から`Churn`と既存のplanning wikiの`Exit Rate`定義の整合性チェックが必要
- `Session Time Per User`と`sessions / user`ユニット解析の分離が必要なメモ
- `Back`ボタンの初期mandatoryレビュー後spec out切替、以降category拡張時再議論の可能性
- release以降は `Pilot Test` 運用影響と結果確認が残っている状態
- scope 表の region/device/mode 別 support カンヌ多数空欄、完全なサポート範囲確定文書で見にくい状態

### Spec 007. 現在の基準として知っておくべき未確定事項

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | Full-Flex View / Floating View / Action Menu / Developer Console |
|ユーザーアクション/トリガーGame MINI App Full-Flex View pilot rolloutスコープ機能を整理または確認するとき|
|基本動作Release Checklist TBD |
|ポリシー| JP Pilot Test 対象サービス TBD/Data Analysis, Pilot Test Result Report TBD | REVOLVE
|例外/エラー| Release Checklist TBD |
| XLT /メッセージ|なし
|備考/歴史target `26.8.0` |

#### Source Highlights

- `Release Checklist` `TBD`
- `JP` Pilot Test対象サービス `TBD`
- `Data Analysis`、`Pilot Test Result Report` `TBD`
- region/device/mode support matrix 球体値空白
- `Developer Console`のsize option / validation実装 `CBD`主導 `TBD`ステータス
- Game以外のカテゴリ拡張時の「Back」ボタンとview typeポリシーの再定義の可能性

### Spec 008. 適用範囲/非対象|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | Full-Flex View / Floating View / Action Menu / Developer Console |
|ユーザーアクション/トリガーGame MINI App Full-Flex View pilot rolloutスコープ機能を整理または確認するとき|
|基本動作Gameカテゴリ中心の認証済みMINI App pilot testとFull-Flex / floatingポリシーの整理範囲
|ポリシー| TW pilot test ターゲットと JP/TW/TH
|例外/エラー|サポートマトリックスブランクは残りますが、個人管理ベースのターゲットバージョンは26.8.0に固定されています。
| XLT /メッセージ|なし
|備考/歴史target `26.8.0` |

#### Source Highlights

- 「Game」カテゴリ中心の認証されたMINI App pilot testと「Full-Flex / floating」ポリシーの整理範囲
- `TW` pilot testターゲットと`JP/TW/TH`サポート可能性レビュー範囲
- 非ゲームカテゴリの前面拡大と全サービス即時のランチは、直接実装外の段階的なレビュー範囲
- サポートmatrix空欄は残るが、個人管理基準ターゲットバージョンは「26.8.0」に固定した状態

### Spec 009. 問題

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | Full-Flex View / Floating View / Action Menu / Developer Console |
|ユーザーアクション/トリガー既存の動作のペインポイントまたは制約を確認するとき
|基本動作サービスタイプとは無関係の一括ブラウザ型ネイティブヘッダーの使用
|ポリシー|その結果、ゲームコンテンツが占めることができる視覚領域が縮小/コンテンツよりもヘッダーが優先して見える没入型体験を提供することが難しい。
|例外/エラー|背景の固定ヘッダの後の残存構造によるコンテンツ拡張の制限の可能性
| XLT /メッセージ|なし
|備考/歴史target `26.8.0` |

#### Source Highlights

### 1. ゲームコンテンツに最適化されていない共通ヘッダ構造

- サービスタイプとは無関係の一括ブラウザ型ネイティブヘッダーの使用
- その結果、ゲームコンテンツが占めることができる視覚領域が縮小
- コンテンツよりもヘッダーがまず見える没入型体験を提供するのが難しい

### 2. 没入の低下がパフォーマンス指標の低下につながる可能性

- ユーザー集中度の低下による平均セッション長短縮の可能性
- 再訪問率とリテンションが低下する可能性
- ゲームコンテンツ特性対応UI最適化不足とengagegement改善余地

### 3. 現在のFull-Flexをそのまま適用しにくい構造

- 既存のFull-Flex Viewのゲーム用「Action Menu」中心ナビゲーション構造保証部材
- 背景の固定ヘッダの後の残存構造によるコンテンツ拡張の制限の可能性
- カテゴリ拡張時の「バック」ボタンポリシーと開発主体の再整理問題

### Spec 010. カテゴリ別セッション baseline|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | KPI baseline / Game category / Full-Flex pilot rationale | REVOLVE
|ユーザーアクション/トリガーFull-Flex View pilotのターゲットカテゴリと没入型UIの必要性を確認するとき
|基本動作「Game」カテゴリは、campaign流入除外基準平均セッション時間「11.2分」、セッション数「1,411,534」、UU「664,618」、1人当たりのセッション数「2.12」と解釈されます。
|ポリシー| 「Game> 30s」基準は、平均セッション時間「20.1分」、セッション数「518,546」、UU「226,717」、1人当たりセッション数「2.29」で初期離脱を除く没入利用参考値として使用
|例外/エラー| 「Mobile Order」の店内注文は、食事中のメニューの確認と追加注文の文脈が反映されるため、Gameと同じ目的の使用で直接比較しません。
| XLT /メッセージ|なし
|備考/歴史「20260521 - Session time analysis by app category」（「pageId = 4185832289」、「v88」）ベース、JP

#### Source Highlights

|カテゴリー平均セッション時間セッション数UU |一人当たりのセッション数
| --- | --- | --- | --- | --- |
| `Game`（campaignを除く）| 「11.2分」| 「1,411,534」| 「664,618」| `2.12` |
| 「ゲーム> 30秒」| 「20.1分」| 「518,546」| 「226,717」| `2.29` |
| 「My Card」| 「3.74分」| 「460,830」| 「389,042」| 「1.18」|
| 「Waiting」| 「7.79分」| `87,258` | 「70,411」| 「1.24」|
| 「Mobile Order（All）」| 「13.92分」| 「158,829」| 「128,868」| `1.23` |
| 「Take-out」| 「5.86分」| `83,286` | 「73,957」| 「1.13」|
| 「店内注文」| 「23.00分」| 「50,583」| 「37,593」| `1.35` |
| 「Hair Salon」 「4.84分」| 「14,700」| 「11,748」| 「1.25」|

#### Interpretation

- 「Game」はすべてのカテゴリーの中で絶対最長滞在ではないが、「My Card」、「Hair Salon」、「Waiting」よりも滞在が長く、「1人当たりのセッション数」は最も高い
- 「Game」の「30秒以上」セッションは平均「20.1分」、中央値「13.0分」で、初期離脱を除けば実際の没入利用度はより高く見える
- したがって、FFV pilotの根拠は「すべてのカテゴリの中で最長滞在」ではなく、「短く数回再進入するゲーム利用パターン」と「没入型UIの必要性」と解釈

## 4. Related Notes- カテゴリハブ: [README.md](README.md)
- ソース プロジェクト: [full-flex-view-mini-app.md](/Users/user/mini-pm-docs/팀공통/projects/done/full-flex-view-mini-app.md)
- 関連するコア仕様: -
- プライマリ Wiki: `https://wiki.workers-hub.com/display/CommunicationCompany/LINE+MINI+PF+-+Full-Flex+View+in+MINI+App`
- リリース分析: -
- リリース概要: -
- ジラ: -
