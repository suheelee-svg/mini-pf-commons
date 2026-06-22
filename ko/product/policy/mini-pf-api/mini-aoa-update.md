---
title: "MINI AOA Update"
owner: Jean.sjkim
last_updated: 2026-06-17
name: "MINI AOA Update"
status: "release"
category: "mini-pf-api"
wikiurl: "https://wiki.workers-hub.com/pages/viewpage.action?spaceKey=CommunicationCompany&title=MINI+AOA+Landing+URL"
---

# MINI AOA Update

## 0. Quick Reference

| 항목 | 내용 |
| --- | --- |
| Source Project File | [mini-aoa-update.md](/Users/user/mini-pm-docs/팀공통/projects/done/mini-aoa-update.md) |
| Category Hub | [README.md](README.md) |
| Category | `mini-pf-api` |
| Related Core Spec | [01-phase1-module-baseline.md](01-phase1-module-baseline.md) |
| Target / Release | `26.7.0` |
| Date Range | `2026-05-06 ~ 2026-05-13` |
| Primary Link | `https://wiki.workers-hub.com/pages/viewpage.action?spaceKey=CommunicationCompany&title=MINI+AOA+Landing+URL` |
| Release Analysis | - |
| Expected Impact | AOA를 통한 MINI Tab 진입 +11K, CTR 10% 달성 |
| Keywords | `AOA`, `landing URL`, `MINI Tab`, `version split` |

## 1. Scenario Scope

| 항목 | 내용 |
| --- | --- |
| 시나리오 / 기능 | AOA landing update for MINI Tab inflow |
| 목적 | AOA 알림을 통한 MINI Tab 진입 유도 및 CTR 개선 |
| 관련 페이지 / Surface | AOA Rich Menu / MINI Tab / Wallet |
| 관련 범위 | - |
| 상태 | `RELEASE` / target `26.7.0` / done backfill note |

## 2. Spec Index

| Path | Page / Surface | Spec No | 항목 | 비고 |
| --- | --- | --- | --- | --- |
| Source Section | AOA Rich Menu / MINI Tab / Wallet | `001` | Expected Impact | AOA를 통한 MINI Tab 진입 유저 +11K |
| Source Section | AOA Rich Menu / MINI Tab / Wallet | `002` | Update Log | 2026-05-08 QA 완료 및 AOA 설정 완료 |
| Source Section | AOA Rich Menu / MINI Tab / Wallet | `003` | 목적 | AOA 알림을 통한 MINI Tab 진입 유도 및 CTR 개선 |
| Source Section | AOA Rich Menu / MINI Tab / Wallet | `004` | AOA Rich Menu Button A(1번) 버전별 랜딩 이슈 정리 | AOA Rich Menu는 버튼이 3개(A/B/C)이며, 본 건은 Button A(1번) 대상입니다. |

## 3. Detailed Specs

### Spec 001. Expected Impact

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | AOA Rich Menu / MINI Tab / Wallet |
| 유저 액션 / 트리거 | release 후 성과와 영향도를 확인할 때 |
| 기본 동작 | AOA를 통한 MINI Tab 진입 유저 +11K |
| 정책 | CTR 10% 달성 |
| 예외 / 에러 | 없음 |
| XLT / Message | 없음 |
| 비고 / History | target `26.7.0` |

#### Source Highlights

- AOA를 통한 MINI Tab 진입 유저 **+11K**
- CTR 10% 달성

---

### Spec 002. Update Log

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | AOA Rich Menu / MINI Tab / Wallet |
| 유저 액션 / 트리거 | 배포 시점, rollout 조건, 후속 운영 이력을 확인할 때 |
| 기본 동작 | 2026-05-08 QA 완료 및 AOA 설정 완료 |
| 정책 | - Wallet QA 검증 완료 (Step 1 완료) / - AOA 측에서 이미지 사이즈(2500px × 843px) 조정 후 OA Manager 입稿 완료 |
| 예외 / 에러 | 없음 |
| XLT / Message | 없음 |
| 비고 / History | target `26.7.0` |

#### Source Highlights

- **2026-05-08** QA 완료 및 AOA 설정 완료
  - Wallet QA 검증 완료 (Step 1 완료)
  - AOA 측에서 이미지 사이즈(2500px × 843px) 조정 후 OA Manager 입稿 완료
  - **2026-05-13 10:00**에 새로운 Rich Menu 디자인 및 랜딩 URL로 업데이트 예정 ([Slack](https://group-workers-hub.slack.com/archives/C08P8RNNJLE/p1778464686399939?thread_ts=1773806166.090629&cid=C08P8RNNJLE))

_마지막 확인: 2026-05-11_

### Spec 003. 목적

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | AOA Rich Menu / MINI Tab / Wallet |
| 유저 액션 / 트리거 | AOA landing update for MINI Tab inflow 범위 기능을 정리하거나 확인할 때 |
| 기본 동작 | AOA 알림을 통한 MINI Tab 진입 유도 및 CTR 개선 |
| 정책 | source section 참조 |
| 예외 / 에러 | 없음 |
| XLT / Message | 없음 |
| 비고 / History | target `26.7.0` |

#### Source Highlights

AOA 알림을 통한 MINI Tab 진입 유도 및 CTR 개선

### Spec 004. AOA Rich Menu Button A(1번) 버전별 랜딩 이슈 정리

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | AOA Rich Menu / MINI Tab / Wallet |
| 유저 액션 / 트리거 | AOA landing update for MINI Tab inflow 범위 기능을 정리하거나 확인할 때 |
| 기본 동작 | AOA Rich Menu는 버튼이 3개(A/B/C)이며, 본 건은 Button A(1번) 대상입니다. |
| 정책 | 이슈는 LINE 버전에 따라 Button A 클릭 시 랜딩 결과가 달라지는 점입니다. / LINE < 26.2.0 |
| 예외 / 에러 | - スクリーン: 에러 메시지 노출 (MINI 탭 정상 진입 불가) |
| XLT / Message | 없음 |
| 비고 / History | target `26.7.0` |

#### Source Highlights

### 1) 배경
- AOA Rich Menu는 버튼이 3개(A/B/C)이며, 본 건은 **Button A(1번)** 대상입니다.
- 이슈는 LINE 버전에 따라 Button A 클릭 시 랜딩 결과가 달라지는 점입니다.

### 2) 버전별 동작
- **LINE < 26.2.0**
  - ユーザータブ: `Wallet` 탭
  - スクリーン: 에러 메시지 노출 (MINI 탭 정상 진입 불가)
- **LINE >= 26.2.0**
  - ユーザータブ: `MINI` 탭
  - スクリーン: MINI 탭 정상 노출

### 3) 데이터 근거
- 기준일: **2026-05-07 시점**
- JP 내 `<=26.2.0` 비중: **약 11%** (정확치 약 11.18%)
- A 버튼 클릭 데이터 기간: **2026-02-04 ~ 2026-04-01 (57일)**
  - A 클릭 총합: `349,297` → 일평균 약 `6,128`
  - A 유니크 클릭 총합: `287,283` → 일평균 약 `5,040`

### 4) 영향 추정 (Button A 기준)
- 클릭 기준 추정 영향: `6,128 × 11%` ≈ **670~690건/일**
- 유저(유니크) 기준 추정 영향: `5,040 × 11%` ≈ **550~560명/일**

### 5) 해석 시 주의사항
- 위 추정은 **JP 전체 버전 비율(11%)을 AOA 사용자에 그대로 적용한 보수적 상한 추정**입니다.
- 실제 AOA 사용자군은 최신 버전 비중이 더 높을 가능성이 있어, 실영향은 이보다 작을 수 있습니다.

### 6) 판단 포인트
- CMS에서 버전별 URL 분기 설정이 불가하다면, 현상은 **Known Issue**로 관리 가능.
- 단, 영향이 완전히 미미하다고 단정하긴 어려우므로(유니크 기준 약 550명/일 추정),
  - 모니터링 지표(일 영향 유저 수, CS/불만 지표) 설정
  - 버전 업데이트 추세(주간 5~7% 감소 가정) 반영한 재평가 시점 합의
  를 함께 가져가는 것이 권장됩니다.

---

## 4. Related Notes

- category hub: [README.md](README.md)
- source project: [mini-aoa-update.md](/Users/user/mini-pm-docs/팀공통/projects/done/mini-aoa-update.md)
- related core spec: [01-phase1-module-baseline.md](01-phase1-module-baseline.md)
- primary wiki: `https://wiki.workers-hub.com/pages/viewpage.action?spaceKey=CommunicationCompany&title=MINI+AOA+Landing+URL`
- release analysis: -
- release summary: -
- jira: `https://jira.workers-hub.com/browse/LINEPLAN-82667`
---

## 日本語訳

> 多国籍チームで参照しやすいように追加した日本語要約です。仕様判断では、上部の原文と最新の担当チーム確認を優先してください。

### 概要

AOA Rich Menu から MINI Tab への流入を促進するため、Button A の landing を MINI Tab 向けに更新した release note です。

### 確認ポイント

- 対象 Surface は AOA Rich Menu、MINI Tab、Wallet です。
- 期待効果は AOA 経由の MINI Tab 流入ユーザー `+11K`、CTR `10%` です。
- QA と AOA 設定は `2026-05-08` に完了しています。
- 画像サイズは `2500px x 843px` に調整後、OA Manager に入稿されています。
- Button A クリック時の landing は LINE version により結果が変わるため、`26.2.0` 未満の挙動と error message 表示に注意します。
