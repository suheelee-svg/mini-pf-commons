<!-- auto-translated: 2026-07-15 -->
---
owner: kyungmin-chune
last_updated: 2026-07-15
---

# My MINI Improvement

## 機能概要
My MINI 改善プロジェクトは MINI Tab チームがリードしており、MINI PF サーバー API の変更作業を含んでいます。主な目標は UX 改善による再訪問率の向上です。

## 主要ポリシーと制約
### Phase 1 — OA LIFF Dedup 除去 + ラベル提供 (26.11.0)
- **API 変更**: `GET /internal/mini/app-suggestions` API に OA LIFF 重複除去ロジックを制御するフラグを追加。
- **ラベル表示**: OA LIFF (クーポン/ショップカード/メンバーシップ)に対して多言語ラベルをレスポンスに含む `sourceDisplayName` フィールドを追加。

### Phase 2 — Favorites 改善 (26.14.0)
- **Favorites ON/OFF 機能実装**: 法務レビューが必要で、1.5 ヶ月の工数予算。
- **Favorites API 変更**: Favorites 数の制限を無制限にするための検討。

## 進行状態
- **現段階**: 開発進行中 (DEV)
- **次のマイルストーン**: QA 開始スケジュール 2026 年 6 月 29 日

## エッジケース
- `DISABLE_MULTI_TAB=true` のアプリは Redirection 除外対象
- キャッシュベースのアプリ再起動時に MY MINI の履歴順位が更新されない (次バージョンで改善予定)

## 主要スケジュール
- **開発開始**: 2026-06-15
- **QA 開始**: 2026-06-29
- **リリース目標**: 2026-07-13 (バージョン 26.11.0)

## 参考資料
- [プロジェクト Wiki](https://wiki.workers-hub.com/x/8M-N5w)
- [Jira チケット](https://jira.workers-hub.com/browse/LIFF-1423)

## R&R 現状
- **MINI Tab PM (유지현)**: 全体企画リードおよび MINI PF Dev との連携。
- **MINI PF PM (천경민)**: MINI PF 製品仕様の把握とサポート。
