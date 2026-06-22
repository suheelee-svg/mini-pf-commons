---
title: "'HISTORY_PAGE_ON' Feature Flag 일원화"
owner: Jean.sjkim
last_updated: 2026-06-17
name: "'HISTORY_PAGE_ON' Feature Flag 일원화"
status: "release"
category: "mini-pf-api"
wikiurl: "https://wiki.workers-hub.com/display/CommunicationCompany/4.+FY26+Completed+Projects"
---

# 'HISTORY_PAGE_ON' Feature Flag 일원화

## 0. Quick Reference

| 항목 | 내용 |
| --- | --- |
| Source Project File | [history-page-on-feature-flag-unification.md](/Users/user/mini-pm-docs/팀공통/projects/done/history-page-on-feature-flag-unification.md) |
| Category Hub | [README.md](README.md) |
| Category | `mini-pf-api` |
| Related Core Spec | [05-history-redirection.md](05-history-redirection.md) |
| Target / Release | `26.5.0` |
| Date Range | `2026-04-21 ~ 2026-04-23` |
| Primary Link | `https://wiki.workers-hub.com/display/CommunicationCompany/4.+FY26+Completed+Projects` |
| Release Analysis | `https://wiki.workers-hub.com/display/CommunicationCompany/4.+FY26+Completed+Projects` |
| Expected Impact | 운영 효율화 및 기능별 MINI/LIFF 개별 ON/OFF 제어 |
| Keywords | `feature flag`, `history page`, `My MINI`, `on/off control` |

## 1. Scenario Scope

| 항목 | 내용 |
| --- | --- |
| 시나리오 / 기능 | My MINI history feature flag unification |
| 목적 | MINI/LIFF 노출 제어를 HISTORY_PAGE_ON 중심으로 일원화해 기능별 운영 제어를 효율화 |
| 관련 페이지 / Surface | My MINI / History / Favorite / Recommendation / Feature Flag |
| 관련 범위 | - |
| 상태 | `RELEASE` / target `26.5.0` / done backfill note |

## 2. Spec Index

| Path | Page / Surface | Spec No | 항목 | 비고 |
| --- | --- | --- | --- | --- |
| Source Section | My MINI / History / Favorite / Recommendation / Feature Flag | `001` | 목적 | MINI/LIFF 노출 제어를 HISTORY_PAGE_ON 중심으로 일원화해 기능별 운영 제어를 효율화 |
| Source Section | My MINI / History / Favorite / Recommendation / Feature Flag | `002` | 문제점 | MINI Tab 내 표시하는 MINI/LIFF에 관한 On/Off 제어를 기능별로 수행하지 못함 |
| Source Section | My MINI / History / Favorite / Recommendation / Feature Flag | `003` | 솔루션 | 각 기능별 Feature Flag를 형성해 목적에 맞게 MINI/LIFF 노출을 On/Off 제어 |
| Source Section | My MINI / History / Favorite / Recommendation / Feature Flag | `004` | 기대 효과 | 히스토리, 즐겨찾기, 추천 각 기능별로 노출을 원하지 않는 MINI/LIFF를 개별 ON/OFF 처리 가능 |
| Source Section | My MINI / History / Favorite / Recommendation / Feature Flag | `005` | 릴리즈 | HISTORY_PAGE_ON Feature Flag 일원화 릴리즈: 2026-04-22 |

## 3. Detailed Specs

### Spec 001. 목적

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | My MINI / History / Favorite / Recommendation / Feature Flag |
| 유저 액션 / 트리거 | My MINI history feature flag unification 범위 기능을 정리하거나 확인할 때 |
| 기본 동작 | MINI/LIFF 노출 제어를 HISTORY_PAGE_ON 중심으로 일원화해 기능별 운영 제어를 효율화 |
| 정책 | source section 참조 |
| 예외 / 에러 | 없음 |
| XLT / Message | 없음 |
| 비고 / History | target `26.5.0` / MHP 중심 일원화로 히스토리/즐겨찾기/추천 기능별 MINI/LIFF 제어 효율화, 4/23 LIFF 5건 추가 완료 |

#### Source Highlights

MINI/LIFF 노출 제어를 `HISTORY_PAGE_ON` 중심으로 일원화해 기능별 운영 제어를 효율화

### Spec 002. 문제점

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | My MINI / History / Favorite / Recommendation / Feature Flag |
| 유저 액션 / 트리거 | 기존 동작의 pain point나 제약을 검토할 때 |
| 기본 동작 | MINI Tab 내 표시하는 MINI/LIFF에 관한 On/Off 제어를 기능별로 수행하지 못함 |
| 정책 | 하나의 Feature Flag가 여러 기능을 동시에 지원해 운영 목적별 제어가 어려움 |
| 예외 / 에러 | 없음 |
| XLT / Message | 없음 |
| 비고 / History | target `26.5.0` / MHP 중심 일원화로 히스토리/즐겨찾기/추천 기능별 MINI/LIFF 제어 효율화, 4/23 LIFF 5건 추가 완료 |

#### Source Highlights

- MINI Tab 내 표시하는 MINI/LIFF에 관한 On/Off 제어를 기능별로 수행하지 못함
- 하나의 Feature Flag가 여러 기능을 동시에 지원해 운영 목적별 제어가 어려움

### Spec 003. 솔루션

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | My MINI / History / Favorite / Recommendation / Feature Flag |
| 유저 액션 / 트리거 | 해당 기능의 동작 규칙이나 운영 정책을 설계·검토할 때 |
| 기본 동작 | 각 기능별 Feature Flag를 형성해 목적에 맞게 MINI/LIFF 노출을 On/Off 제어 |
| 정책 | 운영 방향을 MINI_HISTORY_PAGE 중심으로 일원화 |
| 예외 / 에러 | 없음 |
| XLT / Message | 없음 |
| 비고 / History | target `26.5.0` / MHP 중심 일원화로 히스토리/즐겨찾기/추천 기능별 MINI/LIFF 제어 효율화, 4/23 LIFF 5건 추가 완료 |

#### Source Highlights

- 각 기능별 Feature Flag를 형성해 목적에 맞게 MINI/LIFF 노출을 On/Off 제어
- 운영 방향을 `MINI_HISTORY_PAGE` 중심으로 일원화

### Spec 004. 기대 효과

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | My MINI / History / Favorite / Recommendation / Feature Flag |
| 유저 액션 / 트리거 | release 후 성과와 영향도를 확인할 때 |
| 기본 동작 | 히스토리, 즐겨찾기, 추천 각 기능별로 노출을 원하지 않는 MINI/LIFF를 개별 ON/OFF 처리 가능 |
| 정책 | 각 기능별 Feature Flag로 운영 환경 변화에 맞춰 즉시 제어 가능 / My MINI 내 LIFF 추가 표시를 위한 운영 환경 조성 |
| 예외 / 에러 | 없음 |
| XLT / Message | 없음 |
| 비고 / History | target `26.5.0` / MHP 중심 일원화로 히스토리/즐겨찾기/추천 기능별 MINI/LIFF 제어 효율화, 4/23 LIFF 5건 추가 완료 |

#### Source Highlights

- 히스토리, 즐겨찾기, 추천 각 기능별로 노출을 원하지 않는 MINI/LIFF를 개별 ON/OFF 처리 가능
- 각 기능별 Feature Flag로 운영 환경 변화에 맞춰 즉시 제어 가능
- My MINI 내 LIFF 추가 표시를 위한 운영 환경 조성

### Spec 005. 릴리즈

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | My MINI / History / Favorite / Recommendation / Feature Flag |
| 유저 액션 / 트리거 | 배포 시점, rollout 조건, 후속 운영 이력을 확인할 때 |
| 기본 동작 | HISTORY_PAGE_ON Feature Flag 일원화 릴리즈: 2026-04-22 |
| 정책 | LIFF 5건 추가 완료: 2026-04-23 / _마지막 확인: 2026-05-11_ |
| 예외 / 에러 | 없음 |
| XLT / Message | 없음 |
| 비고 / History | target `26.5.0` / MHP 중심 일원화로 히스토리/즐겨찾기/추천 기능별 MINI/LIFF 제어 효율화, 4/23 LIFF 5건 추가 완료 |

#### Source Highlights

- `HISTORY_PAGE_ON` Feature Flag 일원화 릴리즈: 2026-04-22
- LIFF 5건 추가 완료: 2026-04-23

_마지막 확인: 2026-05-11_

## 4. Related Notes

- category hub: [README.md](README.md)
- source project: [history-page-on-feature-flag-unification.md](/Users/user/mini-pm-docs/팀공통/projects/done/history-page-on-feature-flag-unification.md)
- related core spec: [05-history-redirection.md](05-history-redirection.md)
- primary wiki: `https://wiki.workers-hub.com/display/CommunicationCompany/4.+FY26+Completed+Projects`
- release analysis: `https://wiki.workers-hub.com/display/CommunicationCompany/4.+FY26+Completed+Projects`
- release summary: MHP 중심 일원화로 히스토리/즐겨찾기/추천 기능별 MINI/LIFF 제어 효율화, 4/23 LIFF 5건 추가 완료
- jira: -
---

## 日本語訳

> 多国籍チームで参照しやすいように追加した日本語要約です。仕様判断では、上部の原文と最新の担当チーム確認を優先してください。

### 概要

My MINI の History/Favorite/Recommendation における MINI/LIFF 表示制御を、機能別 feature flag と `MINI_HISTORY_PAGE` 中心の運用に整理するためのメモです。

### 確認ポイント

- 対象 Surface は My MINI、History、Favorite、Recommendation、Feature Flag です。
- 課題は、MINI Tab 内で表示する MINI/LIFF を機能別に ON/OFF 制御できなかったことです。
- 方針は各機能別 feature flag を用意し、目的に応じて MINI/LIFF 表示を制御することです。
- 期待効果は、History/Favorite/Recommendation ごとに非表示にしたい MINI/LIFF を個別制御できることです。
- release は `2026-04-22`、LIFF 5件追加は `2026-04-23` 完了として記録されています。
