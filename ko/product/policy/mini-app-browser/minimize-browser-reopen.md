---
title: "Minimize Browser IAB/LIFF - Reopen"
owner: Jean.sjkim
last_updated: 2026-06-17
name: "Minimize Browser IAB/LIFF - Reopen"
status: "release"
category: "mini-app-browser"
wikiurl: "https://wiki.workers-hub.com/pages/viewpage.action?pageId=917235203"
---

# Minimize Browser IAB/LIFF - Reopen

## 0. Quick Reference

| 항목 | 내용 |
| --- | --- |
| Source Wiki | `pageId=917235203` / `LIFF - Minimize - Functional Specification` |
| Source Wiki 2 | `pageId=935607357` / `(2022) Minimize Browser IAB/LIFF - Reopen` |
| Category Hub | [README.md](README.md) |
| Category | `mini-app-browser` |
| Related Core Spec | [05-minimize-A-running-mini-entry-point.md](05-minimize-A-running-mini-entry-point.md), [06-minimize-B-contextual-tooltip.md](06-minimize-B-contextual-tooltip.md), [07-minimize-C-audio-policy.md](07-minimize-C-audio-policy.md) |
| Coverage | `LIFF`, `IAB`, `iOS`, `Android`, `iPad 일부 제외`, `Phase1 ~ Phase3` |
| Keywords | `LIFF minimize`, `IAB minimize`, `SuspendableV2`, `DISABLE_MINIMIZE`, `swipe down`, `cancel flow`, `edge case`, `permission dialog` |

## 1. Scenario Scope

| 항목 | 내용 |
| --- | --- |
| 시나리오 / 기능 | IAB/LIFF browser minimize 기능의 재오픈, 진입 액션, 부유 아이콘, 예외 흐름 |
| 목적 | 현재 보고 있던 browser page를 완전히 닫지 않고 보관했다가 다시 돌아올 수 있게 하되 Apple QA 제약을 넘지 않도록 제어 |
| 관련 페이지 / Surface | LIFF Browser / IAB / Floating icon / Action Sheet / Cancel flow / Permission dialog |
| 관련 범위 | iOS 중심 phase1~2, Android LIFF phase3, 일부 iPad 제외 조건 |
| 상태 | `RELEASE` / legacy minimize spec backfill |

## 2. Spec Index

| Path | Page / Surface | Spec No | 항목 | 비고 |
| --- | --- | --- | --- | --- |
| Operation Flow / Scope | IAB / LIFF | `001` | minimize 가능 조건과 feature gate | `DISABLE_MINIMIZE`, ESC, browser type |
| Detailed Specs | Floating icon | `002` | minimize 진입 액션과 icon lifecycle | swipe down / menu / in-app noti |
| 12.17 change / cancel flow | iOS behavior | `003` | close/minimize 동작 전환과 cancel flow | iOS pivot |
| Edge Case / Constraints | Browser / modal / call / PIP | `004` | 겹침 상황, LIFF transition, sendMessages, subwindow 제약 | accept as spec 다수 |
| Phase history / reopen wiki | Release / rollout | `005` | Apple QA 배경과 phase별 전개 | 12.6 -> 15.0 |

## 3. Detailed Specs

### Spec 001. minimize 가능 조건과 feature gate

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | IAB / LIFF browser minimize eligibility |
| 유저 액션 / 트리거 | 사용자가 browser를 minimize하려고 하거나 운영자가 대상 조건을 확인할 때 |
| 기본 동작 | minimize는 `ESC=ON` 상태에서 지원되며, LIFF는 `Full/Full-flex` browser type을 전제로 하고 `chat_message.write=OFF`, `DISABLE_MINIMIZE feature 미보유` 조건을 만족해야 한다 |
| 정책 | feature naming은 초기 `SuspendableV2`에서 이후 `DISABLE_MINIMIZE`/`NO_MINIMIZE` 중심으로 반전되어, 기본 ON에 가깝게 운영하고 예외 서비스만 비활성화하는 방향으로 바뀜 |
| 예외 / 에러 | iPad는 일부 swipe/menu action이 제외되고, subwindow/shareTargetPicker/브라우저 기반 modal/action sheet 앞에서는 minimize를 허용하지 않음 |
| XLT / Message | 없음 |
| 비고 / History | Android LIFF는 user release가 `LINE Android v15.0.0+`, iOS는 2022 phase들에서 단계적으로 열림 |

#### Source Highlights

- LIFF 조건: `Full`, `Full-flex`, `ESC ON`, `chat_message.write OFF`
- feature 명칭은 `SuspendableV2 -> DISABLE_MINIMIZE/NO_MINIMIZE` 방향으로 변경
- subwindow, shareTargetPicker, modal 전면 노출 상태는 범위 밖

### Spec 002. minimize 진입 액션과 floating icon lifecycle

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Swipe down / Action Sheet menu / In-app notification / Floating icon |
| 유저 액션 / 트리거 | 사용자가 swipe down, `Minimize browser` 메뉴, in-app notification 등을 사용 |
| 기본 동작 | LIFF는 `swipe down`, Action Sheet의 `Minimize browser`, in-app notification을 통해 minimize할 수 있고, minimize 후에는 작은 floating icon으로 전환되어 탭으로 재확장 가능 |
| 정책 | 기본 표시 위치는 화면 우상단 메뉴를 가리지 않는 영역이며, icon은 hold & drag로 이동 가능 |
| 예외 / 에러 | iOS 12.8 시점의 off-screen close, 12.12 cancel flow, Android overlay permission 같은 platform 차이가 존재 |
| XLT / Message | 메뉴 XLT는 `common.action.minimize`, Android permission dialog는 `minimize_permission_dialog_title`, `announcement_message_error_ok` |
| 비고 / History | 기존 drag & swipe minimize는 후속 버전에서 제거 수순을 밟음 |

#### Source Highlights

- LIFF menu 위치: `More from this service provider` 바로 위
- icon tap으로 expand, hold & drag로 이동
- Android는 `Display over other apps` permission dialog를 선행할 수 있음

### Spec 003. 12.17 기준 close/minimize 동작 전환

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | iOS minimize / close gesture |
| 유저 액션 / 트리거 | 사용자가 swipe 또는 drag 동작으로 browser를 닫거나 minimize하려고 할 때 |
| 기본 동작 | `12.17.0`부터 IAB는 `drag & swipe minimize`를 제거하고 swipe down을 close에 유지, LIFF는 반대로 swipe down을 close가 아니라 minimize로 전환 |
| 정책 | LIFF는 drag & swipe guide와 tooltip을 제거하고, close는 `X` 버튼 중심으로 정리 |
| 예외 / 에러 | iPad는 동작 차이가 있고, cancel flow 위치도 keyboard 상태에 따라 달라짐 |
| XLT / Message | 없음 |
| 비고 / History | `12.12.0`에는 cancel flow와 favicon fetch 개선이 함께 들어감 |

#### Source Highlights

- IAB: swipe down은 close 유지
- LIFF: swipe down은 minimize로 전환, drag & swipe 제거
- cancel flow는 iPhone/iPad orientation 및 keyboard 상태에 따라 위치가 달라짐

### Spec 004. Edge case와 수용된 제약

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Browser over browser / call / PIP / LIFF transition / sendMessages |
| 유저 액션 / 트리거 | minimized browser 위에서 다른 URL을 열거나, call/PIP/video/music/다른 LIFF로 전환할 때 |
| 기본 동작 | 새 browser를 열면 최신 browser가 우선하고, call/PIP/video가 떠 있으면 minimized browser를 숨겼다가 상위 PIP 종료 후 다시 보여 주는 흐름을 따른다 |
| 정책 | LIFF transition에서는 현재 열린 LIFF app의 원래 설정을 존중하고, non-LIFF app으로 이동해도 minimize 유지가 가능하다 (`12.14.0+`) |
| 예외 / 에러 | `chat_message.write`를 가진 LIFF는 원래 chat room으로 message가 전송되는 UX 문제 때문에 minimize 대상에서 제외하고, `IAB on LIFF` 같은 구조는 close/minimize 아키텍처 제약으로 accepted spec 처리 |
| XLT / Message | 없음 |
| 비고 / History | subwindow/shareTargetPicker/browser modal/full-flex tooltip 미표시 등은 모두 cost/UX 이유로 accept as spec |

#### Source Highlights

- 다른 URL(B)을 열어 닫으면, iOS는 기존 minimized A를 다시 보여 주는 흐름이 기본
- call PIP / video PIP / LINE MUSIC PIP가 있으면 minimized browser는 숨김 우선
- `chat_message.write` scope LIFF는 sendMessages 대상 room 혼란 때문에 minimize 제외

### Spec 005. Apple QA 배경과 phase별 rollout

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Release history / roadmap |
| 유저 액션 / 트리거 | 기능의 배경, 승인 조건, phase별 rollout 순서를 확인할 때 |
| 기본 동작 | 2022 reopen 문서는 Apple QA와 business constraint를 반영해 “interactive browser를 띄우는 것이 아니라 screenshot 같은 floating window만 허용”이라는 원칙 아래 phase별로 iOS -> Android LIFF 순으로 전개 |
| 정책 | `12.6.0`은 Apple QA 통과용 silent/off release, `12.8.0/12.9.0/12.10.0/12.12.0/12.17.0`에서 iOS 개선, `15.0.0+`에서 Android LIFF user release로 연결 |
| 예외 / 에러 | Android는 공식 PIP 제약과 task separation 이슈로 장기간 spec out 구간이 있었음 |
| XLT / Message | 없음 |
| 비고 / History | reopen wiki와 LIFF functional spec을 함께 봐야 phase history와 실제 operation flow가 이어짐 |

#### Source Highlights

- Apple QA 승인 포인트: interactive browsing/game/video playback 없이 floating window만 표시
- 2022 reopen 문서는 iOS 중심 phase rollout과 Android feasibility 이력을 담고 있음
- LIFF functional spec은 Android permission, edge case, transition policy까지 이어서 정리함

## 4. Related Notes

- category hub: [README.md](README.md)
- related core spec: [05-minimize-A-running-mini-entry-point.md](05-minimize-A-running-mini-entry-point.md)
- related core spec: [06-minimize-B-contextual-tooltip.md](06-minimize-B-contextual-tooltip.md)
- related core spec: [07-minimize-C-audio-policy.md](07-minimize-C-audio-policy.md)
- source wiki: `https://wiki.workers-hub.com/pages/viewpage.action?pageId=917235203`
- source wiki: `https://wiki.workers-hub.com/pages/viewpage.action?pageId=935607357`
---

## 日本語訳

> 多国籍チームで参照しやすいように追加した日本語訳です。仕様判断では、上部の原文と最新の担当チーム確認を優先してください。

# Minimize Browser IAB/LIFF - Reopen

## 0. Quick Reference

|アイテム|コンテンツ|
| --- | --- |
| Source Wiki | `pageId=917235203` / `LIFF - Minimize - Functional Specification` |
| Source Wiki 2 | 「pageId = 935607357」/「（2022）Minimize Browser IAB / LIFF - Reopen」|
| Category Hub | [README.md]（README.md）|
|カテゴリ| `mini-app-browser` |
| Related Core Spec | [05-minimize-A-running-mini-entry-point.md](05-minimize-A-running-mini-entry-point.md), [06-minimize-B-contextual-tooltip.md](06-minimize-B-contextual-tooltip.md), [07-minimize-C-audio-policy.md]（07-minimize-C-audio-policy.md）|
| Coverage | 「LIFF」、「IAB」、「iOS」、「Android」、「iPadの一部を除く」、「Phase1〜Phase3」
|キーワード「LIFF minimize」、「IAB minimize」、「SuspendableV2」、「DISABLE_MINIMIZE」、「swipe down」、「cancel flow」、「edge case」、「permission dialog」

## 1. Scenario Scope

|アイテム|コンテンツ|
| --- | --- |
|シナリオ/機能| IAB / LIFFブラウザ最小化機能の再オープン、エントリアクション、フローティングアイコン、例外フロー
|目的|現在見ているブラウザページを完全に閉じずにアーカイブしてから戻ることができますが、Apple QA制約を超えないように制御
|関連ページ/ Surface | LIFF Browser / IAB / Floating icon / Action Sheet / Cancel flow / Permission dialog |
|関連範囲| iOS中心のphase1〜2、Android LIFF phase3、一部のiPad除外条件|
|状態`RELEASE` / legacy minimize spec backfill | REVOLVE

## 2. Spec Index| Path | Page / Surface | Spec No |アイテム|備考
| --- | --- | --- | --- | --- |
| Operation Flow / Scope | IAB / LIFF | `001` | minimize可能条件と機能ゲート| `DISABLE_MINIMIZE`、ESC、ブラウザタイプ|
|詳細スペック|フローティングアイコン| `002` | minimizeエントリーアクションとアイコンライフサイクル| swipe down / menu / in-app noti |
| 12.17 change / cancel flow | iOS behavior | `003` | close/minimize 動作の切り替えと cancel flow | REVOLVE iOS pivot |
| Edge Case / Constraints | Browser / modal / call / PIP | `004` |オーバーラップ状況、LIFF transition、sendMessages、subwindow制約accept as spec多数|
| Phase history / reopen wiki |リリース/ロールアウト| `005` | Apple QAの背景とフェーズ別展開| 12.6 - > 15.0 |

## 3. Detailed Specs

### Spec 001. minimize 可能条件と feature gate

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | IAB/LIFFブラウザ minimize eligibility | REVOLVE
|ユーザーアクション/トリガーユーザーがブラウザを最小化しようとした場合、またはオペレータがターゲット条件を確認したとき。
|基本動作minimizeは `ESC = ON`状態でサポートされており、LIFFは `Full / Full-flex`ブラウザタイプを前提としており、 `chat_message.write = OFF`、 `DISABLE_MINIMIZE feature未保有`条件を満たす必要があります。
|ポリシー| feature namingは最初の`SuspendableV2`から以後`DISABLE_MINIMIZE`/`NO_MINIMIZE`中心に反転され、基本ONに近づけて動作し、例外サービスのみ無効にする方向に変わる
|例外/エラー| iPadはswipe / menuアクションの一部を除外し、subwindow / shareTargetPicker /ブラウザベースのmodal / action sheetの前で最小化を許可しません。
| XLT /メッセージ|なし
|備考/歴史Android LIFFはuser releaseが `LINE Android v15.0.0+`、iOSは2022 phaseで段階的に開かれる

#### Source Highlights

- LIFF条件: `Full`, `Full-flex`, `ESC ON`, `chat_message.write OFF`
- feature 名称は `SuspendableV2 -> DISABLE_MINIMIZE/NO_MINIMIZE` 方向に変更
- subwindow、shareTargetPicker、modal 前面露出状態は範囲外

### Spec 002. minimize エントリアクションと floating icon lifecycle|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | Swipe down / Action Sheet menu / In-app notification / Floating icon |
|ユーザーアクション/トリガーユーザーはswipe down、 `Minimize browser`メニュー、in-app notificationなどを使用します。
|基本動作LIFFは `swipe down`、Action Sheetの `Minimize browser`、in-app notificationを通じて minimizeでき、 minimize後は小さなfloating iconに切り替わり、タブで再拡張可能
|ポリシー|デフォルトの表示位置は画面右上のメニューを選ばない領域で、アイコンはホールド＆ドラグに移動できます。
|例外/エラー| iOS 12.8時点のoff-screen close、12.12 cancel flow、Android overlay permissionのようなplatform差が存在
| XLT /メッセージ|メニューXLTは `common.action.minimize`、Android permission dialogは `minimize_permission_dialog_title`、 `announcement_message_error_ok` |
|備考/歴史既存のdrag＆swipe minimizeは後続のバージョンで削除手順を踏みます

#### Source Highlights

- LIFF menuの場所： `More from this service provider` すぐ上
- icon tapでexpand, hold & dragに移動
- Androidは `Display over other apps` permission dialogを先行することができる

### Spec 003. 12.17 基準 close/minimize 動作切り替え

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | iOS minimize / close gesture |
|ユーザーアクション/トリガーユーザーが swipe または drag アクションでブラウザを閉じるか minimize しようとしたとき
|基本動作「12.17.0」以降、IABは「drag＆swipe minimize」を削除し、swipe downをcloseに保ち、LIFFは逆にswipe downをcloseではなくminimizeに切り替えます。
|ポリシー| LIFFはdrag＆swipe guideとtooltipを削除し、closeは `X`ボタンの中心にまとめます。
|例外/エラー| iPadは動作に違いがあり、キャンセルフロー位置もキーボードの状態によって異なります。
| XLT /メッセージ|なし
|備考/歴史「12.12.0」には、キャンセルフローとファビコンフェッチの改善が含まれています。

#### Source Highlights

- IAB: swipe downはcloseを維持
- LIFF：swipe downはminimizeに切り替え、drag＆swipeを削除
- cancel flowはiPhone/iPad orientationおよびkeyboardの状態によって位置が変わる

### Spec 004. Edge case と受け入れられた制約|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | Browser over browser / call / PIP / LIFF transition / sendMessages | REVOLVE
|ユーザーアクション/トリガーminimized browser上で別のURLを開くか、call/PIP/video/music/別のLIFFに切り替えるとき
|基本動作新しいブラウザを開くと最新のブラウザが優先し、call/PIP/videoが浮かんでいる場合は最小化ブラウザを非表示にし、上位PIP終了後に再び表示されるフローに従います。
|ポリシー| LIFF transitionでは、現在開いているLIFFアプリの元の設定を尊重し、non-LIFFアプリに移動しても最小限に抑えることができます（`12.14.0+`）|
|例外/エラー| `chat_message.write`を持つLIFFは元のチャットルームにメッセージが送信されるUXの問題のために minimize ターゲットから除外します。
| XLT /メッセージ|なし
|備考/歴史subwindow/shareTargetPicker/browser modal/full-flex tooltip 未表示などはすべて cost/UX の理由で accept as spec

#### Source Highlights

- 別のURL（B）を開いて閉じると、iOSは既存の最小化Aを再度表示するフローがデフォルトです
- call PIP/video PIP/LINE MUSIC PIPがあれば minimized browser は隠す優先
- `chat_message.write` scope LIFF は sendMessages ターゲット room 混乱のため minimize を除く

### Spec 005. Apple QAの背景とフェーズ別ロールアウト

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface |リリース履歴/ロードマップ|
|ユーザーアクション/トリガー機能の背景、承認条件、フェーズごとのロールアウト順序を確認するとき
|基本動作2022 reopenドキュメントはApple QAとbusiness constraintを反映して「interactive browserを浮かべるのではなく、screenshotのようなfloating windowだけを許可」という原則の下、phase別にiOS -> Android LIFF順に展開
|ポリシー| 「12.6.0」はApple QAを通過するためのsilent / off release、
|例外/エラー| Androidは公式のPIP制約とタスクのセグメンテーション問題で長期間のスペックアウトセクションを持っていました。
| XLT /メッセージ|なし
|備考/歴史reopen wikiとLIFF機能仕様を一緒に見なければ、フェーズ履歴と実際の操作フローが続きます。

#### Source Highlights- Apple QA承認ポイント：interactive browsing/game/video playbackなしでfloating windowのみを表示
- 2022 reopenドキュメントはiOS中心のフェイズロールアウトとAndroid feasibilityの履歴を含んでいます
- LIFF functional specはAndroid permission、edge case、transition policyまで続いてまとめる

## 4. Related Notes

- category hub: [README.md](README.md)
- related core spec: [05-minimize-A-running-mini-entry-point.md](05-minimize-A-running-mini-entry-point.md)
- related core spec: [06-minimize-B-contextual-tooltip.md](06-minimize-B-contextual-tooltip.md)
- related core spec: [07-minimize-C-audio-policy.md](07-minimize-C-audio-policy.md)
- source wiki： `https://wiki.workers-hub.com/pages/viewpage.action?pageId=917235203`
- source wiki： `https://wiki.workers-hub.com/pages/viewpage.action?pageId=935607357`
