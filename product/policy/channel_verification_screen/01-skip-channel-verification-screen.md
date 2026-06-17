---
title: "Skip the channel verification screen"
owner: Jean.sjkim
last_updated: 2026-06-17
name: "Skip the channel verification screen"
status: "active"
category: "channel_verification_screen"
wikiurl: "https://wiki.workers-hub.com/pages/viewpage.action?pageId=192550064"
---

# Skip the channel verification screen

## 0. Quick Reference

| 항목 | 내용 |
| --- | --- |
| Parent Folder | `channel_verification_screen` |
| Primary Source | `pageId=192550064` |
| Functional Spec Reference | `pageId=494323158` |
| Related UI Stub | `pageId=494323107` |
| Keywords | `skip channel verification`, `channel consent simplification`, `comprehensive agreement`, `incremental agreement`, `splash screen`, `SKIP_CHANNEL_VERIFICATION_SCREEN`, `SUBWINDOW_OPEN` |
| 목적 | MINI App의 채널 동의 화면 반복 노출을 줄이고, UID 제공 동의와 추가 권한 동의를 단계별로 나누는 기준을 빠르게 찾기 |

## 1. Scenario Scope

| 항목 | 내용 |
| --- | --- |
| 시나리오 / 기능 | Channel verification screen skip / Channel consent simplification |
| 목적 | 모든 MINI App에 대해 최초 1회 포괄 동의를 받고, 이후 개별 MINI App 진입 때 채널 동의 화면을 반복 노출하지 않기 |
| 관련 페이지 | Channel comprehensive agreement screen / Splash screen / Incremental agreement screen / LINE Developers / IIMS |
| 관련 플랫폼 / Surface | MINI App channel / LIFF Login and Profile / DevCenter |
| 우선순위 | `P0` |

## 2. Spec Index

| Path | Page / Surface | Spec No | 항목 | 비고 |
| --- | --- | --- | --- | --- |
| Consent Flow | Channel comprehensive agreement screen | `001` | 포괄 동의 화면 노출 조건과 동작 | `openid` 필수 |
| Splash | Splash screen | `002` | 포괄 동의 후 개별 MINI App 최초 진입 안내 | progress `6000ms -> 1000ms` |
| Incremental | Incremental agreement screen | `003` | 추가 권한 요청 시점과 target API | 일부 scope 제외 |
| Developer Setting | LINE Developers / IIMS | `004` | Channel consent simplification ON/OFF와 scope 정책 | 신규 앱 default ON, 기존 앱 default OFF |
| UI Components | Consent / Splash / Incremental UI | `005` | UI 구성 요소와 XLT key | close button은 Native 제공 |

## 3. Detailed Specs

### Spec 001. Channel comprehensive agreement screen

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Channel comprehensive agreement screen |
| 유저 액션 / 트리거 | 유저가 Channel consent simplification 대상 MINI App에 진입 |
| 기본 동작 | 유저가 MINI App 전체에 대한 UID 제공 포괄 동의에 동의하면 `Skip verification screen mode`로 진입 |
| 정책 | `SKIP_CHANNEL_VERIFICATION_SCREEN` feature 보유, 유저가 아직 포괄 동의하지 않음, app이 `openid` 요청, LINE Client version `> 11.13.0`, LIFF Transition 직후가 아님, app 요청 권한에 아직 동의하지 않음, 마지막 `Not now` 후 24시간 경과 시 노출 |
| 예외 / 에러 | 조건을 만족하지 않거나 유저가 cancel하면 일반 channel verification screen과 normal login flow로 진행 |
| XLT / Message | title: `channel.title.comprehensiveagreement`, allow: `loginv21.button.comprehensive.allow`, cancel: `loginv21.button.comprehensive.cancel` |
| 비고 / History | `Not now`는 24시간 동안 전체 MINI App 기준으로 포괄 동의 화면을 숨김 |

#### UI Component

| Display Area | Item | Component | XLT / 내용 | Behavior |
| --- | --- | --- | --- | --- |
| `1` | Image | Image | Channel Icon | - |
| `2` | Title | Text | `channel.title.comprehensiveagreement` / `channel_title_comprehensiveagreement` | LINE `11.14.0`에서는 header title 공백, `11.15.0`에서 신규 XLT 반영 예정 |
| `3~7` | Agreement description | Text / Image | `loginv21.text.comprehensive.section1.*`, `section2.*` | UID 제공과 MINI App 진입 안내 |
| `8` | Allow button | Button | `loginv21.button.comprehensive.allow` | 화면을 닫고 MINI App 진입 |
| `9` | Cancel button | Button | `loginv21.button.comprehensive.cancel` | 화면을 닫고 MINI App 진입 불가 |
| `10` | Close button | Button | Native implementation | LINE `v26.0.0`부터 기본 숨김, 10초 초과 로딩 또는 WebView error 시 표시 |

### Spec 002. Splash screen

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Splash screen |
| 유저 액션 / 트리거 | 포괄 동의 이후, 해당 MINI App이 바로 직전에 comprehensive agreement page를 보여주지 않았고 아직 `openid` 권한을 얻지 않은 상태에서 진입 |
| 기본 동작 | 유저에게 MINI App 진입 중임을 보여주고, 진행 후 app이 `openid` 권한을 얻음 |
| 정책 | 한 번 해당 app에 진입하면 다시 보이지 않음 |
| 예외 / 에러 | 유저가 LINE setting의 authorized app page에서 `openid` 권한을 unlink하면 splash screen 재노출 |
| XLT / Message | title: `loginv21.text.splash.title`, description: `loginv21.text.splash.description`, cancel: `loginv21.button.splash.cancel`, go to service: `loginv21.button.splash.skip` |
| 비고 / History | progress bar duration은 `LIFF-660` 기준 `6000ms`에서 `1000ms`로 변경 |

#### UI Component

| Display Area | Item | Component | XLT / 내용 | Behavior |
| --- | --- | --- | --- | --- |
| `1` | Icon image | Image | Channel Icon | - |
| `2` | Title | Text | `loginv21.text.splash.title`, `{{Channel name}}` 포함 | - |
| `3` | Progress bar | Progress bar | 약 `1000ms` | 진입 진행 상태 표시 |
| `4` | Description | Text | `loginv21.text.splash.description` | - |
| `5` | Cancel button | Button | `loginv21.button.splash.cancel` | 진입 취소 |
| `6` | Go to service button | Button | `loginv21.button.splash.skip` | 즉시 서비스 열기 |
| `7` | Close button | Button | Native implementation | LINE `v26.0.0`부터 기본 숨김, 10초 초과 로딩 또는 WebView error 시 표시 |

### Spec 003. Incremental agreement screen

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Incremental agreement screen / Request permission page |
| 유저 액션 / 트리거 | MINI App 사용 중 추가 권한이 필요한 API 호출 |
| 기본 동작 | 이미 `Skip verification screen mode`인 유저에게 남은 권한을 한 번에 요청 |
| 정책 | `SKIP_CHANNEL_VERIFICATION_SCREEN` feature 보유, skip mode 상태, 아직 허용되지 않은 권한이 1개 이상 있을 때 노출 |
| 예외 / 에러 | `openchat.info`, `openchat.create.join`, `openchat.term.agreement.status`는 incremental agreement screen 미지원 |
| XLT / Message | detail link: `loginv21.text.userConsent.detailOfAgreement`, `loginv21.button.userConsent.detailOfAgreement` |
| 비고 / History | `bot_prompt=aggressive`는 incremental agreement screen에서 `normal`처럼 동작 |

#### Target APIs

| API | 목적 |
| --- | --- |
| `liff.getProfile` | profile scope와 기타 권한 취득 |
| `liff.getFriendship` | friendship 관련 권한 취득 |
| `liff.sendMessages` | `chat_message.write`와 기타 권한 취득 |
| `liff.permission.requestAll` | 권한을 의도적으로 한 번에 요청 |

#### UI Component

| Area | Item | Behavior |
| --- | --- | --- |
| Header area | Title / Cancel | Cancel 시 request permission page 닫힘 |
| Provider area | Icon / Service name / Provider / Detail button | Provider detail 2-depth로 이동 |
| Permission area | Permission name / description / On-Off | 권한별 check / uncheck |
| Linked OA area | OA icon / name / Add button | Linked OA가 있으면 permission page 노출 때마다 고정 노출 |
| Allow button area | Allow button | 권한 허용 후 request permission page 닫힘 |
| Provider detail | Back / provider info / description | 1-depth로 복귀 가능 |
| Important description detail | Back / description | 요청 권한 상세 설명 |

### Spec 004. Developer setting and scope policy

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | LINE Developers / IIMS |
| 유저 액션 / 트리거 | CP가 MINI App channel의 LIFF tab에서 Channel consent simplification 설정 |
| 기본 동작 | ON이면 channel consent screen을 skip하고, `openid`는 필수 ON, 다른 scope는 incremental agreement에서 요청 가능 |
| 정책 | 신규 MINI App은 default ON, 기존 MINI App은 default OFF |
| 예외 / 에러 | Bot link feature ON + Channel consent simplification ON + scope가 `openid`만 선택된 경우 OA Add Friend를 사용자 화면에 표시하기 어려움 |
| XLT / Message | DevCenter notice message 필요 |
| 비고 / History | 설정 ON 시 `SKIP_CHANNEL_VERIFICATION_SCREEN`과 `SUBWINDOW_OPEN` feature가 함께 ON |

#### Developer guide notes

- Channel agreement simplification 기능은 LINE Developers의 MINI App channel > LIFF tab에서 설정
- ON이면 모든 MINI App에 대한 UID 제공 동의를 한 번만 받고, 개별 channel consent 반복 노출을 줄임
- 추가 permission은 incremental screen에서 요청
- 사용 조건은 LIFF SDK `2.13+`, LINE `11.14.0+`

### Spec 005. Scope and known constraints

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | LIFF Login / MINI App channel |
| 유저 액션 / 트리거 | 기능 적용 여부를 검토할 때 |
| 기본 동작 | JP MINI App channel을 중심으로 제공 |
| 정책 | comprehensive agreement는 JP channel 중심, incremental agreement 자체는 all region release 가능 |
| 예외 / 에러 | LIFF Transition, OpenChat 미지원. 유저가 포괄 동의를 거절해도 24시간 후 다시 볼 수 있고, 한 번 승인하면 유저가 직접 취소하는 기능은 없음 |
| XLT / Message | 없음 |
| 비고 / History | 외부 브라우저 AutoLogin 후 consent screen 자동 이동 제약 존재 |

## 4. Related Notes

- category hub: [README.md](README.md)
- primary wiki: `https://wiki.workers-hub.com/pages/viewpage.action?pageId=192550064`
- functional spec: `https://wiki.workers-hub.com/pages/viewpage.action?pageId=494323158`
- related UI spec stub: `https://wiki.workers-hub.com/pages/viewpage.action?pageId=494323107`
- related change spec: [02-close-button-ui-improvement.md](02-close-button-ui-improvement.md)
---

## 日本語訳

> 多国籍チームで参照しやすいように追加した日本語訳です。仕様判断では、上部の原文と最新の担当チーム確認を優先してください。

# Skip the channel verification screen

## 0. Quick Reference

|アイテム|コンテンツ|
| --- | --- |
| Parent Folder | `channel_verification_screen` |
| Primary Source | 「pageId = 192550064」|
| Functional Spec Reference | 「pageId = 494323158」|
| Related UI Stub | 「pageId = 494323107」|
|キーワード`skip channel verification`, `channel consent simplification`, `comprehensive agreement`, `incremental agreement`, `splash screen`, `SKIP_CHANNEL_VERIFICATION_SCREEN`, `SUBWINDOW_OPEN` |
|目的| MINIアプリのチャンネル同意

## 1. Scenario Scope

|アイテム|コンテンツ|
| --- | --- |
|シナリオ/機能| Channel verification screen skip / Channel consent simplification | REVOLVE
|目的|すべてのMINIアプリに対して最初の1回の包括的な同意を得てから、個々のMINIアプリに入ったときにチャンネル同意画面を繰り返し公開しないでください。
|関連ページ| Channel comprehensive agreement screen / Splash screen / Incremental agreement screen / LINE Developers / IIMS |
|関連プラットフォーム/ Surface | MINI App channel / LIFF Login and Profile / DevCenter | REVOLVE
|優先順位「P0」|

## 2. Spec Index

| Path | Page / Surface | Spec No |アイテム|備考
| --- | --- | --- | --- | --- |
| Consent Flow | Channel comprehensive agreement screen | `001` |包括同意画面露出条件と動作`openid`必須|
| Splash |スプラッシュスクリーン| `002` |包括同意後の個別MINIアプリ初参入ガイド| progress `6000ms -> 1000ms` |
| Incremental | Incremental agreement screen | `003` |追加の権限を要求する時点とターゲットAPI |一部のスコープを除く
|開発者設定| LINE Developers / IIMS | `004` | Channel consent simplification ON / OFFとscopeポリシー|新規アプリdefault ON、既存アプリdefault OFF |
| UIコンポーネント| Consent / Splash / Incremental UI | `005` | UIコンポーネントとXLTキー| close buttonはNative提供|

## 3. Detailed Specs

### Spec 001. Channel comprehensive agreement screen|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | Channel comprehensive agreement screen |
|ユーザーアクション/トリガーユーザーがチャンネルコンセンサスシンプリフィケーションターゲットMINIアプリに入る
|基本動作ユーザーがMINIアプリ全体のUIDを提供する包括的な同意に同意すると、「Skip verification screen mode」に入ります。
|ポリシー| `SKIP_CHANNEL_VERIFICATION_SCREEN` feature 保持、ユーザーがまだ包括同意していない、app が `openid` 要求​​、LINE Client version `> 11.13.0`、LIFF Transition 直後ではない、app 要求権限にまだ同意していない、最後の `Not now` 後 24 時間経過時に露出
|例外/エラー|条件を満たさない場合、またはユーザーがキャンセルした場合は、通常のchannel verification screenとnormal login flowに進みます。
| XLT /メッセージ| title: `channel.title.comprehensiveagreement`, allow: `loginv21.button.comprehensive.allow`, cancel: `loginv21.button.comprehensive.cancel` |
|備考/歴史「Not now」は24時間のMINIアプリ全体で包括的な同意画面を隠します。

#### UI Component

|ディスプレイエリア|アイテム| Component | XLT /コンテンツ| Behavior |
| --- | --- | --- | --- | --- |
| 「1」|画像|画像|チャンネルアイコン| - |
| 「2」|タイトル| Text | `channel.title.comprehensiveagreement` / `channel_title_comprehensiveagreement` | LINE `11.14.0`ではheader titleスペース、 `11.15.0`で新規XLTを反映予定
| 「3〜7」| Agreement description |テキスト/イメージ| `loginv21.text.comprehensive.section1.*`、`section2.*` | UID提供とMINIアプリエントリガイド|
| `8` | Allow button |ボタン| `loginv21.button.comprehensive.allow` |画面を閉じてMINIアプリに入る|
| `9` | Cancel button |ボタン| `loginv21.button.comprehensive.cancel` |画面を閉じてMINIアプリに入ることはできません。
| 「10」|クローズボタン|ボタン| Native implementation | LINE `v26.0.0`からデフォルトの非表示、10秒超のロード、またはWebView error時の表示

### Spec 002. Splash screen|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface |スプラッシュスクリーン|
|ユーザーアクション/トリガー包括的な同意の後、そのMINIアプリは直前にcomprehensive agreement pageを示しておらず、まだopenid権限を取得していません。
|基本動作ユーザーがMINIアプリに入っていることを示し、進行後にアプリが `openid`権限を取得する
|ポリシー|一度そのアプリに入ると、もう見えません。
|例外/エラー|ユーザーがLINE settingのauthorized app pageで `openid`権限をunlinkするとsplash screenを再露出
| XLT /メッセージ| title: `loginv21.text.splash.title`, description: `loginv21.text.splash.description`, cancel: `loginv21.button.splash.cancel`, go to service: `loginv21.button.splash.skip` |
|備考/歴史progress bar durationは「LIFF-660」基準「6000ms」から「1000ms」に変更

#### UI Component

|ディスプレイエリア|アイテム| Component | XLT /コンテンツ| Behavior |
| --- | --- | --- | --- | --- |
| 「1」| Icon image |画像|チャンネルアイコン| - |
| 「2」|タイトル| Text | `loginv21.text.splash.title`、 `{{Channel name}}`を含む| - |
| 「3」| Progress bar | Progress bar |約「1000ms」|進入進行状況表示|
| `4` |説明| Text | `loginv21.text.splash.description` | - |
| `5` | Cancel button |ボタン| `loginv21.button.splash.cancel` |エントリーキャンセル
| `6` | Go to service button |ボタン| `loginv21.button.splash.skip` |即時サービスを開く
| `7` |クローズボタン|ボタン| Native implementation | LINE `v26.0.0`からデフォルトの非表示、10秒超のロード、またはWebView error時の表示

### Spec 003. Incremental agreement screen|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | Incremental agreement screen / Request permission page |
|ユーザーアクション/トリガーMINIアプリの使用中に追加の権限を必要とするAPI呼び出し
|基本動作すでに `Skip verification screen mode`であるユーザーに残った権限を一度に要求
|ポリシー| `SKIP_CHANNEL_VERIFICATION_SCREEN`機能保持、スキップモード状態、まだ許可されていない権限が1つ以上ある場合の露出
|例外/エラー| 「openchat.info」、「openchat.create.join」、「openchat.term.agreement.status」はincremental agreement screen
| XLT /メッセージ|詳細リンク： `loginv21.text.userConsent.detailOfAgreement`、 `loginv21.button.userConsent.detailOfAgreement` |
|備考/歴史`bot_prompt = aggressive`はincremental agreement screenで `normal`のように動作します

#### Target APIs

| API |目的|
| --- | --- |
| `liff.getProfile` | profile scopeと他の権限を取得|
| `liff.getFriendship` |友達関連の権利を取得|
| `liff.sendMessages` | `chat_message.write`と他の権限を取得|
| `liff.permission.requestAll` |権限を意図的に一度に要求する

#### UI Component

|エリア|アイテム| Behavior |
| --- | --- | --- |
|ヘッドエリア| Title / Cancel |キャンセル時のリクエスト許可ページを閉じる|
| Provider area |アイコン/サービス名/プロバイダ/詳細ボタン| Provider detail 2-depthに移動します。
| Permission area | Permission name/description/On-Off |特権別チェック/アンチェック|
|リンクされたOAエリア| OA icon/name/Add button |リンクされたOAがある場合、permission page露出ごとに固定露出
| Allow button area | Allow button |許可を許可した後に要求許可ページを閉じる
| Provider detail | Back / provider info / description | 1-depthに戻ることができます。
| Important description detail | Back / description |要求権限詳細説明|

### Spec 004. Developer setting and scope policy|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | LINE Developers / IIMS |
|ユーザーアクション/トリガーCPがMINI App channelのLIFFタブでChannel consent simplificationを設定する
|基本動作ONの場合はchannel consent screenをスキップし、`openid`は必須ON、他のscopeはincremental agreementからリクエスト可能
|ポリシー|新規MINIアプリはdefault ON、既存のMINIアプリはdefault OFF
|例外/エラー| Bot link feature ON + Channel consent simplification ON + scopeが`openid`のみを選択した場合、OA Add Friendをユーザー画面に表示するのが難しい
| XLT /メッセージ| DevCenterの通知メッセージが必要|
|備考/歴史ONに設定すると、「SKIP_CHANNEL_VERIFICATION_SCREEN」と「SUBWINDOW_OPEN」機能が一緒にON

#### Developer guide notes

- Channel agreement simplification機能はLINE DevelopersのMINI App channel > LIFF tabで設定
- ONの場合は、すべてのMINIアプリのUID提供の同意を1回だけ受け取り、個々のチャンネルコンセントの繰り返し露出を減らす
- 追加のpermissionはincremental screenからリクエスト
- 使用条件はLIFF SDK `2.13+`、LINE `11.14.0+`

### Spec 005. Scope and known constraints

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | LIFFログイン/ミニアプリチャンネル|
|ユーザーアクション/トリガー機能が適用されているかどうかを確認するとき
|基本動作JP MINIアプリチャンネルを中心に提供
|ポリシー| comprehensive agreementはJP channel中心、incremental agreement自体はall region release可能
|例外/エラー| LIFF Transition、OpenChat未サポート。ユーザーが包括同意を拒否しても24時間後に再び見ることができ、一度承認するとユーザーが直接キャンセルする機能はありません。
| XLT /メッセージ|なし
|備考/歴史外部ブラウザ AutoLogin 後 consent screen 自動移動制約が存在します。

## 4. Related Notes

- category hub: [README.md](README.md)
- primary wiki: `https://wiki.workers-hub.com/pages/viewpage.action?pageId=192550064`
- functional spec： `https://wiki.workers-hub.com/pages/viewpage.action?pageId=494323158`
- related UI spec stub: `https://wiki.workers-hub.com/pages/viewpage.action?pageId=494323107`
- related change spec: [02-close-button-ui-improvement.md](02-close-button-ui-improvement.md)
