<!-- auto-translated: 2026-06-24 -->

---
title: "同意画面でのクローズボタンUIの改善"
owner: Jean.sjkim
last_updated: 2026-06-17
name: "同意画面でのクローズボタンUIの改善"
status: "active"
category: "channel_verification_screen"
wikiurl: "https://wiki.workers-hub.com/pages/viewpage.action?pageId=4281703616"
---

# 同意画面でのクローズボタンUIの改善

## 0. クイックリファレンス

| アイテム | 内容 |
| --- | --- |
| Parent Folder | `channel_verification_screen` |
| Primary Source | `pageId=4281703616` |
| Related Existing Spec | [01-skip-channel-verification-screen.md](01-skip-channel-verification-screen.md) |
| Primary Wiki Link | `https://wiki.workers-hub.com/pages/viewpage.action?pageId=4281703616` |
| Related Wiki | `pageId=4211309448`, `pageId=4099874648`, `pageId=2342273350` |
| Target / Release | Native `26.11.0`, MINI PF Server `202607/F`, Login Web Server `N/A` |
| Jira | `LINEPLAN-83166`, `LIFF-1432`, `LIFF-1441` |
| キーワード | `close button`, `Cancel`, `consent screen`, `function.liff.consentscreen_ui_enabled`, `Feature Flag`, `ESC`, `26.11.0`, `loginv21.button.cancel` |
| 目的 | 権限同意画面でネイティブの `X` ボタンを使用したコンテンツ確認前の離脱を減少させ、閉じる動作を Web コンテンツと共に表示される `Cancel` フローに移行する基準を残すこと |

## 1. シナリオ範囲

| アイテム | 内容 |
| --- | --- |
| シナリオ / 機能 | 同意画面クローズボタンUIの改善 |
| 目的 | 権限同意画面の離脱率を下げ、同意コンバージョン率とOAの友達追加率の改善根拠の確保 |
| 関連ページ | Channel comprehensive agreement screen / incremental agreement screen / consent screen close UI |
| 関連プラットフォーム / Surface | Native close button / Login Web FE Cancel / LIFF Server / MINI PF Server |
| 優先順位 | `P0` |

## 2. 仕様インデックス

| パス | ページ / Surface | 仕様番号 | アイテム | 備考 |
| --- | --- | --- | --- | --- |
| UI Change | Consent screen | `001` | Native `X` から Web `Cancel` へのクローズUIの移行 | コンテンツ呼び出し後に露出 |
| ESC | ESC rollout control | `002` | `function.liff.consentscreen_ui_enabled` 制御 | デフォルトOFF |
| Feature Flag | LIFF Appユニット制御 | `003` | subWindow閉じるボタン表示制御 | 対象LIFFアプリ限定 |
| Owner Split | Native / LIFF Server / Login Web FE / ESC / Feature Flag | `004` | パート別担当領域 | `spec_status.md` 基準補強 |
| Release Order | LIFF Server / Native / Login Web FE | `005` | 展開完了前as-isの維持 | ESC / Feature Flag 最後のON |
| KPI | Consent funnel / OA friend add | `006` | CVR、離脱率、OA友達追加率分析 | JPのみ |

## 3. 詳細仕様

### 仕様001. 同意画面クローズUIの変更

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | 権限同意画面 / channel verification consent screen |
| ユーザーアクション / トリガー | ユーザーが権限同意画面に入る |
| 基本動作 | As-IsはNative `X` ボタンがWebコンテンツ呼び出し前にも常時露出 |
| ポリシー | To-BeはWebコンテンツ呼び出しとともにLogin Web FEの `Cancel` ボタンを露出 |
| 例外 / エラー | 下部 `Cancel` が準備される前にNative `X` だけを削除すると、ユーザーが画面を閉じることが難しくなるUXリスクあり |
| XLT / メッセージ | `loginv21.button.cancel` |
| 備考 / 履歴 | UTS logは既存のclose click eventをそのまま使用し、新たなログは実装しない |

#### As-Is / To-Be

| アイテム | As-Is | To-Be |
| --- | --- | --- |
| UI | 右上 `X` ボタン | `Cancel` アイコン / ボタン |
| 実装 | Native | Login Web FE |
| 露出形式 | 権限同意コンテンツ呼び出し完了前でも常時露出 | 権限同意コンテンツ呼び出しとともに表示 |
| XLT | N/A | `loginv21.button.cancel` |

### 仕様002. ESC ロールアウト制御

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | ESC / consent screen UI の変更 |
| ユーザーアクション / トリガー | 運用者がUI変更適用範囲をON/OFFまたはサンプリングで制御 |
| 基本動作 | `function.liff.consentscreen_ui_enabled=false` の場合は既存UI、 `true` の場合は変更UIを適用 |
| ポリシー | Feature FlagとLIFF FE / MINI PF Serverの展開完了まではESCは `OFF` の状態で `26.11.0` を展開 |
| 例外 / エラー | 問題発生時にサンプリングによってUI影響範囲を調整した後、段階的に拡大 |
| XLT / メッセージ | なし |
| 備考 / 履歴 | 現在の包括同意はJP限定であるため、TW/TH拡大時には国条件が追加必要 |

#### ESCキー

| キーID | 目的 | タイプ | 値 | 条件 |
| --- | --- | --- | --- | --- |
| `function.liff.consentscreen_ui_enabled` | 権限同意画面UI変更ON/OFF制御 | Boolean | `True`: To-Be適用 / `False`: As-Is適用 | `APP_TYPE: IOS, IOSIPAD, ANDROID, ANDROIDSECONDARY`, `APP_VERSION >= 26.11.0`, `REGION: JP` |
| `function.liff.consentscreen_ui_enabled` + sampling | UI影響範囲調整 | Sampling | 例: `consent_screen, 0.01, 0` | 上記条件 + サンプリング |

### 仕様003. LIFF Appユニット制御のためのFeature Flag

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | LIFF App単位subWindow close button |
| ユーザーアクション / トリガー | 対象LIFFアプリで権限管理 / 追加同意画面がsubWindowで開く |
| 基本動作 | Feature Flagデフォルトは `OFF` 、Nativeが実装した `X` ボタン表示を維持 |
| ポリシー | Feature Flagはデプロイ完了後にESCと共に最終的にON |
| 例外 / エラー | 一般的なsubWindow機能全体ではなく、権限管理画面 / 追加同意画面LIFFアプリのみ対象 |
| XLT / メッセージ | なし |
| 備考 / 履歴 | 管理単位はLIFF Feature基準、LIFF App単位でON/OFF設定 |

#### スコープ

| 区分 | 対象かどうか | 内容 |
| --- | --- | --- |
| 権限管理画面 / 追加同意画面LIFFアプリ | 対象 | Native `X` ボタン表示ON/OFF制御 |
| 一般subWindow使用LIFFアプリ | 非対象 | 一般的なsubWindow機能は維持 |

### 仕様004. パートオーナーの分割

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | Native subWindow / LIFF Server / Login Web Page(FE) / ESC / Feature Flag |
| ユーザーアクション / トリガー | 権限同意画面に入り、クローズボタン表示制御、運用ON/OFF切り替え |
| 基本動作 | 今回の変更は `LIFF Server`, `Native`, `Login Web Page(FE)` の作業が絡んで動作 |
| ポリシー | `LIFF App(FE)` と `Login Web Server` 修正は今回の範囲に含まれない |
| 例外 / エラー | 下部 `Cancel` 準備前にNative `X` だけを隠すとユーザーがキャンセルする方法が減少する可能性 |
| XLT / メッセージ | `loginv21.button.cancel` |
| 備考 / 履歴 | `/Users/user/aiwork/md/2026/Close Button UI Improvement on Consent Screen/spec_status.md` の `パート別担当領域` 基準 |

#### 担当領域

| パート | 担当領域 | 配布 / 日程メモ | 確認ポイント |
| --- | --- | --- | --- |
| `Native` | `subWindow` の右上 `X` 閉じるボタン提供。この変更では権限同意画面でこのボタンの表示/非表示制御が必要 | `26.11.0` クライアント配布基準 | Webコンテンツ呼び出し前 `X` ボタンが常時露出されるフローを減らすことが第1のトラブルシューティングポイント |
| `LIFF Server` | `subWindow` 内の閉じるボタンの表示可否を制御するためのサーバー側修正範囲 | `LIFF-1432`, 現在 `202607/F(07/13)`. 必要に応じて `06/M(06/25)` 調整可能意見あり | Feature Flag ID、default value、LIFF App単位適用条件確定必要 |
| `Login Web Page(FE)` | 権限同意Web画面内の下部 `Cancel` ボタンと関連UI担当 | FE担当範囲。Login Web Server 修正は N/A | `Cancel` ボタン露出、XLT `loginv21.button.cancel`、既存のclick event使用可否確認必要 |
| `追加同意LIFF App(FE)` | 権限同意画面が適用されるLIFF App単位 | Slack確認基準今回にはLIFF App(FE)修正なし | Feature Flag適用対象だが、App FEコード変更は今回範囲に含まず |
| `Login Web Server` | サーバー側Login Web 修正領域 | 最新Wiki基準 `N/A`, Slack でも別途修正不必要で確認 | `LIFF-1441` は N/A で管理 |
| `ESC` | UI変更適用範囲制御。問題があれば影響範囲を迅速に減少させるためのrollout装置 | `26.11.0` クライアント配布とLIFFサーバー準備完了後にON | ESCが制御する正確な対象とON/OFF運用主体確認必要 |
| `Feature Flag` | 権限同意画面でNativeが提供する右上 `X` 閉じるボタンの表示/非表示制御 | 配布完了後最後のステップでON | default valueは OFF が安全な前提 |

### 仕様005. リリース順序とロールアウトルール

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | LIFF Server / Native / Login Web FE / ESC / Feature Flag |
| ユーザーアクション / トリガー | 各コンポーネントリリースと運用ON切り替え |
| 基本動作 | LIFF Server、Native、Login Web FEがすべて配布されるまでas-is維持 |
| ポリシー | ESCとFeature Flagはすべての配布が完了した後最後にON |
| 例外 / エラー | アプリ審査や配布中に問題が発生した際はサンプリングを縮小し、問題解消後週単位で段階的拡大 |
| XLT / メッセージ | `loginv21.button.cancel` |
| 備考 / 履歴 | Native `26.11.0` 配布100％完了後、2026-07-14以降ON切り替え推定 |

#### リリース順序

| 順序 | コンポーネント | 日付 / ターゲット | ESC | Feature Flag |
| --- | --- | --- | --- | --- |
| `1` | LIFF Server / 追加同意LIFF App | `202607/F` | `OFF` | `OFF` |
| `2` | Native | `26.11.0` | `OFF` | `OFF` |
| `3` | LIFF Login Web FE | `202607/F` | `OFF` | `OFF` |
| `4` | ESC / Feature Flag ON | Native 26.11.0 100% 配布以降 | `ON` | `ON` |

### 仕様006. KPI とリリース効果確認

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | Consent funnel / リリース効果分析 |
| ユーザーアクション / トリガー | To-Be UI 適用前後の指標比較 |
| 基本動作 | UI変更導入前1ヶ月と導入後1ヶ月を比較 |
| ポリシー | 対象国はJP、OSはiOS / Android |
| 例外 / エラー | as-is / to-be 期間はリリース基準で確定必要 |
| XLT / メッセージ | なし |
| 備考 / 履歴 | DAでrelease effect分析とOASISダッシュボード確認予定 |

#### KPI

| KPI | 指標 | 仮説 | ベースライン |
| --- | --- | --- | --- |
| Primary | 権限同意コンバージョン率CVR | クローズボタンを下部選択フローに移動すると、画面が一時的なポップアップのように見える認識が減り、同意の可能性が上がる | 約 `2〜5%` |
| Primary | 権限同意離脱率 | Webコンテンツ呼び出し前にNative閉じるボタンを制御すると、コンテンツ確認前の離脱が減少 | 約 `95〜98%` 離脱 |
| Primary | OA友達追加率 | 簡単に閉じることができる構造を削減すると、OA友達追加目的の確認可能性が高まる | 約 `14%`, 目標 `19%` |
| Secondary | クローズボタンクリック率 | 右上のXを反射的に閉じる流れが減少し、クリック率が下がることを期待 | TBD |

### 仕様007. 対応範囲とオープンな質問

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | リージョン / デバイス / サービスタイプ / LIFF タイプ / ネイティブモード |
| ユーザーアクション / トリガー | 適用範囲とQAスコープを決定する際 |
| 基本動作 | JP優先適用 |
| ポリシー | TW/THは将来のPIA検討後、包括的な同意拡張時に同一UI適用を希望 |
| 例外 / エラー | iPad / Tablet、ランドスケープ、ダークモード、アクセシビリティのようなサポートマトリクスの値は追加確認必要 |
| XLT / メッセージ | なし |
| 備考 / 履歴 | アクセシビリティは文書上 `N/A (UI Changes)` と記載されているが、閉じるフォールバックの観点では別途確認必要 |

## 4. 関連メモ

- category hub: [README.md](README.md)
- existing base spec: [01-skip-channel-verification-screen.md](01-skip-channel-verification-screen.md)
- primary wiki: `https://wiki.workers-hub.com/pages/viewpage.action?pageId=4281703616`
- related primary wiki: `https://wiki.workers-hub.com/pages/viewpage.action?pageId=4211309448`
- Jira: `LINEPLAN-83166`, `LIFF-1432`, `LIFF-1441`