---

タイトル: "Multi-tab Phase1.5 品質改善"
オーナー: Jean.sjkim
最終更新日: 2026-06-17
名前: "2025 MINI App browser"
ステータス: "release"
カテゴリー: "mini-app-browser"
wikiurl: "https://wiki.workers-hub.com/pages/viewpage.action?pageId=2953142445"

---
<!-- auto-translated: 2026-06-24 -->


# Multi-tab Phase1.5 品質改善

## 0. Quick Reference

| 項目 | 内容 |
| --- | --- |
| Parent Folder | `mini-app-browser` |
| Primary Source | `pageId=2953142445` |
| Related Support | `2872793855`, `3213871055`, `3612310526`, `2862786463` |
| キーワード | `phase1.5`, `screenshot`, `discovery CTA`, `header count`, `quality`, `15.20.0`, `15.21.0` |
| 目的 | リリース後のマルチタブ品質改善項目を速やかに見つける |

## 1. Scenario Scope

| 項目 | 内容 |
| --- | --- |
| シナリオ / 機能 | マルチタブリリース後の品質改善と補助UXの追加 |
| 目的 | 遅い遷移、数字の誤表示、スクリーンショットの喪失、ディスカバリー不足を改善 |
| 関連ページ | Header count / screenshot storage / CTA |
| 関連プラットフォーム / Surface | iOS / Android |
| 優先順位 | `P1` |

## 2. Spec Index

| Path | Page / Surface | Spec No | 項目 | 備考 |
| --- | --- | --- | --- | --- |
| Interaction | Multi-tab transition | `185401-1` | インタラクション速度の改善 | `15.20.0` |
| Header Count | Header icon | `185401-2` | 数字表示の安定化 | Android中心 |
| Screenshot | Multi-tab card | `003` | スクリーンショット永続保存 | `15.21.0` |
| Discovery | Multi-tab page | `004` | `Discover more services` CTA | JPのみ |

## 3. Detailed Specs

### Spec 185401-1. 遷移インタラクション改善

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | Multi-tab transition |
| ユーザーアクション / トリガー | タブリストエントリ / タブ間移動 |
| 基本動作 | 遅くて途切れる遷移を改善し、リスト遷移と進入感をスムーズに調整 |
| ポリシー | 既存の構造を変更せずに品質補正中心で反映 |
| 例外 / エラー | なし |
| XLT / メッセージ | なし |
| 備考 / 履歴 | 配布後の体感品質問題対応 |

### Spec 185401-2. Header count 安定化

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | Header multi-tab badge |
| ユーザーアクション / トリガー | ユーザーがheader badgeを確認 |
| 基本動作 | Androidでバッジが一時的に`1`と表示され再計算される問題を減少 |
| ポリシー | 数字の信頼性を向上させることが目的 |
| 例外 / エラー | なし |
| XLT / メッセージ | なし |
| 備考 / 履歴 | phase1リリース後の代表的な体感バグ |

### Spec 003. スクリーンショット永続保存

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | Multi-tab card thumbnail |
| ユーザーアクション / トリガー | 最近のタブカードがレンダリング |
| 基本動作 | スクリーンショットをキャッシュではなくデバイスの削除されない領域に保存して、喪失の可能性を低減 |
| ポリシー | タブを削除するとスクリーンショットも削除され、orphanファイルはLIFFブラウザ実行時に整理 |
| 例外 / エラー | キャッシュ以外の原因で改善効果が制限される可能性 |
| XLT / メッセージ | なし |
| 備考 / 履歴 | サーバー保存ではなく、デバイスのローカル永続保存 |

### Spec 004. Discover more services CTA

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | Multi-tab page / empty state |
| ユーザーアクション / トリガー | ユーザーがマルチタブページに進入 |
| 基本動作 | 最近のタブの有無に関わらず、`Discover more services` CTAを提供し、推奨MINIページへ移動 |
| ポリシー | JPのみ、`DISABLE_MULTI_TAB=true`の場合は非表示 |
| 例外 / エラー | 推薦エントリー後に戻っても既存のマルチタブ状態は維持 |
| XLT / メッセージ | `line.miniapptabscreen.desc.discovermoreservices` |
| 備考 / 履歴 | オンボーディングを別途仕様化せずにディスカバリーCTAを実質的な補完策として採用 |

## 4. Related Notes

- `pageId=2872793855`: リリース後データ分析
- `pageId=3213871055`: 成功メトリック
- `pageId=3612310526`: リリース後の効果
- `pageId=2862786463`: ダッシュボードの改善
---