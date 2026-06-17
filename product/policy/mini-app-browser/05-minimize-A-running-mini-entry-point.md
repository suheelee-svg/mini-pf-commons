---
title: "Minimize A - Running MINI Entry Point / Minimize UI"
owner: Jean.sjkim
last_updated: 2026-06-17
name: "2025 MINI App browser"
status: "release"
category: "mini-app-browser"
wikiurl: "https://wiki.workers-hub.com/pages/viewpage.action?pageId=2796063831"
---

# Minimize A - Running MINI Entry Point / Minimize UI

## 0. Quick Reference

| 항목 | 내용 |
| --- | --- |
| Managed Folder | `mini-app-browser` |
| Source Parent | `2025-project-running-mini` |
| Primary Source | `pageId=2639015392`, `pageId=2796063831` |
| Keywords | `minimize A`, `running mini`, `minimize`, `floating icon`, `transition message`, `close button`, `center-right`, `12시간` |
| 목적 | browser/minimize 묶음 안에서 Running MINI entry point 사양을 바로 찾기 |

## 1. Scenario Scope

| 항목 | 내용 |
| --- | --- |
| 시나리오 / 기능 | Running MINI Entry Point와 minimize UI 개선 |
| 목적 | 아이콘 인지성, 재진입성, 삭제 방법, 위치 유지 문제를 해결 |
| 관련 페이지 | Header / Floating Icon / Transition Message / Close Button |
| 관련 플랫폼 / Surface | iOS / Android / iPad / LIFF Browser |
| 우선순위 | `P0` |

## 2. Spec Index

| Path | Page / Surface | Spec No | 항목 | 비고 |
| --- | --- | --- | --- | --- |
| Entry Point | Running definition | `D-001` | Running 기준 정의 | 12시간 |
| Floating Icon | Minimize UI | `001/002/003` | 아이콘과 asset 규칙 | MINI/IAB fallback |
| Transition | Capsule message | `006/007/008/009` | 최초 1회 안내 | 2.5초 |
| Delete | Close button | `018` | drag 삭제 대체 | transition 제외 |
| Position | Floating icon | `015/016/020` | 위치 저장 / 기본값 | center-right |

## 3. Detailed Specs

### Spec D-001. Running 정의

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Running MINI concept |
| 유저 액션 / 트리거 | 사용자가 MINI를 종료하지 않고 중간 상태로 남겨둠 |
| 기본 동작 | `12시간 이내 active instance`를 Running으로 보고, multitab과 같은 instant 접근성 기준으로 해석 |
| 정책 | 아직 목표를 완료하지 않은 ongoing MINI 이용 맥락을 전제로 함 |
| 예외 / 에러 | 12시간보다 빨리 cache가 소멸할 수는 있음 |
| XLT / Message | 없음 |
| 비고 / History | 이후 MINI Tab history restore와 개념적으로 연결됨 |

### Spec 001. 떠 있는 minimize icon UI

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Floating minimize icon |
| 유저 액션 / 트리거 | 유저가 MINI를 minimize |
| 기본 동작 | 가독성이 높은 원형 아이콘을 띄우고, MINI LIFF는 logo, IAB는 favicon 또는 기본 브라우저 아이콘을 사용 |
| 정책 | dark mode에서도 icon과 close 영역 가독성을 유지해야 함 |
| 예외 / 에러 | icon 등록 실패/다운로드 실패 시 fallback icon 사용 |
| XLT / Message | 없음 |
| 비고 / History | `pageId=2796063831`의 실동작 기준 |

### Spec 006. Transition message

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Capsule icon / transition message |
| 유저 액션 / 트리거 | 도입 이후 첫 minimize 수행 |
| 기본 동작 | minimize 직후 capsule icon과 문구를 1회 노출하고, `2.5초` 후 원형 icon으로 전환 |
| 정책 | transition 중에는 close button 비노출, fade-out 중에도 capsule 영역 탭으로 재확장 가능 |
| 예외 / 에러 | transition 완료 전 뒤 영역은 클릭되지 않도록 차단 |
| XLT / Message | iOS `line.miniapp.desc.minimizedminiapp`, Android `line_miniapp_desc_minimizedminiapp` |
| 비고 / History | duration과 interaction 방향이 여러 차례 수정된 최종안 |

### Spec 018. Delete는 close button 기준

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Minimize icon / close button |
| 유저 액션 / 트리거 | 떠 있는 icon 옆 close button 클릭 |
| 기본 동작 | transition 상태가 아니면 close button을 항상 노출하고, 클릭 즉시 minimized icon을 삭제 |
| 정책 | drag-and-drop 삭제는 spec out, 로그도 close button click 기준으로 수집 |
| 예외 / 에러 | transition message 노출 중에는 close button 비노출 |
| XLT / Message | 별도 close XLT 확장안은 spec out |
| 비고 / History | OS별 상이하던 삭제 UX를 버튼 기반으로 통일 |

### Spec 015. 위치 기억과 기본 위치

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Floating icon position |
| 유저 액션 / 트리거 | 사용자가 icon을 드래그하거나, 다른 MINI를 minimize |
| 기본 동작 | 마지막 위치를 저장하고 다음 minimize에서 복원 |
| 정책 | 배치 가능 영역은 기존 left/right 제한을 유지하고, 첫 사용자의 기본 위치는 `center-right` |
| 예외 / 에러 | drag 후 삭제하지 않았으면 현재 위치를 last position으로 간주 |
| XLT / Message | 없음 |
| 비고 / History | 기존 `top-right` 기본값을 변경 |

## 4. Related Notes

- `pageId=2628591886`: 초기 entry point review
- `pageId=2677778189`: swipe down review
---

## 日本語訳

> 多国籍チームで参照しやすいように追加した日本語訳です。仕様判断では、上部の原文と最新の担当チーム確認を優先してください。

# Minimize A - Running MINI Entry Point / Minimize UI

## 0. Quick Reference

|アイテム|コンテンツ|
| --- | --- |
| Managed Folder | `mini-app-browser` |
| Source Parent | 「2025-project-running-mini」|
| Primary Source | 「pageId = 2639015392」、「pageId = 2796063831」
|キーワード「minimize A」、「running mini」、「minimize」、「floating icon」、「transition message」、「close button」、「center-right」、「12時間」
|目的| browser/minimize バンドル内で Running MINI entry point 仕様を探す

## 1. Scenario Scope

|アイテム|コンテンツ|
| --- | --- |
|シナリオ/機能|ランニングミニエントリーポイントと最小化UIの改善
|目的|アイコンの認識、再進入、削除方法、位置維持の問題を解決
|関連ページ| Header / Floating Icon / Transition Message / Close Button
|関連プラットフォーム/ Surface | iOS / Android / iPad / LIFF Browser |
|優先順位「P0」|

## 2. Spec Index

| Path | Page / Surface | Spec No |アイテム|備考
| --- | --- | --- | --- | --- |
|エントリーポイント|ランニング定義| 「D-001」ランニング基準の定義12時間|
|フローティングアイコン| Minimize UI | `001/002/003` |アイコンとアセットルール| MINI / IABフォールバック|
| Transition | Capsule message | 「006/007/008/009」|最初の1回のご案内| 2.5秒|
| Delete |クローズボタン| `018` | drag削除の置き換え| transitionを除く
| Position |フローティングアイコン| 「015/016/020」|場所を保存/デフォルト| center-right |

## 3. Detailed Specs

### Spec D-001. Running 定義

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface |ランニングミニコンセプト
|ユーザーアクション/トリガーユーザーがMINIを終了せずに中間状態に残す
|基本動作「12時間以内にアクティブなインスタンス」をランニングとして見て、マルチタブのようなインスタントアクセシビリティに基づいて解釈
|ポリシー|まだ目標を完了していない ongoing MINI の利用状況を前提とする
|例外/エラー| 12時間より早くキャッ​​シュが消滅する可能性があります。
| XLT /メッセージ|なし
|備考/歴史以来、MINI Tab history restoreと概念的にリンクされています。

### Spec 001. 浮遊 minimize icon UI|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface |フローティング最小化アイコン|
|ユーザーアクション/トリガーユーザーがMINIをminimize |
|基本動作可読性の高い円形アイコンを表示し、MINI LIFFはlogo、IABはfaviconまたはデフォルトのブラウザアイコンを使用します。
|ポリシー|暗いモードでもiconとcloseゾーンの読みやすさを維持する必要があります。
|例外/エラー| icon登録失敗/ダウンロード失敗時にfallback iconを使用する
| XLT /メッセージ|なし
|備考/歴史「pageId = 2796063831」の実動基準

### Spec 006. Transition message

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | Capsule icon / transition message |
|ユーザーアクション/トリガー導入後の最初の最小化
|基本動作minimize直後にcapsule iconとフレーズを1回公開し、「2.5秒」後に円形iconに切り替えます。
|ポリシー| transition中はclose button非露出、fade-out中もcapsuleエリアタブで再拡張可能
|例外/エラー| transitionが完了する前後の領域はクリックされないようにブロックします。
| XLT /メッセージ| iOS `line.miniapp.desc.minimizedminiapp`、Android `line_miniapp_desc_minimizedminiapp` |
|備考/歴史durationとinteraction方向が複数回修正された最終案

### Spec 018. Deleteはclose button基準

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface |ミニマイズアイコン/クローズボタン|
|ユーザーアクション/トリガーフローティングアイコンの横のクローズボタンをクリックします。
|基本動作transition 状態でない場合は close button を常に公開し、クリック直ちに minimized icon を削除します。
|ポリシー| drag-and-drop削除はspec out、ログもclose button clickに基づいて収集
|例外/エラー| transition message 露出中はクローズボタン非露出
| XLT /メッセージ|別のclose XLT拡張はspec out |
|備考/歴史OSごとに異なる削除UXをボタンベースで統一

### Spec 015. 位置記憶と基本位置

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | Floating icon position |
|ユーザーアクション/トリガーユーザーがアイコンをドラッグしたり、他のMINIを minimize |
|基本動作最後の場所を保存し、次のminimizeから復元します。
|ポリシー|配置可能領域は既存の左/右制限を維持し、最初のユーザーのデフォルトの場所は `center-right` |
|例外/エラー|ドラッグ後に削除しなかった場合は、現在の位置を最後の位置と見なします。
| XLT /メッセージ|なし
|備考/歴史既存の `top-right` デフォルト値を変更します。

## 4. Related Notes- `pageId=2628591886`: エントリ ポイントのレビュー
- `pageId=2677778189`: 下にスワイプしてレビューします
