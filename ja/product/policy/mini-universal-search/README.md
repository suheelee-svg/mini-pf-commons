---
title: "Universal Search 2025 사양 자산화"
owner: Jean.sjkim
last_updated: 2026-06-17
name: "Universal search 2025"
status: "release"
category: "mini-universal-search"
wikiurl: "https://wiki.workers-hub.com/pages/viewpage.action?pageId=3670527038"
---
<!-- auto-translated: 2026-07-06 -->


# Universal Search 2025 仕様の資産化

## 0. Source Anchor

| 項目 | 内容 |
| --- | --- |
| Topic | `LINE MINI PF - Universal search_ 2025` / `Universal Search` / `Wallet tab MINI Search` |
| Parent Source | `pageId=3670527038` / `https://wiki.workers-hub.com/pages/viewpage.action?pageId=3670527038` |
| Parent の役割 | PRD、実際の phase1 仕様、TODO/その他参考ページをまとめたコンテナ |
| 整理基準 | `検索 entry/result でユーザーが実際に目にする仕様` と `MINI-only search surface` を中心に direct child を再構成 |
| 文書の目的 | `検索において MINI がどのように表示されるか` を entry/result/surface 基準で素早く検索する |

## 1. Feature Map

| 区分 | Source Page | 役割 | コア仕様軸 |
| --- | --- | --- | --- |
| Core Direction | `Product Requirement Document (PRD) - MINI PF Universal Search` | 全体ロードマップ / 背景 | phase1〜3、SLM 制約、out-of-scope |
| Core Spec | `MINI PF - Universal search (Phase1)` | 実際の phase1 仕様 | search order、icon/label、recent search、wallet integration |
| Support | `MINI PF - Universal search Others` | その他整理用ページ | 実質的な内容はほぼなし |
| Support | `MINI PF - Universal search TODO` | backlog / 未完了メモ | 後続作業の参照用 |

## 2. Feature Files

| Feature | File | コアキーワード |
| --- | --- | --- |
| Search Entry Branding and Ordering | [01-search-entry-branding-order.md](01-search-entry-branding-order.md) | `search order`, `MINI App`, `Service -> MINI`, `recent search` |
| Search Result Phase1 | [02-search-result-phase1.md](02-search-result-phase1.md) | `result icon`, `SLM`, `verified icon` |
| MINI-only Search Surfaces | [03-mini-only-search-surfaces.md](03-mini-only-search-surfaces.md) | `Wallet tab search`, `MINI Home search`, `local DB`, `recent search sync` |
| Roadmap and Constraints | [04-roadmap-and-constraints.md](04-roadmap-and-constraints.md) | `phase1`, `phase2`, `phase3`, `SLM`, `new API` |

## 3. 詳細仕様要約

### Feature 1. Search Entry Branding and Ordering

#### 2.1 シナリオスコープ

| 項目 | 内容 |
| --- | --- |
| シナリオ / 機能 | Universal Search entry での MINI 優先度とブランディング強化 |
| 目的 | Home/Chat search で MINI をより素早く認識し、直接見つけられるようにする |
| 関連機能 | Search order / icon & label / recent search |
| 関連パス / ページ | Home tab search / Chat tab search / Search by category |
| 関連プラットフォーム / Surface | JP / Universal Search |
| 優先順位 | `P0` |

#### 2.2 Spec Index

| Path | Page / Surface | Spec No | 項目 | 備考 |
| --- | --- | --- | --- | --- |
| Search Entry | Home / Chat search | `001` | MINI の表示順を上位へ変更 | JP `15.16.0+` |
| Branding | Category / Result / Tab | `002` | `Service -> MINI App` icon/label 変更 | JP 中心 |
| Recent Search | Search Entry | `003` | MINI recent search のカード化 | local DB、最大 20 件 |

#### Spec 001. Search order の上位変更

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | Home tab search / Chat tab search / Search by category |
| ユーザーアクション / トリガー | ユーザーが Home または Chat search bar で検索 |
| 基本動作 | 検索 entry/result で MINI を OA/OpenChat よりも前の位置へ再配置 |
| ポリシー | JP `v15.16.0+` のみ新しい順序を適用し、TW/TH/その他の国は既存の順序を維持 |
| 例外 / エラー | OA/OpenChat 側への影響が大きい場合は再調整可能という前提でモニタリングが必要 |
| XLT / Message | なし |
| 備考 / History | PRD の `1-1 MINI order in the Search` を phase1 で実装 |

##### 状態表

| Entry | Result order | Tab order | Search by category |
| --- | --- | --- | --- |
| Home tab | `Friends > Chats > Messages > Stickers > MINI App > OA > OpenChat > Themes` | `All > Friends > Chats > Messages > MINI App > OpenChat > Stickers > Themes > OA` | `Stickers > MINI App > OA > OpenChat` |
| Chat tab | `Chats > Messages > Friends > Stickers > MINI App > OA > OpenChat > Themes` | `All > Chats > Messages > Friends > MINI App > OpenChat > Stickers > Themes > OA` | `Stickers > MINI App > OA > OpenChat` |

#### Spec 002. Service icon/label を MINI App に変更

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | Search by category / Result / Tab |
| ユーザーアクション / トリガー | ユーザーが search entry/result を確認 |
| 基本動作 | 既存の `Service` アイコン/ラベルを `MINI App` 基準のアイコン/ラベルに変更 |
| ポリシー | category では JP 用クエリ/ラベル `おすすめミニアプリ`、result では `JP=ミニアプリ`、`EN/その他=MINI App` を使用 |
| 例外 / エラー | JP 以外の国は phase1 で既存 icon/label を維持 |
| XLT / Message | label key branching が必要 |
| 備考 / History | ブランド認知の強化が主要目的 |

#### Spec 003. MINI Recent Search のカード化

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | Recent Search |
| ユーザーアクション / トリガー | ユーザーが MINI を閲覧した後 recent search エリアを再確認 |
| 基本動作 | MINI recent search は単純なキーワードではなく `thumbnail + verified MINI icon + MINI name` の形式で表示し、タップ時に MINI URL へ直接進入 |
| ポリシー | recent search の最大件数は全タイプ合計 `20` 件、LINE Service は従来通りキーワードのみ表示 |
| 例外 / エラー | デバイス変更時は local DB 基準のため過去の recent search は新しいデバイスに同期されない |
| XLT / Message | なし |
| 備考 / History | Home/Chat/Wallet(MINI) search 間で同一 local DB を共有 |

### Feature 2. Search Result Phase1

#### 2.3 シナリオスコープ

| 項目 | 内容 |
| --- | --- |
| シナリオ / 機能 | Search Result で MINI の結果をより明確に識別できるようにする |
| 目的 | 同じ検索結果の中から MINI を素早く区別できるようにする |
| 関連機能 | MINI icon in result / SLM 構造制約 |
| 関連パス / ページ | Search Result / MINI tab result |
| 関連プラットフォーム / Surface | Universal Search result |
| 優先順位 | `P0` |

#### 2.4 Spec Index

| Path | Page / Surface | Spec No | 項目 | 備考 |
| --- | --- | --- | --- | --- |
| Search Result | Result card | `001` | 結果カードに MINI icon を追加 | verified のみ |
| Search Result | MINI tab result | `002` | phase1 の SLM 混在制約 | LINE Service が一部含まれる可能性あり |

#### Spec 001. Search Result に MINI icon を表示

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | Search result card |
| ユーザーアクション / トリガー | ユーザーが検索結果リストを表示 |
| 基本動作 | MINI 結果カードに `thumbnail + name + MINI icon` を合わせて表示 |
| ポリシー | verified MINI のみ対応するため、phase1 の icon も verified icon のみ使用 |
| 例外 / エラー | app type の結果は既存の download icon をそのまま維持し、LINE Service には MINI icon 非適用 |
| XLT / Message | server が XLT message 基準で MINI 判定を行う |
| 備考 / History | unverified MINI icon は phase2 以降に検討 |

#### Spec 002. Phase1 の SLM 制約

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | `MINI App` tab result |
| ユーザーアクション / トリガー | ユーザーが MINI tab で検索結果を確認 |
| 基本動作 | phase1 は SLM 構造をそのまま使用するため、`MINI App` tab 内にも一部 LINE Service が混在する可能性がある |
| ポリシー | phase1 は `既存 MINI Data structure 維持 + SLM 使用` が前提 |
| 例外 / エラー | キーワードによって LINE Service が結果に混在する場合とそうでない場合がある |
| XLT / Message | なし |
| 備考 / History | PRD では phase2 で `MINI server 新規 API` に切り替えてこの制約を解消する方向を明記 |

### Feature 3. MINI-only Search Surfaces

#### 2.5 シナリオスコープ

| 項目 | 内容 |
| --- | --- |
| シナリオ / 機能 | MINI Home / Wallet tab のように MINI のみを表示すべき検索 surface |
| 目的 | Universal Search エンジンを再利用しつつ、結果は MINI 専用に限定する |
| 関連機能 | MINI Home search / Wallet tab MINI Search / recent search sync |
| 関連パス / ページ | MINI Home search / Wallet tab search |
| 関連プラットフォーム / Surface | Wallet tab / MINI Home |
| 優先順位 | `P0` |

#### 2.6 Spec Index

| Path | Page / Surface | Spec No | 項目 | 備考 |
| --- | --- | --- | --- | --- |
| Planned Surface | MINI Home | `001` | PRD 基準 MINI Home search の方向性 | MINI-only |
| Delivered Surface | Wallet tab | `002` | Wallet tab MINI Search の実際の実装 | `15.18.0` |
| Recent Search Sync | Local DB | `003` | Home/Chat/Wallet 間の sync ルール | MINI タイプのみ表示 |

#### Spec 001. MINI Home search の方向性

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | MINI Home search bar |
| ユーザーアクション / トリガー | ユーザーが MINI Home search bar で検索 |
| 基本動作 | Universal Search を使用するが、MINI Home 進入時は MINI data のみ表示する必要がある |
| ポリシー | entry collection 非表示、recent search も MINI タイプのみ表示、result sub-tab も非表示 |
| 例外 / エラー | なし |
| XLT / Message | なし |
| 備考 / History | PRD の `3-1 MINI search in MINI home` 項目 |

#### Spec 002. Wallet tab MINI Search の実際の実装

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | Wallet tab search |
| ユーザーアクション / トリガー | ユーザーが Wallet tab から search に進入 |
| 基本動作 | Universal Search UI を使用するが、result は `MINI` data のみ表示し、sub-tab は非表示 |
| ポリシー | search entry/back/close は Wallet page に復帰、entry collection 非表示、recent search は MINI タイプのみフィルタリング |
| 例外 / エラー | 検索語が長い場合は既存の search ルールをそのまま適用 |
| XLT / Message | なし |
| 備考 / History | `v15.18.0` Wallet integration でリリース |

#### Spec 003. Recent Search 同期ルール

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | Local DB / recent search |
| ユーザーアクション / トリガー | Home/Chat または Wallet/MINI search で履歴を削除したり auto save を変更 |
| 基本動作 | Home/Chat search はすべてのタイプの recent search を表示し、Wallet/MINI search は `MINI タイプ` のみ表示するが DB は共有 |
| ポリシー | `MINI タイプ` は最大 20 件保存、auto save ON/OFF も Home/Chat と Wallet 側で互いに同期 |
| 例外 / エラー | Wallet で delete all を行うと MINI タイプのみ削除され、Home/Chat の一般キーワード/friend/message 履歴は維持 |
| XLT / Message | なし |
| 備考 / History | local DB 基準のため cross-device sync はなし |

##### 状態表

| 区分 | Home/Chat search | Wallet/MINI search |
| --- | --- | --- |
| 表示タイプ | すべてのタイプの recent search | MINI タイプのみ |
| 最大件数 | 全体 20 件 | MINI 20 件 |
| 1件削除 | 削除後に他のタイプの履歴が再び補充される場合あり | MINI 履歴数のみ減少 |
| 全件削除 | 全 recent search を削除 | MINI タイプのみ削除 |
| データソース | local DB shared | same local DB shared |

### Feature 4. Roadmap / Constraint

#### 2.7 要点まとめ

| Spec No | 項目 | 要件要約 |
| --- | --- | --- |
| `R-001` | Phase1 | 現在の SLM 構造を維持したまま `order / icon-label / recent search / MINI-only surface` を先に実装 |
| `R-002` | Phase2 | `sorting`、`detailed MINI info`、`MINI server 新規 API`、`recommend logic` へ拡張 |
| `R-003` | Phase3 | recommend keyword / banner / discovery 強化による追加の探索誘導 |
| `R-004` | Spec Out | OA 情報の表示、rolling search keyword は phase 範囲外として整理 |
| `R-005` | Remaining Task | darkmode MINI icon の適用は別途残課題として管理 |

## 4. Descendant Index

| 分類 | タイトル | pageId | 役割 |
| --- | --- | --- | --- |
| Direct Spec | MINI PF - Universal search (Phase1) | `2462724657` | phase1 実際の仕様 |
| Direct Spec | MINI PF - Universal search Others | `2429051432` | その他/空の補助ページ |
| Direct Spec | MINI PF - Universal search TODO | `2499287357` | backlog / TODO |
| Direct Spec | Product Requirement Document (PRD) - MINI PF Universal Search | `2418518201` | 全体 PRD / roadmap |
| Support | Universal search data - After release Phase1 | `3117881090` | リリース後のデータ |
| Support | Universal search data before Phase1 | `2616871100` | リリース前のデータ |
| Support | MINI PF - Universal search TS (Phase1) | `2702915228` | TS ログ |
| Support | Search from MINI Home - Native hierarchy check | `2551735358` | MINI Home 適用検討 |
| Support | MINI PF Universal Search - Recommend service issue | `2314490723` | 推薦課題 |
| Support | (Archived)MINI PF Universal Search - Feature list | `2314492428` | 初期 feature list |

## 5. Completed Project Notes

| Source Project | File | 基準 |
| --- | --- | --- |
| Universal Search MINI API Migration | [universal-search-mini-api-migration.md](universal-search-mini-api-migration.md) | done `RELEASE` 文書 backfill |
