---
title: "Support for OA-LIFF Dedup Removal in MyMINI"
owner: Jean.sjkim
last_updated: 2026-07-15
name: "Support for OA-LIFF Dedup Removal in MyMINI"
status: "release"
category: "mini-pf-api"
wikiurl: "https://wiki.workers-hub.com/pages/viewpage.action?pageId=3889025008"
---

# Support for OA-LIFF Dedup Removal in MyMINI

## 0. Quick Reference

| 항목 | 내용 |
| --- | --- |
| Source Project File | [support-for-oa-liff-dedup-removal-in-mymini.md](/Users/user/mini-pm-docs/팀공통/projects/done/support-for-oa-liff-dedup-removal-in-mymini.md) |
| Category Hub | [README.md](README.md) |
| Category | `mini-pf-api` |
| Related Core Spec | [05-history-redirection.md](05-history-redirection.md) |
| Related Release Note | [history-scope-expansion-phase-1.md](history-scope-expansion-phase-1.md) |
| Target / Release | `26.11.0` |
| Primary Source | `2026_JP_Mini Tab_MyMINI - Improvement_v26.11.0` (`pageId=3889025008`, latest checked `v349`) |
| Jira | `LIFF-1422` |
| Release Analysis | `-` |
| Expected Impact | OA-LIFF 중복 로직 제거 후 모든 OA-LIFF 접근 이력 표시 환경 지원 |
| Keywords | `OA-LIFF dedup`, `LIFF ID x botMID`, `My MINI history`, `LIFF-1422`, `coupon`, `shopcard`, `membership`, `Kafka`, `26.11.0` |

## 1. Scenario Scope

| 항목 | 내용 |
| --- | --- |
| 시나리오 / 기능 | My MINI History에서 동일 OA 하위 OA-LIFF 접근 이력을 dedup하지 않고 개별 이력으로 표시 |
| 목적 | `Coupon`, `ShopCard`, `Membership` 등 같은 OA 아래 여러 OA-LIFF를 사용한 유저의 실제 접근 이력을 숨기지 않음 |
| 관련 페이지 / Surface | MINI Tab / My MINI / History / Recently used / OA-LIFF |
| 관련 데이터 흐름 | 사용자 LIFF 조작 -> OA 서버 API 호출 -> Kafka 전송 -> MINI Tab History 표시 |
| 상태 | `RELEASE` / target `26.11.0` / done backfill note |

## 2. Spec Index

| Path | Page / Surface | Spec No | 항목 | 비고 |
| --- | --- | --- | --- | --- |
| History Display | My MINI History / OA-LIFF | `001` | `LIFF ID x botMID` 기준 최근 1건 표시 dedup 제거 | 모든 OA-LIFF 접근 이력 표시 |
| Data Flow | OA server API / Kafka / MINI Tab | `002` | History 기록 이벤트는 프론트 화면 진입이 아니라 OA 서버 API 호출 시점 기준 | 신규 저장 구조 추가 아님 |
| Scope Boundary | MyMINI API update / LIFF-1422 | `003` | 직접 범위와 비대상 범위를 분리 | UI labeling / Favorites / Multi-tab 제외 |
| SaaS MINI Note | OA-linked MINI operation | `004` | `SaaS MINI`는 concept-only 운영 메모로 유지 | 일반 MINI App 기준 처리 |
| Release / QA | 26.11.0 release band | `005` | Design / Dev / QA 일정과 답변 기준 정리 | `LIFF-1422` 연결 |

## 3. Detailed Specs

### Spec 001. OA-LIFF History dedup 제거

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | My MINI History / OA-LIFF |
| 유저 액션 / 트리거 | 유저가 같은 OA 아래 `Coupon`, `ShopCard`, `Membership` 등 여러 OA-LIFF를 사용 |
| 기본 동작 | As-Is는 `LIFF ID x botMID`가 같으면 최근 1건만 표시 |
| 정책 | To-Be는 같은 OA 아래 OA-LIFF 접근 이력도 개별로 표시하고, dedup으로 숨기지 않음 |
| 예외 / 에러 | `3rd-party LINE Login Channel LIFF`는 이번 범위에서 제외하는 방향으로 정리 |
| XLT / Message | 없음 |
| 비고 / History | Phase 1에서는 가독성을 위해 dedup을 적용했으나, `26.11.0`에서는 실제 접근 이력 보존을 우선 |

#### As-Is / To-Be

| 항목 | As-Is | To-Be |
| --- | --- | --- |
| OA-LIFF History 노출 기준 | `LIFF ID x botMID`가 같으면 최근 1건만 표시 | 같은 OA 아래 OA-LIFF 접근 이력도 개별 표시 |
| 동일 OA 하위 여러 서비스 | 최근 접근한 1개만 남음 | 각 접근 이력이 남음 |
| 구분 방식 | dedup으로 중복 감소 | dedup 제거 + 식별 정보로 유형 구분 |
| 화면 목적 | 가독성 우선 | 실제 접근 이력 보존 우선 |

### Spec 002. History 기록 이벤트와 데이터 흐름

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | OA server API / Kafka / MINI Tab History |
| 유저 액션 / 트리거 | 사용자가 OA-LIFF에서 서버 호출이 발생하는 기능을 이용 |
| 기본 동작 | History 생성은 프론트 화면 진입이 아니라 `OA 서버 API 호출`을 기준으로 이해 |
| 정책 | 데이터 흐름은 `사용자 LIFF 조작 -> OA 서버 API 호출 -> Kafka 전송 -> MINI Tab History 표시`로 정리 |
| 예외 / 에러 | dedup 제거 위치가 API 레벨인지 응답 후 필터 레벨인지는 구현 확인 포인트로 남김 |
| XLT / Message | 없음 |
| 비고 / History | 이번 안건은 새 데이터를 더 모으는 것보다 기존 dedup 필터 제거와 표시 정책 정리에 가까움 |

### Spec 003. 구현 범위와 비대상 분리

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | MyMINI API update / `LIFF-1422` |
| 유저 액션 / 트리거 | 기획, 개발, QA, OA 사업팀이 OA-LIFF history 표시 기준을 확인 |
| 기본 동작 | `LIFF-1422`는 My MINI API Updates on LINE `v26.11.0`의 Server 티켓으로 관리 |
| 정책 | 이번 정책 기준은 `OA-LIFF dedup 제거`, `식별 정보 전달`, `사양 변경 배경 정리`에 집중 |
| 예외 / 에러 | `labeling UI`, `Favorites`, `Multi-tab`, `2 depth 편집`, `MY MINI Redirection Logic`, `Favorite 영역 scope 확대`, `Top 페이지 이동 UX안`은 직접 범위가 아님 |
| XLT / Message | 없음 |
| 비고 / History | `2026-05-19` 개발 답변에서는 공수가 크지 않다는 판단이 공유됨 |

### Spec 004. `SaaS MINI` 운영 메모

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | OA-linked MINI operation / My MINI policy |
| 유저 액션 / 트리거 | SaaS MINI 언급으로 dedup 제거 범위가 확장되는지 확인할 때 |
| 기본 동작 | 음식·뷰티 SaaS MINI는 우선 `일반 MINI App 기준 처리`로 정리 |
| 정책 | `SaaS MINI`는 이번 dedup 제거 과제의 직접 구현 범위가 아니라 OA 연동 앱 처리 맥락의 concept-only note로 유지 |
| 예외 / 에러 | 중복 앱명은 드문 예외로 보고 known issue 수준 메모만 유지 |
| XLT / Message | 없음 |
| 비고 / History | 범위가 불필요하게 커 보이지 않도록, 운영 정책 메모와 직접 구현 범위를 분리 |

### Spec 005. Release band와 답변 기준

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | `26.11.0` MyMINI update / QA calendar |
| 유저 액션 / 트리거 | 릴리즈 상태, QA 범위, 관련자 Q&A를 확인 |
| 기본 동작 | `26.11.0` 기준 Design, Dev, QA 일정에 맞춰 관리 |
| 정책 | 릴리즈 이후 질문에는 `3rd-party LIFF 제외 + OA-LIFF 포함 + dedup 제거 + 식별 정보 전달`을 기준 답변으로 사용 |
| 예외 / 에러 | Phase 2에서 검토했던 broader dedup removal, backfill, mapping은 ROI 문제로 중단된 히스토리로만 설명 |
| XLT / Message | 없음 |
| 비고 / History | Source Updated At `2026-07-15 RELEASE 상태 전환` |

#### Release timeline

| Phase | Period | Note |
| --- | --- | --- |
| Policy / Design alignment | `2026-05-12~2026-06-12` | 3rd-party LIFF 제외, OA-LIFF 포함, dedup 제거 방향 재정리 |
| Dev | `2026-06-15~2026-06-26` | `LIFF-1422` 기준 My MINI API update |
| QA | `2026-06-29~2026-07-13` | `26.11.0` release band QA |
| Release tracking | `2026-07-15` | done + policy backfill note 반영 |

## 4. Related Notes

- source project: [support-for-oa-liff-dedup-removal-in-mymini.md](/Users/user/mini-pm-docs/팀공통/projects/done/support-for-oa-liff-dedup-removal-in-mymini.md)
- category hub: [README.md](README.md)
- related core spec: [05-history-redirection.md](05-history-redirection.md)
- related release note: [history-scope-expansion-phase-1.md](history-scope-expansion-phase-1.md)
- primary wiki: `https://wiki.workers-hub.com/pages/viewpage.action?pageId=3889025008`
- Jira: `LIFF-1422`
- release summary: `26.11.0`에서 같은 OA 하위 OA-LIFF 접근 이력을 dedup으로 숨기지 않고, 실제 사용 이력을 개별 history로 표시하는 방향으로 My MINI API 표시 정책을 정리한다.

---

## 日本語要約

> 多国籍チームで確認しやすいように追加した要約です。仕様判断では上部の韓国語原文と最新の担当チーム確認を優先してください。

- この release note は、My MINI History における OA-LIFF dedup 削除の `26.11.0` 基準をまとめる。
- As-Is では、同一 OA 配下の OA-LIFF が `LIFF ID x botMID` で dedup され、最新 1 件のみ表示される場合があった。
- To-Be では、`Coupon`, `ShopCard`, `Membership` など同一 OA 配下の OA-LIFF アクセス履歴も個別に表示する。
- History 作成はフロント画面表示ではなく、OA server API call -> Kafka -> MINI Tab History の流れを基準に理解する。
- `3rd-party LINE Login Channel LIFF` は対象外、OA-LIFF は対象、SaaS MINI は直接実装範囲ではなく運用メモとして扱う。
