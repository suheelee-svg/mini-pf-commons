---
title: "Sally Campaign Renewal"
owner: Jean.sjkim
last_updated: 2026-06-17
name: "MINI Tab - Specification"
status: "release"
category: "mini-pf-api"
wikiurl: "https://wiki.workers-hub.com/pages/viewpage.action?pageId=4109829517"
---

# Sally Campaign Renewal

## 0. Quick Reference

| 항목 | 내용 |
| --- | --- |
| Parent Folder | `mini-pf-api` |
| Primary Source | `pageId=4109829517` |
| Keywords | `sally renewal`, `liff.utm_medium`, `daily mission`, `weekly mission`, `Option A`, `campaign access` |
| 목적 | 차기 Sally Campaign의 Daily/Weekly mission 구조와 open point를 따로 찾기 |

## 1. Scenario Scope

| 항목 | 내용 |
| --- | --- |
| 시나리오 / 기능 | MINI Tab 유입을 Daily Mission으로 보는 차기 Sally Campaign |
| 목적 | Wallet이 직접 보내는 유입뿐 아니라 MINI Tab 자체 inflow를 mission으로 관리 |
| 관련 기능 | `liff.utm_medium`, daily mission, weekly mission |
| 관련 경로 / 페이지 | MINI Tab -> MINI / Wallet Campaign |
| 관련 플랫폼 / Surface | JP / `2026/08~` 검토 |
| 우선순위 | `P1` |

## 2. Spec Index

| Path | Page / Surface | Spec No | 항목 | 비고 |
| --- | --- | --- | --- | --- |
| Daily Mission | MINI Tab inflow | `001` | `liff.utm_medium` 기반 식별 | `subEventId` 없음 |
| Daily Mission | Option Review | `002` | Option A 권장 | Wallet dedupe 담당 |
| Weekly Mission | Previous Sally flow | `003` | 기존 `subEventId + POST` 유지 | v1 재사용 |
| Open Points | Planning | `004` | 미정 조건 | in progress |

## 3. Detailed Specs

### Spec 001. Daily Mission inflow 식별

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | MINI Tab inflow |
| 유저 액션 / 트리거 | 유저가 MINI Tab에서 아무 MINI App을 열기 |
| 기본 동작 | MINI PF는 `liff.utm_medium`으로 MINI Tab 유입 여부를 판별 |
| 정책 | Daily Mission에는 `subEventId`가 없으므로 `utm_medium`이 primary signal |
| 예외 / 에러 | 어떤 module까지 campaign access로 볼지는 아직 미확정 |
| XLT / Message | 없음 |
| 비고 / History | “당일 첫 방문”을 Daily Mission 기본 조건으로 검토 중 |

### Spec 002. Option A 권장안

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Daily Mission API flow |
| 유저 액션 / 트리거 | Daily Mission 조건 충족 |
| 기본 동작 | MINI Tab inflow가 감지되면 참여 여부 사전확인 없이 Wallet Campaign Server를 항상 호출 |
| 정책 | Wallet server가 MID 기준으로 dedupe와 eligibility를 담당 |
| 예외 / 에러 | non-participant도 API 호출 대상이 되므로 트래픽은 늘지만, MID list 신규 API와 추가 PIA를 피할 수 있음 |
| XLT / Message | 없음 |
| 비고 / History | 문서상 `MINI PF - Recommended` |

### Spec 003. Weekly Mission은 기존 재사용

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Weekly Mission |
| 유저 액션 / 트리거 | Wallet이 지정한 weekly mission MINI 접근 |
| 기본 동작 | `subEventId` 전달 -> POST participation API 호출 -> duplicate 3001 무시의 기존 Sally flow를 재사용 |
| 정책 | consent/access 정의도 기존 26/03 스펙과 동일 |
| 예외 / 에러 | 없음 |
| XLT / Message | 없음 |
| 비고 / History | Renewal 문서에서도 “same as previous Sally Campaign”으로 명시 |

### Spec 004. 아직 열린 조건

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Renewal planning |
| 유저 액션 / 트리거 | 스펙 확정 전 |
| 기본 동작 | planning 상태 유지 |
| 정책 | `campaign access 범위`, `Daily Mission용 subEventId 구조`, `Daily/Weekly 동시 충족 처리`가 남아 있음 |
| 예외 / 에러 | 없음 |
| XLT / Message | 없음 |
| 비고 / History | 진행 중 검토 문서이므로 최종 스펙으로 보기는 어려움 |
---

## 日本語訳

> 多国籍チームで参照しやすいように追加した日本語訳です。仕様判断では、上部の原文と最新の担当チーム確認を優先してください。

#Sally Campaign Renewal

## 0. Quick Reference

|アイテム|コンテンツ|
| --- | --- |
| Parent Folder | `mini-pf-api` |
| Primary Source | 「pageId = 4109829517」|
|キーワード「sally renewal」、「liff.utm_medium」、「daily mission」、「weekly mission」、「Option A」、「campaign access」
|目的|次期Sally Campaignのデイリー/ウィークリーミッション構造とオープンポイントを別々に探す

## 1. Scenario Scope

|アイテム|コンテンツ|
| --- | --- |
|シナリオ/機能| MINI Tabの流入をDaily Missionと見る次期Sally Campaign | REVOLVE
|目的|ウォレットが直接送る流入だけでなく、MINIタブ自体のインフローをmissionとして管理
|関連機能| `liff.utm_medium`、daily mission、weekly mission |
|関連パス/ページ| MINI Tab -> MINI / Wallet Campaign |マウサー
|関連プラットフォーム/ Surface | JP / `2026/08〜`レビュー|
|優先順位「P1」|

## 2. Spec Index

| Path | Page / Surface | Spec No |アイテム|備考
| --- | --- | --- | --- | --- |
|デイリーミッションMINI Tab inflow | `001` | `liff.utm_medium`ベースの識別| `subEventId`なし|
|デイリーミッションOption Review | `002` | Option A推奨| Wallet dedupe担当|
| Weekly Mission | Previous Sally flow | `003` |既存の`subEventId + POST`を維持する| v1再利用|
|オープンポイント| Planning | `004` |未定条件| in progress |

## 3. Detailed Specs

### Spec 001. Daily Mission inflowの識別

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | MINI Tab inflow |
|ユーザーアクション/トリガーユーザーがMINIタブでMINIアプリを開く
|基本動作MINI PFは `l​​iff.utm_medium`でMINI Tabを流入するかどうかを決定します。
|ポリシー| Daily Missionには `subEventId`がないので、 `utm_medium`はprimary signal |
|例外/エラー|どのモジュールまで campaign access で見られるかはまだ未確定
| XLT /メッセージ|なし
|備考/歴史「当日初訪問」をDaily Missionの基本条件としてレビュー中

### Spec 002. Option A 推奨事項|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | Daily Mission APIフロー|
|ユーザーアクション/トリガーデイリーミッション条件を満たす
|基本動作MINI Tabインフローが検出されたときに参加するかどうかを事前に確認せずにWallet Campaign Serverを常に呼び出す
|ポリシー|ウォレットサーバーがMIDに基づいてdedupeとeligibilityを担当
|例外/エラー| non-participantもAPI呼び出しの対象となるため、トラフィックは増加しますが、MID listの新しいAPIと追加のPIAを回避できます。
| XLT /メッセージ|なし
|備考/歴史ドキュメント上「MINI PF - Recommended」|

### Spec 003. Weekly Missionは既存の再利用

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | Weekly Mission |
|ユーザーアクション/トリガーウォレットが指定したweekly mission MINIアプローチ
|基本動作`subEventId`渡す - > POST participation API呼び出し - > duplicate 3001無視の既存のSally flowを再利用する
|ポリシー| consent / access定義も既存の26/03仕様と同じです。
|例外/エラー|なし
| XLT /メッセージ|なし
|備考/歴史Renewal文書でも「same as previous Sally Campaign」と明記

### Spec 004. まだ開いている条件

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | Renewal planning |
|ユーザーアクション/トリガースペック確定前
|基本動作プランニング状態を維持
|ポリシー| 「campaign access range」、「Daily Mission用のsubEventId構造」、「Daily / Weekly同時満たす処理」が残ります。
|例外/エラー|なし
| XLT /メッセージ|なし
|備考/歴史進行中のレビュー文書なので最終仕様で見るのは難しい
