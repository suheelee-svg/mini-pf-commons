---
title: "Minimize C - MINI Audio Policy"
owner: Jean.sjkim
last_updated: 2026-06-17
name: "2025 MINI App browser"
status: "release"
category: "mini-app-browser"
wikiurl: "https://wiki.workers-hub.com/pages/viewpage.action?pageId=2951240411"
---

# Minimize C - MINI Audio Policy

## 0. Quick Reference

| 항목 | 내용 |
| --- | --- |
| Managed Folder | `mini-app-browser` |
| Source Parent | `2025-project-running-mini` |
| Primary Source | `pageId=2951240411` |
| Keywords | `minimize C`, `audio`, `minimize`, `background`, `tab switch`, `mute`, `unmute`, `26.2.0` |
| 목적 | browser/minimize 묶음 안에서 오디오 lifecycle 정책을 바로 찾기 |

## 1. Scenario Scope

| 항목 | 내용 |
| --- | --- |
| 시나리오 / 기능 | minimize / background / tab switch 시 오디오 정책 통일 |
| 목적 | iOS/Android 간 불일치를 해소하고 minimize의 의미를 “일시 보관”으로 맞춤 |
| 관련 페이지 | MINI Browser / Multi-tab / Minimize icon |
| 관련 플랫폼 / Surface | iOS / Android / iPad |
| 우선순위 | `P0` |

## 2. Spec Index

| Path | Page / Surface | Spec No | 항목 | 비고 |
| --- | --- | --- | --- | --- |
| Audio Policy | Browser lifecycle | `001` | 기본 lifecycle 정책 | 예외 없음 |
| Multi-tab Switch | A/B tabs | `001-2` | 탭 전환 상세 케이스 | Android 동일화 |
| Minimize / Close | Minimize icon | `001-3` | minimize 관점 종료 조건 | close면 stop |

## 3. Detailed Specs

### Spec 001. 기본 lifecycle 정책

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | MINI Browser / Multi-tab / Minimize |
| 유저 액션 / 트리거 | 사용자가 MINI를 minimize, background, tab switch |
| 기본 동작 | `Minimize = continue`, `Background = continue`, `Tab switch = stop`을 iOS/Android 공통으로 적용 |
| 정책 | 오디오가 핵심 기능인지 여부와 관계없이 모든 MINI/LIFF에 동일 적용 |
| 예외 / 에러 | 서비스 타입별 차등 정책은 spec out |
| XLT / Message | 없음 |
| 비고 / History | target `26.2.0` |

##### 상태표

| 조건 | 결과 |
| --- | --- |
| MINI A 재생 중 minimize | A 계속 재생 |
| LINE background 전환 | 현재 오디오 계속 재생 |
| MINI A -> MINI B 전환 | A 중지 |
| B에서 다시 A로 복귀 | A 재생 재개 |
| minimize 후 A close | A 중지 |

### Spec 001-2. 탭 전환 상세 케이스

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Multi-tab window switching |
| 유저 액션 / 트리거 | A에서 B로 전환, B 재생, 다시 A 복귀 |
| 기본 동작 | 전환 시 이전 탭 오디오를 끄고, 복귀하면 해당 탭 오디오를 다시 재생할 수 있도록 함 |
| 정책 | Android도 신규 API를 통해 iOS와 같은 mute/unmute 동작을 지원해야 함 |
| 예외 / 에러 | minimize 상태에서 새 MINI를 열 때 일부 조합 케이스는 QA 표를 기준으로 확인 필요 |
| XLT / Message | 없음 |
| 비고 / History | 2025-12-09 논의에서 Android feasibility 확인 |

### Spec 001-3. minimize 관점 종료 조건

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Minimize icon / Close |
| 유저 액션 / 트리거 | 오디오 재생 중 A를 minimize하거나 close |
| 기본 동작 | minimize만으로는 오디오를 유지하지만, close 또는 tab switch 상황에서는 종료 |
| 정책 | visual cue, audio badge, multi-tab audio icon은 제공하지 않음 |
| 예외 / 에러 | indicator 관련 제안은 모두 spec out |
| XLT / Message | 없음 |
| 비고 / History | 제어는 하되 시각적 피드백은 최소화한 방향 |

## 4. Related Notes

- minimize interaction 후속안은 minimize UI 스펙과 함께 확인
---

## 日本語訳

> 多国籍チームで参照しやすいように追加した日本語訳です。仕様判断では、上部の原文と最新の担当チーム確認を優先してください。

# Minimize C - MINI Audio Policy

## 0. Quick Reference

|アイテム|コンテンツ|
| --- | --- |
| Managed Folder | `mini-app-browser` |
| Source Parent | 「2025-project-running-mini」|
| Primary Source | 「pageId = 2951240411」|
|キーワード`minimize C`、`audio`、`minimize`、`background`、`tab switch`、`mute`、`unmute`、`26.2.0` |
|目的| browser / minimizeバンドル内のオーディオライフサイクルポリシーを探す

## 1. Scenario Scope

|アイテム|コンテンツ|
| --- | --- |
|シナリオ/機能| minimize / background / tab switch時のオーディオポリシーの統一
|目的| iOS/Android間の不一致を解消し、minimizeの意味を「一時保存」に合わせる
|関連ページ|ミニブラウザ/マルチタブ/ミニマイズアイコン|
|関連プラットフォーム/ Surface | iOS / Android / iPad |
|優先順位「P0」|

## 2. Spec Index

| Path | Page / Surface | Spec No |アイテム|備考
| --- | --- | --- | --- | --- |
|オーディオポリシー|ブラウザライフサイクル| `001` |基本的なライフサイクルポリシー|例外なし|
| Multi-tab Switch | A / Bタブ「001-2」|タップ切り替え詳細ケース| Android同一化|
| Minimize / Close | Minimize icon | `001-3` | minimize視点終了条件| closeなら stop |

## 3. Detailed Specs

### Spec 001. 基本的なライフサイクルポリシー

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface |ミニブラウザ/マルチタブ/ミニマイズ|
|ユーザーアクション/トリガーユーザーがMINIをminimize、background、tab switch |
|基本動作「Minimize = continue」、「Background = continue」、「Tab switch = stop」をiOS / Androidで共通
|ポリシー|オーディオがコア機能であるかどうかにかかわらず、すべてのMINI / LIFFに同じ適用
|例外/エラー|サービスタイプ別の差分ポリシーはspec out |
| XLT /メッセージ|なし
|備考/歴史target `26.2.0` |

#####ステータステーブル

|条件結果
| --- | --- |
| MINI A再生中の最小化| A再生を続ける
| LINE背景の切り替え|現在のオーディオ再生を続ける
| MINI A -> MINI B切り替え| A停止|
| Bから再びAに戻るA再生再開|
| minimize後A close | A停止|

### Spec 001-2.タップ切替詳細ケース|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface |マルチタブウィンドウスイッチング|
|ユーザーアクション/トリガーAからBに切り替え、B再生、再びAに戻る
|基本動作切り替え時に前のタブオーディオをオフにし、戻ると、そのタブオーディオを再び再生できます。
|ポリシー| Androidも新しいAPIを介してiOSなどのmute / unmute動作をサポートする必要があります。
|例外/エラー| minimize状態で新しいMINIを開くと、一部の組み合わせケースはQAテーブルに基づいて確認する必要があります。
| XLT /メッセージ|なし
|備考/歴史2025-12-09議論でAndroid feasibilityを確認する

### Spec 001-3. minimize 視点終了条件

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | Minimize icon / Close |
|ユーザーアクション/トリガーオーディオ再生中にAをminimizeまたはclose |
|基本動作minimizeだけではオーディオを保持しますが、closeまたはtab switchの状況では終了
|ポリシー| visual cue、オーディオバッジ、マルチタブオーディオアイコンは提供していません。
|例外/エラー| indicator関連の提案はすべてspec out |
| XLT /メッセージ|なし
|備考/歴史制御は行われますが、視覚的なフィードバックは最小限に抑えられます。

## 4. Related Notes

- minimize interaction 後続は minimize UI 仕様とともに確認
