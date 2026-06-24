<!-- auto-translated: 2026-06-24 -->

---

title: "Universal Searchのロードマップと制約"
owner: Jean.sjkim
last_updated: 2026-06-17
name: "Universal search 2025"
status: "release"
category: "mini-universal-search"
wikiurl: "https://wiki.workers-hub.com/pages/viewpage.action?pageId=2418518201"

# Universal Searchのロードマップと制約

## 0. クイックリファレンス

| 項目 | 内容 |
| --- | --- |
| 親フォルダ | `mini-universal-search` |
| 主要ソース | `pageId=2418518201`, `pageId=2462724657` |
| キーワード | `phase1`, `phase2`, `phase3`, `SLM`, `new API`, `recommend logic`, `spec out`, `darkmode icon` |
| 目的 | なぜphase1はここまでだったのか、次の段階で何を解決しようとしているかを一目で確認 |

## 1. シナリオスコープ

| 項目 | 内容 |
| --- | --- |
| シナリオ / 機能 | Universal Searchの段階ごとのロードマップと構造的制約 |
| 目的 | phase1の範囲、phase2以降の拡張、spec out、残りのリスクの迅速な把握 |
| 関連機能 | phase roadmap / SLM制限 / new API / discovery |
| 関連パス / ページ | Universal Search全体 |
| 関連プラットフォーム / Surface | Home / Chat / MINI search |
| 優先順位 | `P1` |

## 2. ロードマップインデックス

| Phase | 項目 | 核心内容 |
| --- | --- | --- |
| Phase1 | MVP | order / icon-label / recent search / MINI-only surface |
| Phase2 | 構造拡張 | sorting / more MINI info / MINI server 新API / recommend logic |
| Phase3 | discovery拡張 | keyword/banner/recommend content強化 |
| Out of Scope | 除外項目 | OA info, rolling keyword |
| Remaining | 後続課題 | darkmode MINI iconなど |

## 3. 詳細ノート

### Phase1. なぜここまでだったのか

| 区分 | 内容 |
| --- | --- |
| 範囲 | search order, MINI App branding, MINI recent search, Wallet/MINI surface対応 |
| 理由 | MVPを迅速にリリースするために既存のMINI data structureとSLMをそのまま使用 |
| 長所 | 開発範囲を縮小しphase1のリリースを可能に |
| 限界 | sorting, detailed info, pure MINI-only result, richer recommendationは不可 |

### Phase2. 何が変わるのか

| 区分 | 内容 |
| --- | --- |
| 範囲 | sorting priority, detailed MINI info, MINI server 新API, recommend logic |
| 理由 | SLM構造ではname/thumbnail以外の拡張が難しく、custom sortも困難 |
| 期待効果 | keyword relevance, personalization, richer MINI info, better discovery |
| 核心前提 | SLMの代わりにMINI serverが直接MINI dataを提供する必要がある |

### Phase3. discovery拡張

| 区分 | 内容 |
| --- | --- |
| 範囲 | recommend keyword, banner, content highlight, further discovery装置 |
| 理由 | MINIの数と検索キーワードのプールが十分に蓄積されてこそrecommendationの品質を確保できる |
| 期待効果 | 新規ユーザーの探索性とMINIブランドの露出強化 |
| 備考 | recommend MINI, keyword, bannerの組み合わせを検討対象 |

### 制約とspec out

| 区分 | 内容 |
| --- | --- |
| Data構造の制約 | SLMはMINI情報を制限的にしか保存せず拡張性が低い |
| MINI情報の制約 | description/categoryがユーザー表示用にそのまま使用困難 |
| MINIの数の制約 | 推薦と探索強化を行うにはより大きなMINIプールが必要 |
| Spec out | OA informationの露出、rolling search keyword |
| Remaining task | darkmode MINI iconは別途後続作業として残る |

## 日本語訳

> 多国籍チームで参照しやすいように追加した日本語要約です。仕様判断では、上部の原文と最新の担当チーム確認を優先してください。

### 概要

Universal Search の phase roadmap と構造的制約をまとめた note です。phase1 の範囲、phase2 以降の拡張、spec out、残課題を確認できます。

### 確認ポイント

- Phase1 は既存 SLM structure を維持したまま order、icon/label、recent search、MINI-only surface を先に改善します。
- Phase2 では sorting、detailed MINI info、MINI server new API、recommend logic を拡張します。
- Phase3 は recommend keyword、banner、discovery による探索強化が検討対象です。
- OA information 表示と rolling search keyword は spec out です。
- darkmode MINI icon など残タスクは別途管理します。