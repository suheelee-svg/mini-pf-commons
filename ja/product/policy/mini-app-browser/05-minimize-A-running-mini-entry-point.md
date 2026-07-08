---

title: "Minimize A - Running MINI Entry Point / Minimize UI"  
owner: Jean.sjkim  
last_updated: 2026-06-17  
name: "2025 MINI App browser"  
status: "release"  
category: "mini-app-browser"  
wikiurl: "https://wiki.workers-hub.com/pages/viewpage.action?pageId=2796063831"  
---
<!-- auto-translated: 2026-06-24 -->


# Minimize A - Running MINI Entry Point / Minimize UI

## 0. Quick Reference

|アイテム|コンテンツ|
| --- | --- |
| Managed Folder | `mini-app-browser` |
| Source Parent | `2025-project-running-mini` |
| Primary Source | `pageId=2639015392`, `pageId=2796063831` |
|キーワード | `minimize A`, `running mini`, `minimize`, `floating icon`, `transition message`, `close button`, `center-right`, `12시간` |
|目的 | browser/minimize バンドル内で Running MINI entry point 仕様を探す|

## 1. Scenario Scope

|アイテム|コンテンツ|
| --- | --- |
|シナリオ/機能 | Running MINI Entry Pointとminimize UIの改善 |
|目的 | アイコンの認識、再進入、削除方法、位置維持の問題を解決 |
|関連ページ | Header / Floating Icon / Transition Message / Close Button |
|関連プラットフォーム/ Surface | iOS / Android / iPad / LIFF Browser |
|優先順位 | `P0` |

## 2. Spec Index

| Path | Page / Surface | Spec No |アイテム|備考|
| --- | --- | --- | --- | --- |
|エントリーポイント | Running definition | `D-001` | Running 基準の定義 | 12時間 |
|フローティングアイコン | Minimize UI | `001/002/003` | アイコンと asset ルール | MINI/IAB fallback |
| Transition | Capsule message | `006/007/008/009` | 最初の1回の案内 | 2.5秒 |
| Delete | Close button | `018` | drag削除の置き換え | transition 除外 |
| Position | Floating icon | `015/016/020` | 位置保存 / 基本値 | center-right |

## 3. Detailed Specs

### Spec D-001. Running 定義

|区分|コンテンツ|
| --- | --- |
|関連ページ/ Surface | Running MINI コンセプト |
|ユーザーアクション/トリガー | ユーザーがMINIを終了せずに中間状態に残す |
|基本動作 | `12時間以内にアクティブなインスタンス` をRunningとして解釈し、multitabのようなインスタントアクセス性基準で解釈 |
|ポリシー | まだ目標を完了していない ongoing MINI の利用状況を前提 |
|例外/エラー | 12時間より早くキャッシュが消滅する可能性あり |
| XLT /メッセージ | なし |
|備考/履歴 | 以後MINI タブ履歴の復元と概念的にリンク |

### Spec 001. 浮遊 minimize icon UI

|区分|コンテンツ|
| --- | --- |
|関連ページ/ Surface | Floating minimize icon |
|ユーザーアクション/トリガー | ユーザーがMINIを最小化 |
|基本動作 | 可読性の高い円形アイコンを表示し、MINI LIFFはlogo、IABはfaviconまたは基本ブラウザアイコンを使用 |
|ポリシー | ダークモードでもアイコンとcloseゾーンの可読性を保持 |
|例外/エラー | アイコン登録失敗/ダウンロード失敗時にフォールバックアイコン使用 |
| XLT /メッセージ | なし |
|備考/履歴 | `pageId=2796063831` の実動基準 |

### Spec 006. Transition message

|区分|コンテンツ|
| --- | --- |
|関連ページ/ Surface | Capsule アイコン / transition メッセージ |
|ユーザーアクション/トリガー | 導入後の最初のminimize 実行 |
|基本動作 | minimize直後にcapsuleアイコンとメッセージを1回表示し、`2.5秒`後に円形アイコンに切り替え |
|ポリシー | トランジション中はcloseボタン非表示、フェードアウト中もカプセルエリアタップで再拡張可能 |
|例外/エラー | トランジション完了前はその背後のエリアクリックを防止 |
| XLT /メッセージ | iOS `line.miniapp.desc.minimizedminiapp`、Android `line_miniapp_desc_minimizedminiapp` |
|備考/履歴 | durationとinteraction方向が数回修正された最終案 |

### Spec 018. Deleteはclose button基準

|区分|コンテンツ|
| --- | --- |
|関連ページ/ Surface | Minimize アイコン / クローズボタン |
|ユーザーアクション/トリガー | フローティングアイコンの横のcloseボタンクリック |
|基本動作 | トランジション状態でないときにcloseボタンを常に表示し、クリック即時にminimizedアイコンを削除 |
|ポリシー | ドラッグ＆ドロップ削除はspec out、ログもcloseボタンクリック基準で収集 |
|例外/エラー | トランジションメッセージが表示されている間はcloseボタン非表示 |
| XLT /メッセージ | 別途close XLT拡張案は spec out |
|備考/履歴 | OSごとに異なる削除UXをボタン基準で統一 |

### Spec 015. 位置記憶と基本位置

|区分|コンテンツ|
| --- | --- |
|関連ページ/ Surface | Floating アイコン位置 |
|ユーザーアクション/トリガー | ユーザーがアイコンをドラッグまたは他のMINIを最小化 |
|基本動作 | 最後の位置を保存し、次のminimizeで復元 |
|ポリシー | 配置可能な領域は既存の左/右制限を維持し、最初のユーザーの基本位置は `center-right` |
|例外/エラー | ドラッグ後に削除しなかった場合、現在の位置をlast positionとみなす |
| XLT /メッセージ | なし |
|備考/履歴 | 既存の `top-right` 基本値を変更 |

## 4. Related Notes

- `pageId=2628591886`: 初期エントリーポイントレビュー
- `pageId=2677778189`: 下にスワイプレビュー