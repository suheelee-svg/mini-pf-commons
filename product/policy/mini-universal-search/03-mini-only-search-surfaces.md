---
title: "MINI-only Search Surfaces"
owner: Jean.sjkim
last_updated: 2026-06-17
name: "Universal search 2025"
status: "release"
category: "mini-universal-search"
wikiurl: "https://wiki.workers-hub.com/pages/viewpage.action?pageId=2462724657"
---

# MINI-only Search Surfaces

## 0. Quick Reference

| 항목 | 내용 |
| --- | --- |
| Parent Folder | `mini-universal-search` |
| Primary Source | `pageId=2462724657`, `pageId=2418518201` |
| Related Support | `2551735358` |
| Keywords | `Wallet tab search`, `MINI Home search`, `entry collection off`, `local DB`, `recent search sync`, `sub-tab off` |
| 목적 | MINI만 보여야 하는 search surface의 차이를 따로 찾기 |

## 1. Scenario Scope

| 항목 | 내용 |
| --- | --- |
| 시나리오 / 기능 | MINI Home / Wallet tab에서의 MINI-only search |
| 목적 | Universal Search 엔진을 재사용하되 결과는 MINI 전용으로 제한 |
| 관련 기능 | MINI Home search / Wallet tab MINI Search / recent search sync |
| 관련 경로 / 페이지 | MINI Home / Wallet tab |
| 관련 플랫폼 / Surface | MINI Home / Wallet tab |
| 우선순위 | `P0` |

## 2. Spec Index

| Path | Page / Surface | Spec No | 항목 | 비고 |
| --- | --- | --- | --- | --- |
| MINI Home | Planned surface | `001` | PRD 기준 MINI-only search | 예정 방향 |
| Wallet Tab | Delivered surface | `002` | Wallet tab MINI Search 구현 | `15.18.0` |
| Recent Search Sync | Local DB | `003` | Home/Chat/Wallet sync rule | MINI type only display |

## 3. Detailed Specs

### Spec 001. MINI Home search 방향

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | MINI Home search bar |
| 유저 액션 / 트리거 | 사용자가 MINI Home에서 검색 |
| 기본 동작 | Universal Search를 쓰되 MINI Home 진입에서는 MINI data만 보여야 함 |
| 정책 | entry collection OFF, recent search도 MINI type만, result sub-tab OFF |
| 예외 / 에러 | 없음 |
| XLT / Message | 없음 |
| 비고 / History | PRD의 planned feature, native hierarchy 검토가 별도 지원 문서로 존재 |

### Spec 002. Wallet tab MINI Search

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Wallet tab search |
| 유저 액션 / 트리거 | 유저가 Wallet tab에서 search 진입 |
| 기본 동작 | Universal Search UI를 재사용하되 결과는 `MINI` data만 노출하고 sub-tab은 숨김 |
| 정책 | back/close는 Wallet page로 복귀, entry collection 비노출, recent search는 MINI type만 필터링 |
| 예외 / 에러 | 긴 검색어는 기존 search truncation 규칙을 그대로 따름 |
| XLT / Message | 없음 |
| 비고 / History | `v15.18.0` integration으로 출시 |

### Spec 003. Recent Search 동기화 규칙

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Local DB / recent search |
| 유저 액션 / 트리거 | Home/Chat 또는 Wallet/MINI search에서 history 삭제 / auto save 변경 |
| 기본 동작 | Home/Chat은 모든 유형 recent search를 보여주고, Wallet/MINI는 `MINI type`만 보여주지만 DB는 공유 |
| 정책 | `MINI type` 최대 `20`, auto save ON/OFF도 Home/Chat과 Wallet이 서로 동기화 |
| 예외 / 에러 | Wallet에서 delete all을 해도 일반 keyword/friend/message history는 유지되고 MINI type만 삭제 |
| XLT / Message | 없음 |
| 비고 / History | local DB 기반이라 cross-device sync는 없음 |

##### 상태표

| 구분 | Home/Chat search | Wallet/MINI search |
| --- | --- | --- |
| Display type | 모든 타입 recent search | MINI type만 |
| Max count | 전체 20 | MINI 20 |
| Delete one | 다른 타입 history가 다시 채워질 수 있음 | MINI count만 감소 |
| Delete all | 전체 recent search 삭제 | MINI type만 삭제 |
| Data source | local DB shared | same local DB shared |
---

## 日本語訳

> 多国籍チームで参照しやすいように追加した日本語要約です。仕様判断では、上部の原文と最新の担当チーム確認を優先してください。

### 概要

MINI Home / Wallet tab のように MINI だけを表示すべき search surface の spec です。

### 確認ポイント

- Universal Search engine を再利用しつつ、result は MINI data のみに限定します。
- MINI Home search では entry collection OFF、recent search は MINI type のみ、result sub-tab も OFF です。
- Wallet tab MINI Search は Universal Search UI を使いますが、result は `MINI` data のみ表示し sub-tab を隠します。
- back/close は Wallet page に戻り、recent search は MINI type だけを filter します。
- Home/Chat と Wallet/MINI search は local DB を共有しますが、Wallet の delete all は MINI type だけを削除します。
