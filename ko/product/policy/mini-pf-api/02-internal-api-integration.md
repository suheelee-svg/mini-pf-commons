---
title: "MINI Internal API Integration"
owner: Jean.sjkim
last_updated: 2026-06-17
name: "MINI Tab - Specification"
status: "release"
category: "mini-pf-api"
wikiurl: "https://wiki.workers-hub.com/pages/viewpage.action?pageId=3472517338"
---

# MINI Internal API Integration

## 0. Quick Reference

| 항목 | 내용 |
| --- | --- |
| Parent Folder | `mini-pf-api` |
| Primary Source | `pageId=3472517338` |
| Keywords | `internal api`, `categories`, `Athenz`, `domain`, `group`, `analyticsTag` |
| 목적 | MINI Internal API 연동 조건과 인증 방식을 바로 찾기 |

## 1. Scenario Scope

| 항목 | 내용 |
| --- | --- |
| 시나리오 / 기능 | Wallet 등 내부 서비스의 MINI API 연동 |
| 목적 | 카테고리/콘텐츠 데이터를 MINI PF에서 programmatic하게 제공 |
| 관련 기능 | Categories API / Athenz auth |
| 관련 경로 / 페이지 | Internal API / Wallet |
| 관련 플랫폼 / Surface | Internal Service Developers |
| 우선순위 | `P0` |

## 2. Spec Index

| Path | Page / Surface | Spec No | 항목 | 비고 |
| --- | --- | --- | --- | --- |
| Endpoint | Internal API | `001` | categories API contract | query params |
| Auth | Athenz | `002` | domain / group 전달 | env 구분 |
| Consumer | Internal Service | `003` | 사용 범위 | internal only |

## 3. Detailed Specs

### Spec 001. Categories API

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | `GET /internal/mini/categories` |
| 유저 액션 / 트리거 | Wallet 같은 내부 서비스가 카테고리 목록을 요청 |
| 기본 동작 | `lang`, `region`, `maxCategories`, `maxApps`, `appsLowerLimit`, `analyticsTag`를 받아 카테고리/앱을 반환 |
| 정책 | public API가 아니라 내부 서비스용 contract로 사용 |
| 예외 / 에러 | 없음 |
| XLT / Message | 없음 |
| 비고 / History | 상세 스펙은 API portal 기준 |

### Spec 002. Athenz 인증

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Athenz |
| 유저 액션 / 트리거 | consumer가 dev/prod 권한 요청 |
| 기본 동작 | 호출 서비스는 dev/prod 각각의 `domain`과 `group` 값을 MINI PF에 전달 |
| 정책 | local/beta와 real/staging에서 domain/group naming이 다름 |
| 예외 / 에러 | env별 release/beta group이 구분됨 |
| XLT / Message | 없음 |
| 비고 / History | guide는 domain/group 공유를 선행 조건으로 명시 |

### Spec 003. 사용 범위

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Internal service integration |
| 유저 액션 / 트리거 | Wallet 등 내부 서비스가 MINI data를 사용 |
| 기본 동작 | internal service developers가 MINI categories/contents를 programmatic하게 가져갈 수 있게 지원 |
| 정책 | external/public use는 범위 밖 |
| 예외 / 에러 | 없음 |
| XLT / Message | 없음 |
| 비고 / History | 문서 status는 `Draft / Active` |
---

## 日本語訳

> 多国籍チームで参照しやすいように追加した日本語訳です。仕様判断では、上部の原文と最新の担当チーム確認を優先してください。

#MINI Internal API Integration

## 0. Quick Reference

|アイテム|コンテンツ|
| --- | --- |
| Parent Folder | `mini-pf-api` |
| Primary Source | 「pageId = 3472517338」|
|キーワード`internal api`、`categories`、`Athenz`、`domain`、`group`、`analyticsTag` |
|目的| MINI Internal API連携条件と認証方式を探す

## 1. Scenario Scope

|アイテム|コンテンツ|
| --- | --- |
|シナリオ/機能| Walletなどの内部サービスのMINI API連携
|目的|カテゴリ/コンテンツデータをMINI PFでプログラマティックに提供
|関連機能| Categories API / Athenz auth |
|関連パス/ページ| Internal API / Wallet |
|関連プラットフォーム/ Surface | Internal Service Developers |
|優先順位「P0」|

## 2. Spec Index

| Path | Page / Surface | Spec No |アイテム|備考
| --- | --- | --- | --- | --- |
|エンドポイント| Internal API | `001` | categories API contract | query params |
| Auth | Athenz | `002` |ドメイン/グループ配信| env区分|
|消費者Internal Service | `003` |使用範囲| internal only |

## 3. Detailed Specs

### Spec 001. Categories API

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | `GET /internal/mini/categories` |
|ユーザーアクション/トリガーWalletのような内部サービスがカテゴリリストを要求
|基本動作「lang」、「region」、「maxCategories」、「maxApps」、「appsLowerLimit」、「analyticsTag」を受け取り、カテゴリ/アプリを返します。
|ポリシー| public APIではなく、内部サービスのcontractとして使用|
|例外/エラー|なし
| XLT /メッセージ|なし
|備考/歴史詳細仕様はAPIポータルに基づいています。

### Spec 002. Athenz認証

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | Athenz |
|ユーザーアクション/トリガーconsumerがdev / prod権限を要求する
|基本動作呼び出しサービスはdev / prodのそれぞれの`domain`と`group`の値をMINI PFに渡します。
|ポリシー| local/betaとreal/stagingでdomain/group namingが違う
|例外/エラー| env別release / beta groupが区別される
| XLT /メッセージ|なし
|備考/歴史guideはdomain / group共有を前提条件として指定します。

### Spec 003. 使用範囲|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface |内部サービス統合|
|ユーザーアクション/トリガーWalletなどの内部サービスはMINIデータを使用します。
|基本動作internal service developersがMINI categories / contentsをprogrammaticにインポートできるようにする
|ポリシー| external/public useは範囲外です。
|例外/エラー|なし
| XLT /メッセージ|なし
|備考/歴史ドキュメントstatusは `Draft / Active` |
