---
title: "2025 MINI App browser 사양 자산화"
owner: Jean.sjkim
last_updated: 2026-06-17
name: "2025 MINI App browser"
status: "release"
category: "mini-app-browser"
wikiurl: "https://wiki.workers-hub.com/pages/viewpage.action?pageId=3652544018"
---
<!-- auto-translated: 2026-07-06 -->


# 2025 MINI App browser 仕様の資産化

## 0. Source Anchor

| 項目 | 内容 |
| --- | --- |
| Topic | `2025 MINI App browser` / `Multi-tab` / `Navigation Bar` / `Minimize` |
| Parent Source | `pageId=3652544018` / `https://wiki.workers-hub.com/pages/viewpage.action?pageId=3652544018` |
| Parent の役割 | 実質的な仕様がほぼないコンテナページ |
| 整理基準 | direct child spec page を機能単位で再構成し、残りの descendant は参照インデックスとして保管 |
| 文書の目的 | `Multi-tab / Favorite / Navigation Bar / Minimize` 関連の詳細仕様を feature 基準で素早く検索する |

## 1. Feature Map

| 区分 | Source Page | 役割 | コア仕様軸 |
| --- | --- | --- | --- |
| Core Spec | `(v15.12.0)Multi-tab feature (Action sheet improvement)` | Multi-tab 第1基準文書 | Action Sheet 改善、Multi-tab 基本ポリシー、保存/復元、削除/エラー |
| Core Spec | `(v15.18.0)Multi-tab_Add favorite feature (& Action sheet menu UI improvement)` | 後続機能追加 | Favorite、アクションメニューの折りたたみ/並べ替え、toast/上限/エラー |
| Core Spec | `(v15.20-21.0)Multi-tab feature _Phase1.5_Quality issue & Onboarding` | リリース後の品質改善 | インタラクション速度、数値安定化、screenshot 保存、discovery CTA |
| Core Spec | `LINE MINI PF - Navigation Bar ABT Specification` | Close/Minimize/See More A/B Test | Group C/T1/T2、fallback、UTS/XLT、ESC |
| Consolidated Spec | `LINE MINI PF - Running MINI Entry Point Module` + `... Specification` | minimize コア UX | Running 定義、floating icon、transition message、close button、位置記憶 |
| Consolidated Spec | `LINE MINI PF - Use Case Expansion: Contextual Tooltip Display` | minimize 後の再進入ガイド | Wallet-tab tooltip、優先順位、ESC、known issue |
| Consolidated Spec | `LINE MINI PF - Whether the MINI App should play audio` | minimize lifecycle ポリシー | minimize/background/tab switch のオーディオ |
| Supplemental Backfill | `LIFF - Minimize - Functional Specification` + `(2022) Minimize Browser IAB/LIFF - Reopen` | legacy minimize の基盤 | eligibility、gesture 変更、cancel flow、edge case |

## 2. Feature Files

| Feature | File | コアキーワード |
| --- | --- | --- |
| Multi-tab v1 基準仕様 | [01-multi-tab-v1.md](01-multi-tab-v1.md) | `multi-tab`, `action sheet`, `snapshot`, `clear all` |
| Favorite + Action Menu 改善 | [02-favorite-action-menu.md](02-favorite-action-menu.md) | `favorite`, `see more`, `toast`, `500件上限` |
| Phase1.5 品質改善 | [03-phase15-quality.md](03-phase15-quality.md) | `screenshot`, `discovery CTA`, `header count`, `15.20/15.21` |
| Navigation Bar A/B Test | [04-navigation-bar-abt.md](04-navigation-bar-abt.md) | `T1`, `T2`, `See More`, `Libra`, `fallback` |
| Minimize A - Running MINI Entry Point | [05-minimize-A-running-mini-entry-point.md](05-minimize-A-running-mini-entry-point.md) | `running mini`, `floating icon`, `transition message`, `close button` |
| Minimize B - Contextual Tooltip | [06-minimize-B-contextual-tooltip.md](06-minimize-B-contextual-tooltip.md) | `wallet tooltip`, `ESC`, `MINI_HISTORY_PAGE`, `FAB priority` |
| Minimize C - Audio Policy | [07-minimize-C-audio-policy.md](07-minimize-C-audio-policy.md) | `audio`, `minimize`, `background`, `tab switch` |
| Legacy Minimize Browser Reopen | [minimize-browser-reopen.md](minimize-browser-reopen.md) | `LIFF minimize`, `IAB minimize`, `DISABLE_MINIMIZE`, `cancel flow`, `edge case` |

## 3. 詳細仕様要約

### Feature 1. Multi-tab v1 基準仕様

#### 2.1 シナリオスコープ

| 項目 | 内容 |
| --- | --- |
| シナリオ / 機能 | Multi-tab の導入と Action Sheet UI の改善 |
| 目的 | 最近使用した MINI に素早く再進入できるようにし、Action Sheet を MINI のコンテキストに合わせて再定義する |
| 関連ページ | Action Sheet、Multi-tab area、Empty/Error state |
| 関連プラットフォーム / Surface | iOS / Android / MINI LIFF Browser |
| 優先順位 | `P0` |

#### 2.2 Spec Index

| Path | Page / Surface | Spec No | 項目 | 備考 |
| --- | --- | --- | --- | --- |
| Action Sheet Entry | Header / Action Sheet | `001` | ヘッダーアイコンを `Share` から `Multi-tab metaphor` に変更 | 数字 badge は最大 `99` |
| Multi-tab Eligibility | LIFF / Config | `002` | `DISABLE_MULTI_TAB`、view type、module mode の組み合わせで single/multi 動作を分岐 | non-LIFF を除外 |
| Resume Behavior | Multi-tab list / reopen | `003` | `Web Snapshot` vs `WebView instance` 基準で復帰位置を決定 | instance は 12 時間限定 |
| Delete / Empty / Error | Multi-tab area | `004` | 個別削除、全削除、empty、metadata 削除エラー処理 | XLT 定義あり |

#### Spec 001. Action Sheet 進入方式

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | Header / Action Sheet |
| ユーザーアクション / トリガー | ユーザーがヘッダー右側のアイコンをタップ |
| 基本動作 | 既存の `Share` アイコンの代わりに `Multi-tab metaphor` アイコンを表示し、現在の Multi-tab 数を数字で表示 |
| ポリシー | 数字は最大 `99` まで表示、Action Sheet ヘッダーはタイトルなしで X ボタンのみ維持 |
| 例外 / エラー | ネットワークエラーでも既存の feature area は可能な限り表示 |
| XLT / Message | title XLT なし、各 action item の既存 XLT を維持 |
| 備考 / History | `pageId=1975822010`、release target `15.12.0` |

#### Spec 002. Multi-tab 表示対象と single/multi 分岐

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | LIFF config / Browser runtime |
| ユーザーアクション / トリガー | 対象 LIFF に進入後に Action Sheet を開く |
| 基本動作 | Full/Full-Flex + module mode OFF + `DISABLE_MULTI_TAB=OFF` の条件でのみ multi-tab が動作 |
| ポリシー | Tall/Compact、non-LIFF、`DISABLE_MULTI_TAB=ON`、特定の send message 系列 LIFF は multi-tab の非対象 |
| 例外 / エラー | unsupported case は single tab behavior に降格 |
| XLT / Message | `Some services may not provide your recent history.` の empty/disabled 説明が存在 |
| 備考 / History | service/provider によって manual override の許容範囲が異なる |

#### Spec 003. 保存/復帰モデル

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | Multi-tab list / reopen |
| ユーザーアクション / トリガー | 最近のタブで特定の MINI を選択 |
| 基本動作 | `Web Snapshot` の場合は最後のページに復帰するが back stack はなし、`WebView instance` の場合は以前の状態と back stack をより広く維持 |
| ポリシー | Snapshot 最大 `50`、Instance 最大 `10`；両方とも LIFF ID 単位で管理 |
| 例外 / エラー | multiple LIFF sandwich、Pay LIFF、subwindow は非対応または OS 別の例外処理 |
| XLT / Message | なし |
| 備考 / History | Android BGM の問題のため一部の状況では instance discard でオーディオを停止 |

#### Spec 004. 削除/空の状態/共通エラー

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | Multi-tab area / popup |
| ユーザーアクション / トリガー | 個別削除、`Clear all`、空のリストへの進入 |
| 基本動作 | 個別削除はポップアップなし、全削除は confirm popup 後に現在のタブを除いて全削除 |
| ポリシー | empty 時はラベルと `Clear all` を非表示、reorder は非対応 |
| 例外 / エラー | metadata DB 更新エラー時に unknown error popup を表示 |
| XLT / Message | `line.miniapptabscreen.popupdesc.clearrecentlyusedhistory`、`...desc.norecentlyusedservices`、`...popupdesc.unknownerror` |
| 備考 / History | 現在のタブは削除不可 |

### Feature 2. Favorite + Action Menu 改善

#### 2.3 シナリオスコープ

| 項目 | 内容 |
| --- | --- |
| シナリオ / 機能 | Action menu の整理 + Favorite の追加 |
| 目的 | Action menu の可読性を高め、再訪問した MINI をサーバーベースの favorite として保存する |
| 関連ページ | Action Menu / Favorite button / Toast / Loading |
| 関連プラットフォーム / Surface | iOS / Android / Multi-tab action menu |
| 優先順位 | `P0` |

#### 2.4 Spec Index

| Path | Page / Surface | Spec No | 項目 | 備考 |
| --- | --- | --- | --- | --- |
| Action Menu Layout | Action Menu | `001` | ボタン最大 5 個 + 残りは `See more` で折りたたむ | usage 順で並べ替え |
| Favorite Scope | Favorite | `002` | verified/unverified/family 等の対応範囲定義 | 最大 500 件 |
| Favorite Interaction | Favorite | `003` | ON/OFF、loading、toast、long loading 時の cancel | サーバー保存 |
| Favorite Edge | Favorite | `004` | 上限超過、サーバーエラー、sub-page edge case | phase1 は共通エラー toast を使用 |

#### Spec 001. Action Menu の折りたたみと並べ替え

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | Action Menu |
| ユーザーアクション / トリガー | Action Menu を開く |
| 基本動作 | 1〜5 個はそのまま表示、6〜8 個は上位 4 個 + `See more` ボタンで折りたたむ |
| ポリシー | ボタンの順序は `Refresh -> Share -> Add to home -> Favorite -> Minimize -> Permission -> Provider -> Report` の方向で並べ替え |
| 例外 / エラー | なし |
| XLT / Message | `line.browseractions.button.seemore` |
| 備考 / History | 既存の過度なスクロール問題を解決するための目的 |

#### Spec 002. Favorite 対応範囲

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | Favorite button |
| ユーザーアクション / トリガー | Action Menu で Favorite ボタンを確認 |
| 基本動作 | Family service、verified/unverified 3rd party MINI、top page 基準の favorite に対応 |
| ポリシー | sub-page は top page の状態に従い、non-LIFF は非対応、最大 `500` 件 |
| 例外 / エラー | support 不可の sub-page ケースは phase1 で一般的な temporary error toast として処理 |
| XLT / Message | `line.browseractions.button.favorites` |
| 備考 / History | 初回表示時に N badge を提供 |

#### Spec 003. Favorite クリック動作

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | Favorite button / Toast |
| ユーザーアクション / トリガー | Favorite ボタンをタップ |
| 基本動作 | サーバー状態基準で ON/OFF トグル、成功時はアイコン状態変更と toast を表示 |
| ポリシー | background fetch で状態を事前に取得し、5 秒以上 loading が続く場合は cancel を表示 |
| 例外 / エラー | サーバーエラー時は temporary error toast、最大件数超過時は limit exceeded toast |
| XLT / Message | `...addedtofavorites`、`...removedfromfavorites`、`...favoriteslimitexceeded`、`linemain.common.desc.temporaryerror` |
| 備考 / History | すでに favorite 状態でも phase1 は common success toast を使用 |

### Feature 3. Phase1.5 品質改善

#### 2.5 シナリオスコープ

| 項目 | 内容 |
| --- | --- |
| シナリオ / 機能 | Multi-tab リリース後の品質改善と補助 UX |
| 目的 | 遅いインタラクション、数値の誤表示、screenshot の消失、探索動線の不足を改善 |
| 関連ページ | Header count / screenshot storage / discovery CTA |
| 関連プラットフォーム / Surface | iOS / Android |
| 優先順位 | `P1` |

#### 2.6 Spec Index

| Path | Page / Surface | Spec No | 項目 | 備考 |
| --- | --- | --- | --- | --- |
| Interaction | Multi-tab transition | `185401-1` | インタラクション速度/スムーズさの改善 | `15.20.0` |
| Header Count | Header icon | `185401-2` | 数字が 1 に見えてから再補正される現象の改善 | Android 中心 |
| Screenshot | Multi-tab card | `003` | screenshot の保存場所を cache の外へ移動 | `15.21.0` |
| Discovery | Multi-tab page | `004` | `Discover more services` CTA を追加 | JP のみ |

#### Spec 003. Screenshot の永続保存

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | Multi-tab card |
| ユーザーアクション / トリガー | Multi-tab に進入後に最近のタブを確認 |
| 基本動作 | screenshot を cache ではなくローカルデバイスの削除されない領域に保存 |
| ポリシー | タブ削除時に screenshot も同時に削除、残った orphan file は LIFF browser 起動時にクリーンアップ |
| 例外 / エラー | 原因が cache でない場合は改善効果が制限される可能性あり |
| XLT / Message | なし |
| 備考 / History | screenshot のサーバー保存ではなく、ローカルデバイス保存として PIA 整理済み |

#### Spec 004. Discovery CTA

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | Multi-tab empty/non-empty state |
| ユーザーアクション / トリガー | Multi-tab ページへの進入 |
| 基本動作 | 最近のタブがなくても `Discover more services` ボタンを提供し、クリック時におすすめ MINI ページへ移動 |
| ポリシー | JP のみ対応、`DISABLE_MULTI_TAB=true` の場合は非表示 |
| 例外 / エラー | おすすめへの進入のみで選択しない場合は既存の MINI と Multi-tab の状態を維持 |
| XLT / Message | `line.miniapptabscreen.desc.discovermoreservices` |
| 備考 / History | onboarding は spec out、discovery CTA が実質的な補完策 |

### Feature 4. Navigation Bar A/B Test

#### 2.7 シナリオスコープ

| 項目 | 内容 |
| --- | --- |
| シナリオ / 機能 | Header で `Close / Minimize / See More` の組み合わせを検証する ABT |
| 目的 | 終了の混乱を減らしつつ retention の低下なしに Minimize の維持可能性を検証 |
| 関連ページ | Header / Action Sheet / Multi-tab 内部 |
| 関連プラットフォーム / Surface | JP 対象 iOS/Android/iPad |
| 優先順位 | `P0` |

#### 2.8 Spec Index

| Path | Page / Surface | Spec No | 項目 | 備考 |
| --- | --- | --- | --- | --- |
| Group Definition | Header | `001` | `C1 / T1 / T2` グループと各ボタンの組み合わせ | minimize 非対応アプリの fallback あり |
| See More Behavior | Header + Action Sheet | `002` | See More で Action Sheet を開閉、ボタンテキストのルール | T1/T2 専用 |
| Fallback | Header | `003` | minimize 非対応時は C fallback | client 条件が重要 |
| Log / Config | UTS / ESC / XLT | `004` | experiments、key branching、ESC string values | 運営必須 |

#### Spec 001. グループ別 Header ポリシー

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | Header |
| ユーザーアクション / トリガー | 対象アプリに進入時に Libra group を割り当て |
| 基本動作 | `C1=既存`、`T1=Header Close + See More`、`T2=Header Minimize + See More` |
| ポリシー | 対象は JP、26.1.0+、Full/Full-Flex 中心；Family service と minimize 非対応アプリの除外ロジックを含む |
| 例外 / エラー | minimize 不可のアプリが T2 に割り当てられても fallback で C として動作 |
| XLT / Message | T1/T2 用の別途 `line.browseractions.menu.*` key 分岐 |
| 備考 / History | ABT 実験 id は `LINEPLAN-82268` |

#### Spec 004. ログ/ESC/XLT の運営

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | UTS / ESC / Libra |
| ユーザーアクション / トリガー | グループ表示、See More/Action Sheet の使用 |
| 基本動作 | UTS `experiments` でグループを区別、新しいボタンクリックログを追加、ESC `function.liff.navigationbar_abt` でグループ別の値を制御 |
| ポリシー | 306〜1023 スロットは実験除外後に C fallback、T1/T2 は XLT key branching が必要 |
| 例外 / エラー | minimize 非対応アプリかどうかは別途 flag/event param の必要性を検討した履歴あり |
| XLT / Message | `access.common.icon.openmenu`、`line.browseractions.menu.alltabs`、`line.browseractions.menu.closeservice` 等 |
| 備考 / History | 実験解釈の混乱を減らすために log segmentation が重要 |

### Feature 5. Minimize A - Running MINI Entry Point

#### 2.9 シナリオスコープ

| 項目 | 内容 |
| --- | --- |
| シナリオ / 機能 | Running MINI Entry Point と minimize UI の改善 |
| 目的 | フローティングアイコンの認識性、再進入性、削除方法、位置維持の問題を整理 |
| 関連ページ | Header / Floating Icon / Transition Message / Close Button |
| 関連プラットフォーム / Surface | iOS / Android / iPad / LIFF Browser |
| 優先順位 | `P0` |

#### 2.10 Spec Index

| Path | Page / Surface | Spec No | 項目 | 備考 |
| --- | --- | --- | --- | --- |
| Entry Point | Running definition | `D-001` | Running の基準定義 | 12 時間 |
| Floating Icon | Minimize UI | `001/002/003` | アイコンと asset のルール | MINI/IAB fallback |
| Transition | Capsule message | `006/007/008/009` | 初回 1 回のガイド | 2.5 秒 |
| Delete | Close button | `018` | drag 削除の代替 | transition を除く |
| Position | Floating icon | `015/016/020` | 位置の保存 / デフォルト値 | center-right |

#### Spec D-001. Running の定義

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | Running MINI concept |
| ユーザーアクション / トリガー | ユーザーが MINI を終了せずに中間状態で残す |
| 基本動作 | `12 時間以内の active instance` を Running として扱い、Multi-tab と同等の instant アクセシビリティ基準で解釈 |
| ポリシー | まだ目標を完了していない ongoing MINI の利用コンテキストを前提とする |
| 例外 / エラー | 12 時間より早く cache が消滅することがある |
| XLT / Message | なし |
| 備考 / History | 以降の MINI Tab history restore と概念的に連結 |

#### Spec 001. フローティング minimize icon の UI

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | Floating minimize icon |
| ユーザーアクション / トリガー | ユーザーが MINI を minimize |
| 基本動作 | 可読性の高い円形アイコンを表示し、MINI LIFF は logo、IAB は favicon またはデフォルトのブラウザアイコンを使用 |
| ポリシー | ダークモードでも icon と close 領域の可読性を維持する必要がある |
| 例外 / エラー | icon の登録失敗/ダウンロード失敗時は fallback icon を使用 |
| XLT / Message | なし |
| 備考 / History | `pageId=2796063831` の実動作基準 |

#### Spec 006. Transition message

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | Capsule icon / transition message |
| ユーザーアクション / トリガー | 導入後の初回 minimize 実行 |
| 基本動作 | minimize 直後に capsule icon とフレーズを 1 回表示し、`2.5 秒` 後に円形 icon に切り替え |
| ポリシー | transition 中は close button を非表示、fade-out 中も capsule 領域のタップで再拡張可能 |
| 例外 / エラー | transition が完了する前後の領域はクリックされないようにブロック |
| XLT / Message | iOS `line.miniapp.desc.minimizedminiapp`、Android `line_miniapp_desc_minimizedminiapp` |
| 備考 / History | duration と interaction の方向が複数回修正された最終案 |

#### Spec 018. 削除は close button 基準

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | Minimize icon / close button |
| ユーザーアクション / トリガー | フローティングアイコン横の close button をクリック |
| 基本動作 | transition 状態でない場合は close button を常時表示し、クリック直後に minimized icon を削除 |
| ポリシー | drag-and-drop 削除は spec out、ログも close button click 基準で収集 |
| 例外 / エラー | transition message の表示中は close button を非表示 |
| XLT / Message | 別途 close XLT 拡張案は spec out |
| 備考 / History | OS ごとに異なっていた削除 UX をボタン基準で統一 |

#### Spec 015. 位置記憶とデフォルト位置

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | Floating icon position |
| ユーザーアクション / トリガー | ユーザーがアイコンをドラッグ、または別の MINI を minimize |
| 基本動作 | 最後の位置を保存し、次の minimize で復元 |
| ポリシー | 配置可能領域は既存の left/right 制限を維持し、初回ユーザーのデフォルト位置は `center-right` |
| 例外 / エラー | drag 後に削除しなかった場合は現在の位置を last position として扱う |
| XLT / Message | なし |
| 備考 / History | 既存の `top-right` デフォルト値を変更 |

### Feature 6. Minimize B - Contextual Tooltip

#### 2.11 シナリオスコープ

| 項目 | 内容 |
| --- | --- |
| シナリオ / 機能 | Wallet-tab re-entry tooltip |
| 目的 | Home/Chat ユーザーに MINI が Wallet tab にもあることを学習させ、再訪問を促す |
| 関連ページ | Navigation Bar Close / Home-Chat Minimize Deletion / Tooltip |
| 関連プラットフォーム / Surface | JP / Home tab / Chat tab / Wallet tab |
| 優先順位 | `P0` |

#### 2.12 Spec Index

| Path | Page / Surface | Spec No | 項目 | 備考 |
| --- | --- | --- | --- | --- |
| Exposure | Home/Chat / GNB | `001` | 初回 1 回の表示条件 | close + minimize delete |
| Close / Priority | Tooltip lifecycle | `002` | 閉じる条件と優先順位 | FAB / Hometab tooltip |
| Re-exposure | App lifecycle | `003/004` | 再表示 / 維持条件 | 一部 spec out |
| Operation | ESC / XLT | `007` | フレーズと表示期間の制御 | ESC ベース |

#### Spec 001. 表示条件

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | Home / Chat / Navigation Bar / Wallet-tab linked tooltip |
| ユーザーアクション / トリガー | 1) Home/Chat 経由 MINI で navigation bar の `Close` をクリック 2) Home/Chat で minimized icon の close button をクリック |
| 基本動作 | 2 つのアクションのうちユーザーが最初に行ったタイミングで tooltip を 1 回表示 |
| ポリシー | JP のみ対象、`MINI_HISTORY_PAGE=ON` の MINI/LIFF のみ対象、non-LIFF は除外 |
| 例外 / エラー | Wallet tab がオフの場合は tooltip の ESC がオンでも非表示 |
| XLT / Message | iOS `line.miniapp.tooltip.recentlyseenminiapps`、Android `line_miniapp_tooltip_recentlyseenminiapps` |
| 備考 / History | Home/Chat の進入コンテキストがある場合にのみ意味があるガイドとして定義 |

#### Spec 002. 閉じる条件と優先順位

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | Tooltip / Home tab FAB / Hometab tooltip |
| ユーザーアクション / トリガー | クリック、empty area のタップ、scroll、swipe、FAB の登場 |
| 基本動作 | ユーザーが何らかのインタラクションを行うか、Home tab FAB が表示された場合は tooltip を閉じる |
| ポリシー | 原則は `FAB > MINI tooltip`；ただし最新の合意で Hometab tooltip と MINI tooltip の同時表示を例外として許容 |
| 例外 / エラー | ユーザーが見逃した状態で FAB が優先した場合、次の条件充足時に再表示を試みることができる |
| XLT / Message | なし |
| 備考 / History | owner との協議が多く反映された運営性仕様 |

#### Spec 003. 再表示 / 維持条件

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | Tooltip lifecycle |
| ユーザーアクション / トリガー | LINE の強制終了、回転/リサイズ、デバイスボタンの使用 |
| 基本動作 | tooltip 表示中に強制終了すると即座に再表示せず、次の表示条件を満たした際に再表示 |
| ポリシー | iOS は回転とデバイスボタン操作で維持、Android は background/resize 関連の一部維持仕様が実装制約により除外 |
| 例外 / エラー | background -> foreground の維持仕様は known issue として spec out |
| XLT / Message | なし |
| 備考 / History | Android の known issue は別途 JIRA で管理 |

#### Spec 007. ESC の運営

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | ESC / rollout setting |
| ユーザーアクション / トリガー | 運営者が対象バージョンと国を調整 |
| 基本動作 | `function.liff.wallettab_mini_tooltip` がオンになっており、Wallet tab も有効な場合にのみ tooltip が動作 |
| ポリシー | デフォルトの運営範囲は `15.20.0 ~ 15.21.0`、`JP`；既存の 2 バージョン維持ポリシーを ESC で制御 |
| 例外 / エラー | Wallet tab の ESC `main_tab.wallettab` がオフの場合は tooltip を強制非表示 |
| XLT / Message | 1 行固定、`W` 基準で最大 13 文字 |
| 備考 / History | 静的期間ポリシーが ESC 制御方式に変更 |

### Feature 7. Minimize C - Audio Policy

#### 2.13 シナリオスコープ

| 項目 | 内容 |
| --- | --- |
| シナリオ / 機能 | minimize / background / tab switch 時のオーディオポリシーの統一 |
| 目的 | iOS/Android 間の不一致を解消し、minimize の意味を「一時保管」に合わせる |
| 関連ページ | MINI Browser / Multi-tab / Minimize icon |
| 関連プラットフォーム / Surface | iOS / Android / iPad |
| 優先順位 | `P0` |

#### 2.14 Spec Index

| Path | Page / Surface | Spec No | 項目 | 備考 |
| --- | --- | --- | --- | --- |
| Audio Policy | Browser lifecycle | `001` | 基本 lifecycle ポリシー | 例外なし |
| Multi-tab Switch | A/B tabs | `001-2` | タブ切り替えの詳細ケース | Android で同一化 |
| Minimize / Close | Minimize icon | `001-3` | minimize 視点の終了条件 | close の場合は stop |

#### Spec 001. 基本 lifecycle ポリシー

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | MINI Browser / Multi-tab / Minimize |
| ユーザーアクション / トリガー | ユーザーが MINI を minimize、background、tab switch |
| 基本動作 | `Minimize = continue`、`Background = continue`、`Tab switch = stop` を iOS/Android 共通で適用 |
| ポリシー | オーディオがコア機能かどうかに関わらず、すべての MINI/LIFF に同一適用 |
| 例外 / エラー | サービスタイプ別の差分ポリシーは spec out |
| XLT / Message | なし |
| 備考 / History | target `26.2.0` |

##### 状態表

| 条件 | 結果 |
| --- | --- |
| MINI A 再生中に minimize | A を継続再生 |
| LINE を background に切り替え | 現在のオーディオを継続再生 |
| MINI A -> MINI B に切り替え | A を停止 |
| B から再び A に戻る | A の再生を再開 |
| minimize 後に A を close | A を停止 |

#### Spec 001-2. タブ切り替えの詳細ケース

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | Multi-tab window switching |
| ユーザーアクション / トリガー | A から B に切り替え、B を再生、再び A に戻る |
| 基本動作 | 切り替え時に前のタブのオーディオをオフにし、戻った際にそのタブのオーディオを再び再生できるようにする |
| ポリシー | Android も新しい API を通じて iOS と同等の mute/unmute 動作をサポートする必要がある |
| 例外 / エラー | minimize 状態で新しい MINI を開く際の一部の組み合わせケースは QA 表を基準に確認が必要 |
| XLT / Message | なし |
| 備考 / History | 2025-12-09 の議論で Android の feasibility を確認 |

#### Spec 001-3. minimize 視点の終了条件

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | Minimize icon / Close |
| ユーザーアクション / トリガー | オーディオ再生中に A を minimize または close |
| 基本動作 | minimize のみではオーディオを維持するが、close または tab switch の状況では終了 |
| ポリシー | visual cue、audio badge、Multi-tab audio icon は提供しない |
| 例外 / エラー | indicator 関連の提案はすべて spec out |
| XLT / Message | なし |
| 備考 / History | 制御は行うが視覚的なフィードバックは最小限に抑えた方向性 |

## 4. Descendant Index

| 分類 | タイトル | pageId | 役割 |
| --- | --- | --- | --- |
| Direct Spec | (v15.12.0)Multi-tab feature (Action sheet improvement) | `1975822010` | Multi-tab 第 1 基準 |
| Direct Spec | (v15.18.0)Multi-tab_Add favorite feature (& Action sheet menu UI improvement) | `2595699894` | Favorite/Action menu |
| Direct Spec | (v15.20-21.0)Multi-tab feature _Phase1.5_Quality issue & Onboarding | `2953142445` | リリース後の品質改善 |
| Direct Spec | LINE MINI PF - Navigation Bar ABT Specification | `3300107213` | Header ABT |
| Consolidated Source | LINE MINI PF - Running MINI Entry Point Module | `2639015392` | minimize 上位方向 |
| Consolidated Source | LINE MINI PF - Running MINI Entry Point Module Specification | `2796063831` | minimize 実仕様 |
| Consolidated Source | LINE MINI PF - Use Case Expansion: Contextual Tooltip Display | `2946763300` | Wallet tooltip 仕様 |
| Consolidated Source | LINE MINI PF - Whether the MINI App should play audio | `2951240411` | audio ポリシー |
| Supplemental Source | LIFF - Minimize - Functional Specification | `917235203` | LIFF minimize 詳細仕様 |
| Supplemental Source | (2022) Minimize Browser IAB/LIFF - Reopen | `935607357` | reopen の背景 / rollout / 制約 |
| Support | Multi-tab feature_Problem and solution | `2123003480` | 問題/解決の根拠 |
| Support | Multi-tab feature_KPI | `2221623884` | KPI 基準 |
| Support | Multi-tab feature_Issue list | `2123003433` | known issue |
| Support | Multi-tab feature_Schedule / Release checklist | `2123003393` | スケジュール/チェックリスト |
| Support | Multi-tab feature_Dogfooding | `2277731379` | 内部検証計画 |
| Support | Multi-tab feature_Dogfooding_Survey | `2439622290` | アンケート項目 |
| Support | Multi-tab feature_Dogfooding_Test guideline | `2439622401` | テストガイド |
| Support | Multi-tab feature_Dogfooding_Tester Recruitement | `2439622201` | テスター募集 |
| Support | Multi-tab feature_Dogfooding_Result | `2625159232` | dogfooding の結果 |
| Support | Multi-tab feature_Dashboard improvement | `2862786463` | データダッシュボード |
| Support | Multi-tab feature_After Release Data Analysis | `2872793855` | リリース後のデータ |
| Support | After release success metric | `3213871055` | success metric |
| Support | Multi-tab Phase1.5 - After release effect | `3612310526` | 効果分析 |
| Support | Multi-tab_Favorite UX | `3451908301` | favorite UX の詳細案 |

## 5. Completed Project Notes

| Source Project | File | 基準 |
| --- | --- | --- |
| DarkMode Support for ActionSheet | [darkmode-actionsheet.md](darkmode-actionsheet.md) | done `RELEASE` 文書 backfill |
| Full-Flex View (Pilot) | [full-flex-view-mini-app.md](full-flex-view-mini-app.md) | done `RELEASE` 文書 backfill |
| Support for Liquid Glass | [liquid-glass-support.md](liquid-glass-support.md) | done `RELEASE` 文書 backfill |
| Navigation ABT Implementation | [navigation-abt-implementation.md](navigation-abt-implementation.md) | done `RELEASE` 文書 backfill |
