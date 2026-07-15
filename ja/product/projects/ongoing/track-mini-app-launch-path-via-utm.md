<!-- auto-translated: 2026-07-15 -->
---
name: "UTMパラメータでミニアプリ起動経路を追跡"
status: IN PROGRESS
target: "TBD"
startDate: ""
endDate: ""
pic: 박보경
domain: PLATFORM
expectedImpact: ""
wikiUrl: "https://wiki.workers-hub.com/pages/viewpage.action?pageId=4310268051"
planEndDate: ""
devEndDate: ""
qaEndDate: ""
milestones:
  devStart: ""
  devEnd: ""
  qaStart: ""
  qaEnd: ""
owner: bokyung-park
last_updated: 2026-07-15
---

## 目的

Universal Search、ホームタブ、ミニブラウザなどでミニアプリが新規起動される場合に UTM ログが残らず、起動元不明のケースが多数発生。ミニアプリの流入経路分析が不可能なため、KPI 測定およびサービス改善の意思決定に支障をきたしている。

## 背景

- Universal Search、ホームタブ、ミニブラウザなど未記入の経路からミニアプリが新規起動される際に UTM パラメータのログが残らない
- 起動元不明のケースが多数発生 → ミニアプリの流入経路分析が不可能
- KPI 測定およびサービス改善の意思決定に支障

## 参考 Wiki

- [MINI PF_（26/06）Adding UTM Parameter](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4310268051) — この課題の Wiki。HOME Tab / Universal Search UTM 実装依頼の内容をまとめている
- [ミニアプリ起動経路についての現状整理](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4025872209) — CBD 作成。進入経路別 UTM 取得状況および方針のまとめ

## 進入経路別 UTM 状況

集計基準テーブル：`liff_pro.liff_event_log_minimum_columns`（KPI/Session 算出公式テーブル）

| # | 進入経路 | UTM 取得 | 備考 |
|---|-----------|----------|------|
| 1 | MINI Tab | ✅ | `liff.utm_medium=wallet` / `liff.utm_medium=minitab` |
| 2 | OA | ✅ | `request.access_source` で取得可能 |
| 3 | HOME Tab | ✖️ | UTM 未付与 — **MINI PF から担当 PM に実装依頼が必要** |
| 4 | Search（Universal Search） | ✖️ | UTM 未付与 — **MINI PF から担当 PM に実装依頼が必要** |
| 5 | LINE Touch | ▲ | `liff.utm_XXX` 方式で 6 月開発中（CBD 要望） |
| 6 | QR Code | ✖️ | システム構造上の自動付与が困難。URL 発行時にクライアント側で手動付与で対応（CBD から担当に周知予定） |
| 7 | Ads | ✖️ | landing_url へのパラメータ手動付与以外の方法なし。難易度高（CBD 要望） |
| 8 | Share Target Picker | ✖️ | LIFF パラメータの自動付与で対応できる可能性あり（CBD 要望） |

## Solution

**MINI PF 担当の対応**：HOME Tab・Search 進入経路でのミニアプリ新規起動時に UTM パラメータを残せるよう、各担当 PM・Dev に実装依頼。

- **HOME Tab**：担当 PM 確認後に実装依頼
- **Search（Universal Search）**：担当 PM 確認後に実装依頼（関連改善プロジェクトに組み込む予定）

> QR Code・Ads・Share Target Picker は CBD 側から各担当に周知予定のため、MINI PF の直接対応は不要。

## 進行状況

### Universal Search
- **소정님の対応完了**（2026-06-16 Slack 確認）

### HOME Tab
- UTM パラメータ Spec Wiki の整理完了 → LIFF ルールのクロスチェック依頼中
- **Home Tab PM（mika.sasaki san）への実装依頼完了**（2026-06-16）
- 対象モジュール 2 つ：`recently-used`、`services` → `liff.utm_content` で区別
- **Slack（LIFF クロスチェック依頼）**：https://group-workers-hub.slack.com/archives/C08EQC9QZRD/p1781584884283249?thread_ts=1781583667.040679&cid=C08EQC9QZRD
- **Slack（Home Tab PM への実装依頼）**：https://group-workers-hub.slack.com/archives/C05UWBKEX0A/p1781595022665409?thread_ts=1781594126.824229&cid=C05UWBKEX0A

#### 実装方式の検討状況（2026-06-18 更新）

**MINI PF Dev. 1 次検討結果 → HomeTab PM に共有済み（2026-06-18）**
- **結論：HomeTab Client 方式が唯一の正確な方式**
- 根拠：UTM の目的は「実際にどの UI から起動したか」を記録すること → 起動時点に付与する HomeTab Client 方式のみがデータ精度を保証
- SLM 方式は URL 保存時点に `medium=home` が固定され、実際の起動経路に関わらず記録されてしまう → データの歪みが発生
- Slack（MINI PF Dev. 検討結果共有）：https://group-workers-hub.slack.com/archives/C05UWBKEX0A/p1781757970790109?thread_ts=1781594126.824229&cid=C05UWBKEX0A

**Family Service のトラッキング可否**
- HomeTab PM：LIFF 以外のアプリおよび外部 Web URL も含まれており、一括適用が難しいとの回答
- → **Family Service は今回のスコープ外と判断**

**現在の状態：HomeTab 内部検討結果を待機中**
- HomeTab PM が New Home チームとも協議が必要 → 6 月内の確定は難しい可能性あり
- 定期的にフォローアップ予定

**実装方式の比較（結論）**

| 方式 | 評価 | 理由 |
|------|------|------|
| ① HomeTab Client で起動時にパラメータを付与 | ✅ 採用 | 実際の起動経路ベース → データが正確。既存 3 万件もコード修正だけで自動適用 |
| ② SLM 登録時にサーバーで URL に含める | ❌ 不採用 | 起動経路に関わらず `medium=home` が固定記録 → データの歪み。Entry の区別不可 |

#### HOME Tab データ構造の参考

- Recently Used / Services ともに**端末 Local DB ベース** — MINI PF サーバーの介入なし
- Home Tab Client が Local DB を直接読み取って表示（サーバーはユーザー履歴を知らない）
- MINI Tab MY MINI（`GET /internal/mini/app-suggestions`）とは構造が完全に異なる
- 実装主体：Home Tab Client Dev（MINI PF サーバー作業は不要）
- 参考：[hometab-api-구조.md](../../../mini-pm-docs/팀공통/참고자료/가이드/hometab-api-구조.md) / [Services Section Wiki](https://wiki.workers-hub.com/pages/viewpage.action?pageId=2262540508)
