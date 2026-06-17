---
title: "History Expansion (LIFF 5건 추가)"
owner: Jean.sjkim
last_updated: 2026-06-17
name: "History Expansion (LIFF 5건 추가)"
status: "release"
category: "mini-pf-api"
wikiurl: "https://wiki.workers-hub.com/display/CommunicationCompany/LINE+MINI+PF_MINI+Tab+History+Expansion+-+Specification"
---

# History Expansion (LIFF 5건 추가)

## 0. Quick Reference

| 항목 | 내용 |
| --- | --- |
| Source Project File | [history-expansion-liff-5.md](/Users/user/mini-pm-docs/팀공통/projects/done/history-expansion-liff-5.md) |
| Category Hub | [README.md](README.md) |
| Category | `mini-pf-api` |
| Related Core Spec | [05-history-redirection.md](05-history-redirection.md) |
| Target / Release | `26.5.0` |
| Date Range | `2026-03-01 ~ 2026-04-23` |
| Primary Link | `https://wiki.workers-hub.com/display/CommunicationCompany/LINE+MINI+PF_MINI+Tab+History+Expansion+-+Specification` |
| Release Analysis | `https://wiki.workers-hub.com/display/DataI/%5B2026-05%5D%5BApp+Update%5D+MINI+%7C+History+Expansion+in+My+MINI+Phase+2` |
| Expected Impact | - |
| Keywords | `history expansion`, `My MINI`, `LIFF`, `coverage` |

## 1. Scenario Scope

| 항목 | 내용 |
| --- | --- |
| 시나리오 / 기능 | My MINI history coverage expansion for additional LIFF apps |
| 목적 | MY MINI 히스토리 커버리지 확대 — OA LIFF 3건에 이어 추가 5건 배포 |
| 관련 페이지 / Surface | My MINI / History / LIFF / Feature Flag |
| 관련 범위 | - |
| 상태 | `RELEASE` / target `26.5.0` / done backfill note |

## 2. Spec Index

| Path | Page / Surface | Spec No | 항목 | 비고 |
| --- | --- | --- | --- | --- |
| Source Section | My MINI / History / LIFF / Feature Flag | `001` | 목적 | MY MINI 히스토리 커버리지 확대 — OA LIFF 3건에 이어 추가 5건 배포 |
| Source Section | My MINI / History / LIFF / Feature Flag | `002` | 릴리즈 | 릴리즈 완료: 2026-04-23 |
| Source Section | My MINI / History / LIFF / Feature Flag | `003` | 릴리즈 효과 분석 | 분석 위키: Phase 2 분석 위키 |
| Source Section | My MINI / History / LIFF / Feature Flag | `004` | 3rd Party LIFF 히스토리 제외 정책 확정 | 확정일: 2026-05-13 |

## 3. Detailed Specs

### Spec 001. 목적

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | My MINI / History / LIFF / Feature Flag |
| 유저 액션 / 트리거 | My MINI history coverage expansion for additional LIFF apps 범위 기능을 정리하거나 확인할 때 |
| 기본 동작 | MY MINI 히스토리 커버리지 확대 — OA LIFF 3건에 이어 추가 5건 배포 |
| 정책 | source section 참조 |
| 예외 / 에러 | 없음 |
| XLT / Message | 없음 |
| 비고 / History | target `26.5.0` / Mini_History CTR 5.1%(-0.0%p), My MINI CTR 23.5%(-1.2%p), MINI AU 624.8K(-2.6%); LIFF 5종 비중 0.1%로 영향 제한, 서비스 추가만으로는 CTR 개… |

#### Source Highlights

MY MINI 히스토리 커버리지 확대 — OA LIFF 3건에 이어 추가 5건 배포

### Spec 002. 릴리즈

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | My MINI / History / LIFF / Feature Flag |
| 유저 액션 / 트리거 | 배포 시점, rollout 조건, 후속 운영 이력을 확인할 때 |
| 기본 동작 | 릴리즈 완료: 2026-04-23 |
| 정책 | source section 참조 |
| 예외 / 에러 | 없음 |
| XLT / Message | 없음 |
| 비고 / History | target `26.5.0` / Mini_History CTR 5.1%(-0.0%p), My MINI CTR 23.5%(-1.2%p), MINI AU 624.8K(-2.6%); LIFF 5종 비중 0.1%로 영향 제한, 서비스 추가만으로는 CTR 개… |

#### Source Highlights

- 릴리즈 완료: 2026-04-23

### Spec 003. 릴리즈 효과 분석

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | My MINI / History / LIFF / Feature Flag |
| 유저 액션 / 트리거 | release 후 성과와 영향도를 확인할 때 |
| 기본 동작 | 분석 위키: Phase 2 분석 위키 |
| 정책 | 분석 기준: JP / Android only, Before 2026-04-02~04-21, After 2026-04-23~05-12 / My MINI > Mini_History CTR: 5.1%, Before 대비 -0.0%p로 유의미한 변화 없음 |
| 예외 / 에러 | 신규 LIFF 5종 CTR: 2.3%; 다만 일평균 View 4.6K, Click 0.1K, 전체 비중 0.1% 수준이라 전체 지표 기여도는 제한적 |
| XLT / Message | 없음 |
| 비고 / History | target `26.5.0` / Mini_History CTR 5.1%(-0.0%p), My MINI CTR 23.5%(-1.2%p), MINI AU 624.8K(-2.6%); LIFF 5종 비중 0.1%로 영향 제한, 서비스 추가만으로는 CTR 개… |

#### Source Highlights

- 분석 위키: [Phase 2 분석 위키](https://wiki.workers-hub.com/display/DataI/%5B2026-05%5D%5BApp+Update%5D+MINI+%7C+History+Expansion+in+My+MINI+Phase+2)
- 분석 기준: `JP / Android only`, `Before 2026-04-02~04-21`, `After 2026-04-23~05-12`
- `My MINI > Mini_History CTR`: `5.1%`, Before 대비 `-0.0%p`로 유의미한 변화 없음
- 신규 `LIFF 5종` CTR: `2.3%`; 다만 일평균 `View 4.6K`, `Click 0.1K`, 전체 비중 `0.1%` 수준이라 전체 지표 기여도는 제한적
- `My MINI` 전체 CTR: `23.5%`, Before 대비 `-1.2%p`
- `MINI AU`: 일평균 `624.8K`, Before 대비 `-2.6%`
- 시사점: 서비스 추가만으로는 `My MINI CTR` 개선에 한계가 있었고, 이후에는 노출 구조와 클릭 유도 방식 개선 같은 다른 접근이 필요함

### Spec 004. 3rd Party LIFF 히스토리 제외 정책 확정

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | My MINI / History / LIFF / Feature Flag |
| 유저 액션 / 트리거 | 해당 기능의 동작 규칙이나 운영 정책을 설계·검토할 때 |
| 기본 동작 | 확정일: 2026-05-13 |
| 정책 | 결정: 3rd Party LIFF(LINE Login Channel 기반 LIFF)를 MINI Tab 히스토리에서 제외 / 동의: 야마사키상(MINI Tab PO) + 오카모토상 동의 완료 |
| 예외 / 에러 | 결정: 3rd Party LIFF(LINE Login Channel 기반 LIFF)를 MINI Tab 히스토리에서 제외 |
| XLT / Message | 없음 |
| 비고 / History | target `26.5.0` / Mini_History CTR 5.1%(-0.0%p), My MINI CTR 23.5%(-1.2%p), MINI AU 624.8K(-2.6%); LIFF 5종 비중 0.1%로 영향 제한, 서비스 추가만으로는 CTR 개… |

#### Source Highlights

- **확정일**: 2026-05-13
- **결정**: 3rd Party LIFF(LINE Login Channel 기반 LIFF)를 MINI Tab 히스토리에서 제외
- **동의**: 야마사키상(MINI Tab PO) + 오카모토상 동의 완료
- **근거**: ① CP 데이터 동의 미취득 ② Apple 심사 리스크 ③ 상위 KPI에 유의미한 영향을 주기 어려운 트래픽 규모 (Phase 1 분석: View user 30~50명/일, Click user 5명 미만/일)
- Phase 1 분석에서 확인한 5건(LIFF #7/#12/#20/#21/#25) Feature Flag OFF 완료 (소정님)

_마지막 확인: 2026-05-19_

## 4. Related Notes

- category hub: [README.md](README.md)
- source project: [history-expansion-liff-5.md](/Users/user/mini-pm-docs/팀공통/projects/done/history-expansion-liff-5.md)
- related core spec: [05-history-redirection.md](05-history-redirection.md)
- primary wiki: `https://wiki.workers-hub.com/display/CommunicationCompany/LINE+MINI+PF_MINI+Tab+History+Expansion+-+Specification`
- release analysis: `https://wiki.workers-hub.com/display/DataI/%5B2026-05%5D%5BApp+Update%5D+MINI+%7C+History+Expansion+in+My+MINI+Phase+2`
- release summary: Mini_History CTR 5.1%(-0.0%p), My MINI CTR 23.5%(-1.2%p), MINI AU 624.8K(-2.6%); LIFF 5종 비중 0.1%로 영향 제한, 서비스 추가만으로는 CTR 개선 한계 확인
- jira: -
---

## 日本語訳

> 多国籍チームで参照しやすいように追加した日本語要約です。仕様判断では、上部の原文と最新の担当チーム確認を優先してください。

### 概要

My MINI history の対象範囲を追加 LIFF 5件へ広げた release note です。OA LIFF 3件に続く coverage expansion として整理されています。

### 確認ポイント

- 対象 Surface は My MINI、History、LIFF、Feature Flag です。
- リリース完了日は `2026-04-23` です。
- 効果分析では Mini_History CTR `5.1%`、My MINI CTR `23.5%`、MINI AU `624.8K` が記録されています。
- 追加 LIFF 5件の比率は全体の約 `0.1%` で、単純なサービス追加だけでは CTR 改善効果は限定的と判断されています。
- `2026-05-13` に 3rd Party LIFF は MINI Tab history から除外する方針が合意されています。
