<!-- auto-translated: 2026-06-24 -->

---

title: "Favorite + Action Menu改善"
owner: Jean.sjkim
last_updated: 2026-06-17
name: "2025 MINI App browser"
status: "release"
category: "mini-app-browser"
wikiurl: "https://wiki.workers-hub.com/pages/viewpage.action?pageId=2595699894"

---

# Favorite + Action Menu改善

## 0. Quick Reference

| 項目 | 内容 |
| --- | --- |
| Parent Folder | `mini-app-browser` |
| Primary Source | `pageId=2595699894` |
| Related Support | `3451908301` |
| Keywords | `favorite`, `action menu`, `see more`, `toast`, `limit exceeded`, `500개 제한`, `server save` |
| 目的 | favorite導入とaction menu改編で実際のポリシー/例外をすぐに探すこと |

## 1. Scenario Scope

| 項目 | 内容 |
| --- | --- |
| シナリオ / 機能 | Action menu整理とfavorite追加 |
| 目的 | メニューの視認性を高め、頻繁に使用するMINIをサーバーベースで保存 |
| 関連ページ | Action Menu / Favorite button / Toast / Loading |
| 関連プラットフォーム / Surface | iOS / Android / Multi-tab action menu |
| 優先度 | `P0` |

## 2. Spec Index

| Path | Page / Surface | Spec No | 項目 | 備考 |
| --- | --- | --- | --- | --- |
| Action Menu Layout | Action Menu | `001` | 5個表示 + `See more`折りたたみ | usageベースの整列 |
| Favorite Scope | Favorite | `002` | サポート範囲と限度 | 最大 `500` |
| Favorite Interaction | Favorite / Toast | `003` | ON/OFFトグルとロード中 | サーバー保存 |
| Favorite Edge | Favorite | `004` | limit / error / sub-page例外 | 共通エラートースト |

## 3. Detailed Specs

### Spec 001. Action Menu折りたたみと整列

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | Action Menu |
| ユーザーアクション / トリガー | ユーザーがメニューを開く |
| 基本動作 | 1〜5個はすぐに表示、6〜8個は上位4個と`See more`を先に見せ、残りを折りたたむ |
| ポリシー | ボタン順序は `Refresh -> Share -> Add to home -> Favorite -> Minimize -> Permission -> Provider -> Report`基準で再整列 |
| 例外 / エラー | なし |
| XLT / Message | `line.browseractions.button.seemore` |
| 備考 / History | 長いメニュースクロールを減らし、first screen視認性を向上 |

### Spec 002. Favoriteサポート範囲

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | Favorite button |
| ユーザーアクション / トリガー | ユーザーがaction menuを確認 |
| 基本動作 | family service、verified/unverified 3rd party MINI、top page基準でfavoriteサポート |
| ポリシー | sub-pageはtop page状態に従い、non-LIFFはサポート外、最大保存数は`500` |
| 例外 / エラー | サポート不可sub-pageはphase1で別途分岐なく temporary error トーストとして処理 |
| XLT / Message | `line.browseractions.button.favorites` |
| 備考 / History | 初回表示時にNバッジも提供 |

### Spec 003. Favorite トグル動作

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | Favorite button / Toast |
| ユーザーアクション / トリガー | ユーザーがFavoriteボタンをタップ |
| 基本動作 | サーバー状態に基づきON/OFFをトグルし、成功時にアイコン状態とトーストを即時更新 |
| ポリシー | background fetchで状態を事前に取得し、loadingが`5秒`以上続く場合キャンセルを許可 |
| 例外 / エラー | サーバーエラーは temporary error トースト、最大数超過は limit exceeded トースト表示 |
| XLT / Message | `...addedtofavorites`, `...removedfromfavorites`, `...favoriteslimitexceeded`, `linemain.common.desc.temporaryerror` |
| 備考 / History | local stateでなくserver truthに従う |

### Spec 004. 例外ケース

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | Favorite / sub-page / error handling |
| ユーザーアクション / トリガー | sub-pageでfavorite試行、サーバーtimeout、限度超過 |
| 基本動作 | 正常範囲ならtop page favorite状態に接続し、例外は共通トーストで迅速に終了 |
| ポリシー | sub-page特化UXはphase1範囲外 |
| 例外 / エラー | サポート不可page、ネットワークエラー、limit exceededがコアのedge case |
| XLT / Message | 共通temporary error系 |
| 備考 / History | 詳細UXは`pageId=3451908301`参照 |

## 4. Related Notes

- `pageId=3451908301`: Favorite UXの詳細

---