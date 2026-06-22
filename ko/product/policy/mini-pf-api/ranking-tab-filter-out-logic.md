---
title: "Ranking Tab Filter Out Logic"
owner: Jean.sjkim
last_updated: 2026-06-17
name: "Ranking Tab Filter Out Logic"
status: "release"
category: "mini-pf-api"
wikiurl: "https://jira.workers-hub.com/browse/LINEPLAN-82666"
---

# Ranking Tab Filter Out Logic

## 0. Quick Reference

| 항목 | 내용 |
| --- | --- |
| Source Project File | [ranking-tab-filter-out-logic.md](/Users/user/mini-pm-docs/팀공통/projects/done/ranking-tab-filter-out-logic.md) |
| Category Hub | [README.md](README.md) |
| Category | `mini-pf-api` |
| Related Core Spec | [01-phase1-module-baseline.md](01-phase1-module-baseline.md) |
| Target / Release | `26.6.0` |
| Date Range | `2026-03-15 ~ 2026-04-26` |
| Primary Link | `https://jira.workers-hub.com/browse/LINEPLAN-82666` |
| Release Analysis | `https://wiki.workers-hub.com/display/CommunicationCompany/4.+FY26+Completed+Projects` |
| Expected Impact | - |
| Keywords | `ranking tab`, `filter-out`, `maintenance`, `exposure control` |

## 1. Scenario Scope

| 항목 | 내용 |
| --- | --- |
| 시나리오 / 기능 | Ranking Tab filter-out logic update |
| 목적 | Ranking Tab의 filter out 로직 개선 |
| 관련 페이지 / Surface | Trending Now / Ranking Tab / filtering |
| 관련 범위 | - |
| 상태 | `RELEASE` / target `26.6.0` / done backfill note |

## 2. Spec Index

| Path | Page / Surface | Spec No | 항목 | 비고 |
| --- | --- | --- | --- | --- |
| Source Section | Trending Now / Ranking Tab / filtering | `001` | 목적 | Ranking Tab의 filter out 로직 개선 |

## 3. Detailed Specs

### Spec 001. 목적

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Trending Now / Ranking Tab / filtering |
| 유저 액션 / 트리거 | Ranking Tab filter-out logic update 범위 기능을 정리하거나 확인할 때 |
| 기본 동작 | Ranking Tab의 filter out 로직 개선 |
| 정책 | _마지막 확인: 2026-05-07_ |
| 예외 / 에러 | 없음 |
| XLT / Message | 없음 |
| 비고 / History | target `26.6.0` / Trending Now CTR +7.67% / 유의미한 DAU 개선 신호 미확인, CLOSED |

#### Source Highlights

Ranking Tab의 filter out 로직 개선

_마지막 확인: 2026-05-07_

## 4. Related Notes

- category hub: [README.md](README.md)
- source project: [ranking-tab-filter-out-logic.md](/Users/user/mini-pm-docs/팀공통/projects/done/ranking-tab-filter-out-logic.md)
- related core spec: [01-phase1-module-baseline.md](01-phase1-module-baseline.md)
- primary wiki: `https://jira.workers-hub.com/browse/LINEPLAN-82666`
- release analysis: `https://wiki.workers-hub.com/display/CommunicationCompany/4.+FY26+Completed+Projects`
- release summary: Trending Now CTR +7.67% / 유의미한 DAU 개선 신호 미확인, CLOSED
- jira: -
---

## 日本語訳

> 多国籍チームで参照しやすいように追加した日本語要約です。仕様判断では、上部の原文と最新の担当チーム確認を優先してください。

### 概要

Ranking Tab で表示対象から除外すべき MINI App を制御する filter-out logic の maintenance note です。

### 確認ポイント

- 対象 Surface は MINI Tab、Ranking Tab、exposure control です。
- maintenance 中、終了、非表示にすべきサービスを ranking から外すための運用ロジックを確認します。
- Ranking は DAU ベースの自動露出であるため、除外条件がないと不適切な service が露出するリスクがあります。
- 実装・運用判断時は Ranking Tab core spec と filter-out の更新履歴を合わせて確認します。
