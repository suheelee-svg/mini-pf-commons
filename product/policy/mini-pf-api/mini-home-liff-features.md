---
title: "MINI Home - LIFF Features"
owner: Jean.sjkim
last_updated: 2026-06-17
name: "MINI Home - LIFF Features"
status: "release"
category: "mini-pf-api"
wikiurl: "https://wiki.workers-hub.com/pages/viewpage.action?pageId=3903843089"
---

# MINI Home - LIFF Features

## 0. Quick Reference

| 항목 | 내용 |
| --- | --- |
| Source Wiki | `pageId=3903843089` / `MINI Home - LIFF Features` |
| Category Hub | [README.md](README.md) |
| Category | `mini-pf-api` |
| Related Core Spec | [01-phase1-module-baseline.md](01-phase1-module-baseline.md), [05-history-redirection.md](05-history-redirection.md) |
| Related Notes | [history-page-on-feature-flag-unification.md](history-page-on-feature-flag-unification.md), [ranking-tab-expanding-mini-apps.md](ranking-tab-expanding-mini-apps.md) |
| Target / Release | `2026-04-07` feature release, `2026-04-23` service flag setting, `5F` legacy flag sunset |
| Keywords | `MINI Home`, `MINI Tab`, `MINI_HISTORY_PAGE`, `MINI_FAVORITE`, `MINI_RANKING`, `DISABLE_MULTI_TAB`, `FORCED_MINI_ACTIVITY_SUPPORT` |

## 1. Scenario Scope

| 항목 | 내용 |
| --- | --- |
| 시나리오 / 기능 | MINI Home / MINI Tab 관련 LIFF feature flag 운영 기준 |
| 목적 | 노출 제어와 기능 제어를 하나의 예외 flag에 의존하지 않고 기능별 flag로 분리 |
| 관련 페이지 / Surface | MINI Home / MINI Tab / History / Favorite / Ranking / Multi-tab |
| 관련 범위 | Family service / certified MINI / legacy MINI / 3rd LIFF |
| 상태 | `RELEASE` / Confluence direct spec backfill |

## 2. Spec Index

| Path | Page / Surface | Spec No | 항목 | 비고 |
| --- | --- | --- | --- | --- |
| Basic Rule | MINI Home / MINI Tab listing | `001` | 예외 flag 기반 노출 제어에서 기능별 flag 기반 제어로 전환 | `FORCED_MINI_ACTIVITY_SUPPORT` sunset |
| Feature List | History | `002` | `MINI_HISTORY_PAGE`의 역할과 기본값 | Kafka + History 탭 |
| Feature List | Favorite / Ranking | `003` | `MINI_FAVORITE`, `MINI_RANKING`의 독립 제어 | History와 분리 |
| Feature List | Multi-tab | `004` | `DISABLE_MULTI_TAB`는 multi-tab 제어용 별도 flag | 상세 규칙은 browser spec 참조 |
| BTS / Update History | Release / rollout | `005` | 4월 릴리즈와 서비스 flag 반영 이력 | 4/7, 4/21, 4/23 |

## 3. Detailed Specs

### Spec 001. 노출 제어 모델 전환

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | MINI Home / MINI Tab listing |
| 유저 액션 / 트리거 | MINI Home / MINI Tab이 특정 LIFF/MINI를 노출할지 판단할 때 |
| 기본 동작 | 기존 `serviceType + FORCED_MINI_ACTIVITY_SUPPORT` 기반 예외 처리 대신, 기능별 LIFF flag를 기준으로 노출과 기능 적용을 제어 |
| 정책 | `MINI_HISTORY_PAGE`, `MINI_FAVORITE`, `MINI_RANKING`을 분리해서 운영하고, 특정 기능만 개별 ON/OFF 할 수 있게 유지 |
| 예외 / 에러 | 기존 legacy MINI는 초기 릴리즈 전 수동 작업으로 예외 지원했지만, 장기적으로는 `FORCED_MINI_ACTIVITY_SUPPORT`를 sunset |
| XLT / Message | 없음 |
| 비고 / History | 2026-04 시점 문서에서 `FORCED_MINI_ACTIVITY_SUPPORT`는 deprecated 처리됨 |

#### Source Highlights

- As-is: MINI Tab / MINI Home 노출과 기능 제어를 `serviceType`과 `FORCED_MINI_ACTIVITY_SUPPORT` flag로 함께 판단
- To-be: 기능별 독립 flag를 기준으로 노출 및 기능 제어 수행
- 목적은 “History는 보이되 Favorite은 막기”, “History는 보이되 Ranking은 제외” 같은 개별 운영을 가능하게 하는 데 있음

### Spec 002. `MINI_HISTORY_PAGE`는 History 자격 + 데이터 생성 flag

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | History data production / History tab visibility |
| 유저 액션 / 트리거 | 서비스가 My MINI / History에 포함될 수 있는지 판단할 때 |
| 기본 동작 | `MINI_HISTORY_PAGE`가 History 데이터 생성(Kafka)과 History 탭 노출 자격을 함께 제어 |
| 정책 | 기본값은 `Family service=OFF`, `certified MINI=ON`, `other 3rd party=OFF`이며, 수동 변경은 LINE만 가능하고 CP는 변경 불가 |
| 예외 / 에러 | 필요 시 Family service도 개별 대응 가능 |
| XLT / Message | 없음 |
| 비고 / History | 문서상 `History에 나올 자격 + 데이터 생성 ON`으로 정의됨 |

#### Source Highlights

- Usage: History data production(Kafka), History visibility in MINI tab
- Default: certified MINI는 기본 ON, Family/Other는 기본 OFF
- Manual change: LINE on LIFF Admin only

### Spec 003. `MINI_FAVORITE`와 `MINI_RANKING`은 History와 독립 운영

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Favorite / Ranking tab |
| 유저 액션 / 트리거 | 특정 MINI를 Favorite 또는 Ranking 대상에 포함할지 검토할 때 |
| 기본 동작 | `MINI_FAVORITE`는 즐겨찾기 등록/배지 노출을, `MINI_RANKING`은 Ranking 탭 노출과 랭킹 계산 포함 여부를 각각 독립 제어 |
| 정책 | 두 flag 모두 기본값은 `Family service=OFF`, `certified MINI=ON`, `other 3rd party=OFF`이며, History flag와도 독립적으로 운영 |
| 예외 / 에러 | Favorite 없이 History만, Ranking 없이 History만 같은 조합이 허용됨 |
| XLT / Message | 없음 |
| 비고 / History | `MINI_RANKING` 항목에는 `v26.5.0`부터 Ranking 노출 수가 `20 -> 50`으로 확장된 이력도 포함됨 |

#### Source Highlights

- `MINI_FAVORITE`: Favorite 기능 적용 여부와 badge 노출을 개별 제어
- `MINI_RANKING`: Ranking 탭 노출 여부와 계산 대상 포함 여부를 개별 제어
- 둘 다 `MINI_HISTORY_PAGE`와 완전히 독립적으로 운영 가능

### Spec 004. `DISABLE_MULTI_TAB`는 별도 browser 제어 flag

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Multi-tab |
| 유저 액션 / 트리거 | 서비스가 multi-tab 대상인지 확인할 때 |
| 기본 동작 | 이 문서는 `DISABLE_MULTI_TAB`를 feature list에 포함해 multi-tab 기능 제어 flag로 분류 |
| 정책 | MINI Home / MINI Tab 노출 제어와 별도로 browser capability를 제어하는 flag로 봐야 함 |
| 예외 / 에러 | 상세 eligibility와 runtime behavior는 이 문서보다 browser category 문서가 정본에 가까움 |
| XLT / Message | 없음 |
| 비고 / History | 구체 규칙은 [mini-app-browser/01-multi-tab-v1.md](../mini-app-browser/01-multi-tab-v1.md) 참고 |

#### Source Highlights

- Feature list에 `DISABLE_MULTI_TAB`가 포함되어 있으며, multi-tab 기능 제어로 분류됨
- 이 문서의 중심은 Home/Tab 노출 flag이므로 multi-tab 세부 동작은 별도 browser spec을 참조해야 함

### Spec 005. 릴리즈 / 운영 이력

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Release / rollout |
| 유저 액션 / 트리거 | 실제 반영 시점과 운영 변경 이력을 확인할 때 |
| 기본 동작 | 2026-04-07에 feature release, 2026-04-21에서 2026-04-23 사이 서비스별 flag 설정, 이후 `FORCED_MINI_ACTIVITY_SUPPORT`는 `5F`에서 sunset |
| 정책 | 관련 BTS에는 신규 feature 추가와 real env display logic 반영 건이 분리되어 기록됨 |
| 예외 / 에러 | 날짜가 비어 있는 update row가 있어 실제 운영 판단은 BTS와 함께 교차 확인 필요 |
| XLT / Message | 없음 |
| 비고 / History | page version `16` 기준 정리 |

#### Source Highlights

- Add new LIFF features to control whether a LIFF is shown in MINI Home / MINI Tab
- Update usage of `MINI_HISTORY_PAGE` and reflect display logic to real env
- Feature release: `2026-04-07`, set feature to services: `2026-04-21 -> 2026-04-23`

## 4. Related Notes

- category hub: [README.md](README.md)
- related core spec: [01-phase1-module-baseline.md](01-phase1-module-baseline.md)
- related core spec: [05-history-redirection.md](05-history-redirection.md)
- related release note: [history-page-on-feature-flag-unification.md](history-page-on-feature-flag-unification.md)
- related release note: [ranking-tab-expanding-mini-apps.md](ranking-tab-expanding-mini-apps.md)
- primary wiki: `https://wiki.workers-hub.com/pages/viewpage.action?pageId=3903843089`
---

## 日本語訳

> 多国籍チームで参照しやすいように追加した日本語要約です。仕様判断では、上部の原文と最新の担当チーム確認を優先してください。

### 概要

MINI Home / MINI Tab に関係する LIFF feature flag の運用基準をまとめた reference note です。

### 確認ポイント

- 主な flag は `MINI_HISTORY_PAGE`、`MINI_FAVORITE`、`MINI_RANKING`、`FORCED_MINI_ACTIVITY_SUPPORT`、`DISABLE_MULTI_TAB` です。
- History、Favorite、Ranking、Multi-tab の表示・保存・復帰条件を LIFF 単位で確認するための入口文書です。
- My MINI history や recommendation への表示は、flag 状態とサービス種別の組み合わせで判定します。
- 仕様判断時は、この note と同じ category の core specs/release notes を合わせて確認します。
