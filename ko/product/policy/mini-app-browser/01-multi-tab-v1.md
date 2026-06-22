---
title: "Multi-tab v1 기준 사양"
owner: Jean.sjkim
last_updated: 2026-06-17
name: "2025 MINI App browser"
status: "release"
category: "mini-app-browser"
wikiurl: "https://wiki.workers-hub.com/pages/viewpage.action?pageId=1975822010"
---

# Multi-tab v1 기준 사양

## 0. Quick Reference

| 항목 | 내용 |
| --- | --- |
| Parent Folder | `mini-app-browser` |
| Primary Source | `pageId=1975822010` |
| Related Support | `2123003480`, `2221623884`, `2123003393`, `2123003433` |
| Keywords | `multi-tab`, `action sheet`, `snapshot`, `webview instance`, `clear all`, `empty state`, `DISABLE_MULTI_TAB` |
| 목적 | Multi-tab 1차 도입 시점의 기본 행동과 저장/복원 정책을 빠르게 찾기 |

## 1. Scenario Scope

| 항목 | 내용 |
| --- | --- |
| 시나리오 / 기능 | Multi-tab 도입 및 Action Sheet의 MINI 전용 재정의 |
| 목적 | 최근 사용 MINI의 재진입성을 높이고 Action Sheet를 MINI browsing에 맞게 정리 |
| 관련 페이지 | Header / Action Sheet / Multi-tab page |
| 관련 플랫폼 / Surface | iOS / Android / MINI LIFF Browser |
| 우선순위 | `P0` |

## 2. Spec Index

| Path | Page / Surface | Spec No | 항목 | 비고 |
| --- | --- | --- | --- | --- |
| Action Sheet Entry | Header / Action Sheet | `001` | 헤더 아이콘과 badge 정책 | 최대 `99` |
| Eligibility | Browser runtime | `002` | multi-tab 지원 대상 / 제외 대상 | config 기반 |
| Resume Model | Multi-tab list | `003` | snapshot / instance 복귀 방식 | 12시간 기준 |
| Delete / Empty | Multi-tab page | `004` | 개별 삭제 / clear all / error | current tab 제외 |

## 3. Detailed Specs

### Spec 001. Header entry와 badge

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Header / Action Sheet |
| 유저 액션 / 트리거 | 유저가 헤더 우측 action sheet 아이콘을 탭 |
| 기본 동작 | 기존 `Share` 성격 아이콘 대신 multi-tab metaphor 아이콘을 노출하고 현재 탭 개수를 숫자로 표시 |
| 정책 | 숫자 badge는 최대 `99`, action sheet header는 title 없이 close만 유지 |
| 예외 / 에러 | metadata나 일부 feature loading 이슈가 있어도 메뉴 전체는 가능한 한 유지 |
| XLT / Message | title 전용 XLT 없음 |
| 비고 / History | Multi-tab entry point 자체를 header에서 학습시키는 역할 |

### Spec 002. 지원 대상과 제외 대상

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | LIFF config / browser eligibility |
| 유저 액션 / 트리거 | 대상 MINI/LIFF가 실행됨 |
| 기본 동작 | `Full/Full-Flex + module mode OFF + DISABLE_MULTI_TAB=OFF`일 때만 multi-tab으로 동작 |
| 정책 | non-LIFF, `DISABLE_MULTI_TAB=ON`, Tall/Compact, 일부 send-message 계열은 제외하고 single tab으로 처리 |
| 예외 / 에러 | unsupported service는 기능 오류 대신 single-tab fallback으로 강등 |
| XLT / Message | empty/disabled 설명성 문구만 존재 |
| 비고 / History | product policy상 “무조건 지원”이 아니라 조건부 지원 |

### Spec 003. 저장/복귀 모델

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Multi-tab card / reopen |
| 유저 액션 / 트리거 | 최근 탭 리스트에서 특정 MINI를 선택 |
| 기본 동작 | snapshot이면 마지막 페이지로 복귀하되 back stack은 제한적이고, active `WebView instance`면 더 넓은 상태를 유지 |
| 정책 | snapshot 최대 `50`, instance 최대 `10`, 둘 다 LIFF ID 단위로 관리 |
| 예외 / 에러 | multiple LIFF sandwich, Pay LIFF, subwindow 등은 미지원 또는 OS별 예외가 남아 있음 |
| XLT / Message | 없음 |
| 비고 / History | 이후 Running MINI/History restore와 연결되는 기반 정책 |

### Spec 004. 삭제 / empty / error

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Multi-tab page |
| 유저 액션 / 트리거 | 개별 삭제, `Clear all`, empty list 진입 |
| 기본 동작 | 개별 삭제는 popup 없이 즉시 처리, `Clear all`은 confirm 후 current tab을 제외한 나머지를 삭제 |
| 정책 | empty state에서는 label과 `Clear all`을 숨기고 reorder는 지원하지 않음 |
| 예외 / 에러 | metadata DB 업데이트 실패 시 unknown error popup 노출 |
| XLT / Message | `line.miniapptabscreen.popupdesc.clearrecentlyusedhistory`, `...norecentlyusedservices`, `...unknownerror` |
| 비고 / History | current tab은 삭제 대상에서 제외 |

## 4. Related Notes

- `pageId=2123003480`: 문제 정의와 해결 근거
- `pageId=2221623884`: KPI 기준
- `pageId=2123003393`: 일정 / release checklist
- `pageId=2123003433`: known issue list
---

## 日本語訳

> 多国籍チームで参照しやすいように追加した日本語訳です。仕様判断では、上部の原文と最新の担当チーム確認を優先してください。

# Multi-tab v1 基準仕様

## 0. Quick Reference

|アイテム|コンテンツ|
| --- | --- |
| Parent Folder | `mini-app-browser` |
| Primary Source | 「pageId = 1975822010」|
| Related Support | 「2123003480」、「2221623884」、「2123003393」、「2123003433」
|キーワード`multi-tab`、`action sheet`、`snapshot`、`webview instance`、`clear all`、`empty state`、`DISABLE_MULTI_TAB` |
|目的| Multi-tab一次導入時点の基本的な行動と保存/復元ポリシーをすばやく見つける

## 1. Scenario Scope

|アイテム|コンテンツ|
| --- | --- |
|シナリオ/機能| Multi-tabの導入とAction SheetのMINI専用オーバーライド
|目的|最近使用するMINIの再進入性を高め、Action SheetをMINI browsingに合わせて整理
|関連ページ|ヘッド/アクションシート/マルチタブページ|
|関連プラットフォーム/ Surface | iOS / Android / MINI LIFF Browser |
|優先順位「P0」|

## 2. Spec Index

| Path | Page / Surface | Spec No |アイテム|備考
| --- | --- | --- | --- | --- |
|アクションシートエントリー|ヘッド/アクションシート| `001` |ヘッダーアイコンとバッジポリシー|最大 `99` |
| Eligibility |ブラウザランタイム| `002` |マルチタブサポート対象/除外対象| configベース|
| Resume Model |マルチタブリスト| `003` | snapshot / instance復帰方式| 12時間基準|
| Delete / Empty |マルチタブページ| `004` |個々の削除/ clear all / error | current tabを除く

## 3. Detailed Specs

### Spec 001. Header entry と badge

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface |ヘッド/アクションシート|
|ユーザーアクション/トリガーユーザーがヘッダー右アクションシートアイコンをタップします。
|基本動作既存の `Share` 個性アイコンの代わりにマルチタブ metaphor アイコンを公開し、現在のタブ数を数字で表示
|ポリシー|数字のバッジは最大 `99`、action sheet headerはtitleなしでcloseのみを保持します。
|例外/エラー| metadataやいくつかのfeature loading問題があってもメニュー全体はできるだけ維持
| XLT /メッセージ| title専用XLTなし|
|備考/歴史マルチタブエントリポイント自体をヘッダーで学習する役割

### Spec 002. サポート対象と除外対象|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | LIFF config / browser eligibility |
|ユーザーアクション/トリガーターゲットMINI / LIFFが実行されました。
|基本動作`Full / Full-Flex + module mode OFF + DISABLE_MULTI_TAB = OFF`のときだけマルチタブで動作します。
|ポリシー| non-LIFF、 `DISABLE_MULTI_TAB = ON`、Tall / Compact、いくつかのsend-messageファミリーを除いてシングルタブとして扱います。
|例外/エラー|サポートされていないサービスは機能エラーの代わりにシングルタブフォールバックに降格します。
| XLT /メッセージ| empty / disabled説明性フレーズのみ存在|
|備考/歴史product policy賞「無条件サポート」ではなく、条件付きサポート

### Spec 003. 保存/復帰モデル

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface |マルチタブカード/レオペン|
|ユーザーアクション/トリガー最近のタブリストから特定のMINIを選択します。
|基本動作snapshotの場合は最後のページに戻りますが、バックスタックは限られており、active `WebView instance`はより広いままです。
|ポリシー| snapshot最大`50`、instance最大`10`、両方LIFF ID単位で管理|
|例外/エラー| multiple LIFF sandwich、Pay LIFF、subwindowなどは未サポートまたはOS固有の例外が残ります。
| XLT /メッセージ|なし
|備考/歴史その後、Running MINI / History restoreに関連付けられている基盤ポリシー

### Spec 004. 削除/empty/error

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface |マルチタブページ|
|ユーザーアクション/トリガー個々の削除、 `Clear all`、empty listエントリー|
|基本動作個々の削除はポップアップなしですぐに処理され、 `Clear all`はconfirm後current tabを除く残りを削除します。
|ポリシー| empty stateはlabelと `Clear all`を隠し、reorderはサポートしていません。
|例外/エラー| metadata DBの更新に失敗したときの未知のエラーポップアップ露出
| XLT /メッセージ| `line.miniapptabscreen.popupdesc.clearrecentlyusedhistory`、`...norecentlyusedservices`、`...unknownerror` |
|備考/歴史current tabは削除対象から除外されます。

## 4. Related Notes

- `pageId=2123003480`: 問題の定義と解決の根拠
- `pageId=2221623884`: KPI 基準
- `pageId=2123003393`: スケジュール / release checklist
- `pageId=2123003433`: known issue list
