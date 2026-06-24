<!-- auto-translated: 2026-06-24 -->

---

title: "Navigation ABT実装"
owner: Jean.sjkim
last_updated: 2026-06-17
name: "Navigation ABT実装"
status: "release"
category: "mini-app-browser"
wikiurl: "https://wiki.workers-hub.com/display/CommunicationCompany/LINE+MINI+PF+-+Navigation+ABT+Implementation"

---

# Navigation ABT実装

## 0. クイックリファレンス

| 項目 | 内容 |
| --- | --- |
| ソースプロジェクトファイル | [navigation-abt-implementation.md](/Users/user/mini-pm-docs/팀공통/projects/done/navigation-abt-implementation.md) |
| ベースライン仕様 | [04-navigation-bar-abt.md](04-navigation-bar-abt.md) |
| カテゴリー | `mini-app-browser` |
| ターゲット / リリース | `26.7.0` |
| 主要ソース | `LINE MINI PF - Navigation ABT Implementation` (`pageId=3777200378`, `v14`) |
| キーワード | `T1 rollout`, `Full-Flex View`, `Family Service`, `See More`, `Close`, `Minimize`, `ESC cleanup` |
| 目的 | ナビゲーションバーABTの優勝案 `T1`を実際の運用ナビゲーションルールとして昇格させたロールアウト基準文書 |

## 1. シナリオ範囲

| 項目 | 内容 |
| --- | --- |
| シナリオ / 機能 | ナビゲーションバーABT優勝案の全面適用 |
| 目的 | `Close`と`Minimize`の役割を分離した`T1`パターンを`Full-Flex View / Family Service`まで拡張 |
| 関連ページ | ヘッダー / スワイプダウン / See More / アクションシート / マルチタブ |
| 関連プラットフォーム / 表面 | MINIアプリ / ファミリーサービス / フルフレックスビュー / iOS / Android / iPad |
| 優先順位 | `P0` |

## 2. 仕様インデックス

| パス | ページ / 表面 | 仕様番号 | 項目 | 備考 |
| --- | --- | --- | --- | --- |
| 勝利パターン | ヘッダー / ジェスチャー | `001` | `T1`構造をデフォルトナビゲーションとして固定 | `Back + See More + Close` |
| アクション再配置 | See More / アクションシート | `002` | 機能再配置とメニュー構成 | `Minimize`はヘッダー外に移動 |
| 範囲拡張 | フルフレックス / ファミリーサービス | `003` | ABT外側の表面まで拡張 | `menu style`含む |
| ロールアウト / クリーンアップ | ESC / クライアントコード | `004` | 実験コードの削除とロールアウト基準 | ターゲット`26.7.0` |
| オープンポイント | サポートマトリックス / フラグ | `005` | リリース後も残る運用確認ポイント | `TBD`値存在 |

## 3. 詳細仕様

### 仕様001. `T1`優勝パターンをデフォルトナビゲーションとして適用

| 区分 | 内容 |
| --- | --- |
| 関連ページ / 表面 | ヘッダー / スワイプダウン |
| ユーザーアクション / トリガー | `26.7.0`ロールアウト後、対象表面でナビゲーションバーを表示 |
| 基本動作 | ABT優勝案の`T1`を全ユーザー共通の基本構造として使用 |
| ポリシー | ヘッダーは`Back + See More + Close`、`Minimize`はヘッダーボタンではなく`スワイプダウン`ジェスチャーで提供 |
| 例外 / エラー | サブアプリバージョン互換範囲が整理されていない表面は、ロールアウト前に別途確認必要 |
| XLT / メッセージ | 従来の`T1`基準メニューキー体系に従うが、実験群分岐用キー/ブランチは整理対象 |
| 備考 / 履歴 | `C / T2`は実験検証用組み合わせで、リリース後は運用基本値から削除対象 |

#### 適用後のUIルール

| 位置 | 適用規則 |
| --- | --- |
| ヘッダー左 | `Back` |
| ヘッダー右 | `See More`, `Close` |
| ジェスチャー | `スワイプダウン = Minimize` |
| 基本意図分離 | `Close = 終了`, `Minimize = 一時縮小`, `See More = 追加アクション進入` |

### 仕様002. `See More`とアクションシートに機能を再配置

| 区分 | 内容 |
| --- | --- |
| 関連ページ / 表面 | See More / アクションシート / マルチタブ |
| ユーザーアクション / トリガー | ユーザーがヘッダーの`See More`をタップ |
| 基本動作 | `See More`がアクションシートへの入り口となり、ヘッダーから外れたアドオン機能はアクションシートへ移動 |
| ポリシー | トップボタンは`Multi-tab + Refresh`、ボトムリストは`Minimize / Share / Add to Home Screen / Bookmark / Settings / Provider Information`構成 |
| 例外 / エラー | `Tall`, `Compact`はアクションシート自体を設定できないため、同一構造はそのまま適用できない |
| XLT / メッセージ | ラベル/用語は[04-navigation-bar-abt.md](04-navigation-bar-abt.md)のメニューキー体系を基準に続く |
| 備考 / 履歴 | `Multi-tab`画面自体ではアクションシートを削除の方向で整理 |

#### アクションシート構成基準

| 区域 | 項目 |
| --- | --- |
| トップボタン | `Multi-tab`, `Refresh` |
| メニューリスト | `Minimize`, `Share`, `Add to Home Screen`, `Bookmark`, `Settings`, `Provider Information` |
| ヘッダーから降りた機能 | `Minimize` |
| ヘッダーに残る機能 | `Close`, `See More` |

### 仕様003. `Full-Flex View / Family Service`へ拡張適用

| 区分 | 内容 |
| --- | --- |
| 関連ページ / 表面 | フルフレックスビュー / ファミリーサービス / LIFF |
| ユーザーアクション / トリガー | ABT対象ではなかった表面にも同一ナビゲーションルールを適用 |
| 基本動作 | ABTで検証された`T1`構造を`Family Service`と`Full-Flex View`に同様に拡張 |
| ポリシー | `Full-Flex modal mode on = See Moreを隠す`, `modal mode off = See Moreを表示` |
| 例外 / エラー | ソースドキュメントのサポートマトリックスが空のため、地域/デバイス/タイプ別実際のサポート範囲はQA/リリース直前に再確認必要 |
| XLT / メッセージ | 既存のヘッダー/メニューの言葉を表面別に新たに分岐するよりも共通パターンを維持する方向 |
| 備考 / 履歴 | `2026-04-08`メモで`Full-Flex`の全てのメニュースタイル適用要求が反映 |

#### フルフレックス拡張メモ

| 項目 | 適用規則 |
| --- | --- |
| サービスタイプ | `Family Service`まで拡張 |
| LIFFタイプ | `Full-Flex View`まで拡張 |
| メニュースタイル | `lightIcon`, `darkIcon`, `light`, `light_translucent`, `dark_translucent`すべて検討対象 |
| モードモード | `on = See More隠す`, `off = See More表示` |

### 仕様004. ロールアウト時点で実験コードおよび分岐コードを整理

| 区分 | 内容 |
| --- | --- |
| 関連ページ / 表面 | ESC / クライアントナビゲーションコード |
| ユーザーアクション / トリガー | `26.7.0`リリース準備及びロールアウト |
| 基本動作 | `T1`をウィナーロールアウトとして固定し、`C / T2`実験分岐とESCベースの制御を整備 |
| ポリシー | 実験状態ではなく、運用基本ナビゲーションルールに転換するため、クライアントコードから`C / T2`専用ロジック削除が必要 |
| 例外 / エラー | lower app version compatibility戦略はアプリ開発者と最終調整必要 |
| XLT / メッセージ | 実験専用の文字列分岐や構成キーは削除/整備対象 |
| 備考 / 履歴 | ソースドキュメントのコアデリバラブルはUIリデザイン自体よりも`winner rollout + cleanup`にかなり近い |

#### ロールアウト基準

| 項目 | 基準 |
| --- | --- |
| 勝利グループ | `T1` |
| ターゲットバージョン | `26.7.0` |
| 地域ノート | `TW/THフルロールアウト100%`という文言存在 |
| クリーンアップ対象 | `ESC experimental control`, `C/T2 group branch`, legacy test-only code |

### 仕様005. リリース後も残る運用確認ポイント

| 区分 | 内容 |
| --- | --- |
| 関連ページ / 表面 | ロールアウトサポートマトリックス / 機能フラグ / チェックリスト |
| ユーザーアクション / トリガー | リリース後の影響範囲確認またはフォローアップ仕様質問 |
| 基本動作 | 文書に残った`TBD`と空欄項目は運用リファレンスとして別途管理 |
| ポリシー | `feature flag name`, `release checklist`, `support matrix`は文書上確定値ではないため質問時には決めない |
| 例外 / エラー | region / device / LIFF type別のサポート有無をこの文書だけで確定できず |
| XLT / メッセージ | なし |
| 備考 / 履歴 | この文書はロールアウト基準書であり、詳細な実験定義は[04-navigation-bar-abt.md](04-navigation-bar-abt.md)を共に確認する必要あり |

## 4. 関連ノート

- ベースライン実験仕様: [04-navigation-bar-abt.md](04-navigation-bar-abt.md)
- ソースプロジェクト: [navigation-abt-implementation.md](/Users/user/mini-pm-docs/팀공통/projects/done/navigation-abt-implementation.md)
- 主要ウィキ: `https://wiki.workers-hub.com/display/CommunicationCompany/LINE+MINI+PF+-+Navigation+ABT+Implementation`
- ウィナー選択の背景: `T1`で`Close`増加、意図しない`Minimize`減少、アクションシート利用の改善シグナルを確認
- リリースサマリー: ナビゲーションバーABT結果を`Full-Flex View / Family Service`まで拡大適用し、UIの一貫性を確保、FFV後続作業基盤を構築

---