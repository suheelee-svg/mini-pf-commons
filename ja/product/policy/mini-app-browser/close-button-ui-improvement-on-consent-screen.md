<!-- auto-translated: 2026-07-16 -->
---
title: "Close Button UI Improvement on Consent Screen"
owner: Jean.sjkim
last_updated: 2026-07-15
name: "Close Button UI Improvement on Consent Screen"
status: "release"
category: "mini-app-browser"
wikiurl: "https://wiki.workers-hub.com/pages/viewpage.action?pageId=4281703616"
---

# Close Button UI Improvement on Consent Screen

## 0. クイックリファレンス

| 項目 | 内容 |
| --- | --- |
| Source Project File | [close-button-ui-improvement-on-consent-screen.md](/Users/user/mini-pm-docs/팀공통/projects/done/close-button-ui-improvement-on-consent-screen.md) |
| Category Hub | [README.md](README.md) |
| Category | `mini-app-browser` |
| Related Consent Spec | [../channel_verification_screen/02-close-button-ui-improvement.md](../channel_verification_screen/02-close-button-ui-improvement.md) |
| Related Browser Spec | [04-navigation-bar-abt.md](04-navigation-bar-abt.md) |
| Target / Release | `26.11.0` |
| Primary Source | `LINE MINI PF - Close Button UI Improvement on the Consent Screen` (`pageId=4281703616`, `v24`) |
| Jira | `LINEPLAN-83166`、`LIFF-1432`、`LIFF-1441(N/A)`、`LWEBLOGIN-870` |
| Release Analysis | `-` |
| Expected Impact | 権限同意画面の閉じるボタン UI を調整して同意画面からの離脱を減らし、変更した権限同意 UI の拡散根拠を確保 |
| Keywords | `close button`、`Cancel`、`consent screen`、`subWindow`、`SUBWINDOW_HIDE_CLOSE_BUTTON`、`function.liff.consentscreen_ui_enabled`、`DenyPermission`、`26.11.0` |

## 1. シナリオスコープ

| 項目 | 内容 |
| --- | --- |
| シナリオ / 機能 | MINI App browser `subWindow` で権限同意画面の閉じる UI を Native `X` 中心から Login Web Page `Cancel` フローに移動 |
| 目的 | 権限同意 Web コンテンツが表示される前に Native `X` ボタンで即時離脱するフローを減らし、ユーザーが権限内容を確認してから許可または取消を選択できるようにする |
| 関連ページ / Surface | 権限リクエスト画面、追加同意画面、Native `subWindow`、Login Web Page(FE)、consent screen |
| 関連プラットフォーム | iOS、iPad、Android、Android secondary、JP |
| 状態 | `RELEASE` / target `26.11.0` / done backfill note |

## 2. Spec Index

| Path | Page / Surface | Spec No | 項目 | 備考 |
| --- | --- | --- | --- | --- |
| UI Change | Consent screen / subWindow | `001` | 右上の Native `X` ボタンを非表示にして下部 `Cancel` 選択フローに移動 | `loginv21.button.cancel` |
| Dimmed / A11y / Error | Bottom sheet / error UI | `002` | Dimmed の既存動作維持、アクセシビリティ XLT とエラーケース閉じる UI の整合 | 詳細 UI 一部 TBD |
| ESC | Rollout control | `003` | `function.liff.consentscreen_ui_enabled` で UI 変更の ON/OFF と sampling 制御 | Native 26.11.0 配布後 ON |
| Feature Flag | LIFF App unit | `004` | `SUBWINDOW_HIDE_CLOSE_BUTTON` で subWindow close button 表示有無を制御 | default OFF |
| Owner / Release Order | Native / LIFF Server / Login Web Page | `005` | 各コンポーネントが準備された後に ESC と Feature Flag を最後に ON | release order guardrail |
| KPI / Logs | Consent funnel | `006` | `Display` 以降の転換率と `Subwindow View` 基準の推定損失を分離 | `DenyPermission` 収集 |

## 3. 詳細仕様

### Spec 001. Native `X` から Login Web Page `Cancel` への閉じる UI 移動

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | 権限同意画面 / Native `subWindow` / Login Web Page(FE) |
| ユーザーアクション / トリガー | ユーザーが権限リクエストまたは追加同意画面に進入 |
| 基本動作 | As-Is では Web コンテンツ呼び出し完了前でも Native 右上 `X` が先に表示されて即時閉じが可能 |
| ポリシー | To-Be では権限同意コンテンツと一緒に Login Web Page(FE) の下部 `Cancel` ボタンを表示し、Native `X` ボタンは対象画面で非表示または削除 |
| 例外 / エラー | 下部 `Cancel` ボタンが準備される前に Native `X` のみ非表示にするとユーザーが画面を閉じにくくなりうる |
| XLT / Message | `loginv21.button.cancel` |
| 備考 / History | `26.11.0` release band 基準 Design `2026-06-09~2026-06-12`、Dev `2026-06-15~2026-06-26`、QA `2026-06-29~2026-07-13` |

#### As-Is / To-Be

| 項目 | As-Is | To-Be |
| --- | --- | --- |
| 閉じる UI | 右上 Native `X` | Login Web Page(FE) 下部 `Cancel` |
| 表示タイミング | Web コンテンツ呼び出し完了前でも常時表示 | Web コンテンツ表示と共に表示 |
| ユーザー行動 | 内容を見る前に閉じやすい | 内容を確認してから許可または取消を選択 |
| 実装領域 | Native | Native + Login Web Page(FE) + LIFF Server |

### Spec 002. Dimmed、アクセシビリティ XLT、エラーケース UI

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | Bottom sheet / Dimmed area / error UI |
| ユーザーアクション / トリガー | ユーザーが Compact タイプの Dimmed エリアをタップするか、権限同意画面でエラーケースに遭遇 |
| 基本動作 | Dimmed エリアタップで `subWindow` が閉じる既存動作は維持 |
| ポリシー | 今回の 1 次スコープは Native `X` ボタンの表示制御と Login Web Page `Cancel` ボタンの整合であり、Dimmed 閉じ防止は除外 |
| 例外 / エラー | サーバー接続自体の失敗は Native、Web アプリサーバー内部エラーは Login Web Page(FE) が担当 |
| XLT / Message | アクセシビリティユーザーも同様に理解できるよう `Cancel` ボタン XLT を適用 |
| 備考 / History | エラーケース詳細 UI はデザインガイドと各パート実装可能範囲を一緒に確認 |

### Spec 003. ESC rollout control

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | ESC / consent screen UI rollout |
| ユーザーアクション / トリガー | 運営者が UI 変更適用範囲を ON/OFF または sampling で制御 |
| 基本動作 | `function.liff.consentscreen_ui_enabled=false` であれば既存 UI、`true` であれば変更 UI 適用 |
| ポリシー | `APP_VERSION >= 26.11.0`、`REGION: JP`、iOS/iPad/Android 条件で管理し、問題発生時は sampling を下げる |
| 例外 / エラー | Native が先に配布されて FE 準備が終わっていない状態で ON にすると close button だけが消える可能性がある |
| XLT / Message | なし |
| 備考 / History | Native から FE に ESC 値を hash fragment で渡す方式が議論されたが、値の名称と fallback 動作は追加確認が必要 |

### Spec 004. `SUBWINDOW_HIDE_CLOSE_BUTTON` Feature Flag

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | LIFF App 単位 `subWindow` close button |
| ユーザーアクション / トリガー | 対象 LIFF App で権限管理または追加同意画面が `subWindow` で開く |
| 基本動作 | Feature Flag のデフォルトは `OFF` であり、準備完了前まで既存 Native `X` ボタン表示を維持 |
| ポリシー | 一般 `subWindow` 全体ではなく権限管理画面 / 追加同意画面 LIFF App のみを対象とする |
| 例外 / エラー | LIFF App(FE) 修正は今回のスコープに含まず、Login Web Server 修正も最新確認基準 N/A |
| XLT / Message | なし |
| 備考 / History | LIFF Server、Native、Login Web Page(FE) 配布完了後に ESC と一緒に最後に ON |

### Spec 005. Part owner と release order guardrail

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | Native `subWindow` / LIFF Server / Login Web Page(FE) / ESC / Feature Flag |
| ユーザーアクション / トリガー | コンポーネント別 release と運営 ON 切り替え |
| 基本動作 | LIFF Server、Native、Login Web Page(FE) がすべて準備されるまで As-Is 維持 |
| ポリシー | Feature Flag と ESC は関連配布がすべて終わった後の最終段階で一緒に ON |
| 例外 / エラー | アプリ審査や配布過程で問題が起きたら sampling を下げ、問題対応後に週単位で拡大配布を再協議 |
| XLT / Message | `loginv21.button.cancel` |
| 備考 / History | Wiki 最終版基準 ESC と Feature Flag は Native `26.11.0` 100% 配布後に ON 切り替え |

#### Owner split

| パート | 担当領域 |
| --- | --- |
| `Native` | `subWindow` 右上 `X` ボタン表示/非表示制御、サーバー接続失敗エラーケース UI |
| `LIFF Server` | `subWindow` close button 表示有無を制御するためのサーバー側修正 |
| `Login Web Page(FE)` | 下部 `Cancel` ボタン、アクセシビリティ XLT、Web アプリサーバー内部エラーケース UI、`deny` endpoint 呼び出し |
| `ESC` | ユーザー露出範囲と sampling 制御 |
| `Feature Flag` | 対象 LIFF App の Native close button 表示有無制御 |

### Spec 006. KPI とログ解釈基準

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | Consent funnel / release effect analysis |
| ユーザーアクション / トリガー | To-Be UI 適用前後の指標比較 |
| 基本動作 | `Display` 以降の権限同意転換率と OA 友だち追加率を primary として見る |
| ポリシー | Web コンテンツ表示前終了の有無は直接分析指標にせず、`Subwindow View`、`Display`、`Close`、`DenyPermission` を分離して解釈 |
| 例外 / エラー | サーバー応答完了前にユーザーが Close すると `Close` には含まれる場合があるが `Display` には残らない場合がある |
| XLT / Message | なし |
| 備考 / History | `2026-06-23` Slack 基準、`Cancel` 選択時に `deny` endpoint 呼び出しと `DenyPermission` イベント収集予定 |

#### KPI マップ

| KPI | 定義 / 解釈 |
| --- | --- |
| 権限同意転換率 | `AllowPermission / Display`、Web コンテンツ表示以降基準 |
| OA 友だち追加率 | `AllowPermission & Add Friend / Display`、Web コンテンツ表示以降基準 |
| 閉じるボタンクリック指数 | As-Is `Close` と To-Be `Cancel` クリック数の比較 |
| サーバー応答待ち中推定離脱率 | `Subwindow View` 確保時 `(View - Display) / View` で補助解釈 |
| 明示的非同意率 | `DenyPermission / Display` |

## 4. 関連メモ

- source project: [close-button-ui-improvement-on-consent-screen.md](/Users/user/mini-pm-docs/팀공통/projects/done/close-button-ui-improvement-on-consent-screen.md)
- category hub: [README.md](README.md)
- consent-specific policy: [../channel_verification_screen/02-close-button-ui-improvement.md](../channel_verification_screen/02-close-button-ui-improvement.md)
- browser navigation baseline: [04-navigation-bar-abt.md](04-navigation-bar-abt.md)
- primary wiki: `https://wiki.workers-hub.com/pages/viewpage.action?pageId=4281703616`
- related tickets: `LINEPLAN-83166`、`LIFF-1432`、`LIFF-1441(N/A)`、`LWEBLOGIN-870`
- release summary: Native `X` ボタンで Web コンテンツ確認前に離脱するフローを減らすため、権限同意画面の close action を Login Web Page `Cancel` フローに移動し、ESC / Feature Flag で rollout を制御する
