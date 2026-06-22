---
title: "Featured MINI (LIFF Transition Spec)"
owner: Jean.sjkim
last_updated: 2026-06-17
name: "Featured MINI (LIFF Transition Spec)"
status: "release"
category: "mini-pf-api"
wikiurl: "https://wiki.workers-hub.com/pages/viewpage.action?pageId=3973887924"
---

# Featured MINI (LIFF Transition Spec)

## 0. Quick Reference

| 항목 | 내용 |
| --- | --- |
| Source Project File | [featured-mini-liff-transition-spec.md](/Users/user/mini-pm-docs/팀공통/projects/done/featured-mini-liff-transition-spec.md) |
| Category Hub | [README.md](README.md) |
| Category | `mini-pf-api` |
| Related Core Spec | [03-featured-mini-landing-page.md](03-featured-mini-landing-page.md) |
| Target / Release | `26.5.0` |
| Date Range | `2026-03-01 ~ 2026-04-30` |
| Primary Link | `https://wiki.workers-hub.com/pages/viewpage.action?pageId=3973887924` |
| Release Analysis | `https://wiki.workers-hub.com/display/CommunicationCompany/4.+FY26+Completed+Projects` |
| Expected Impact | N/A (minor update) |
| Keywords | `featured mini`, `LIFF transition`, `toast`, `dev console` |

## 1. Scenario Scope

| 항목 | 내용 |
| --- | --- |
| 시나리오 / 기능 | Featured MINI LIFF transition behavior adjustment |
| 목적 | 솔루션: Dev. Console 설정 변경 |
| 관련 페이지 / Surface | Featured MINI / Landing Page / LIFF Transition / Toast |
| 관련 범위 | 문제점: Dev. Console에 등록된 LIFF App name이 LIFF Transition 시 사용자 단말기에 하단 Toast Pop-Up으로 표시됨 / 솔루션: Dev. Console 설정 변경 |
| 상태 | `RELEASE` / target `26.5.0` / done backfill note |

## 2. Spec Index

| Path | Page / Surface | Spec No | 항목 | 비고 |
| --- | --- | --- | --- | --- |
| Source Section | Featured MINI / Landing Page / LIFF Transition / Toast | `001` | 개요 | 문제점: Dev. Console에 등록된 LIFF App name이 LIFF Transition 시 사용자 단말기에 하단 Toa… |

## 3. Detailed Specs

### Spec 001. 개요

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Featured MINI / Landing Page / LIFF Transition / Toast |
| 유저 액션 / 트리거 | Featured MINI LIFF transition behavior adjustment 범위 기능을 정리하거나 확인할 때 |
| 기본 동작 | 문제점: Dev. Console에 등록된 LIFF App name이 LIFF Transition 시 사용자 단말기에 하단 Toast Pop-Up으로 표시됨 |
| 정책 | 솔루션: Dev. Console 설정 변경 |
| 예외 / 에러 | 없음 |
| XLT / Message | 문제점: Dev. Console에 등록된 LIFF App name이 LIFF Transition 시 사용자 단말기에 하단 Toast Pop-Up으로 표시됨 |
| 비고 / History | target `26.5.0` / N/A (minor update), CLOSED |

#### Source Highlights

- **문제점**: Dev. Console에 등록된 LIFF App name이 LIFF Transition 시 사용자 단말기에 하단 Toast Pop-Up으로 표시됨
- **솔루션**: Dev. Console 설정 변경

## 4. Related Notes

- category hub: [README.md](README.md)
- source project: [featured-mini-liff-transition-spec.md](/Users/user/mini-pm-docs/팀공통/projects/done/featured-mini-liff-transition-spec.md)
- related core spec: [03-featured-mini-landing-page.md](03-featured-mini-landing-page.md)
- primary wiki: `https://wiki.workers-hub.com/pages/viewpage.action?pageId=3973887924`
- release analysis: `https://wiki.workers-hub.com/display/CommunicationCompany/4.+FY26+Completed+Projects`
- release summary: N/A (minor update), CLOSED
- jira: -
---

## 日本語訳

> 多国籍チームで参照しやすいように追加した日本語要約です。仕様判断では、上部の原文と最新の担当チーム確認を優先してください。

### 概要

Featured MINI の LIFF Transition 時に、Dev Console に登録された LIFF App name がユーザー端末の下部 Toast として表示される問題への対応メモです。

### 確認ポイント

- 対象 Surface は Featured MINI、Landing Page、LIFF Transition、Toast です。
- 対応方針は Dev Console 設定を変更し、遷移時に意図しないアプリ名 Toast が出ないようにすることです。
- target は `26.5.0` で、minor update として CLOSED 管理されています。
- XLT/message の実装判断では、Toast に表示される LIFF App name の扱いを重点確認します。
