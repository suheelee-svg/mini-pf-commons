---
title: "Search Result Phase1"
owner: Jean.sjkim
last_updated: 2026-06-17
name: "Universal search 2025"
status: "release"
category: "mini-universal-search"
wikiurl: "https://wiki.workers-hub.com/pages/viewpage.action?pageId=2462724657"
---

# Search Result Phase1

## 0. Quick Reference

| 항목 | 내용 |
| --- | --- |
| Parent Folder | `mini-universal-search` |
| Primary Source | `pageId=2462724657`, `pageId=2418518201` |
| Keywords | `search result`, `MINI icon`, `verified`, `SLM`, `MINI App tab`, `LINE Service mixed` |
| 목적 | phase1 search result에서 실제로 유저가 보는 MINI 결과 규칙을 찾기 |

## 1. Scenario Scope

| 항목 | 내용 |
| --- | --- |
| 시나리오 / 기능 | Search Result에서 MINI 결과 식별 강화 |
| 목적 | 같은 결과 목록 안에서 MINI를 더 쉽게 구분하도록 만들기 |
| 관련 기능 | MINI icon in result / SLM restriction |
| 관련 경로 / 페이지 | Search Result / MINI App tab |
| 관련 플랫폼 / Surface | Universal Search |
| 우선순위 | `P0` |

## 2. Spec Index

| Path | Page / Surface | Spec No | 항목 | 비고 |
| --- | --- | --- | --- | --- |
| Result Card | Search result | `001` | MINI icon 추가 | verified only |
| MINI App Tab | SLM result | `002` | phase1 SLM 제약 | LINE Service 일부 혼재 |

## 3. Detailed Specs

### Spec 001. Search Result에 MINI icon 표시

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Search result card |
| 유저 액션 / 트리거 | 사용자가 검색 결과 목록을 확인 |
| 기본 동작 | MINI 결과 카드에 `thumbnail + name + MINI icon`을 함께 표시 |
| 정책 | phase1은 verified MINI만 지원하므로 icon도 verified icon만 사용 |
| 예외 / 에러 | app type 결과는 기존 download icon 유지, LINE Service에는 MINI icon 비적용 |
| XLT / Message | server가 XLT message를 보고 MINI 여부를 판정 |
| 비고 / History | unverified MINI icon은 phase2 이후 검토 |

### Spec 002. Phase1의 SLM 제약

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | `MINI App` tab result |
| 유저 액션 / 트리거 | 유저가 MINI App tab에서 결과를 확인 |
| 기본 동작 | phase1은 SLM 구조를 그대로 사용하므로 `MINI App` tab 안에도 일부 LINE Service가 섞일 수 있음 |
| 정책 | phase1은 `기존 MINI Data structure 유지 + SLM 사용`이 전제 |
| 예외 / 에러 | keyword에 따라 LINE Service가 결과에 섞일 수도 있고 안 섞일 수도 있음 |
| XLT / Message | 없음 |
| 비고 / History | phase2에 MINI server 신규 API를 도입해 이 제약을 푸는 것이 roadmap |
---

## 日本語訳

> 多国籍チームで参照しやすいように追加した日本語要約です。仕様判断では、上部の原文と最新の担当チーム確認を優先してください。

### 概要

Search Result で MINI result を識別しやすくする phase1 spec です。

### 確認ポイント

- MINI result card には `thumbnail + name + MINI icon` を表示します。
- phase1 は verified MINI のみ対象のため、icon も verified icon のみ使います。
- app type result は既存 download icon を維持し、LINE Service には MINI icon を適用しません。
- phase1 は既存 SLM structure を使うため、`MINI App` tab 内に一部 LINE Service が混在する可能性があります。
- phase2 では MINI server new API によりこの制約を解消する roadmap です。
