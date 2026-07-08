---
title: "MINI Tab Phase1 Module Baseline"
owner: Jean.sjkim
last_updated: 2026-06-17
name: "MINI Tab - Specification"
status: "release"
category: "mini-pf-api"
wikiurl: "https://wiki.workers-hub.com/pages/viewpage.action?pageId=2982655401"
---
<!-- auto-translated: 2026-06-24 -->


# MINI Tab Phase1 Module Baseline

## 0. Quick Reference

| アイテム | コンテンツ |
| --- | --- |
| Parent Folder | `mini-pf-api` |
| Primary Source | `pageId=2982655401` |
| キーワード | `MINI Notice`, `My MINI`, `Featured MINI`, `Trending Now`, `Wallet CMS`, `metadata fallback`, `ranking tab` |
| 目的 | MINI Tab Phase1でMINI PFが実際に準備する必要があるモジュールベースラインを1つのファイルで見つけます。 |

## 1. Scenario Scope

| アイテム | コンテンツ |
| --- | --- |
| シナリオ / 機能 | MINI Tab Phase1共通モジュール構成 |
| 目的 | Wallet Tabベースの1-depth / 2-depthでMINIデータを公開する方法を定義します。 |
| 関連機能 | General Setting / Notice / My MINI / Featured MINI / Trending Now |
| 関連パス / ページ | MINI Tab 1-depth / 2-depth / Wallet CMS / MINI API |
| 関連プラットフォーム / Surface | JP |
| 優先順位 | `P0` |

## 2. Spec Index

| Path | Page / Surface | Spec No | アイテム | 備考 |
| --- | --- | --- | --- | --- |
| General Setting | Module common | `001` | データsource / fallback | CMS + MINI API |
| MINI Notice | Notice module | `002` | API + CMSデュアルオペレーション | error時hide |
| My MINI | History/Favorite/Reco | `003` | 露出構造とdedupe | priority定義 |
| Featured MINI | Featured cards | `004` | card/button/shuffle | 1-depth |
| Trending Now | Ranking/category tabs | `005` | ranking logic / title / badge | Ranking tab特化 |

## 3. Detailed Specs

### Spec 001. 共通データソースとフォールバック

| 区分 | コンテンツ |
| --- | --- |
| 関連ページ / Surface | MINIタブモジュール共通 |
| ユーザーアクション / トリガー | MINI Tabがモジュールデータをレンダリング |
| 基本動作 | module titleはPhase1から`Wallet CMS Setting`に基づいて管理し、MINI PFは内部APIとCMS連携をサポート |
| ポリシー | カテゴリの変更は承認ワークフローなしで即座に反映され、変更履歴はserver access logで最大1年間維持 |
| 例外 / エラー | metadataが空の場合、fallbackの優先順位に従う |
| XLT / メッセージ | 名前/説明は言語fallback適用 |
| 備考 / History | app nameは最新基準で`DPP -> i18n -> fallback`, descriptionはi18n中心 |

### Spec 002. MINI Notice

| 区分 | コンテンツ |
| --- | --- |
| 関連ページ / Surface | Notice module |
| ユーザーアクション / トリガー | MINI Tabに入ると通知を見る |
| 基本動作 | Wallet CMSが一般通知とMINI API通知の間でsourceを転換し、MINI API応答があればそのまま露出 |
| ポリシー | icon `20x20`, text limit `18 W`, URLがあればarrow表示 |
| 例外 / エラー | MINI APIエラーまたはendpoint未設定時、module全体を隠す |
| XLT / メッセージ | alt textをAPI payloadに含める |
| 備考 / History | personalizationが必要な場合、server cache `0`で運用可能 |

### Spec 003. My MINI

| 区分 | コンテンツ |
| --- | --- |
| 関連ページ / Surface | My MINI |
| ユーザーアクション / トリガー | ユーザーがMINI TabでMy MINIを確認 |
| 基本動作 | Wallet family service, Sally slot, promotional MINI, history/favorite MINI, fallback wallet shortcutを組み合わせ露出 |
| ポリシー | UI優先順位は`Recommendation > Favorite > History`, API dedupe優先順位は`Favorite > History > Recommendation` |
| 例外 / エラー | history/favoritesがない場合、Wallet family service露出 |
| XLT / メッセージ | なし |
| 備考 / History | family serviceがMINIに転換してもWallet shortcutと重複しないようflag filtering必要 |

### Spec 004. Featured MINI

| 区分 | コンテンツ |
| --- | --- |
| 関連ページ / Surface | Featured MINIカード |
| ユーザーアクション / トリガー | Featured MINI moduleエントリー |
| 基本動作 | 1-depth bannerはLP Contentsから、カードリストはMINI APIから提供 |
| ポリシー | banner shuffleは`1日1回`, カードリストshuffleは`1時間1回`, button露出はCMS ON/OFFを全カードに一括適用 |
| 例外 / エラー | internal releaseはbutton OFF / landing URLなし |
| XLT / メッセージ | なし |
| 備考 / History | real releaseはすべてのURLが準備されている時にのみbutton ON |

### Spec 005. Trending Now / Ranking Tab

| 区分 | コンテンツ |
| --- | --- |
| 関連ページ / Surface | Trending Now / Ranking tab |
| ユーザーアクション / トリガー | ユーザーがTrending Nowに入るかタブ転換 |
| 基本動作 | Ranking tabは前日のDAU基準で上位20個MINIを自動露出し、ランキング番号はRanking tabでのみ表示 |
| ポリシー | cutoffは`JST 4:00 AM`, other tabsは`1時間1回shuffle`, Ranking tabはtext badgeを隠す |
| 例外 / エラー | 説明がないMINIもDAU急増時露出可能 |
| XLT / メッセージ | Ranking tab title`Daily top trends`, 他は`Trending Now` |
| 備考 / History | 次のバージョンで50へ拡張とフォールバック強化検討 |

## 4. Related Notes

- `pageId=4221883664`: MINI PF release history
- `pageId=4105837459`: MINI Tab feature update analysis