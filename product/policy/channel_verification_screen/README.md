---
title: "Channel Verification Screen 사양 자산화"
owner: Jean.sjkim
last_updated: 2026-06-17
name: "Channel Verification Screen"
status: "active"
category: "channel_verification_screen"
wikiurl: "https://wiki.workers-hub.com/pages/viewpage.action?pageId=192550064"
---

# Channel Verification Screen 사양 자산화

## 0. Source Anchor

| 항목 | 내용 |
| --- | --- |
| Topic | `Skip the channel verification screen` / `Channel comprehensive agreement` / `Consent screen close UI` |
| Primary Source | `pageId=192550064` / `https://wiki.workers-hub.com/pages/viewpage.action?pageId=192550064` |
| Change Source | `pageId=4281703616` / `https://wiki.workers-hub.com/pages/viewpage.action?pageId=4281703616` |
| Functional Spec Reference | `pageId=494323158` / `LIFF Login and Profile - Functional Specification - Skip the channel verification screen` |
| 문서 목적 | 권한 동의 화면의 기존 skip / comprehensive agreement 구조와 `26.11.0` close button UI 변경을 같이 찾기 |

## 1. Feature Map

| 구분 | Source Page | 역할 | 핵심 사양 축 |
| --- | --- | --- | --- |
| Core Spec | `Skip the channel verification screen` | MINI App의 채널 동의 간소화 기준 | comprehensive agreement, splash, incremental agreement, DevCenter setting |
| Core Spec | `LIFF Login and Profile - Functional Specification - Skip the channel verification screen` | server / LIFF 조건 상세 | show / not show 조건, target API, unavailable scope, developer setting |
| Change Spec | `LINE MINI PF - Close Button UI Improvement on the Consent Screen` | `26.11.0` 권한 동의 화면 닫기 UI 변경 | Native close button, Login Web FE Cancel, ESC, Feature Flag, rollout |

## 2. Feature Files

| Feature | File | 핵심 키워드 |
| --- | --- | --- |
| Skip channel verification / channel consent simplification | [01-skip-channel-verification-screen.md](01-skip-channel-verification-screen.md) | `SKIP_CHANNEL_VERIFICATION_SCREEN`, `comprehensive agreement`, `splash screen`, `incremental agreement` |
| Close Button UI Improvement on Consent Screen | [02-close-button-ui-improvement.md](02-close-button-ui-improvement.md) | `close button`, `Cancel`, `function.liff.consentscreen_ui_enabled`, `Feature Flag`, `26.11.0` |

## 3. 상세 사양 요약

### Feature 1. Skip channel verification screen

| 항목 | 내용 |
| --- | --- |
| 목적 | MINI App 최초 진입 때마다 채널 동의 화면을 반복 노출하지 않고, 포괄 동의와 추가 동의 화면으로 권한 취득 시점을 나누기 |
| 기본 흐름 | 최초 1회 포괄 동의 → 각 MINI App 최초 진입 시 splash screen → 권한이 필요한 시점에 incremental agreement |
| 주요 조건 | MINI App channel, `SKIP_CHANNEL_VERIFICATION_SCREEN`, `SUBWINDOW_OPEN`, `openid`, LINE version `> 11.13.0` |
| 주요 제한 | JP 중심, MINI channel 대상, LIFF Transition / OpenChat 미지원, 일부 외부 브라우저 AutoLogin 제약 |

### Feature 2. Close button UI improvement

| 항목 | 내용 |
| --- | --- |
| 목적 | 권한 동의 화면 진입 직후 Native `X` 버튼으로 콘텐츠 확인 전 이탈하는 흐름을 줄이기 |
| As-Is | Native가 구현한 `X` 버튼이 Web 콘텐츠 호출 전에도 상시 노출 |
| To-Be | Web 콘텐츠 호출과 함께 Login Web FE의 `Cancel` 버튼을 노출 |
| 운영 조건 | LIFF Server / Native / Login Web FE 배포 완료 전까지 ESC와 Feature Flag는 `OFF` 유지 |
| 타겟 | Native `26.11.0`, JP 우선 |

## 4. Related Notes

- 기존 사양 primary wiki: `https://wiki.workers-hub.com/pages/viewpage.action?pageId=192550064`
- 기능 상세 reference: `https://wiki.workers-hub.com/pages/viewpage.action?pageId=494323158`
- 변경 사양 wiki: `https://wiki.workers-hub.com/pages/viewpage.action?pageId=4281703616`
- 관련 Jira: `LINEPLAN-83166`, `LIFF-1432`, `LIFF-1441`
---

## 日本語訳

> 多国籍チームで参照しやすいように追加した日本語訳です。仕様判断では、上部の原文と最新の担当チーム確認を優先してください。

# Channel Verification Screen 仕様の自動化

## 0. Source Anchor

|アイテム|コンテンツ|
| --- | --- |
|トピック| `Skip the channel verification screen` / `Channel comprehensive agreement` / `Consent screen close UI` |
| Primary Source | `pageId=192550064` / `https://wiki.workers-hub.com/pages/viewpage.action?pageId=192550064` |
| Change Source | `pageId=4281703616` / `https://wiki.workers-hub.com/pages/viewpage.action?pageId=4281703616` |
| Functional Spec Reference | `pageId=494323158` / `LIFF Login and Profile - Functional Specification - Skip the channel verification screen` |
|文書の目的権限同意画面の既存のskip / comprehensive agreement構造と `26.11.0` close button UI変更を一緒に見つける

## 1. Feature Map

|区分ソースページ|役割|コア仕様軸|
| --- | --- | --- | --- |
| Core Spec | `Skip the channel verification screen` | MINIアプリのチャンネル同意の合理化基準| comprehensive agreement, splash, incremental agreement, DevCenter setting |
| Core Spec | `LIFF Login and Profile - Functional Specification - Skip the channel verification screen` | server / LIFF条件詳細| show / not show条件、target API、unavailable scope、developer setting |
| Change Spec | 「LINE MINI PF - Close Button UI Improvement on the Consent Screen」 「26.11.0」権限同意画面を閉じるUIを変更するNative close button, Login Web FE Cancel, ESC, Feature Flag, rollout | REVOLVE

## 2. Feature Files| Feature |ファイル|キーワード
| --- | --- | --- |
| Skip channel verification/channel consent simplification | [01-skip-channel-verification-screen.md]（01-skip-channel-verification-screen.md）| `SKIP_CHANNEL_VERIFICATION_SCREEN`、`comprehensive agreement`、`splash screen`、`incremental agreement` |
| Close Button UI Improvement on Consent Screen | REVOLVE [02-close-button-ui-improvement.md]（02-close-button-ui-improvement.md）| 「close button」、「Cancel」、「function.liff.consentscreen_ui_enabled」、「Feature Flag」、「26.11.0」

## 3.詳細仕様のまとめ

### Feature 1. Skip channel verification screen

|アイテム|コンテンツ|
| --- | --- |
|目的| MINI App 初回に入るたびにチャンネル同意画面を繰り返し露出せず、包括同意と追加同意画面に権限取得時を分ける
|基本フロー|最初の1回の包括的な同意→各MINIアプリの最初の入場時にスプラッシュスクリーン→権限が必要な時点でのincremental agreement |
|主な条件MINIアプリチャンネル、 `SKIP_CHANNEL_VERIFICATION_SCREEN`、 `SUBWINDOW_OPEN`、 `openid`、LINE version `> 11.13.0` |
|主な制限| JP中心、MINIチャンネルターゲット、LIFF Transition / OpenChat未サポート、一部の外部ブラウザAutoLogin制約

### Feature 2. Close button UI improvement

|アイテム|コンテンツ|
| --- | --- |
|目的|権限同意画面に入った直後にNative `X`ボタンでコンテンツを確認する前に離脱する流れを減らす
| As-Is | Nativeによって実装された「X」ボタンがWebコンテンツを呼び出す前でも常時公開
| To-Be | Webコンテンツ呼び出しでLogin Web FEの「キャンセル」ボタンを公開
|動作条件LIFF Server / Native / Login Web FE展開が完了するまで、ESCとFeature Flagは `OFF`を維持します。
|ターゲット| Native `26.11.0`、JP優先|

## 4. Related Notes

- 既存の仕様primary wiki： `https://wiki.workers-hub.com/pages/viewpage.action?pageId=192550064`
- 機能詳細リファレンス： `https://wiki.workers-hub.com/pages/viewpage.action?pageId=494323158`
- 変更仕様wiki： `https://wiki.workers-hub.com/pages/viewpage.action?pageId=4281703616`
- 関連Jira：「LINEPLAN-83166」、「LIFF-1432」、「LIFF-1441」
