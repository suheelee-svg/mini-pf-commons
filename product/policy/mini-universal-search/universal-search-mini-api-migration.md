---
title: "Universal Search MINI API Migration"
owner: Jean.sjkim
last_updated: 2026-06-17
name: "Universal Search MINI API Migration"
status: "release"
category: "mini-universal-search"
wikiurl: "https://wiki.workers-hub.com/display/CommunicationCompany/MINI+PF+-+Universal+Search_+MINI+API+Migration_API_Specification"
---

# Universal Search MINI API Migration

## 0. Quick Reference

| 항목 | 내용 |
| --- | --- |
| Source Project File | [universal-search-mini-api-migration.md](/Users/user/mini-pm-docs/팀공통/projects/done/universal-search-mini-api-migration.md) |
| Category Hub | [README.md](README.md) |
| Category | `mini-universal-search` |
| Related Core Spec | [04-roadmap-and-constraints.md](04-roadmap-and-constraints.md) |
| Target / Release | `2026-04-30` |
| Date Range | `2025-11-03 ~ 2026-04-30` |
| Primary Link | `https://wiki.workers-hub.com/display/CommunicationCompany/MINI+PF+-+Universal+Search_+MINI+API+Migration_API_Specification` |
| Release Analysis | - |
| Expected Impact | SLM 의존도 축소와 MINI API 기반 Universal Search 검색/추천 운영 기반 확보 |
| Keywords | `universal search`, `MINI API`, `SLM migration`, `sync` |

## 1. Scenario Scope

| 항목 | 내용 |
| --- | --- |
| 시나리오 / 기능 | Universal Search MINI API migration |
| 목적 | 솔루션: Universal Search의 MINI 결과/추천 노출을 위한 MINI API specification과 개발을 완료하고, SLM 및 일부 LIFF 데이터를 MINI PF 저장소로 동기화하는 구조를 정의함. |
| 관련 페이지 / Surface | Universal Search / MINI API / Search Result / Recommendation / Data Sync |
| 관련 범위 | Universal Search의 MINI 결과/추천을 SLM 중심 구조에서 MINI API 중심 구조로 전환하는 API 요구사항 정의 / 검색 ON/OFF (SLM)와 검색 ON/OFF (Dev Center)가 모두 ON일 때만 검색 결과를 노출하는… |
| 상태 | `RELEASE` / target `2026-04-30` / done backfill note |

## 2. Spec Index

| Path | Page / Surface | Spec No | 항목 | 비고 |
| --- | --- | --- | --- | --- |
| Source Section | Universal Search / MINI API / Search Result / Recommendation / Data Sync | `001` | 개요 | 문제점: Universal Search를 MINI App의 주요 유입 채널로 강화하려 했지만, 검색 결과와 추천 운영이 SLM에… |
| Source Section | Universal Search / MINI API / Search Result / Recommendation / Data Sync | `002` | 핵심 범위 | Universal Search의 MINI 결과/추천을 SLM 중심 구조에서 MINI API 중심 구조로 전환하는 API 요구사항… |
| Source Section | Universal Search / MINI API / Search Result / Recommendation / Data Sync | `003` | 기대 효과 | Universal Search의 MINI 검색/추천 운영에서 SLM 의존도를 낮추고 MINI 측 제어권을 확대 |
| Source Section | Universal Search / MINI API / Search Result / Recommendation / Data Sync | `004` | 관리 메모 | Service PM Jira: LINEPLAN-82463 |

## 3. Detailed Specs

### Spec 001. 개요

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Universal Search / MINI API / Search Result / Recommendation / Data Sync |
| 유저 액션 / 트리거 | Universal Search MINI API migration 범위 기능을 정리하거나 확인할 때 |
| 기본 동작 | 문제점: Universal Search를 MINI App의 주요 유입 채널로 강화하려 했지만, 검색 결과와 추천 운영이 SLM에 의존해 구조적 제약과 운영 유연성 한계가 있었음. |
| 정책 | 솔루션: Universal Search의 MINI 결과/추천 노출을 위한 MINI API specification과 개발을 완료하고, SLM 및 일부 LIFF 데이터를 MINI PF 저장소로 동기화하는 구조를 정의함. / 완료 관리 기준: 위키 상태… |
| 예외 / 에러 | 없음 |
| XLT / Message | 없음 |
| 비고 / History | target `2026-04-30` / Universal Search용 MINI API specification 및 개발 완료, SLM 의존도 축소 기반 확보 (API 배포는 Phase 2 프로젝트로 진행 예정) |

#### Source Highlights

- **문제점**: Universal Search를 MINI App의 주요 유입 채널로 강화하려 했지만, 검색 결과와 추천 운영이 SLM에 의존해 구조적 제약과 운영 유연성 한계가 있었음.
- **솔루션**: Universal Search의 MINI 결과/추천 노출을 위한 MINI API specification과 개발을 완료하고, SLM 및 일부 LIFF 데이터를 MINI PF 저장소로 동기화하는 구조를 정의함.
- **완료 관리 기준**: 위키 상태는 `DONE`이며, 팀공통 `done` 버킷에는 API 개발 완료 기준으로 보관한다. 실제 API 배포 및 런타임 트래픽 전환은 본 프로젝트의 직접 범위에 포함하지 않는다.

### Spec 002. 핵심 범위

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Universal Search / MINI API / Search Result / Recommendation / Data Sync |
| 유저 액션 / 트리거 | 해당 기능의 동작 규칙이나 운영 정책을 설계·검토할 때 |
| 기본 동작 | Universal Search의 MINI 결과/추천을 SLM 중심 구조에서 MINI API 중심 구조로 전환하는 API 요구사항 정의 |
| 정책 | 검색 ON/OFF (SLM)와 검색 ON/OFF (Dev Center)가 모두 ON일 때만 검색 결과를 노출하는 정책 정의 / 검색 키워드, 검색 ON/OFF 설정, 기타 메타 정보를 MINI API 저장소로 동기화하는 배치 구조 정의 |
| 예외 / 에러 | Family Service는 일일 배치 복사, MINI App/LIFF는 일부 항목 제외 대부분 실시간 동기화하는 기준 정리 |
| XLT / Message | 없음 |
| 비고 / History | target `2026-04-30` / Universal Search용 MINI API specification 및 개발 완료, SLM 의존도 축소 기반 확보 (API 배포는 Phase 2 프로젝트로 진행 예정) |

#### Source Highlights

- Universal Search의 MINI 결과/추천을 `SLM` 중심 구조에서 `MINI API` 중심 구조로 전환하는 API 요구사항 정의
- `검색 ON/OFF (SLM)`와 `검색 ON/OFF (Dev Center)`가 모두 `ON`일 때만 검색 결과를 노출하는 정책 정의
- 검색 키워드, 검색 ON/OFF 설정, 기타 메타 정보를 MINI API 저장소로 동기화하는 배치 구조 정의
- `Family Service`는 일일 배치 복사, `MINI App`/`LIFF`는 일부 항목 제외 대부분 실시간 동기화하는 기준 정리
- SLM과 LIFF 양쪽에 중복 보유한 name/description 등 데이터는 `LIFF` 기준으로 일원화하는 처리 원칙 정리
- `Family Service Description`의 SLM → LIFF 마이그레이션 필요 사항 반영
- 추천 MINI는 기존 `WalletTab / MiniTab` 추천 API를 활용하는 방향으로 정리

### Spec 003. 기대 효과

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Universal Search / MINI API / Search Result / Recommendation / Data Sync |
| 유저 액션 / 트리거 | release 후 성과와 영향도를 확인할 때 |
| 기본 동작 | Universal Search의 MINI 검색/추천 운영에서 SLM 의존도를 낮추고 MINI 측 제어권을 확대 |
| 정책 | 검색 결과 및 추천 운영 변경 시 타 조직 협의 부담을 줄여 운영 유연성 확보 / 데이터 소스 일원화로 name/description 다국어 정합성 리스크 완화 |
| 예외 / 에러 | 데이터 소스 일원화로 name/description 다국어 정합성 리스크 완화 |
| XLT / Message | 없음 |
| 비고 / History | target `2026-04-30` / Universal Search용 MINI API specification 및 개발 완료, SLM 의존도 축소 기반 확보 (API 배포는 Phase 2 프로젝트로 진행 예정) |

#### Source Highlights

- Universal Search의 MINI 검색/추천 운영에서 SLM 의존도를 낮추고 MINI 측 제어권을 확대
- 검색 결과 및 추천 운영 변경 시 타 조직 협의 부담을 줄여 운영 유연성 확보
- 데이터 소스 일원화로 name/description 다국어 정합성 리스크 완화
- Universal Search Phase 2의 검색 결과 고도화와 추천 운영 개편을 위한 API 기반 확보

### Spec 004. 관리 메모

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Universal Search / MINI API / Search Result / Recommendation / Data Sync |
| 유저 액션 / 트리거 | Universal Search MINI API migration 범위 기능을 정리하거나 확인할 때 |
| 기본 동작 | Service PM Jira: LINEPLAN-82463 |
| 정책 | MINI PF Jira: MINIPF-103 / Confluence 원문 Project Information 기준 상태는 Green DONE |
| 예외 / 에러 | 없음 |
| XLT / Message | 없음 |
| 비고 / History | target `2026-04-30` / Universal Search용 MINI API specification 및 개발 완료, SLM 의존도 축소 기반 확보 (API 배포는 Phase 2 프로젝트로 진행 예정) |

#### Source Highlights

- Service PM Jira: `LINEPLAN-82463`
- MINI PF Jira: `MINIPF-103`
- Confluence 원문 `Project Information` 기준 상태는 `Green DONE`
- Target Version은 로컬 관리 기준 `2026-04-30`으로 정리
- PIA 항목에는 `SLM 등록 정보 기반 유저 행동 분석 시 DD 추가 리뷰 필요` 메모가 남아 있음

## 4. Related Notes

- category hub: [README.md](README.md)
- source project: [universal-search-mini-api-migration.md](/Users/user/mini-pm-docs/팀공통/projects/done/universal-search-mini-api-migration.md)
- related core spec: [04-roadmap-and-constraints.md](04-roadmap-and-constraints.md)
- primary wiki: `https://wiki.workers-hub.com/display/CommunicationCompany/MINI+PF+-+Universal+Search_+MINI+API+Migration_API_Specification`
- release analysis: -
- release summary: Universal Search용 MINI API specification 및 개발 완료, SLM 의존도 축소 기반 확보 (API 배포는 Phase 2 프로젝트로 진행 예정)
- jira: -
---

## 日本語訳

> 多国籍チームで参照しやすいように追加した日本語要約です。仕様判断では、上部の原文と最新の担当チーム確認を優先してください。

### 概要

Universal Search の MINI result/recommendation を SLM 中心構造から MINI API 中心構造へ移行するための release note です。

### 確認ポイント

- 対象 Surface は Universal Search、MINI API、Search Result、Recommendation、Data Sync です。
- 課題は Search result/recommendation 運用が SLM に依存し、構造的制約と運用柔軟性の限界があったことです。
- 方針は Universal Search 用 MINI API specification と開発を完了し、SLM および一部 LIFF data を MINI PF repository に同期する構造を定義することです。
- 検索 ON/OFF は SLM と Dev Center の両方が ON の場合のみ search result を表示します。
- Family Service は daily batch copy、MINI App/LIFF は一部項目を除きほぼ real-time sync を基準にします。
- target は `2026-04-30` で、API deployment は Phase 2 project として進める予定です。
