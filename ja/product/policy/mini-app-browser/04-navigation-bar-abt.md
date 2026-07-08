---

title: "Navigation Bar A/B Test" owner: Jean.sjkim last_updated: 2026-06-17 name: "2025 MINI App browser" status: "release" category: "mini-app-browser" wikiurl: "https://wiki.workers-hub.com/pages/viewpage.action?pageId=3300107213"

---
<!-- auto-translated: 2026-06-24 -->


# Navigation Bar A/B Test

## 0. Quick Reference

|アイテム|コンテンツ|
| --- | --- |
| Parent Folder | `mini-app-browser` |
| Primary Source | `pageId=3300107213` |
|キーワード | `navigation bar`, `ABT`, `T1`, `T2`, `See More`, `Libra`, `experiments`, `fallback` |
|目的| Close/Minimize/See More 組み合わせ実験の露出ルールとログポイントを探す |

## 1. Scenario Scope

|アイテム|コンテンツ|
| --- | --- |
|シナリオ/機能 | Navigation Barの `Close / Minimize / See More` の組み合わせ実験 |
|目的| シャットダウンの混乱を減らしながらリテンションを損なわないヘッダーの組み合わせを検証 |
|関連ページ | Header / Action Sheet / See More |
|関連プラットフォーム/ Surface | JP / iOS / Android / iPad |
|優先順位 | `P0` |

## 2. Spec Index

| Path | Page / Surface | Spec No |アイテム|備考 |
| --- | --- | --- | --- | --- |
|グループ定義 | Header | `001` | `C1 / T1 / T2` グループポリシー | Libra group |
| See More | Header / Action Sheet | `002` | See More アクションとテキストルール | T1/T2 |
|フォールバック | Header | `003` | minimize 非サポート fallback | C 動作で回帰 |
| Logs / Config | UTS / ESC / XLT | `004` | 操作設定と実験ログ | 運用必須 |

## 3. Detailed Specs

### Spec 001. グループ別 Header ポリシー

|区分|コンテンツ|
| --- | --- |
|関連ページ/ Surface | Header |
|ユーザーアクション/トリガー | 対象アプリが実験群に割り当てられています |
|基本動作 | `C1=既存`, `T1=Header Close + See More`, `T2=Header Minimize + See More` の組み合わせで公開 |
|ポリシー | JP, `26.1.0+`, Full/Full-Flex 中心; family service および minimize 非サポートアプリは実験対象から除外または fallback 処理 |
|例外/エラー | T2 に割り当てられても minimize 非サポートなら C group behavior に戻る |
| XLT /メッセージ | グループ別メニューキーブランチが必要 |
|備考/歴史 | 実験チケットは `LINEPLAN-82268` |

### Spec 002. See More アクション

|区分|コンテンツ|
| --- | --- |
|関連ページ/ Surface | Header + Action Sheet |
|ユーザーアクション/トリガー | ユーザーが `See More` をタップ |
|基本動作 | action sheet を開くための新しいエントリとして機能し、閉じる/切り替えは既存の action sheet パターンに従います |
|ポリシー | T1/T2でのみ新しいエントリとして提供 |
|例外/エラー | なし |
| XLT /メッセージ | `line.browseractions.menu.alltabs`, 関連メニューキー |
|備考/歴史 | minimize/close を header から直接見えますが、残りはSee Moreに移動するように設計されています |

### Spec 003. fallback ルール

|区分|コンテンツ|
| --- | --- |
|関連ページ/ Surface | Header |
|ユーザーアクション/トリガー | minimize を提供できないアプリが実験群に含まれています |
|基本動作 | minimize 非サポートアプリは T2 でも control と同じ安全な組み合わせで回帰 |
|ポリシー | client capability と service flag を一緒に考える |
|例外/エラー | いくつかの実験スロットは意図的に control fallback 処理 |
| XLT /メッセージ | なし |
|備考/歴史 | 実験解析汚染を減らすための必須ガード |

### Spec 004. ログ/ESC 操作

|区分|コンテンツ|
| --- | --- |
|関連ページ/ Surface | UTS / ESC / Libra |
|ユーザーアクション/トリガー | 露出、クリック、メニューオープン |
|基本動作 | `experiments` の値でグループを区切って新しいボタンクリックログを追加収集 |
|ポリシー | `306~1023` スロットは除外後に control fallback, ESC/XLT 分岐管理が必要 |
|例外/エラー | minimize 支援有無をログパラメータに分割する必要性が検討されました |
| XLT /メッセージ | `access.common.icon.openmenu`, `line.browseractions.menu.closeservice` など |
|備考/歴史 | 実験群の解釈は、UI よりも log segmentation に大きく依存しています |

## 4. Related Notes

- この文書は Header `Close / Minimize / See More` の組み合わせを検証した ABT 基準文書である。