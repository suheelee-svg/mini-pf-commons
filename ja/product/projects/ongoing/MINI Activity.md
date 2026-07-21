<!-- auto-translated: 2026-07-21 -->
---
name: MINI Activity  # renamed from MINI Noti Hub
status: DESIGN
target: 26.15.0 (TBD)
startDate: "2026-05-13"
endDate: ""
pic: 박보경
domain: PLATFORM
expectedImpact: ""
wikiUrl: "https://wiki.workers-hub.com/pages/viewpage.action?spaceKey=CommunicationCompany&title=Product+Brief%3A+MINI+Notification+Hub"
prdUrl: ""
jiraUrl: "https://jira.workers-hub.com/browse/LINEPLAN-82713"
milestones:
  devStart: ""
  devEnd: ""
  qaStart: ""
  qaEnd: ""
owner: bokyung-park
last_updated: 2026-07-15
---

## 関連ドキュメント

- **Main Docu (検討状況まとめ)**: https://wiki.workers-hub.com/pages/viewpage.action?pageId=4230290705
- PB Wiki: https://wiki.workers-hub.com/display/CommunicationCompany/Product+Brief%3A+MINI+Notification+Hub
- UX Review Wiki: https://wiki.workers-hub.com/display/CommunicationCompany/Notification+Hub+UX+Review
- AOA Message Template データ: https://wiki.workers-hub.com/display/CommunicationCompany/UX+Reference_AOA+Message+Template
- PM Internal Review Wiki: https://wiki.workers-hub.com/display/CommunicationCompany/PM+Internal+Review
- Field Research Wiki: https://wiki.workers-hub.com/display/CommunicationCompany/Field+Research
- UX Demo: https://p2a-notification-hub.website.line-apps.com/

---

## 1. 背景と目的

MINI Tab 内に通知ハブを追加し、予約・注文・メンバーシップの通知を一箇所で確認できるようにする。

**核心課題定義（6/11 内部 MTG 確定）:**
- AOA は問題なく動作中。Chat AOA とは別に、**ユーザーがサービス利用中の重要な状態変化を見逃さず確認できる UX が存在しない**
- DAU 25% に相当する AOA 受信ユーザー（471k）が Chat Tab のメッセージ過負荷（64件/日、5〜6 チャットルーム）によりリアルタイムのサービス状態を適時確認できない構造的な空白が存在
- スターバックスの事例：パートナーが名前を呼び、電光掲示板もあるにもかかわらず Dynamic Island/Floating Button を追加した理由 — 「不便だから」ではなく「ユーザーが気にしなくてよい状態を作るための機能」

## 2. 機能要件

### 2.1 Phase 構成（2026-06-26 UX/PM MTG 確定）

企画が揺れ続けた理由 — 互いに異なる 3 つの問題を 1 つの機能で解決しようとしていたため。3 つの問題に分離し、それぞれ異なるソリューションで対応。

| # | 問題 | ソリューション | Phase |
|---|---|---|---|
| ① | 予約リマインダーを見逃す（バッチ型） | MINI Tab バナー（D-day 常駐） | Phase 1 |
| ② | 待機・注文のリアルタイム状況をアプリ外で確認できない | Live Activity / Dynamic Island + MINI Tab バナー | Phase 2 |
| ③ | 過去の利用履歴を一箇所で見つけられない | 統合 History ページ | Phase 1（基本）→ Phase 2（高度化） |

| Phase | 内容 | 前提条件 |
|---|---|---|
| **Phase 1-A** | 予約リマインダーバナー（MINI Tab）— AOA パース基盤 | CP 開発不要、内部開発のみ |
| **Phase 1-B** | History ページ — AOA パース基盤、履歴一覧表示（リアルタイム状態バー未含） | CP 開発不要 |
| **Phase 2** | リアルタイム状態（Live Activity + MINI Tab バナー）+ History ページ高度化 | CP 開発 + Backend API + DPP メニュー — **Okamoto-san 確認必要** |

> **Phase 2 をすぐに進めない理由**: 効果不確実な状態で CP 開発・Backend・DPP の 3 箇所へ同時に工数投入するとサンクコストリスクが高い

### 2.2 UX Demo

Phase 1 検討候補 3 案をインタラクティブな試案として実装。別 repo（`bk-lp-deploy-`）で管理し、LandPress Deploy でデプロイ中。

| Option | 説明 |
|--------|------|
| Option A | MINI Tab Top Banner |
| Option B | Full-Tab Overlay Banner |
| Option C | Home Tab Recent Apps Badge |

各案の UX 観点および Dev. コスト/課題：[UX Review Wiki](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4144679995)

### 2.3 データ連携候補

| # | 区分 | 候補 | 備考 |
|---|---|---|---|
| 1 | **1st Party** | LINE Reservation（LINEで注文） | AOA 利用予定、連携メリット明確 |
| 1 | **1st Party** | LINE Beauty | 現在 AOA 未使用 — Reminder が新規通知チャネルになる構造 |
| 2 | **3rd Party** | AOA Top 30 中 PoC 選別（例：スシロー、貢茶） | Top 30 AOA トラフィックの約 20% カバー |

### 2.4 Field Research 計画（2026-07 JP 出張）

- **目的**: AOA 上位 30 件の MINI App の実際の通知メッセージ template 構造を直接受信・確認し、共通 template 設計を完成させる
- **カバレッジ**: Top 30 AOA 送信トラフィック基準で約 **90%** カバー
- KR で確認済み：2 件（貢茶、スターバックス）— 約 12%
- KR で一部確認済み：3 件（スシロー、コメダ、Housqueest）— 約 26%
- **JP 現地訪問必須：17 件以上 — 約 62%**

**Team 分類（赤坂オフィス基準、3 名 × 4 チーム）**

| チーム | サービス |
|---|---|
| Team 1 — スシローチーム | スシロー（現場キオスク）、コメダ珈琲、ChargeSPOT |
| Team 2 — matoca チーム | matoca、JINS、マルイノアニメ |
| Team 3 — スタバチーム | スタバ、吉野家、Qol 薬局 |
| Team 4 — PAL CLOSET チーム | PAL CLOSET、Agu 美容室、アルペン |

#### Phase 2 説得根拠確保 — 注目ポイント（2026-06-26 追加）

**核心目的**: 「ミニアプリごとに入ればすでに見られるのに、ドラマチックな改善なのか？」というチャレンジを現場実測で反証または認める。ここで出た結果が Phase 2 進行可否の判断基準。

**① Phase 2 説得根拠 — アプリごとに情報が異なることを実測で証明**

| 確認項目 | 理由 |
|---|---|
| 各ミニアプリでリアルタイム情報をどの程度表示しているか（待機人数 / 予想時間 / 進行状態 — 3 つのうち何を表示し何を表示しないか） | 「アプリごとに異なる」という PF 規格化論理の実測根拠 |
| スターバックス JP ミニアプリにリアルタイム注文状況があるか | 「なさそうだ」という推測を現場確認 |
| ユーザーが実際にアプリを開いて確認するのか、そのまま現場で待機するのか | 不便さの程度 — Phase 2 優先順位判断に直結 |

**② Phase 1 AOA パース品質確認**

| 確認項目 | 理由 |
|---|---|
| 予約関連 AOA メッセージに D-day 計算に必要な日付情報が含まれているか | 予約バナーのパース可否 |
| 同一予約に対して AOA が何回送信されるか（完了 + リマインダーなど） | History ページでの重複処理方式決定 |
| キャンセル / 変更時に AOA メッセージが来るか、来ないか | History 状態整合性 — キャンセルされたのに予約バナーが表示し続けるケースを防止 |

**③ Phase 2 CP オンボーディング可能性の打診**

| 確認項目 | 理由 |
|---|---|
| スシロー / スタバなどが自社アプリでリアルタイムデータをすでに持っているか | あれば Backend 準備済み — CP 連携工数が下がる |
| リアルタイム情報がないミニアプリはなぜないのか（技術的限界？意図的な非提供？） | Phase 2 CP 説得戦略の判断 |

## 6. KPI / 成果測定

- 主要指標：MINI Tab DAU、MINI App Session（AOA 経由 vs Reminder 経由比較）
- Phase 1 リリース後のユーザー反応検証 → Phase 2 投資可否決定

## 7. スケジュール

- devStart / devEnd / qaStart / qaEnd：未確定（Phase 構成確定後 Dev. Feasibility 検討予定）
- Okamoto-san Phase 2 進入基準確認：TBD

---

## 進行ログ

- **5/12（火）** UX 側と MTG 完了 — 全体内容確認および UX 検討案 1 次 sync（[Slack](https://group-workers-hub.slack.com/archives/C08DKSGGEES/p1777275816763039?thread_ts=1774934117.853159&cid=C08DKSGGEES)）
  - 既存 AOA 通知メッセージは維持予定
  - データ統合優先順位：1 位 AOA → 以降 OA など検討
- **5/20** AOA 送信数基準 Top 30 件の MINI App 確認完了。UX 案のうち Phase 1 適用可能な 3 案（Option A/B/C）LandPress デプロイ完了
- **5/21** 2-depth Noti Hub List ページのバイブコーディング実装完了 → [UX Demo](https://p2a-notification-hub.website.line-apps.com/)
- **5/28（水）** Shin-san の関心確認 — Okamoto-san より **6/2 までに AOA UX 要約スライド 1 枚**のリクエスト（[Slack](https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1779932200764469)）。UX チーム（ヨンウク님）が更新された UX 案を完成、14:30 MTG 完了（[MTG Log Wiki](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4144679995)）
- **5/29（木）** Okamoto-san へ 1 次資料まとめ wiki 共有完了（[Slack](https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1780038284089759?thread_ts=1779932200.764469&cid=C08G6L1FFUJ)）
- **6/4** UX/PM MTG — 方向性の再検討必要と決定（[議事録 Wiki](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4258063183)）
  - 主要結論：Hub 位置の定義、状態 vs 履歴構造の再検討、3depth 不要（Option A 2depth 確定）
- **6/11** 内部 MTG — 製品方向転換確定（MINI Notification Hub → MINI Reminder 仮称）
  - Before/After：通知まとめ Hub → ① Reminder（揮発性）+ ② History ページ（履歴）
- **6/16（火）** UX チーム（スラ님）と変更された方向性の共有および Option 議論 MTG（[Slack](https://group-workers-hub.slack.com/archives/C08DKSGGEES/p1781604299324229?thread_ts=1781255097.717169&cid=C08DKSGGEES)）
  - Option 1（AOA 基盤）/ Option 2（新規プラットフォーム API）2 つの方向を整理
- **6/19** 6/24 UX MTG 準備完了。Top 30 サービス送信状況表の整理、AOA メッセージフロー図の作成完了
- **6/24** 問題定義の再整理進行中。経民님が開発チーム（Nakano-san）+ CBD（Nakamura-san）に 1 案/2 案の検討を依頼
- **6/25** 方向性更新。UX 最終方向：Dynamic Island / ロック画面など OS レベルの UX 中心。Dev. 構造：2 案（新規 API）方向で検討進行
- **6/26** UX/PM MTG — Phase 構成確定（3 問題 × 3 ソリューション分離）。リアルタイム機能は Phase 2 に分離（[議事録 Wiki](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4144679995)）
- **7/7〜10（JP 出張中）** Field Research 実施 — 収集内容整理後 Phase 1 対象サービスおよび UX フロー再検討予定
  - プロジェクト名 **MINI Noti Hub → MINI Activity** に変更
  - 連携データを段階別に分離：**Phase 1**（AOA パース基盤、予約リマインダー・History）/ **Phase 2**（リアルタイム状態、Live Activity + MINI Tab バナー）— Workshop で経民님の共有基準で最終確定
  - Field Research 結果整理完了後 Phase 1 対象サービス範囲および UX フロー詳細再検討予定
- **7/14** Family Service（LINE Beauty / LINE 注文）Phase 1 包含可否 — Nakamura-san（CBD）に Wiki 基準で SaaS 側確認依頼完了 → SaaS 側回答待ち
- **7/20** Phase 1 詳細内容整理完了 — AOA 共通 template 必須フィールド値、連携 Scope、バナー表示ロジック、History ページ考慮事項を含む。Wiki に記載完了（[MINI Activity_Phase 1](https://wiki.workers-hub.com/display/CommunicationCompany/MINI+Activity_Phase+1)）
  - UX チーム（スラ님）に Phase 1 議論依頼 Slack 共有完了
  - **7/22（水）16 時 UX MTG 予定** — MINI Tab Reminder バナーおよび History Page 必須フィールド値議論後 Dev. Feasibility レビュー並列進行予定

## 関連 Slack 議論

- UX 1 次 sync：https://group-workers-hub.slack.com/archives/C08DKSGGEES/p1777275816763039?thread_ts=1774934117.853159&cid=C08DKSGGEES
- Shin-san 関心確認：https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1779932200764469
- Okamoto-san 共有：https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1780038284089759?thread_ts=1779932200.764469&cid=C08G6L1FFUJ
- 6/16 UX MTG：https://group-workers-hub.slack.com/archives/C08DKSGGEES/p1781604299324229?thread_ts=1781255097.717169&cid=C08DKSGGEES
