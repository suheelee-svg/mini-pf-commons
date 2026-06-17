---
title: "Search Entry Branding and Ordering"
owner: Jean.sjkim
last_updated: 2026-06-17
name: "Universal search 2025"
status: "release"
category: "mini-universal-search"
wikiurl: "https://wiki.workers-hub.com/pages/viewpage.action?pageId=2462724657"
---

# Search Entry Branding and Ordering

## 0. Quick Reference

| 항목 | 내용 |
| --- | --- |
| Parent Folder | `mini-universal-search` |
| Primary Source | `pageId=2462724657`, `pageId=2418518201` |
| Keywords | `search order`, `Service -> MINI App`, `Home tab search`, `Chat tab search`, `recent search`, `JP 15.16.0` |
| 목적 | search entry에서 MINI를 어떻게 앞세웠는지 바로 찾기 |

## 1. Scenario Scope

| 항목 | 내용 |
| --- | --- |
| 시나리오 / 기능 | Universal Search entry에서 MINI 브랜드 노출 강화 |
| 목적 | Home/Chat search 이용자가 MINI를 더 빨리 인지하고 선택하게 만들기 |
| 관련 기능 | search order / icon-label / recent search |
| 관련 경로 / 페이지 | Home tab search / Chat tab search / Search by category |
| 관련 플랫폼 / Surface | JP / Universal Search |
| 우선순위 | `P0` |

## 2. Spec Index

| Path | Page / Surface | Spec No | 항목 | 비고 |
| --- | --- | --- | --- | --- |
| Search Entry | Home / Chat search | `001` | MINI 노출 순서 상향 | JP `15.16.0+` |
| Branding | Category / Result / Tab | `002` | `Service -> MINI App` 전환 | JP 중심 |
| Recent Search | Entry | `003` | MINI recent search 카드화 | local DB |

## 3. Detailed Specs

### Spec 001. Search order 상향

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Home tab search / Chat tab search / Search by category |
| 유저 액션 / 트리거 | 사용자가 Home 또는 Chat search bar에서 검색 |
| 기본 동작 | 검색 entry/result에서 MINI를 OA/OpenChat보다 앞 단에 재배치 |
| 정책 | JP `v15.16.0+`에서만 신규 순서를 적용하고, TW/TH/기타는 기존 순서 유지 |
| 예외 / 에러 | 타 서비스 영향이 크면 재조정 가능하다는 전제 |
| XLT / Message | 없음 |
| 비고 / History | phase1의 핵심 브랜딩 액션 |

##### 상태표

| Entry | Result order | Tab order | Search by category |
| --- | --- | --- | --- |
| Home tab | `Friends > Chats > Messages > Stickers > MINI App > OA > OpenChat > Themes` | `All > Friends > Chats > Messages > MINI App > OpenChat > Stickers > Themes > OA` | `Stickers > MINI App > OA > OpenChat` |
| Chat tab | `Chats > Messages > Friends > Stickers > MINI App > OA > OpenChat > Themes` | `All > Chats > Messages > Friends > MINI App > OpenChat > Stickers > Themes > OA` | `Stickers > MINI App > OA > OpenChat` |

### Spec 002. Service icon/label -> MINI App

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Search by category / Result / Tab |
| 유저 액션 / 트리거 | 유저가 search entry/result를 확인 |
| 기본 동작 | 기존 `Service` icon/label을 `MINI App` 기준으로 교체 |
| 정책 | category에서는 JP용 query `おすすめミニアプリ`, result label은 `JP=ミニアプリ`, `EN/기타=MINI App` |
| 예외 / 에러 | JP 외 region은 phase1에서 변경하지 않음 |
| XLT / Message | label branching 필요 |
| 비고 / History | 브랜드 인지 강화 목적이 분명한 변경 |

### Spec 003. MINI recent search 카드화

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Recent Search |
| 유저 액션 / 트리거 | 유저가 이전에 봤던 MINI를 다시 찾음 |
| 기본 동작 | MINI recent search는 keyword가 아니라 `thumbnail + verified MINI icon + MINI name` 카드로 노출되고, 탭하면 MINI URL로 바로 진입 |
| 정책 | recent search 최대 수는 전체 유형 합산 `20`, LINE Service는 기존 keyword 형태를 유지 |
| 예외 / 에러 | local DB 기반이라 device 변경 시 이전 history는 새 기기로 오지 않음 |
| XLT / Message | 없음 |
| 비고 / History | Home/Chat/Wallet(MINI) search가 같은 local DB를 공유 |
---

## 日本語訳

> 多国籍チームで参照しやすいように追加した日本語要約です。仕様判断では、上部の原文と最新の担当チーム確認を優先してください。

### 概要

Universal Search entry で MINI の優先順位とブランド表示を強化する phase1 spec です。

### 確認ポイント

- Home/Chat search で MINI を OA/OpenChat より前に配置します。
- 新しい order は JP `v15.16.0+` のみ対象で、TW/TH/その他 region は既存順序を維持します。
- `Service` icon/label を `MINI App` 基準に変更します。JP では `おすすめミニアプリ`、result label は `ミニアプリ` を使います。
- MINI recent search は keyword ではなく `thumbnail + verified MINI icon + MINI name` の card として表示し、tap で MINI URL に遷移します。
- recent search は local DB ベースのため cross-device sync はありません。
