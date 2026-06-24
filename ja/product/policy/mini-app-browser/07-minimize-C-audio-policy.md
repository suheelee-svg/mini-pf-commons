<!-- auto-translated: 2026-06-24 -->

---

title: "Minimize C - MINI Audio Policy" owner: Jean.sjkim last_updated: 2026-06-17 name: "2025 MINI App browser" status: "release" category: "mini-app-browser" wikiurl: "https://wiki.workers-hub.com/pages/viewpage.action?pageId=2951240411"

---

# Minimize C - MINI Audio Policy

## 0. Quick Reference

|アイテム|コンテンツ|
| --- | --- |
| Managed Folder | `mini-app-browser` |
| Source Parent | `2025-project-running-mini` |
| Primary Source | `pageId=2951240411` |
|キーワード| `minimize C`, `audio`, `minimize`, `background`, `tab switch`, `mute`, `unmute`, `26.2.0` |
|目的| browser/minimizeバンドル内でオーディオライフサイクルポリシーをすぐに見つける|

## 1. Scenario Scope

|アイテム|コンテンツ|
| --- | --- |
|シナリオ/機能| minimize / background / tab switch時のオーディオポリシーの統一|
|目的| iOS/Android間の不一致を解消し、minimizeの意味を「一時保管」に合わせる|
|関連ページ| MINI Browser / Multi-tab / Minimize icon |
|関連プラットフォーム/ Surface | iOS / Android / iPad |
|優先順位| `P0` |

## 2. Spec Index

| Path | Page / Surface | Spec No |アイテム|備考|
| --- | --- | --- | --- | --- |
|オーディオポリシー| Browser lifecycle | `001` |基本的なライフサイクルポリシー|例外なし|
| Multi-tab Switch | A/B tabs | `001-2` |タブ切り替え詳細ケース| Android同一化|
| Minimize / Close | Minimize icon | `001-3` | minimize視点終了条件| closeなら stop |

## 3. Detailed Specs

### Spec 001. 基本的なライフサイクルポリシー

|区分|コンテンツ|
| --- | --- |
|関連ページ/ Surface | MINI Browser / Multi-tab / Minimize |
|ユーザーアクション/トリガー|ユーザーがMINIをminimize、background、tab switch|
|基本動作| `Minimize = continue`, `Background = continue`, `Tab switch = stop`をiOS/Android共通で適用|
|ポリシー|オーディオがコア機能かどうかに関係なく、すべてのMINI/LIFFに同じ適用|
|例外/エラー|サービスタイプ別の差異政策はspec out|
| XLT /メッセージ|なし|
|備考/歴史|ターゲット `26.2.0`|

#####ステータステーブル

|条件|結果|
| --- | --- |
| MINI A再生中にminimize | Aが引き続き再生 |
| LINE背景に移行 | 現在のオーディオ再生が続く |
| MINI A -> MINI Bに移行 | A停止 |
| Bから再びAに戻る | A再生再開 |
| minimize後にA close | A停止 |

### Spec 001-2. タブ切替詳細ケース

|区分|コンテンツ|
| --- | --- |
|関連ページ/ Surface | Multi-tab window switching |
|ユーザーアクション/トリガー| AからBに切り替え、B再生、再びA戻り|
|基本動作|切り替え時に前のタブオーディオをオフにし、戻るとそのタブオーディオを再び再生可能|
|ポリシー| Androidも新しいAPIを使ってiOSのようなmute/unmute動作をサポートする必要あり|
|例外/エラー| minimize状態で新しいMINI開く際のいくつかの組み合わせケースはQAテーブル基準で確認必要|
| XLT /メッセージ|なし|
|備考/歴史| 2025-12-09の議論でAndroidの実現可能性を確認|

### Spec 001-3. minimize 視点終了条件

|区分|コンテンツ|
| --- | --- |
|関連ページ/ Surface | Minimize icon / Close |
|ユーザーアクション/トリガー|オーディオ再生中にAをminimizeまたはclose|
|基本動作| minimizeだけではオーディオを維持するが、closeまたはtab switch状況では終了|
|ポリシー| visual cue、audio badge、multi-tab audio iconは提供せず|
|例外/エラー| indicator関連提案はすべてspec out|
| XLT /メッセージ|なし|
|備考/歴史|制御は行いながら視覚的フィードバックは最小限にする方向|

## 4. Related Notes

- minimize interaction後続案はminimize UI仕様と共に確認