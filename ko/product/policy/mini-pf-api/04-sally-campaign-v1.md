---
title: "Sally Campaign v1 Support"
owner: Jean.sjkim
last_updated: 2026-06-17
name: "MINI Tab - Specification"
status: "release"
category: "mini-pf-api"
wikiurl: "https://wiki.workers-hub.com/pages/viewpage.action?pageId=3633675032"
---

# Sally Campaign v1 Support

## 0. Quick Reference

| 항목 | 내용 |
| --- | --- |
| Parent Folder | `mini-pf-api` |
| Primary Source | `pageId=3633675032` |
| Keywords | `sally`, `subEventId`, `participation API`, `POST`, `3001`, `1008`, `1012`, `consent` |
| 목적 | Sally v1에서 MINI 유입을 미션 완료로 처리하는 규칙을 단독 문서로 찾기 |

## 1. Scenario Scope

| 항목 | 내용 |
| --- | --- |
| 시나리오 / 기능 | Sally Campaign MINI mission 연동 |
| 목적 | Sally 유입을 MINI DAU 증가와 Wallet reward 지급으로 연결 |
| 관련 기능 | URL parameter / POST participation API / consent pass-through |
| 관련 경로 / 페이지 | Wallet Sally page -> MINI App / Family Service |
| 관련 플랫폼 / Surface | JP |
| 우선순위 | `P0` |

## 2. Spec Index

| Path | Page / Surface | Spec No | 항목 | 비고 |
| --- | --- | --- | --- | --- |
| Inflow | Campaign URL | `001` | `subEventId` 기반 inflow 판별 | parameter 존재 여부 |
| Mission Completion | Consent / Access | `002` | 완료 정의 | URL handoff 기준 |
| Participation API | Wallet API | `003` | POST only / duplicate 3001 | GET 제거 |
| Edge Cases | Error handling | `004` | timeout / invalid id / multi-device | code 기반 |

## 3. Detailed Specs

### Spec 001. Campaign inflow 판별

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Sally -> MINI URL |
| 유저 액션 / 트리거 | 사용자가 Sally campaign에서 MINI를 탭 |
| 기본 동작 | URL에 `liff.campaign_sub_event_id={mission ID}`가 있으면 campaign inflow로 간주 |
| 정책 | MINI PF는 parameter를 수정하지 않고 추출해서 Wallet API로 전달 |
| 예외 / 에러 | `subEventId`가 없으면 natural inflow |
| XLT / Message | 없음 |
| 비고 / History | `subEventType = MINI_APP_MISSION` 전제 |

### Spec 002. Mission 완료 정의

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Consent screen / MINI main page |
| 유저 액션 / 트리거 | 사용자가 consent를 통과하고 MINI에 진입 |
| 기본 동작 | MINI App은 `1) consent 동의 2) target URL이 LINE Client에 성공적으로 전달된 시점`을 완료로 본다 |
| 정책 | 이미 consent를 마친 유저는 동의 화면이 없어도 `subEventId`만 있으면 동일하게 POST를 보냄 |
| 예외 / 에러 | 실제 첫 화면 render는 MINI PF BE가 알 수 없으므로 완료 판단 기준에서 제외 |
| XLT / Message | 없음 |
| 비고 / History | Family Service는 consent 없이 URL handoff만으로 완료 |

### Spec 003. Participation API 호출

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Wallet Mission Participate API |
| 유저 액션 / 트리거 | 미션 완료 조건 충족 |
| 기본 동작 | 사전 GET 체크 없이 바로 Wallet의 POST participation API 호출 |
| 정책 | Wallet이 duplicate를 판정하고, `3001`은 MINI PF가 중복으로 무시 |
| 예외 / 에러 | 중복이 아니면 Wallet이 stamp/point를 부여 |
| XLT / Message | 없음 |
| 비고 / History | “Check Participated GET”은 최종 스펙에서 제거 |

### Spec 004. Edge case

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Campaign participation |
| 유저 액션 / 트리거 | consent 후 drop, timeout, invalid id, multi-device access |
| 기본 동작 | consent 후 URL handoff까지 성공하면 화면 render를 확인하지 못해도 success로 처리 |
| 정책 | timeout/error로 main screen 진입 실패 시 미완료, refresh 후 성공하면 완료 |
| 예외 / 에러 | expired campaign=`1008`, invalid `subEventId`=`1012`는 natural inflow, 같은 MID의 multi-device는 duplicate |
| XLT / Message | 없음 |
| 비고 / History | Wallet server가 eligibility와 duplication의 최종 판단 주체 |
---

## 日本語訳

> 多国籍チームで参照しやすいように追加した日本語訳です。仕様判断では、上部の原文と最新の担当チーム確認を優先してください。

#Sally Campaign v1 サポート

## 0. Quick Reference

|アイテム|コンテンツ|
| --- | --- |
| Parent Folder | `mini-pf-api` |
| Primary Source | 「pageId = 3633675032」|
|キーワード`sally`、`subEventId`、`participation API`、`POST`、`3001`、`1008`、`1012`、`consent` |
|目的| Sally v1でMINIの流入をミッション完了として扱うためのルールを単独の文書として見つける

## 1. Scenario Scope

|アイテム|コンテンツ|
| --- | --- |
|シナリオ/機能| Sally Campaign MINI mission 連動
|目的| Sallyの流入をMINI DAUの増加とウォレットリワード支払いにリンクする
|関連機能| URL parameter / POST participation API / consent pass-through |
|関連パス/ページ| Wallet Sally page -> MINIアプリ/ファミリーサービス|
|関連プラットフォーム/ Surface | JP |
|優先順位「P0」|

## 2. Spec Index

| Path | Page / Surface | Spec No |アイテム|備考
| --- | --- | --- | --- | --- |
| Inflow | Campaign URL | `001` | `subEventId`ベースのインフロー判別|パラメータの有無
| Mission Completion | Consent / Access | `002` |完了定義| URLハンドオフ基準|
| Participation API | Wallet API | `003` | POST only / duplicate 3001 | GETを削除
| Edge Cases |エラーハンドリング| `004` | timeout / invalid id / multi-device |コードベース|

## 3. Detailed Specs

### Spec 001. Campaign inflow 判別

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | Sally -> MINI URL |
|ユーザーアクション/トリガーユーザーがSally campaignでMINIをタップ
|基本動作URLに `liff.campaign_sub_event_id={mission ID}`が含まれている場合は、campaign inflowと見なされます。
|ポリシー| MINI PFはパラメータを変更せずに抽出してWallet APIに渡します。
|例外/エラー| `subEventId`がない場合は、自然インフロー|
| XLT /メッセージ|なし
|備考/歴史`subEventType = MINI_APP_MISSION`前提|

### Spec 002. Mission完了定義|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | Consent screen / MINIメインページ|
|ユーザーアクション/トリガーユーザーがconsentを通過し、MINIに入る
|基本動作MINIアプリは `1）consent同意2）ターゲットURLがLINE Clientに正常に配信された時点を完了と見ます。
|ポリシー|すでにconsentを終えたユーザーは、同意画面がなくても`subEventId`だけあれば同じようにPOSTを送る
|例外/エラー|実際の最初の画面レンダリングはMINI PF BEが不明であるため、完了判断基準から除外されます。
| XLT /メッセージ|なし
|備考/歴史Family ServiceはconsentなしでURL handoffのみで完了

### Spec 003. Participation API 呼び出し

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | Wallet Mission Participate API |
|ユーザーアクション/トリガーミッション完了条件を満たす
|基本動作辞書GETチェックなしでWalletのPOST participation APIを呼び出す
|ポリシー| Walletがデュプリケートを決定し、「3001」はMINI PFが重複して無視されます。
|例外/エラー|重複していない場合、ウォレットはスタンプ/ポイントを与えます。
| XLT /メッセージ|なし
|備考/歴史「Check Participated GET」は最終仕様から削除

### Spec 004. Edge case

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | Campaign participation |
|ユーザーアクション/トリガーconsent後drop、timeout、invalid id、マルチデバイスアクセス|
|基本動作consent後にURL handoffまで成功すると、画面レンダリングを確認できなくてもsuccessで処理
|ポリシー| timeout / errorでmain screenエントリに失敗した場合は未完了、refresh後に成功すると完了
|例外/エラー| expired campaign=`1008`, invalid `subEventId`=`1012` は natural inflow, 同じ MID の multi-device は duplicate
| XLT /メッセージ|なし
|備考/歴史ウォレットサーバーがエリジビリティとデュプリケーションの最終判断主体
