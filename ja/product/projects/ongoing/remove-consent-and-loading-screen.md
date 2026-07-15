<!-- auto-translated: 2026-07-15 -->
---
name: Remove Consent and Loading Screen for Verified MINI Apps
status: IN PROGRESS
target: "TBD"
startDate: "2026-07-10"
endDate: ""
pic: 박보경
domain: PLATFORM
expectedImpact: "セッション（起動）数の増加 — 同意/ロード画面による離脱の減少（Okamoto-san：Tab・広告流入の阻害要素の除去により指標改善を期待）"
wikiUrl: "https://wiki.workers-hub.com/pages/viewpage.action?pageId=4321420687"
prdUrl: "https://wiki.workers-hub.com/pages/viewpage.action?pageId=4321420687"
jiraUrl: ""
milestones:
  devStart: ""
  devEnd: ""
  qaStart: ""
  qaEnd: ""
owner: bokyung-park
last_updated: 2026-07-15
---

## 関連ドキュメント

- PRD Wiki：https://wiki.workers-hub.com/pages/viewpage.action?pageId=4321420687
- Spec Wiki：https://wiki.workers-hub.com/pages/viewpage.action?pageId=4343112030
- Slack スレッド：https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1782435863415139

---

## 1. 背景と目的

認証済み MINI アプリ起動時に包括同意画面とロード画面が毎回表示されることでユーザー離脱とセッション数の低下が発生。MINI PF の核心 KPI がセッション数（Tab + 全体）である以上、起動フローの摩擦要素の除去が直接的な指標改善につながる。

- PIA 承認済み：認証 MINI に限り UID 取得までは個人情報処理方針の包括同意で十分という解釈（JP のみ）
- 流入経路に関わらず廃止を適用（talk 内リンク、Tab など同様）
- 開発規模：1 sprint 予定（onoue-san 確認）

## 2. 機能要件

認証 MINI アプリ（JP）対象に包括同意画面とロード画面を廃止。

## 6. KPI / 成果測定

- 認証 MINI アプリのセッション数増加（CBD 分析値基準 83% 流入率に関するデータあり — muroi-san にセッション予測値の追加を依頼中）
- Tab および広告流入時のコンバージョン率改善

## 7. スケジュール

- リリースバージョン：TBD（担当者配置後に確定）

---

## 進行ログ

- **7/2** Okamoto-san Go 決定 — 優先順位を高く設定するよう依頼
- **7/10** 보경님の担当配置確定

## 関連 Slack 議論

- https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1782435863415139
