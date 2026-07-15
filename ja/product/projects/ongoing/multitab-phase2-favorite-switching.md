<!-- auto-translated: 2026-07-15 -->
---
name: Multi-tab Phase2 - Favorite-based switching
status: PLAN
target: "TBD"
startDate: "2026-04-06"
endDate: "TBD"
pic: 김용민
domain: UX
expectedImpact: "MINIアプリセッション数の増加"
wikiUrl: "https://wiki.workers-hub.com/pages/viewpage.action?pageId=3973900936"
owner: yongmin-kim
last_updated: 2026-07-15
---

## 目的
See more中心の構造に移行した現在のナビゲーションの中で、Favorite追加後の再進入につながらない構造的な断絶を補完し、Multi-tabをRecently Used / Favorite / Discoverをつなぐswitching hubとして整理し直すことで、ユーザーのアプリ切り替え体験とMINIアプリセッション数を合わせて改善する

## Expected Impact
| KPI | Baseline | Target |
|-----|----------|--------|
| ユーザーMINIアプリセッション数 | — | 増加 |
| Multi-tab entry → MINI transition rate | — | 改善 |
| Favorite基点のMINI進入率 | 約18%（675K UU中125K利用） | 増加 |
| Favorite add後7/14日再訪問率 | — | 改善 |

## 現況
_最終確認: 2026-05-11_

- **ステータス**: DESIGN — UXレビュー案完成、チーム内共有後来週月曜スクラムで共有予定
- 2026-04-06: Wiki初稿作成、データ分析および背景整理完了
- 2026-04-30: チーム内（경민/소정/보경）レビュー依頼 → 同意。UXUI（이현지/주윤정）レビュー依頼
- 2026-05-??: UXレビュー案Wiki共有（[リンク](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4022255272)）、5時半ミーティングでUX共有予定
- **次のステップ**: 来週月曜スクラム共有 → 開発レビュースケジュール算定

## 背景データ
- Favorite保有UU: **675,646**（26.03.29基準）
- MINI Tab Favoriteエリア未利用比率: **約80%**（ただし、観測期間内に再訪問なしのケース含む — 絶対値として断定禁止）
- Favorite追加後Favoriteエリア初回利用まで: **中央値0.189日**、平均1.53日
- Multi-tab Phase 1.5以降Discover CTR: 2.6%（既存WalletタブカテゴリSee more 0.2%比較で高い）

## ソリューション方向
| エリア | 方向 |
|------|------|
| Recently Used / Discover | 既存recentロジック維持、Action sheet削除済みカードUIのみ改善 |
| Favorite | Multi-tab内に別途Favoritesエリア提供 → MINI遷移誘導。Shortcut直接提供（現在Favoriteの大多数が1〜2個利用） |
| Favorite add | EntryはSee more / Action Sheet維持。Favorite Nudge連携検討（TBD） |

## Open Issues
- [ ] Favorite list See Moreクリック時のランディング: MINI Tabへ移動 vs マルチタブ内モーダル（소정님意見: モーダル選好 — MINI Tab → マルチタブ復帰の進入点がない問題）
- [ ] My MINI 2depthと役割重複時に別途Favorite Landing pageが必要か否か
- [ ] recentとfavoriteの重複表示ポリシー
- [ ] Favorite addの進入点をSee more単一で維持するか → Favorite Nudgeに含める検討
- [ ] リリースターゲットバージョン確定（既存26.7.0 → スコープ拡大により日程再算定が必要）

## 内部議論メモ
- 경민（U08Q934LEEM）: UIのみの変更ではKPI説得力が弱い。Favoriteを含めてこそ意味がある → 同意
- UX MUSTアイテムとして登録 — KPI直結でなくてもUX基準で進行可能
- Favorite 80%未利用数値: 観測期間内に再訪問なしのケース含む → 「MINI Tabルート活用不足」のシグナルとしてのみ解釈

## FY25ヒストリー（Irene引き継ぎ）
> 出典: https://wiki.workers-hub.com/pages/viewpage.action?pageId=3622762167

| Phase | バージョン | 主な内容 |
|-------|------|-----------|
| Phase1 | v15.12.0 | 最近使用したMINIアプリ履歴最大50件、WebViewインスタンス10個、Action Sheet統合 |
| Phase1結果 | — | 日間20万人進入（LIFF DAU 3.4%）。90% currentタブ復帰。ユーザーは「整理・削除」中心の防御的利用。アクションメニュー使用率大幅低下 |
| v15.18.0 | — | Favoriteマシン能追加、使用量の少ないアクションボタンを「もっと見る」に折りたたみ |
| v26.0.0 | — | マルチタブFavoriteツールチップ（CBD要請、Maru san対応） |
| Phase1.5 | v15.20.0~21.0 | インタラクション改善、Androidアイコン番号表示、Discoveryボタン追加 → Recommend 2nd depth UU +50.9%、PV +27.6% |
| Phase1.5結果 | — | Discovery CTR 2.6%（WalletタブカテゴリSee more 0.2%比較で高い）。ただし個人化推薦の必要性を示唆 |

### 商標関連
- アプリ内名称: **Multi-tab → All tabs**変更（商標リスク対応）
- IP検討はMitsuya san（Okamoto san）に依頼（LY社員のみAnaqua接続可能）

## 参考リンク
- 📄 企画Wiki: https://wiki.workers-hub.com/pages/viewpage.action?pageId=3973900936
- 📄 UXレビュー案Wiki: https://wiki.workers-hub.com/pages/viewpage.action?pageId=4022255272
- 🎫 Plan Ticket: LINEPLAN-82781
- 📊 OASIS Favorite: https://oasis.linecorp.com/notebooks/69a5d023f2519029578eb825
- 📊 OASIS Multi-tab: https://oasis.linecorp.com/notebooks/686c93cfe3b919170b9191a0
- 📄 Favorite分析Wiki: https://wiki.workers-hub.com/display/CommunicationCompany/202604+MINI+-+Analysis+of+Favorite+Feature+Usage+on+MINI+Tab
