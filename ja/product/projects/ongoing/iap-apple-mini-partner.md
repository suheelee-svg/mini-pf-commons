<!-- auto-translated: 2026-07-15 -->
---
name: IAP Apple Mini Partner
status: DEV
target: "26.14.0"
startDate: "2026-06-01"
endDate: "2026-08-28"
pic: 김용민
domain: IAP
expectedImpact: "CP手数料負担 35%→20% (Apple 15%+LY 5%)、FY26 GMV目標12億円"
wikiUrl: "https://wiki.workers-hub.com/display/CommunicationCompany/Kickoff%3A+IAP+for+Apple+MINI+partner+Program"
milestones:
  devStart: "2026-05-04"
  devEnd: "2026-08-05"
  qaStart: "2026-08-06"
  qaEnd: "2026-08-28"
owner: yongmin-kim
last_updated: 2026-07-15
---

## 目的
Apple Mini App Partner Program資格条件対応およびアプリ内購入手数料削減

## Expected Impact
- IAP手数料 30% → **15%** (開発者収益85%)
- 既存IAP売上 (26.01基準 **70M JPY**) 対比15%追加確保
- 新規IAP導入サービス増加 (予定: 18アプリ)

## 現状
_最終確認: 2026-07-03_

- **スコープ**: ACAのみ (Refund除外、MINI事業側合意完了)
  - RefundはACA日程確定後に並行検討予定 (別途リリースではなくACAとタイミングを合わせる方向)
- **ターゲットバージョン**: **26.14.0確定** (2026-06-01 IAP定期ミーティング — ACA+DAR統合リリース決定)
- **リリース方向転換** (2026-05-12 Okamoto同意完了):
  - 既存: ACA先行出荷 (手数料割引なしで審査先行 + CPオープン)
  - **変更: DAR同タイミング/以後ACA出荷** — Apple Q&A依存性 + GAIA migrationにより日程確定困難 → DAR日程に合わせて一緒に準備
- **日程**: 開発完了5月末 → Integration Test/QA日程未定 (ACAターゲットバージョン確定後決定予定)
- **GAIA**: **26.12.0完了確定** (혜연님確認、2026-05-18)
- **🆕 2026-06-18 IAP会議 — Apple Q&A 1次終結 (その後6/19 Apple回答によりQ9訂正):**
  - **Q7 Display Name**: Item ID自体はApple審査に影響なし。**Option B (Dynamic Display Name) 方向確定** — ユーザー誤認防止により審査リスク最小化。別途TFビルド実装は保留
  - **Q8 Refund URL**: 現行方式維持確定。Refund link追加時はむしろリジェクト可能性あり。Send Consumption Information APIで詳細情報送信する方式が適切 → hayaishiがAppleに返信予定
  - **Q9 partnerId/partnerName**: 6/18時点ではMINIアプリ単位(cpId/cpName)方向で進行仮定 → **6/19 Apple回答受信後CP社単位(provider、例: Playco)方向に訂正確定** ([Apple回信スレッド](https://group-all-workers-hub.slack.com/archives/C07S5RLGXLL/p1781770456472269))。Apple ガイドライン [Creating SKUs for the Mini App Partner Program](https://developer.apple.com/documentation/advancedcommerceapi/creating-skus-for-the-mini-app-partner-program) 基準
  - **Q10 customerConsented**: 既存LINE IAP ToS 7.6条同意ベース `true` 送信維持確定。URL refund flow廃棄により別途同意UI不要

## 🚨 現在のリスク

### 🔴 HIGH — 即時アクション必要

| # | リスク | 影響範囲 | 必要なアクション |
|---|--------|----------|----------|
| R7 | **[入力フロー確定完了 — 実装スコープ確定必要]** Partner Name/ID = Provider Name/ID確定 (7/2)。Reserve API (`aca.partnerId` / `aca.partnerName` / `aca.displayProductName`) でMINI IAP → Billing動的伝達確定 (7/3 현웅님 API仕様共有)。Callback pgId `40A0B`(ACA)/`40A0C`(Sandbox)確定。**残り: Billing実装工数・ターゲットバージョン影響確定** | Billing Server追加実装範囲・ターゲットバージョン影響 | 경수님と実装スコープ・工数協議 |

### ✅ 解決済み

| # | リスク | 結果 |
|---|--------|------|
| ~~R1~~ | ~~Apple fixed DisplayName回答未受信~~ | ✅ 解消 — Q7 Option B (Dynamic Display Name) 方向確定 |
| ~~R2~~ | ~~ACAターゲットバージョン未確定~~ | ✅ 26.14.0確定 (2026-06-01) |
| ~~R3~~ | ~~ACA partnerId/partnerName — Apple Q&A回答待ち~~ | ✅ 解消 — 6/19 Apple回答でCP社単位(provider、例: Playco)方向確定 |
| ~~R1-NEW~~ | ~~Display Name構成方式確定中~~ | ✅ 解消 (7/2) |

## PIA / Legal検討状況

### ✅ 完了項目
| 項目 | 結果 |
|------|------|
| LY PIA (self PIA) | 完了 — 追加対応不要 |
| 現行約款カバー有無 | LINE IAP利用規約範囲内カバー可能 (約款改定不要) |
| 第三者提供申請 | 申請不要 (確認・記録義務なしで確認) |
| `customerConsented`処理方針 | 既存IAP利用規約同意ユーザー = `true`処理。法務(pak.kwiryong)確認完了 (2026-05-11) |
| 同意撤回UI義務有無 | 日本法上設置義務なし。法務(pak.kwiryong)確認完了 (2026-05-11) |

### 🆕 追加PIA検討必要項目 (2026-07-03識別)

| # | 項目 | 検討ポイント | 優先順位 |
|---|------|-----------|---------|
| 1 | **Provider Name/ID → Apple送付** | SKUに含めてApple USへ送信。個人名含有可能性(~6-9%)、海外移転適法性 | 🔴 HIGH |
| 2 | **ACA Callback Payload受信・保存** | Apple → Billing受信。pgId=`40A0B`でACA区分。保存期間・利用目的範囲確認必要 | 🔴 HIGH |
| 3 | **reserve phase動的伝達構造** | MINI IAP Server → Billing間provider_name/id伝達経路新設 | 🔴 HIGH |

## 未決項目

### 🔴 処理必要
- [x] **ACA QA日程再構築** — qaEnd 2026-08-28逆算基準: qaStart 2026-08-06 / qaEnd 2026-08-28 (ACA+DAR統合QA)
- [x] **[MAPP] SKU & Display Name構成最終確定** — (1) Partner Name/ID = Provider Name/ID使用確定 (7/2)
- [ ] **Consumption API呼び出し時点確認** — Refund flowでAPI呼び出し時点内部確認 (Billingチーム)

### ⏳ 外部回答待ち
- [ ] **Apple QA MINI 準備方針 — Kudo-san ↔ Hayaishi-san 再確認待ち** (pj-line-iap-platform、7/7~7/10)
  - **Kudo-san認識誤り認定 (7/10)**: Apple Reviewプロセス2つ(①MAPP適用確認 ②LINE 26.1.4通常Apple Review)に対する理解が不十分だったことを認定。Hayaishi-sanと再確認後DEMO MINI必要性整理予定 → **来週中に結果共有予定**
  - **DAR Apple QA方式未決**: ①LINE アプリ年齢認証に含める vs ②MINI App別途審査 — Kudo-san↔Hayaishi-san再確認後整理予定

## 参考リンク
- 📄 Wiki (Kickoff): https://wiki.workers-hub.com/display/CommunicationCompany/Kickoff%3A+IAP+for+Apple+MINI+partner+Program
- 📄 Wiki (Project Status): https://wiki.workers-hub.com/display/CommunicationCompany/%5BProject+Status%5D+2026+LINE+MINI+Service+PM
- 🎫 Plan Ticket: https://jira.workers-hub.com/browse/LINEPLAN-82557
