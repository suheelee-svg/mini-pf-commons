---
title: "Universal Search Roadmap and Constraints"
owner: Jean.sjkim
last_updated: 2026-06-17
name: "Universal search 2025"
status: "release"
category: "mini-universal-search"
wikiurl: "https://wiki.workers-hub.com/pages/viewpage.action?pageId=2418518201"
---

# Universal Search Roadmap and Constraints

## 0. Quick Reference

| 항목 | 내용 |
| --- | --- |
| Parent Folder | `mini-universal-search` |
| Primary Source | `pageId=2418518201`, `pageId=2462724657` |
| Keywords | `phase1`, `phase2`, `phase3`, `SLM`, `new API`, `recommend logic`, `spec out`, `darkmode icon` |
| 목적 | 왜 phase1은 여기까지였고, 다음 단계에서 무엇을 풀려는지 한 번에 보기 |

## 1. Scenario Scope

| 항목 | 내용 |
| --- | --- |
| 시나리오 / 기능 | Universal Search의 단계별 roadmap과 구조적 제약 |
| 목적 | phase1 범위, phase2 이후 확장, spec out, 남은 리스크를 빠르게 파악 |
| 관련 기능 | phase roadmap / SLM limitation / new API / discovery |
| 관련 경로 / 페이지 | Universal Search 전체 |
| 관련 플랫폼 / Surface | Home / Chat / MINI search |
| 우선순위 | `P1` |

## 2. Roadmap Index

| Phase | 항목 | 핵심 내용 |
| --- | --- | --- |
| Phase1 | MVP | order / icon-label / recent search / MINI-only surface |
| Phase2 | 구조 확장 | sorting / more MINI info / MINI server 신규 API / recommend logic |
| Phase3 | discovery 확장 | keyword/banner/recommend content 강화 |
| Out of Scope | 제외 항목 | OA info, rolling keyword |
| Remaining | 후속 과제 | darkmode MINI icon 등 |

## 3. Detailed Notes

### Phase1. 왜 여기까지였는가

| 구분 | 내용 |
| --- | --- |
| 범위 | search order, MINI App branding, MINI recent search, Wallet/MINI surface 지원 |
| 이유 | MVP를 빠르게 내기 위해 기존 MINI data structure와 SLM을 그대로 사용 |
| 장점 | 개발 범위를 줄이고 phase1 출시를 가능하게 함 |
| 한계 | sorting, detailed info, pure MINI-only result, richer recommendation은 불가 |

### Phase2. 무엇이 달라지는가

| 구분 | 내용 |
| --- | --- |
| 범위 | sorting priority, detailed MINI info, MINI server 신규 API, recommend logic |
| 이유 | SLM 구조로는 name/thumbnail 외 확장이 어렵고, custom sort도 힘듦 |
| 기대 효과 | keyword relevance, personalization, richer MINI info, better discovery |
| 핵심 전제 | SLM 대신 MINI server가 직접 MINI data를 제공해야 함 |

### Phase3. discovery 확장

| 구분 | 내용 |
| --- | --- |
| 범위 | recommend keyword, banner, content highlight, further discovery 장치 |
| 이유 | MINI 수와 검색 키워드 pool이 충분히 쌓여야 recommendation 품질을 확보할 수 있음 |
| 기대 효과 | 신규 유저의 탐색성과 MINI 브랜드 노출 강화 |
| 비고 | recommend MINI, keyword, banner 조합이 검토 대상 |

### 제약과 spec out

| 구분 | 내용 |
| --- | --- |
| Data 구조 제약 | SLM은 MINI 정보를 제한적으로만 저장하고 확장성이 낮음 |
| MINI 정보 제약 | description/category가 사용자 표시용으로 바로 쓰기 어려움 |
| MINI 수 제약 | 추천과 탐색 강화를 하려면 더 큰 MINI pool이 필요 |
| Spec out | OA information 노출, rolling search keyword |
| Remaining task | darkmode MINI icon은 별도 후속 작업으로 남음 |
---

## 日本語訳

> 多国籍チームで参照しやすいように追加した日本語要約です。仕様判断では、上部の原文と最新の担当チーム確認を優先してください。

### 概要

Universal Search の phase roadmap と構造的制約をまとめた note です。phase1 の範囲、phase2 以降の拡張、spec out、残課題を確認できます。

### 確認ポイント

- Phase1 は既存 SLM structure を維持したまま order、icon/label、recent search、MINI-only surface を先に改善します。
- Phase2 では sorting、detailed MINI info、MINI server new API、recommend logic を拡張します。
- Phase3 は recommend keyword、banner、discovery による探索強化が検討対象です。
- OA information 表示と rolling search keyword は spec out です。
- darkmode MINI icon など残タスクは別途管理します。
