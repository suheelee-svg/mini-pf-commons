---
title: "Navigation Bar A/B Test"
owner: Jean.sjkim
last_updated: 2026-06-17
name: "2025 MINI App browser"
status: "release"
category: "mini-app-browser"
wikiurl: "https://wiki.workers-hub.com/pages/viewpage.action?pageId=3300107213"
---

# Navigation Bar A/B Test

## 0. Quick Reference

| 항목 | 내용 |
| --- | --- |
| Parent Folder | `mini-app-browser` |
| Primary Source | `pageId=3300107213` |
| Keywords | `navigation bar`, `ABT`, `T1`, `T2`, `See More`, `Libra`, `experiments`, `fallback` |
| 목적 | Close/Minimize/See More 조합 실험의 노출 규칙과 로그 포인트를 바로 찾기 |

## 1. Scenario Scope

| 항목 | 내용 |
| --- | --- |
| 시나리오 / 기능 | Navigation Bar의 `Close / Minimize / See More` 조합 실험 |
| 목적 | 종료 혼란을 줄이면서 retention을 해치지 않는 header 조합을 검증 |
| 관련 페이지 | Header / Action Sheet / See More |
| 관련 플랫폼 / Surface | JP / iOS / Android / iPad |
| 우선순위 | `P0` |

## 2. Spec Index

| Path | Page / Surface | Spec No | 항목 | 비고 |
| --- | --- | --- | --- | --- |
| Group Definition | Header | `001` | `C1 / T1 / T2` 그룹 정책 | Libra group |
| See More | Header / Action Sheet | `002` | See More 동작과 텍스트 규칙 | T1/T2 |
| Fallback | Header | `003` | minimize 비지원 fallback | C 동작으로 회귀 |
| Logs / Config | UTS / ESC / XLT | `004` | 운영 설정과 실험 로그 | 운영 필수 |

## 3. Detailed Specs

### Spec 001. 그룹별 Header 정책

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Header |
| 유저 액션 / 트리거 | 대상 앱이 실험군에 할당됨 |
| 기본 동작 | `C1=기존`, `T1=Header Close + See More`, `T2=Header Minimize + See More` 조합으로 노출 |
| 정책 | JP, `26.1.0+`, Full/Full-Flex 중심; family service 및 minimize 비지원 앱은 실험 타깃에서 제외하거나 fallback 처리 |
| 예외 / 에러 | T2로 배정돼도 minimize 비지원이면 C group behavior로 복귀 |
| XLT / Message | group별 menu key branching 필요 |
| 비고 / History | 실험 ticket은 `LINEPLAN-82268` |

### Spec 002. See More 동작

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Header + Action Sheet |
| 유저 액션 / 트리거 | 사용자가 `See More`를 탭 |
| 기본 동작 | action sheet를 여는 새로운 entry로 동작하고, 닫힘/전환은 기존 action sheet 패턴을 따름 |
| 정책 | T1/T2에서만 새 entry로 제공 |
| 예외 / 에러 | 없음 |
| XLT / Message | `line.browseractions.menu.alltabs`, 관련 menu key |
| 비고 / History | minimize/close를 header에서 직접 보이되 나머지는 See More로 이동시키는 설계 |

### Spec 003. fallback 규칙

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Header |
| 유저 액션 / 트리거 | minimize를 제공할 수 없는 앱이 실험군에 포함됨 |
| 기본 동작 | minimize 미지원 앱은 T2라도 control과 동일한 안전한 조합으로 회귀 |
| 정책 | client capability와 service flag를 함께 고려 |
| 예외 / 에러 | 일부 실험 slot은 의도적으로 control fallback 처리 |
| XLT / Message | 없음 |
| 비고 / History | 실험 해석 오염을 줄이기 위한 필수 가드 |

### Spec 004. 로그 / ESC 운영

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | UTS / ESC / Libra |
| 유저 액션 / 트리거 | 노출, 클릭, 메뉴 오픈 |
| 기본 동작 | `experiments` 값으로 group을 구분하고 신규 button click log를 추가 수집 |
| 정책 | `306~1023` slot은 제외 후 control fallback, ESC/XLT 분기 관리 필요 |
| 예외 / 에러 | minimize 지원 여부를 로그 파라미터로 분리할 필요성이 검토됨 |
| XLT / Message | `access.common.icon.openmenu`, `line.browseractions.menu.closeservice` 등 |
| 비고 / History | 실험군 해석은 UI보다도 log segmentation에 크게 의존 |

## 4. Related Notes

- 이 문서는 Header `Close / Minimize / See More` 조합을 검증한 ABT 기준 문서다.
---

## 日本語訳

> 多国籍チームで参照しやすいように追加した日本語訳です。仕様判断では、上部の原文と最新の担当チーム確認を優先してください。

# Navigation Bar A/B Test

## 0. Quick Reference

|アイテム|コンテンツ|
| --- | --- |
| Parent Folder | `mini-app-browser` |
| Primary Source | 「pageId = 3300107213」|
|キーワード「ナビゲーションバー」、「ABT」、「T1」、「T2」、「See More」、「Libra」、「experiments」、「fallback」
|目的| Close/Minimize/See More 組み合わせ実験の露出ルールとログポイントを探す

## 1. Scenario Scope

|アイテム|コンテンツ|
| --- | --- |
|シナリオ/機能| Navigation Barの「Close / Minimize / See More」の組み合わせ実験
|目的|シャットダウンの混乱を減らしながらリテンションを損なわないヘッダーの組み合わせを検証
|関連ページ| Header / Action Sheet / See More |
|関連プラットフォーム/ Surface | JP / iOS / Android / iPad |
|優先順位「P0」|

## 2. Spec Index

| Path | Page / Surface | Spec No |アイテム|備考
| --- | --- | --- | --- | --- |
|グループ定義| Header | `001` | 「C1 / T1 / T2」グループポリシー|リブラグループ|
| See More |ヘッド/アクションシート| `002` | See Moreアクションとテキストルール| T1/T2 |
|フォールバック| Header | `003` | minimize 非サポート fallback | REVOLVE C動作で回帰|
| Logs / Config | UTS / ESC / XLT | `004` |操作設定と実験ログ|運用必須

## 3. Detailed Specs

### Spec 001. グループ別 Header ポリシー

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | Header |
|ユーザーアクション/トリガーターゲットアプリが実験群に割り当てられています。
|基本動作「C1 =既存」、「T1 = Header Close + See More」、「T2 = Header Minimize + See More」の組み合わせで公開
|ポリシー| JP、 `26.1.0+`、Full / Full-Flex中心。 family service and minimize 非サポートアプリは実験対象から除外またはfallback処理
|例外/エラー| T2に割り当てられても minimize 非サポートなら C group behaviorに戻る
| XLT /メッセージ|グループ別メニューキーブランチが必要|
|備考/歴史実験チケットは `LINEPLAN-82268`

### Spec 002. See More アクション|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface |ヘッダー+アクションシート|
|ユーザーアクション/トリガーユーザーが `See More`をタップ
|基本動作アクションシートを開くための新しいエントリとして機能し、閉じる/切り替えは既存のアクションシートパターンに従います。
|ポリシー| T1 / T2でのみ新しいエントリとして提供|
|例外/エラー|なし
| XLT /メッセージ| `line.browseractions.menu.alltabs`、関連メニューキー|
|備考/歴史minimize / closeをheaderから直接見えますが、残りはSee Moreに移動するように設計されています。

### Spec 003. fallback ルール

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | Header |
|ユーザーアクション/トリガーminimizeを提供できないアプリが実験群に含まれています。
|基本動作minimize未サポートアプリはT2でもcontrolと同じ安全な組み合わせで回帰
|ポリシー| client capabilityとservice flagを一緒に考える
|例外/エラー|いくつかの実験スロットは意図的に制御フォールバック処理
| XLT /メッセージ|なし
|備考/歴史実験解析汚染を減らすための必須ガード

### Spec 004. ログ/ESC 操作

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | UTS / ESC / Libra |
|ユーザーアクション/トリガー露出、クリック、メニューオープン|
|基本動作`experiments`の値でグループを区切って新しいボタンクリックログを追加収集
|ポリシー| 「306〜1023」スロットは除外後にcontrol fallback、ESC / XLT分岐管理が必要
|例外/エラー| minimizeがサポートされているかどうかをログパラメータに分割する必要性が検討されました。
| XLT /メッセージ| 「access.common.icon.openmenu」、「line.browseractions.menu.closeservice」など
|備考/歴史実験群の解釈は、UIよりもlog segmentationに大きく依存しています。

## 4. Related Notes

- この文書はHeader `Close / Minimize / See More`の組み合わせを検証したABT基準文書である。
