<!-- auto-translated: 2026-06-24 -->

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

| アイテム | コンテンツ |
| --- | --- |
| Source Wiki | `pageId=917235203` / `LIFF - Minimize - Functional Specification` |
| Source Wiki 2 | `pageId=935607357` / `(2022) Minimize Browser IAB/LIFF - Reopen` |
| Category Hub | [README.md](README.md) |
| カテゴリ | `mini-app-browser` |
| Related Core Spec | [05-minimize-A-running-mini-entry-point.md](05-minimize-A-running-mini-entry-point.md), [06-minimize-B-contextual-tooltip.md](06-minimize-B-contextual-tooltip.md), [07-minimize-C-audio-policy.md](07-minimize-C-audio-policy.md) |
| Coverage | `LIFF`, `IAB`, `iOS`, `Android`, `iPadの一部を除く`, `Phase1 ~ Phase3` |
| キーワード | `LIFF minimize`, `IAB minimize`, `SuspendableV2`, `DISABLE_MINIMIZE`, `swipe down`, `cancel flow`, `edge case`, `permission dialog` |

## 1. Scenario Scope

| アイテム | コンテンツ |
| --- | --- |
| シナリオ / 機能 | IAB/LIFFブラウザ最小化機能の再オープン、エントリアクション、フローティングアイコン、例外フロー |
| 目的 | 現在見ているブラウザページを完全に閉じずにアーカイブしてから戻ることができますが、Apple QA制約を超えないように制御 |
| 関連ページ / Surface | LIFF Browser / IAB / Floating icon / Action Sheet / Cancel flow / Permission dialog |
| 関連範囲 | iOS中心のphase1〜2, Android LIFF phase3, 一部のiPad除外条件 |
| 状態 | `RELEASE` / legacy minimize spec backfill |

## 2. Spec Index

| Path | Page / Surface | Spec No | アイテム | 備考 |
| --- | --- | --- | --- | --- |
| Operation Flow / Scope | IAB / LIFF | `001` | minimize可能条件と機能ゲート | `DISABLE_MINIMIZE`, ESC, ブラウザタイプ |
| Detailed Specs | Floating icon | `002` | minimizeエントリーアクションとアイコンライフサイクル | swipe down / menu / in-app noti |
| 12.17 change / cancel flow | iOS behavior | `003` | close/minimize動作の切り替えとcancel flow | iOS pivot |
| Edge Case / Constraints | Browser / modal / call / PIP | `004` | オーバーラップ状況、LIFF transition、sendMessages、subwindow制約 | accept as spec多数 |
| Phase history / reopen wiki | Release / rollout | `005` | Apple QA背景とフェーズ別展開 | 12.6 -> 15.0 |

## 3. Detailed Specs

### Spec 001. minimize可能条件とfeature gate

| 区分 | コンテンツ |
| --- | --- |
| 関連ページ / Surface | IAB / LIFF browser minimize eligibility |
| ユーザーアクション / トリガー | ユーザーがブラウザを最小化しようとした場合、またはオペレータがターゲット条件を確認したとき |
| 基本動作 | minimizeは `ESC=ON`状態でサポートされており、LIFFは `Full/Full-flex`ブラウザタイプを前提として `chat_message.write=OFF`、 `DISABLE_MINIMIZE feature未保有`条件を満たす必要がある |
| ポリシー | feature namingは初期 `SuspendableV2`から以降 `DISABLE_MINIMIZE`/`NO_MINIMIZE`中心に反転され、基本ONに近づけて運用し、例外サービスのみ無効にする方向に変わる |
| 例外 / エラー | iPadは一部swipe/menuアクションが除外され、subwindow/shareTargetPicker/ブラウザベースmodal/action sheetの前では最小化を許可しない |
| XLT / メッセージ | なし |
| 備考 / History | Android LIFFはuser releaseが `LINE Android v15.0.0+`, iOSは2022 phaseで段階的に開放 |

#### Source Highlights

- LIFF条件: `Full`, `Full-flex`, `ESC ON`, `chat_message.write OFF`
- feature名称は `SuspendableV2 -> DISABLE_MINIMIZE/NO_MINIMIZE`方向に変更
- subwindow、shareTargetPicker、modal前面露出状態は範囲外

### Spec 002. minimizeエントリアクションとfloating icon lifecycle

| 区分 | コンテンツ |
| --- | --- |
| 関連ページ / Surface | Swipe down / Action Sheet menu / In-app notification / Floating icon |
| ユーザーアクション / トリガー | ユーザーがswipe down、 `Minimize browser` メニュー、in-app notification などを使用 |
| 基本動作 | LIFFは `swipe down`、Action Sheetの `Minimize browser`、in-app notificationを通じてminimizeでき、minimize後は小さなfloating iconに切り替わりタップで再拡張可能 |
| ポリシー | 基本表示位置は画面右上メニューを選ばない領域で、アイコンはホールド＆ドラッグで移動可能 |
| 例外 / エラー | iOS 12.8時点のoff-screen close, 12.12 cancel flow, Android overlay permission といったplatform差が存在 |
| XLT / メッセージ | メニューXLTは `common.action.minimize`、Android permission dialogは `minimize_permission_dialog_title`、 `announcement_message_error_ok` |
| 備考 / History | 既存drag＆swipe minimizeは後続バージョンで削除手順を踏む |

#### Source Highlights

- LIFFメニュー位置: `More from this service provider`直上
- icon tapでexpand, hold & dragで移動
- Androidは `Display over other apps` permission dialogを先行する可能性

### Spec 003. 12.17基準close/minimize動作切り替え

| 区分 | コンテンツ |
| --- | --- |
| 関連ページ / Surface | iOS minimize / close gesture |
| ユーザーアクション / トリガー | ユーザーがswipeまたはdragでブラウザを閉じるかminimizeしようとする場合 |
| 基本動作 | `12.17.0`からIABは `drag & swipe minimize` を削除しswipe downをcloseに維持、LIFFは逆にswipe downをcloseではなくminimizeに切り替え |
| ポリシー | LIFFはdrag & swipeガイドとtooltipを削除し、closeは `X`ボタン中心に整理 |
| 例外 / エラー | iPadは動作差があり、cancel flow位置もキーボード状態により異なる |
| XLT / メッセージ | なし |
| 備考 / History | `12.12.0`にはcancel flowとfavicon fetch改善が含まれた |

#### Source Highlights

- IAB: swipe downはclose維持
- LIFF: swipe downはminimizeに転換、drag & swipe削除
- cancel flowはiPhone/iPad orientation及びキーボード状態により位置が変わる

### Spec 004. Edge caseと受け入れられた制約

| 区分 | コンテンツ |
| --- | --- |
| 関連ページ / Surface | Browser over browser / call / PIP / LIFF transition / sendMessages |
| ユーザーアクション / トリガー | minimized browser上で他のURLを開くか、call/PIP/video/music/他のLIFFに切り替える場合 |
| 基本動作 | 新しいブラウザを開くと最新ブラウザが優先し、call/PIP/videoがあればminimized browserを隠し、上位PIP終了後に再表示 |
| ポリシー | LIFF transitionでは現在開いているLIFFアプリの元設定を尊重し、non-LIFFアプリへの移動もminimize 維持可能 (`12.14.0+`) |
| 例外 / エラー | `chat_message.write`を持つLIFFは元のchat roomへメッセージが送信されるUX問題によりminimize 対象外 |
| XLT / メッセージ | なし |
| 備考 / History | subwindow/shareTargetPicker/browser modal/full-flex tooltip未表示などはコスト/UX理由でaccept as spec |

#### Source Highlights

- 他のURL(B)を開いて閉じると、iOSは既存minimized Aを再表示するフローが基本
- call PIP/video PIP/LINE MUSIC PIPがあるとminimized browserは隠す優先
- `chat_message.write`があるLIFFはsendMessages対象room混乱によりminimize除外

### Spec 005. Apple QA背景とフェーズ別ロールアウト

| 区分 | コンテンツ |
| --- | --- |
| 関連ページ / Surface | リリース履歴 / ロードマップ |
| ユーザーアクション / トリガー | 機能の背景、承認条件、フェーズ別ロールアウト順を確認 |
| 基本動作 | 2022 reopenドキュメントはApple QAとビジネス制約を反映し「インタラクティブなブラウザを表示せず、スクリーンショットのようなフローティングウィンドウのみ許可」という原則の下でフェーズ別にiOS -> Android LIFFに順次展開 |
| ポリシー | `12.6.0`はApple QA通過用のsilent/off release, `12.8.0/12.9.0/12.10.0/12.12.0/12.17.0`でiOS改善, `15.0.0+`でAndroid LIFF user releaseへ接続 |
| 例外 / エラー | Androidは公式PIP制約とタスク分離イシューで長期間spec outセクションが存在 |
| XLT / メッセージ | なし |
| 備考 / History | reopen wikiとLIFF functional specを合わせてフェーズ履歴と実際の操作フローが続く |

#### Source Highlights

- Apple QA承認ポイント：インタラクティブブラウジング/ゲーム/ビデオ再生なしでフローティングウィンドウのみ表示
- 2022 reopenドキュメントはiOS中心フェーズロールアウトとAndroid feasibility歴史を含む
- LIFF functional specはAndroid permission、edge case、transition policyまで続けて整理

## 4. Related Notes

- category hub: [README.md](README.md)
- related core spec: [05-minimize-A-running-mini-entry-point.md](05-minimize-A-running-mini-entry-point.md)
- related core spec: [06-minimize-B-contextual-tooltip.md](06-minimize-B-contextual-tooltip.md)
- related core spec: [07-minimize-C-audio-policy.md](07-minimize-C-audio-policy.md)
- source wiki: `https://wiki.workers-hub.com/pages/viewpage.action?pageId=917235203`
- source wiki: `https://wiki.workers-hub.com/pages/viewpage.action?pageId=935607357`