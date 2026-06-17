---
title: "Ranking Tab_Expanding MINI Apps"
owner: Jean.sjkim
last_updated: 2026-06-17
name: "Ranking Tab_Expanding MINI Apps"
status: "release"
category: "mini-pf-api"
wikiurl: "https://wiki.workers-hub.com/pages/viewpage.action?pageId=3973887924"
---

# Ranking Tab_Expanding MINI Apps

## 0. Quick Reference

| 항목 | 내용 |
| --- | --- |
| Source Project File | [ranking-tab-expanding-mini-apps.md](/Users/user/mini-pm-docs/팀공통/projects/done/ranking-tab-expanding-mini-apps.md) |
| Category Hub | [README.md](README.md) |
| Category | `mini-pf-api` |
| Related Core Spec | [01-phase1-module-baseline.md](01-phase1-module-baseline.md) |
| Target / Release | `26.5.0` |
| Date Range | `2026-03-01 ~ 2026-04-07` |
| Primary Link | `https://wiki.workers-hub.com/pages/viewpage.action?pageId=3973887924` |
| Release Analysis | `https://wiki.workers-hub.com/display/CommunicationCompany/4.+FY26+Completed+Projects` |
| Expected Impact | Ranking Tab 노출 MINI App 수 20개 → 50개로 확장 (데이터 관점 유의미한 개선 신호 미확인) |
| Keywords | `ranking tab`, `top 50`, `trending now`, `DAU exposure` |

## 1. Scenario Scope

| 항목 | 내용 |
| --- | --- |
| 시나리오 / 기능 | Ranking Tab top app count expansion |
| 목적 | 솔루션: 노출되는 MINI App 수를 최대 50개로 확장 |
| 관련 페이지 / Surface | Trending Now / Ranking Tab / MINI Tab |
| 관련 범위 | 문제점: Trending Now Module의 Ranking Tab에 최대 20개까지만 노출되어 DAU가 높은 MINI App 확인이 제한적 / 솔루션: 노출되는 MINI App 수를 최대 50개로 확장 |
| 상태 | `RELEASE` / target `26.5.0` / done backfill note |

## 2. Spec Index

| Path | Page / Surface | Spec No | 항목 | 비고 |
| --- | --- | --- | --- | --- |
| Source Section | Trending Now / Ranking Tab / MINI Tab | `001` | 개요 | 문제점: Trending Now Module의 Ranking Tab에 최대 20개까지만 노출되어 DAU가 높은 MINI App … |
| Source Section | Trending Now / Ranking Tab / MINI Tab | `002` | 결과 | Trending Now CTR +7.67% (View 감소로 인한 수치적 현상) |

## 3. Detailed Specs

### Spec 001. 개요

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Trending Now / Ranking Tab / MINI Tab |
| 유저 액션 / 트리거 | Ranking Tab top app count expansion 범위 기능을 정리하거나 확인할 때 |
| 기본 동작 | 문제점: Trending Now Module의 Ranking Tab에 최대 20개까지만 노출되어 DAU가 높은 MINI App 확인이 제한적 |
| 정책 | 솔루션: 노출되는 MINI App 수를 최대 50개로 확장 |
| 예외 / 에러 | 문제점: Trending Now Module의 Ranking Tab에 최대 20개까지만 노출되어 DAU가 높은 MINI App 확인이 제한적 |
| XLT / Message | 없음 |
| 비고 / History | target `26.5.0` / Trending Now CTR +7.67% / 유의미한 DAU 개선 신호 미확인, CLOSED |

#### Source Highlights

- **문제점**: Trending Now Module의 Ranking Tab에 최대 20개까지만 노출되어 DAU가 높은 MINI App 확인이 제한적
- **솔루션**: 노출되는 MINI App 수를 최대 50개로 확장

### Spec 002. 결과

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Trending Now / Ranking Tab / MINI Tab |
| 유저 액션 / 트리거 | release 후 성과와 영향도를 확인할 때 |
| 기본 동작 | Trending Now CTR +7.67% (View 감소로 인한 수치적 현상) |
| 정책 | Ranking Tab Click -14% / 데이터 관점의 유의미한 개선 신호 미확인, CLOSED |
| 예외 / 에러 | 없음 |
| XLT / Message | 없음 |
| 비고 / History | target `26.5.0` / Trending Now CTR +7.67% / 유의미한 DAU 개선 신호 미확인, CLOSED |

#### Source Highlights

- Trending Now CTR +7.67% (View 감소로 인한 수치적 현상)
- Ranking Tab Click -14%
- 데이터 관점의 유의미한 개선 신호 미확인, CLOSED

## 4. Related Notes

- category hub: [README.md](README.md)
- source project: [ranking-tab-expanding-mini-apps.md](/Users/user/mini-pm-docs/팀공통/projects/done/ranking-tab-expanding-mini-apps.md)
- related core spec: [01-phase1-module-baseline.md](01-phase1-module-baseline.md)
- primary wiki: `https://wiki.workers-hub.com/pages/viewpage.action?pageId=3973887924`
- release analysis: `https://wiki.workers-hub.com/display/CommunicationCompany/4.+FY26+Completed+Projects`
- release summary: Trending Now CTR +7.67% / 유의미한 DAU 개선 신호 미확인, CLOSED
- jira: -
---

## 日本語訳

> 多国籍チームで参照しやすいように追加した日本語要約です。仕様判断では、上部の原文と最新の担当チーム確認を優先してください。

### 概要

Ranking Tab で表示する MINI App 数を拡張した release note です。Trending Now / Ranking での露出量と DAU ベースのランキング運用に関係します。

### 確認ポイント

- 対象 Surface は MINI Tab、Ranking Tab、Trending Now です。
- 方針は Ranking Tab の表示数を従来より増やし、より多くの MINI App を発見できるようにすることです。
- Ranking は前日 DAU を基準に運用され、title や badge の扱いは core spec と合わせて確認します。
- 露出拡大による CTR/DAU への影響は release analysis と合わせて見る必要があります。
