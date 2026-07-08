---
title: "Channel Verification Screen 사양 자산화"
owner: Jean.sjkim
last_updated: 2026-06-17
name: "Channel Verification Screen"
status: "active"
category: "channel_verification_screen"
wikiurl: "https://wiki.workers-hub.com/pages/viewpage.action?pageId=192550064"
---
<!-- auto-translated: 2026-07-06 -->


# Channel Verification Screen 仕様の資産化

## 0. Source Anchor

| 項目 | 内容 |
| --- | --- |
| Topic | `Skip the channel verification screen` / `Channel comprehensive agreement` / `Consent screen close UI` |
| Primary Source | `pageId=192550064` / `https://wiki.workers-hub.com/pages/viewpage.action?pageId=192550064` |
| Change Source | `pageId=4281703616` / `https://wiki.workers-hub.com/pages/viewpage.action?pageId=4281703616` |
| Functional Spec Reference | `pageId=494323158` / `LIFF Login and Profile - Functional Specification - Skip the channel verification screen` |
| 文書の目的 | 権限同意画面の既存 skip / comprehensive agreement 構造と `26.11.0` close button UI 変更を合わせて検索する |

## 1. Feature Map

| 区分 | Source Page | 役割 | コア仕様軸 |
| --- | --- | --- | --- |
| Core Spec | `Skip the channel verification screen` | MINI App のチャンネル同意簡素化基準 | comprehensive agreement, splash, incremental agreement, DevCenter setting |
| Core Spec | `LIFF Login and Profile - Functional Specification - Skip the channel verification screen` | server / LIFF 条件詳細 | show / not show 条件、target API、unavailable scope、developer setting |
| Change Spec | `LINE MINI PF - Close Button UI Improvement on the Consent Screen` | `26.11.0` 権限同意画面の閉じる UI 変更 | Native close button, Login Web FE Cancel, ESC, Feature Flag, rollout |

## 2. Feature Files

| Feature | File | コアキーワード |
| --- | --- | --- |
| Skip channel verification / channel consent simplification | [01-skip-channel-verification-screen.md](01-skip-channel-verification-screen.md) | `SKIP_CHANNEL_VERIFICATION_SCREEN`, `comprehensive agreement`, `splash screen`, `incremental agreement` |
| Close Button UI Improvement on Consent Screen | [02-close-button-ui-improvement.md](02-close-button-ui-improvement.md) | `close button`, `Cancel`, `function.liff.consentscreen_ui_enabled`, `Feature Flag`, `26.11.0` |

## 3. 詳細仕様要約

### Feature 1. Skip channel verification screen

| 項目 | 内容 |
| --- | --- |
| 目的 | MINI App の初回進入のたびにチャンネル同意画面を繰り返し表示せず、包括同意と追加同意画面に権限取得タイミングを分ける |
| 基本フロー | 最初の1回の包括同意 → 各 MINI App 初回進入時に splash screen → 権限が必要なタイミングで incremental agreement |
| 主要条件 | MINI App channel、`SKIP_CHANNEL_VERIFICATION_SCREEN`、`SUBWINDOW_OPEN`、`openid`、LINE version `> 11.13.0` |
| 主要制限 | JP 中心、MINI channel 対象、LIFF Transition / OpenChat 非対応、一部外部ブラウザ AutoLogin 制約 |

### Feature 2. Close button UI improvement

| 項目 | 内容 |
| --- | --- |
| 目的 | 権限同意画面の進入直後に Native `X` ボタンでコンテンツ確認前に離脱するフローを減らす |
| As-Is | Native が実装した `X` ボタンが Web コンテンツ呼び出し前でも常時表示 |
| To-Be | Web コンテンツ呼び出しと合わせて Login Web FE の `Cancel` ボタンを表示 |
| 運営条件 | LIFF Server / Native / Login Web FE の配布完了まで ESC と Feature Flag は `OFF` 維持 |
| ターゲット | Native `26.11.0`、JP 優先 |

## 4. Related Notes

- 既存仕様 primary wiki: `https://wiki.workers-hub.com/pages/viewpage.action?pageId=192550064`
- 機能詳細リファレンス: `https://wiki.workers-hub.com/pages/viewpage.action?pageId=494323158`
- 変更仕様 wiki: `https://wiki.workers-hub.com/pages/viewpage.action?pageId=4281703616`
- 関連 Jira: `LINEPLAN-83166`、`LIFF-1432`、`LIFF-1441`
