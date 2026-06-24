<!-- auto-translated: 2026-06-24 -->

---
title: "チャネル確認画面をスキップ"
owner: Jean.sjkim
last_updated: 2026-06-17
name: "チャネル確認画面をスキップ"
status: "active"
category: "channel_verification_screen"
wikiurl: "https://wiki.workers-hub.com/pages/viewpage.action?pageId=192550064"
---

# チャネル確認画面をスキップ

## 0. クイックリファレンス

| アイテム | コンテンツ |
| --- | --- |
| Parent Folder | `channel_verification_screen` |
| Primary Source | `pageId=192550064` |
| Functional Spec Reference | `pageId=494323158` |
| Related UI Stub | `pageId=494323107` |
| キーワード | `skip channel verification`, `channel consent simplification`, `comprehensive agreement`, `incremental agreement`, `splash screen`, `SKIP_CHANNEL_VERIFICATION_SCREEN`, `SUBWINDOW_OPEN` |
| 目的 | MINI Appのチャネル同意画面の繰り返し露出を減らし、UID提供同意と追加権限同意を段階的に分ける基準を迅速に見つける |

## 1. シナリオ範囲

| アイテム | コンテンツ |
| --- | --- |
| シナリオ / 機能 | Channel verification screen skip / Channel consent simplification |
| 目的 | すべてのMINI Appに対し最初の1回で包括的同意を取得し、その後個別のMINI Appに入る際にチャネル同意画面を繰り返し表示しない |
| 関連ページ | Channel comprehensive agreement screen / Splash screen / Incremental agreement screen / LINE Developers / IIMS |
| 関連プラットフォーム / Surface | MINI App channel / LIFF Login and Profile / DevCenter |
| 優先順位 | `P0` |

## 2. 仕様インデックス

| パス | ページ / サーフェス | 仕様番号 | アイテム | 備考 |
| --- | --- | --- | --- | --- |
| 同意フロー | Channel comprehensive agreement screen | `001` | 包括同意画面露出条件と動作 | `openid`必須 |
| スプラッシュ | スプラッシュ画面 | `002` | 包括同意後、個別MINI Appへの初回入場案内 | progress `6000ms -> 1000ms` |
| インクリメンタル | Incremental agreement screen | `003` | 追加権限要求時点とターゲットAPI | 一部スコープを除く |
| デベロッパー設定 | LINE Developers / IIMS | `004` | チャネル同意の簡素化ON/OFFとスコープポリシー | 新規アプリdefault ON、既存アプリdefault OFF |
| UIコンポーネント | Consent / Splash / Incremental UI | `005` | UI構成要素とXLTキー | クローズボタンはNative提供 |

## 3. 詳細仕様

### 仕様 001. Channel comprehensive agreement screen

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | Channel comprehensive agreement screen |
| ユーザーアクション / トリガ | ユーザーがChannel consent simplification対象MINI Appに入る |
| 基本動作 | ユーザーがMINI App全体へのUID提供に関する包括同意に同意すると `Skip verification screen mode` に移行 |
| ポリシー | `SKIP_CHANNEL_VERIFICATION_SCREEN`フィーチャー所有、ユーザーがまだ包括同意していない、appが`openid`を要求、LINEクライアントバージョン`> 11.13.0`、LIFFトランジション直後ではない、app要求権限にまだ同意していない、最後の`Not now`後24時間経過時に表示 |
| 例外 / エラー | 条件が満たされない場合やユーザーがキャンセルした場合は、通常のchannel verification screenおよびnormal login flowで進行 |
| XLT / メッセージ | title: `channel.title.comprehensiveagreement`, allow: `loginv21.button.comprehensive.allow`, cancel: `loginv21.button.comprehensive.cancel` |
| 備考 / 歴史 | `Not now`は24時間、MINI App全体に対し包括同意画面を非表示にする |

#### UIコンポーネント

| ディスプレイエリア | アイテム | コンポーネント | XLT / 内容 | 動作 |
| --- | --- | --- | --- | --- |
| `1` | 画像 | 画像 | チャンネルアイコン | - |
| `2` | タイトル | テキスト | `channel.title.comprehensiveagreement` / `channel_title_comprehensiveagreement` | LINE `11.14.0`ではヘッダータイトル空白、`11.15.0`で新XLT反映予定 |
| `3~7` | 同意説明 | テキスト / 画像 | `loginv21.text.comprehensive.section1.*`, `section2.*` | UID提供とMINI App入場案内 |
| `8` | 許可ボタン | ボタン | `loginv21.button.comprehensive.allow` | 画面を閉じてMINI App入場 |
| `9` | キャンセルボタン | ボタン | `loginv21.button.comprehensive.cancel` | 画面を閉じてMINI App入場不可 |
| `10` | クローズボタン | ボタン | Native implementation | LINE `v26.0.0`からデフォルト非表示、10秒超過ローディングまたはWebView error時に表示 |

### 仕様 002. スプラッシュ画面

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | スプラッシュ画面 |
| ユーザーアクション / トリガ | 包括同意後、該当MINI Appが直前にcomprehensive agreement pageを表示しておらず、まだ`openid`権限を得ていない状態で入場 |
| 基本動作 | ユーザーにMINI Appの入場中であることを示し、進行後にappが `openid`権限を得る |
| ポリシー | 一度そのappに入場すると再表示されない |
| 例外 / エラー | ユーザーがLINE設定のauthorized app pageで `openid`権限をunlinkするとスプラッシュ画面を再表示 |
| XLT / メッセージ | title: `loginv21.text.splash.title`, description: `loginv21.text.splash.description`, cancel: `loginv21.button.splash.cancel`, go to service: `loginv21.button.splash.skip` |
| 備考 / 歴史 | プログレスバーの持続時間は`LIFF-660`基準`6000ms`から`1000ms`に変更 |

#### UIコンポーネント

| ディスプレイエリア | アイテム | コンポーネント | XLT / 内容 | 動作 |
| --- | --- | --- | --- | --- |
| `1` | アイコン画像 | 画像 | チャンネルアイコン | - |
| `2` | タイトル | テキスト | `loginv21.text.splash.title`, `{{Channel name}}`含む | - |
| `3` | プログレスバー | プログレスバー | 約`1000ms` | 入場進行状態表示 |
| `4` | 説明 | テキスト | `loginv21.text.splash.description` | - |
| `5` | キャンセルボタン | ボタン | `loginv21.button.splash.cancel` | 入場キャンセル |
| `6` | サービスに移動ボタン | ボタン | `loginv21.button.splash.skip` | 即時サービスオープン |
| `7` | クローズボタン | ボタン | Native implementation | LINE `v26.0.0`からデフォルト非表示、10秒超過ローディングまたはWebView error時に表示 |

### 仕様 003. Incremental agreement screen

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | Incremental agreement screen / Request permission page |
| ユーザーアクション / トリガ | MINI App使用中に追加権限が必要なAPI呼び出し |
| 基本動作 | 既に `Skip verification screen mode`であるユーザーに残りの権限を一度に要求 |
| ポリシー | `SKIP_CHANNEL_VERIFICATION_SCREEN`機能保有、スキップモード状態、まだ許可されていない権限が1つ以上ある場合に表示 |
| 例外 / エラー | `openchat.info`, `openchat.create.join`, `openchat.term.agreement.status`はincremental agreement screen未対応 |
| XLT / メッセージ | 詳細リンク: `loginv21.text.userConsent.detailOfAgreement`, `loginv21.button.userConsent.detailOfAgreement` |
| 備考 / 歴史 | `bot_prompt=aggressive`はincremental agreement screenで`normal`のように動作 |

#### ターゲットAPI

| API | 目的 |
| --- | --- |
| `liff.getProfile` | プロフィールスコープと他の権限取得 |
| `liff.getFriendship` | フレンドシップ関連の権限取得 |
| `liff.sendMessages` | `chat_message.write`と他の権限取得 |
| `liff.permission.requestAll` | 権限を意図的に一括要求 |

#### UIコンポーネント

| エリア | アイテム | 動作 |
| --- | --- | --- |
| ヘッダーエリア | Title / Cancel | キャンセル時にrequest permission pageを閉じる |
| Providerエリア | アイコン/サービス名/プロバイダ/詳細ボタン | Provider detail 2-depthへ移動 |
| Permissionエリア | Permission名/説明/On-Off | 権限別チェック/解除 |
| Linked OAエリア | OAアイコン/名前/追加ボタン | リンクされたOAが存在する場合、permission page表示時に固定表示 |
| 許可ボタンエリア | 許可ボタン | 権限許可後にrequest permission pageを閉じる |
| Provider詳細 | 戻る/プロバイダ情報/説明 | 1-depthに戻ることが可能 |
| 重要説明詳細 | 戻る/説明 | 要求権限詳細説明 |

### 仕様 004. デベロッパー設定とスコープポリシー

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | LINE Developers / IIMS |
| ユーザーアクション / トリガ | CPがMINI App channelのLIFFタブでチャネル同意の簡素化を設定 |
| 基本動作 | ONの場合はチャネル同意画面をスキップし、`openid`は必須ON、他のスコープはincremental agreementで要求可能 |
| ポリシー | 新規MINI Appはdefault ON、既存MINI Appはdefault OFF |
| 例外 / エラー | Bot link機能ON + Channel consent simplification ON + scopeが`openid`のみ選択された場合、OA Add Friendをユーザー画面に表示するのが困難 |
| XLT / メッセージ | DevCenterの通知メッセージ必要 |
| 備考 / 歴史 | 設定ON時に`SKIP_CHANNEL_VERIFICATION_SCREEN`と`SUBWINDOW_OPEN`機能が一緒にON |

#### デベロッパーガイドノート

- Channel agreement simplification機能はLINE DevelopersのMINI App channel > LIFFタブで設定
- ONの場合はすべてのMINI Appに対してUID提供の同意を一度だけ受け、その後の個別チャネル同意の繰り返し露出を減少
- 追加のpermissionはincremental screenから要求
- 使用条件はLIFF SDK `2.13+`, LINE `11.14.0+`

### 仕様 005. スコープと既知の制約

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | LIFFログイン/ MINI Appチャネル |
| ユーザーアクション / トリガ | 機能適用の検討時 |
| 基本動作 | JP MINI Appチャネルを中心に提供 |
| ポリシー | comprehensive agreementはJPチャンネル中心、incremental agreement自体は全地域でリリース可能 |
| 例外 / エラー | LIFFトランジション、OpenChat未対応。ユーザーが包括同意を拒否しても24時間後に再び見ることができ、一度承認するとユーザーが直接キャンセルする機能はなし |
| XLT / メッセージ | なし |
| 備考 / 歴史 | 外部ブラウザAutoLogin後にconsent screen自動移動制約あり |

## 4. 関連メモ

- カテゴリハブ: [README.md](README.md)
- プライマリウィキ: `https://wiki.workers-hub.com/pages/viewpage.action?pageId=192550064`
- 機能仕様: `https://wiki.workers-hub.com/pages/viewpage.action?pageId=494323158`
- 関連UI仕様スタブ: `https://wiki.workers-hub.com/pages/viewpage.action?pageId=494323107`
- 関連変更仕様: [02-close-button-ui-improvement.md](02-close-button-ui-improvement.md)
---