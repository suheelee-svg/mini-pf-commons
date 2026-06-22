---
title: "Minimize B - Contextual Tooltip for Wallet-tab Re-entry"
owner: Jean.sjkim
last_updated: 2026-06-17
name: "2025 MINI App browser"
status: "release"
category: "mini-app-browser"
wikiurl: "https://wiki.workers-hub.com/pages/viewpage.action?pageId=2946763300"
---

# Minimize B - Contextual Tooltip for Wallet-tab Re-entry

## 0. Quick Reference

| 항목 | 내용 |
| --- | --- |
| Managed Folder | `mini-app-browser` |
| Source Parent | `2025-project-running-mini` |
| Primary Source | `pageId=2946763300` |
| Keywords | `minimize B`, `tooltip`, `wallet tab`, `MINI_HISTORY_PAGE`, `function.liff.wallettab_mini_tooltip`, `FAB`, `close from navigation bar` |
| 목적 | browser/minimize 묶음 안에서 Wallet tab 재진입 tooltip 운영 조건을 찾기 |

## 1. Scenario Scope

| 항목 | 내용 |
| --- | --- |
| 시나리오 / 기능 | Wallet-tab re-entry tooltip |
| 목적 | Home/Chat 이용자에게 MINI가 Wallet tab에도 있다는 점을 학습시키고 재방문을 유도 |
| 관련 페이지 | Navigation Bar Close / Home-Chat Minimize Deletion / Tooltip |
| 관련 플랫폼 / Surface | JP / Home tab / Chat tab / Wallet tab |
| 우선순위 | `P0` |

## 2. Spec Index

| Path | Page / Surface | Spec No | 항목 | 비고 |
| --- | --- | --- | --- | --- |
| Exposure | Home/Chat / GNB | `001` | 최초 1회 노출 조건 | close + minimize delete |
| Close / Priority | Tooltip lifecycle | `002` | 닫힘 조건과 우선순위 | FAB / Hometab tooltip |
| Re-exposure | App lifecycle | `003/004` | 재노출 / 유지 조건 | 일부 spec out |
| Operation | ESC / XLT | `007` | 문구와 노출 기간 제어 | ESC 기반 |

## 3. Detailed Specs

### Spec 001. 노출 조건

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Home / Chat / Navigation Bar / Wallet-tab linked tooltip |
| 유저 액션 / 트리거 | 1) Home/Chat 경유 MINI에서 navigation bar의 `Close` 클릭 2) Home/Chat에서 minimized icon close button 클릭 |
| 기본 동작 | 두 액션 중 사용자가 처음 수행한 시점에 tooltip을 1회 노출 |
| 정책 | JP만 대상, `MINI_HISTORY_PAGE=ON`인 MINI/LIFF만 대상, non-LIFF는 제외 |
| 예외 / 에러 | Wallet tab이 꺼져 있으면 tooltip ESC가 켜져 있어도 비노출 |
| XLT / Message | iOS `line.miniapp.tooltip.recentlyseenminiapps`, Android `line_miniapp_tooltip_recentlyseenminiapps` |
| 비고 / History | Home/Chat 진입 문맥이 있을 때만 의미가 있는 안내로 정의 |

### Spec 002. 닫힘 조건과 우선순위

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Tooltip / Home tab FAB / Hometab tooltip |
| 유저 액션 / 트리거 | 클릭, empty area tap, scroll, swipe, FAB 등장 |
| 기본 동작 | 사용자가 어떤 상호작용을 하거나 Home tab FAB가 뜨면 tooltip을 닫음 |
| 정책 | 원칙은 `FAB > MINI tooltip`; 단 최신 합의로 Hometab tooltip과 MINI tooltip의 동시 노출을 예외 허용 |
| 예외 / 에러 | 사용자가 못 본 상태에서 FAB가 우선한 경우 다음 조건 충족 시 다시 노출 시도 가능 |
| XLT / Message | 없음 |
| 비고 / History | owner 협의가 많이 반영된 운영성 스펙 |

### Spec 003. 재노출 / 유지 조건

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Tooltip lifecycle |
| 유저 액션 / 트리거 | LINE 강제 종료, 회전/리사이즈, 기기 버튼 사용 |
| 기본 동작 | tooltip 표시 중 강제 종료되면 즉시 재노출하지 않고, 다음 노출 조건 충족 시 다시 표시 |
| 정책 | iOS는 회전과 기기 버튼 조작에서 유지, Android는 background/resize 관련 일부 유지 스펙이 구현 제약으로 빠짐 |
| 예외 / 에러 | background -> foreground 유지 스펙은 known issue로 spec out |
| XLT / Message | 없음 |
| 비고 / History | Android known issue는 별도 JIRA로 관리 |

### Spec 007. ESC 운영

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | ESC / rollout setting |
| 유저 액션 / 트리거 | 운영자가 대상 버전과 국가를 조정 |
| 기본 동작 | `function.liff.wallettab_mini_tooltip`가 켜져 있고 Wallet tab도 활성화된 경우에만 tooltip 동작 |
| 정책 | 기본 운영 범위는 `15.20.0 ~ 15.21.0`, `JP`; 기존 2버전 유지 정책을 ESC로 제어 |
| 예외 / 에러 | Wallet tab ESC `main_tab.wallettab`가 꺼져 있으면 tooltip 강제 비노출 |
| XLT / Message | 한 줄 고정, `W` 기준 최대 13자 |
| 비고 / History | 정적 기간 정책이 ESC 제어 방식으로 바뀜 |

## 4. Related Notes

- `pageId=3565837187`: tooltip release effect
---

## 日本語訳

> 多国籍チームで参照しやすいように追加した日本語訳です。仕様判断では、上部の原文と最新の担当チーム確認を優先してください。

# Minimize B - Contextual Tooltip for Wallet-tab Re-entry

## 0. Quick Reference

|アイテム|コンテンツ|
| --- | --- |
| Managed Folder | `mini-app-browser` |
| Source Parent | 「2025-project-running-mini」|
| Primary Source | 「pageId = 2946763300」|
|キーワード`minimize B`、`tooltip`、`wallet tab`、`MINI_HISTORY_PAGE`、`function.liff.wallettab_mini_tooltip`、`FAB`、`close from navigation bar` |
|目的| browser / minimizeバンドル内のウォレットタブの再エントリツールチップの動作条件を探します。

## 1. Scenario Scope

|アイテム|コンテンツ|
| --- | --- |
|シナリオ/機能| Wallet-tab re-entry tooltip |
|目的| Home / ChatユーザーにMINIがウォレットタブにもあることを学び、再訪問を促す
|関連ページ| Navigation Bar Close / Home-Chat Minimize Deletion / Tooltip |
|関連プラットフォーム/ Surface | JP / Homeタブ/チャットタブ/ウォレットタブ|
|優先順位「P0」|

## 2. Spec Index

| Path | Page / Surface | Spec No |アイテム|備考
| --- | --- | --- | --- | --- |
| Exposure | Home / Chat / GNB | `001` |最初の1回露出条件close + minimize delete |
| Close / Priority |ツールチップライフサイクル| `002` |閉じる条件と優先順位FAB / Hometabツールチップ|
| Re-exposure |アプリライフサイクル| 「003/004」|再露出/維持条件|いくつかのスペックアウト|
| Operation | ESC / XLT | `007` |フレーズと露出期間の制御| ESCベース|

## 3. Detailed Specs

### Spec 001. 露出条件

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | Home / Chat / Navigation Bar / Wallet-tab linked tooltip |
|ユーザーアクション/トリガー1）ホーム/チャット経由MINIでナビゲーションバーの「閉じる」をクリック2）ホーム/チャットで最小化されたアイコンを閉じるボタン
|基本動作2つのアクションのうち、ユーザーが最初に行ったときにtooltipを1回公開する
|ポリシー| JPのみ対象、「MINI_HISTORY_PAGE = ON」のMINI / LIFFのみ対象、非LIFFは除外
|例外/エラー| Wallet tabがオフの場合、tooltip ESCがオンになっても非露出
| XLT /メッセージ| iOS `line.miniapp.tooltip.recentlyseenminiapps`、Android `line_miniapp_tooltip_recentlyseenminiapps` |
|備考/歴史Home / Chatエントリーコンテキストがある場合にのみ意味のあるガイドとして定義|### Spec 002. クローズ条件と優先順位

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface |ツールチップ/ホームタブFAB/ホームタブツールチップ|
|ユーザーアクション/トリガークリック、empty area tap、scroll、swipe、FAB登場
|基本動作ユーザーがどのようなやり取りをしたり、Home tab FABが開いたらツールチップを閉じます。
|ポリシー|原則は `FAB> MINI tooltip`;ただし、最新の合意でHometab tooltipとMINI tooltipの同時露出を例外することができます。
|例外/エラー|ユーザーが失敗した状態でFABが優先した場合、
| XLT /メッセージ|なし
|備考/歴史owner協議が多く反映された運用性仕様

### Spec 003. 再露出/維持条件

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface |ツールチップライフサイクル|
|ユーザーアクション/トリガーLINE強制終了、回転/リサイズ、機器ボタンの使用|
|基本動作ツールチップ表示中に強制終了すると直ちに再露出せず、次の露出条件を満たして再表示
|ポリシー| iOSは回転とデバイスボタン操作で維持、Androidはbackground/resize関連一部保持仕様が実装制約に陥る
|例外/エラー| background -> foregroundメンテナンス仕様はknown issueでspec out |
| XLT /メッセージ|なし
|備考/歴史Android known issueは別途JIRAで管理

### Spec 007. ESC操作

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | ESC /ロールアウト設定|
|ユーザーアクション/トリガーオペレータはターゲットバージョンと国を調整します。
|基本動作`function.liff.wallettab_mini_tooltip`がオンになっていてウォレットタブも有効になっている場合にのみtooltipアクション
|ポリシー|デフォルトの動作範囲は「15.20.0〜15.21.0」、「JP」。既存の2バージョン維持ポリシーをESCで制御
|例外/エラー| Wallet tab ESC `main_tab.wallettab`がオフの場合、tooltip強制非露出|
| XLT /メッセージ| 1行固定、 `W`で最大13文字
|備考/歴史静的期間ポリシーがESC制御方式に変更されました。

## 4. Related Notes

- `pageId=3565837187`: tooltip release effect
