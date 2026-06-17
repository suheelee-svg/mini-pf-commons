---
title: "MINI App History Redirection Logic"
owner: Jean.sjkim
last_updated: 2026-06-17
name: "MINI Tab - Specification"
status: "release"
category: "mini-pf-api"
wikiurl: "https://wiki.workers-hub.com/pages/viewpage.action?pageId=3365002101"
---

# MINI App History Redirection Logic

## 0. Quick Reference

| 항목 | 내용 |
| --- | --- |
| Parent Folder | `mini-pf-api` |
| Primary Source | `pageId=3365002101` |
| Related Support | `4105833219` |
| Keywords | `history redirection`, `liff.preferCachedInstance`, `12시간`, `OA LIFF`, `PIA`, `preferCachedInstance` |
| 목적 | My MINI History에서 last viewed restore 동작과 guardrail을 단독 문서로 찾기 |

## 1. Scenario Scope

| 항목 | 내용 |
| --- | --- |
| 시나리오 / 기능 | My MINI History에서 마지막 본 페이지 복귀 |
| 목적 | top page reset을 줄이고 task continuity를 유지 |
| 관련 기능 | last viewed restore / server parameter injection / client guardrail |
| 관련 경로 / 페이지 | MINI Tab `Your MINI Apps` History |
| 관련 플랫폼 / Surface | MINI Tab / LIFF Browser |
| 우선순위 | `P0` |

## 2. Spec Index

| Path | Page / Surface | Spec No | 항목 | 비고 |
| --- | --- | --- | --- | --- |
| Redirect Scope | My MINI History | `001` | 12시간 이내 복귀 | no cache면 top page |
| Server Injection | MINI PF BE | `002` | `liff.preferCachedInstance=true` | client URL 수정 없음 |
| Guardrail | OA LIFF / LIFF context | `003` | OA 제외 + client block | PIA driven |
| Limitation | Context-dependent MINI | `004` | table order / offline 예외 | CP 대응 필요 |

## 3. Detailed Specs

### Spec 001. 12시간 이내 last viewed restore

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | My MINI History |
| 유저 액션 / 트리거 | 유저가 history에서 특정 MINI를 다시 열기 |
| 기본 동작 | active `WebView instance`가 살아 있으면 마지막 본 페이지로 복귀하고, 없으면 top page로 fallback |
| 정책 | 기준은 `12시간 이내 active instance` |
| 예외 / 에러 | 12시간 경과 또는 cache 조기 소멸 시 top page 복귀 |
| XLT / Message | 없음 |
| 비고 / History | table-order 같은 context 의존 MINI는 별도 UX 한계가 남음 |

### Spec 002. 서버 주도 parameter injection

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | MINI PF BE / History API |
| 유저 액션 / 트리거 | MINI Tab이 history list를 요청 |
| 기본 동작 | client는 표준 URL을 호출하고, MINI PF BE가 응답 URL에 `liff.preferCachedInstance=true`를 inject |
| 정책 | older version에도 parameter가 붙을 수 있으나 `liff.` prefix라 CP 콘텐츠에는 영향이 없다고 판단 |
| 예외 / 에러 | parameter presence만으로 redirect를 허용하지는 않음 |
| XLT / Message | 없음 |
| 비고 / History | client 개조안보다 server-side inject안이 최종 채택 |

### Spec 003. PIA-driven guardrail

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | OA LIFF / generic LIFF / client redirect |
| 유저 액션 / 트리거 | redirect/session resume 조건이 충족된 것처럼 보여도 |
| 기본 동작 | OA LIFF는 BE filtering으로 제외하고, client는 LIFF context를 감지하면 session-resume parameter를 무시 |
| 정책 | `Backend parameter presence`는 trigger candidate일 뿐 충분조건이 아님 |
| 예외 / 에러 | Coupon / ShopCard / Membership 같은 OA LIFF는 shared LIFF ID 때문에 restore 금지 |
| XLT / Message | 없음 |
| 비고 / History | `parameter O + LIFF = block`, `parameter O + non-LIFF = allow` |

### Spec 004. 범위 밖 케이스

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Table order / other offline MINI |
| 유저 액션 / 트리거 | context-dependent MINI를 history에서 다시 열기 |
| 기본 동작 | active instance가 없으면 top page fallback |
| 정책 | CP가 별도 대체 landing page를 제공해야 완전한 UX가 됨 |
| 예외 / 에러 | known category 기준 약 6% 수준이라 전체 개선 효과에는 제한적 영향으로 판단 |
| XLT / Message | 없음 |
| 비고 / History | 자세한 PIA 배경은 `pageId=4105833219` 참고 |
---

## 日本語訳

> 多国籍チームで参照しやすいように追加した日本語訳です。仕様判断では、上部の原文と最新の担当チーム確認を優先してください。

#MINI App History Redirection Logic

## 0. Quick Reference

|アイテム|コンテンツ|
| --- | --- |
| Parent Folder | `mini-pf-api` |
| Primary Source | 「pageId = 3365002101」|
| Related Support | 「4105833219」|
|キーワード「history redirection」、「liff.preferCachedInstance」、「12時間」、「OA LIFF」、「PIA」、「preferCachedInstance」
|目的| My MINI Historyで最後に閲覧された restore アクションと guardrail を単独ドキュメントとして検索

## 1. Scenario Scope

|アイテム|コンテンツ|
| --- | --- |
|シナリオ/機能| My MINI Historyから最後に見たページに戻る
|目的|トップページのリセットを減らし、タスクの継続性を維持する
|関連機能| last viewed restore / server parameter injection / client guardrail | REVOLVE
|関連パス/ページ| MINI Tab `Your MINI Apps` History |
|関連プラットフォーム/ Surface | MINI Tab / LIFF Browser |マウサー
|優先順位「P0」|

## 2. Spec Index

| Path | Page / Surface | Spec No |アイテム|備考
| --- | --- | --- | --- | --- |
| Redirect Scope | My MINI History | `001` | 12時間以内に戻る| no cacheならトップページ|
| Server Injection | MINI PF BE | `002` | `liff.preferCachedInstance=true` | client URL変更なし|
| Guardrail | OA LIFF / LIFFコンテキスト`003` | OA除外+ client block | PIAドライブ|
| Limitation | Context-dependent MINI | `004` | table order/offline 例外CP対応が必要

## 3. Detailed Specs

### Spec 001. 12時間以内にlast viewed restore

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | My MINI History |
|ユーザーアクション/トリガーユーザーが履歴で特定のMINIを再度開く
|基本動作active `WebView instance`が生きていれば最後のページに戻り、なければトップページに戻ります。
|ポリシー|基準は `12時間以内にアクティブなインスタンス` |
|例外/エラー| 12時間経過またはcache早期消滅時にトップページに戻る
| XLT /メッセージ|なし
|備考/歴史table-orderのようなコンテキスト依存MINIは別々のUX制限が残ります。

### Spec 002. サーバー主導 parameter injection|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | MINI PF BE / History API |
|ユーザーアクション/トリガーMINI Tabがhistory listを要求
|基本動作clientは標準URLを呼び出し、MINI PF BEは応答URLに `liff.preferCachedInstance = true`を入力します。
|ポリシー| older versionにもパラメータが付くことがありますが、 `liff.` prefixはCPコンテンツには影響しません。
|例外/エラー| parameter presenceだけでredirectを許可しない|
| XLT /メッセージ|なし
|備考/歴史client改造案よりserver-side inject案が最終採用

### Spec 003. PIA-driven guardrail

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | OA LIFF / generic LIFF / client redirect |
|ユーザーアクション/トリガーredirect / session resume条件が満たされているように見えます。
|基本動作OA LIFF は BE filtering 以外、client は LIFF コンテキストを検出すると session-resume パラメータを無視します。
|ポリシー| 「Backend parameter presence」はトリガー candidateだけで十分ではありません。
|例外/エラー| Coupon / ShopCard / MembershipのようなOA LIFFはshared LIFF IDのためrestoreを禁止します。
| XLT /メッセージ|なし
|備考/歴史`parameter O + LIFF = block`、 `parameter O + non-LIFF = allow` |

### Spec 004. 範囲外ケース

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface |テーブル注文/その他のオフラインMINI |
|ユーザーアクション/トリガーcontext-dependent MINIをhistoryで再度開く
|基本動作active instanceがない場合は、トップページのフォールバック|
|ポリシー| CPは別の代替ランディングページを提供する必要があり、完全なUXになります。
|例外/エラー| known category基準約6％レベルであり、全体の改善効果には制限的な影響と判断
| XLT /メッセージ|なし
|備考/歴史詳細なPIAの背景は `pageId=4105833219`
