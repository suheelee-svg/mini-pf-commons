---
title: "Favorite + Action Menu 개선"
owner: Jean.sjkim
last_updated: 2026-06-17
name: "2025 MINI App browser"
status: "release"
category: "mini-app-browser"
wikiurl: "https://wiki.workers-hub.com/pages/viewpage.action?pageId=2595699894"
---

# Favorite + Action Menu 개선

## 0. Quick Reference

| 항목 | 내용 |
| --- | --- |
| Parent Folder | `mini-app-browser` |
| Primary Source | `pageId=2595699894` |
| Related Support | `3451908301` |
| Keywords | `favorite`, `action menu`, `see more`, `toast`, `limit exceeded`, `500개 제한`, `server save` |
| 목적 | favorite 도입과 action menu 개편에서 실제 정책/예외를 바로 찾기 |

## 1. Scenario Scope

| 항목 | 내용 |
| --- | --- |
| 시나리오 / 기능 | Action menu 정리와 favorite 추가 |
| 목적 | 메뉴 가독성을 높이고 자주 쓰는 MINI를 서버 기반으로 저장 |
| 관련 페이지 | Action Menu / Favorite button / Toast / Loading |
| 관련 플랫폼 / Surface | iOS / Android / Multi-tab action menu |
| 우선순위 | `P0` |

## 2. Spec Index

| Path | Page / Surface | Spec No | 항목 | 비고 |
| --- | --- | --- | --- | --- |
| Action Menu Layout | Action Menu | `001` | 5개 노출 + `See more` 접기 | usage 기반 정렬 |
| Favorite Scope | Favorite | `002` | 지원 범위와 한도 | 최대 `500` |
| Favorite Interaction | Favorite / Toast | `003` | ON/OFF 토글과 loading | 서버 저장 |
| Favorite Edge | Favorite | `004` | limit / error / sub-page 예외 | 공통 에러 토스트 |

## 3. Detailed Specs

### Spec 001. Action Menu 접기와 정렬

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Action Menu |
| 유저 액션 / 트리거 | 사용자가 메뉴를 열기 |
| 기본 동작 | 1~5개는 바로 노출, 6~8개는 상위 4개와 `See more`를 먼저 보여주고 나머지를 접어둠 |
| 정책 | 버튼 순서는 `Refresh -> Share -> Add to home -> Favorite -> Minimize -> Permission -> Provider -> Report` 기준으로 재정렬 |
| 예외 / 에러 | 없음 |
| XLT / Message | `line.browseractions.button.seemore` |
| 비고 / History | 긴 메뉴 스크롤을 줄여 first screen 가독성을 개선 |

### Spec 002. Favorite 지원 범위

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Favorite button |
| 유저 액션 / 트리거 | 사용자가 action menu를 확인 |
| 기본 동작 | family service, verified/unverified 3rd party MINI, top page 기준으로 favorite 지원 |
| 정책 | sub-page는 top page 상태를 따르고, non-LIFF는 비지원, 최대 저장 수는 `500` |
| 예외 / 에러 | 지원 불가 sub-page는 phase1에서 별도 분기 없이 temporary error 토스트로 처리 |
| XLT / Message | `line.browseractions.button.favorites` |
| 비고 / History | 첫 노출 시 N badge를 함께 제공 |

### Spec 003. Favorite 토글 동작

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Favorite button / Toast |
| 유저 액션 / 트리거 | 사용자가 Favorite 버튼을 탭 |
| 기본 동작 | 서버 상태를 기준으로 ON/OFF를 토글하고, 성공 시 아이콘 상태와 toast를 즉시 갱신 |
| 정책 | background fetch로 상태를 미리 가져오고, loading이 `5초` 이상 지속되면 cancel 허용 |
| 예외 / 에러 | 서버 오류는 temporary error toast, 최대 개수 초과는 limit exceeded toast 노출 |
| XLT / Message | `...addedtofavorites`, `...removedfromfavorites`, `...favoriteslimitexceeded`, `linemain.common.desc.temporaryerror` |
| 비고 / History | local state가 아니라 server truth를 따름 |

### Spec 004. 예외 케이스

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Favorite / sub-page / error handling |
| 유저 액션 / 트리거 | sub-page에서 favorite 시도, 서버 timeout, 한도 초과 |
| 기본 동작 | 정상 범위면 top page favorite 상태에 연결하고, 예외는 공통 toast로 빠르게 종료 |
| 정책 | sub-page 특화 UX는 phase1 범위 밖 |
| 예외 / 에러 | 지원 불가 page, 네트워크 오류, limit exceeded가 핵심 edge case |
| XLT / Message | 공통 temporary error 계열 |
| 비고 / History | 세부 UX는 `pageId=3451908301` 참고 |

## 4. Related Notes

- `pageId=3451908301`: Favorite UX 세부안
---

## 日本語訳

> 多国籍チームで参照しやすいように追加した日本語訳です。仕様判断では、上部の原文と最新の担当チーム確認を優先してください。

#Favorite+Action Menuの改善

## 0. Quick Reference

|アイテム|コンテンツ|
| --- | --- |
| Parent Folder | `mini-app-browser` |
| Primary Source | 「pageId = 2595699894」|
| Related Support | 「3451908301」|
|キーワード「favorite」、「action menu」、「see more」、「toast」、「limit exceeded」、「500制限」、「server save」
|目的| favoriteの導入とアクションメニューの再編で実際のポリシー/例外を探す

## 1. Scenario Scope

|アイテム|コンテンツ|
| --- | --- |
|シナリオ/機能|アクションメニューのクリーンアップと favoriteの追加|
|目的|メニューの読みやすさを高め、頻繁に書き込むMINIをサーバーベースで保存します。
|関連ページ|アクションメニュー/お気に入りボタン/トースト/読み込み|
|関連プラットフォーム/ Surface | iOS / Android / Multi-tabアクションメニュー|
|優先順位「P0」|

## 2. Spec Index

| Path | Page / Surface | Spec No |アイテム|備考
| --- | --- | --- | --- | --- |
|アクションメニューレイアウト|アクションメニュー| `001` | 5つの露出+ `See more`折りたたみ| usageベースのソート
| Favorite Scope | Favorite | `002` |サポート範囲と制限|最大 `500` |
| Favorite Interaction | Favorite / Toast | `003` | ON / OFFトグルとロードサーバーの保存
| Favorite Edge | Favorite | `004` | limit / error / sub-page例外|共通エラートースト

## 3. Detailed Specs

### Spec 001. アクションメニューの折りたたみと並べ替え

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface |アクションメニュー|
|ユーザーアクション/トリガーユーザーがメニューを開く
|基本動作1～5個はすぐに露出、6～8個は上位4個と「See more」を先に見せて残りを折る
|ポリシー|ボタンの順序は `Refresh -> Share -> Add to home -> Favorite -> Minimize -> Permission -> Provider -> Report`に基づいて並べ替えられます。
|例外/エラー|なし
| XLT /メッセージ| `line.browseractions.button.seemore` |
|備考/歴史長いメニューのスクロールを減らしてfirst screenを読みやすくする

### Spec 002. Favorite サポート範囲|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface |お気に入りのボタン|
|ユーザーアクション/トリガーユーザーがアクションメニューを確認する
|基本動作family service, verified/unverified 3rd party MINI, top page に基づいて favorite をサポート
|ポリシー|サブページはトップページの状態に従い、非LIFFは非サポート、最大保存数は「500」
|例外/エラー|サポートされていないサブページは、phase1で別のブランチなしでtemporary errorトーストとして処理されます。
| XLT /メッセージ| `line.browseractions.button.favorites` |
|備考/歴史最初の露出時にNバッジが付属

### Spec 003. Favorite トグル動作

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface |お気に入りボタン/トースト|
|ユーザーアクション/トリガーユーザーがお気に入りボタンをタップ
|基本動作サーバーの状態に基づいてオン/オフを切り替え、成功するとアイコンの状態とトーストを即座に更新します。
|ポリシー| background fetchに状態を事前にインポートし、loadingが `5秒`以上続く場合はキャンセルを許可します。
|例外/エラー|サーバーエラーはtemporary error toast、最大数を超えた場合は limit exceeded toast
| XLT /メッセージ| `...addedtofavorites`、`...removedfromfavorites`、`...favoriteslimitexceeded`、`linemain.common.desc.temporaryerror` |
|備考/歴史local stateではなくserver truthに従う

### Spec 004. 例外ケース

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface |お気に入り/サブページ/エラーハンドリング|
|ユーザーアクション/トリガーsub-page で favorite 試行、サーバー timeout、制限を超えました。
|基本動作通常の範囲の場合、トップページの favorite 状態に接続し、例外は共通の toast で迅速に終了します。
|ポリシー|サブページ特化UXはphase1の範囲外
|例外/エラー|サポート不可ページ、ネットワークエラー、 limit exceeded がコア edge case
| XLT /メッセージ|共通temporary errorシリーズ|
|備考/歴史詳細UXは `pageId = 3451908301`

## 4. Related Notes

- `pageId=3451908301`: Favorite UXの詳細
