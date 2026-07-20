<!-- auto-translated: 2026-07-15, updated: 2026-07-20 -->
---
title: "Android IAP PENDING Status Handling"
owner: yongmin-kim
last_updated: 2026-07-20
name: Android IAP PENDING Status Handling
status: IN PROGRESS
domain: IAP
target: "26.13.0"
startDate: "2026-06-29"
endDate: "2026-08-13"
pic: 김용민
expectedImpact: "コンビニ決済利用ユーザーへの誤った決済失敗ポップアップ表示の解消、CP側の不要なエラー対応の削除"
wikiUrl: "https://jira.workers-hub.com/browse/LINEPLAN-83295"
milestones:
  devStart: "2026-07-13"
  devEnd: "2026-07-24"
  qaStart: "2026-07-30"
  qaEnd: "2026-08-13"
---

## 目的

Android IAP moduleがGoogle PlayのコンビニPENDING状態をINTERNAL_ERRORとして誤マッピングするバグを修正。CP（ゲームなど）に正しいPENDING状態を伝達し、ユーザーの混乱を防止する。

## 背景 / 問題の原因

- **コンビニ決済フロー**: アプリ内で決済選択 → QRコード発行 → ユーザーがQR画面を閉じる → コンビニで現金支払い（遅延完了）
- **現在のAndroid問題**:
  - `LineBillingResponseStatus.PENDING` → `IapPlatformBillingError.INTERNAL_ERROR` ❌ （誤ったマッピング）
  - LIFF bridge → `IAP_MODULE_ERROR` としてCPに伝達
  - CP（Playco）は決済失敗と認識 → ユーザーに失敗ポップアップを表示
- **iOSは正常**: `AppStoreError.pending` → `IAPPlatformPurchaseError.deferredState` → `PENDING` ✅
- **Jira**: [LINEPLAN-83295](https://jira.workers-hub.com/browse/LINEPLAN-83295)
- **問題発見スレッド**: [pj-line-iap-platform](https://group-all-workers-hub.slack.com/archives/C07S5RLGXLL/p1782741659233989?thread_ts=1782106375.779479)

## 現状

_最終確認: 2026-06-29_

- **問題確認**: Android IAP moduleのマッピングバグ確認完了
- **開発スケジュール**: 未確定（Kyle/Khánh のスケジュール確認が必要）
- **CPワークアラウンド**: 未伝達（Playcoへのガイドが必要）

## 対応作業

### ① Android IAP Module （Owner: Kyle/Khánh）
- `LineBillingResponseStatus.PENDING` → `IAPPlatformPurchaseError.deferredState` へのマッピングを修正
- iOS処理方式と同様に合わせる

### ② LIFF Android Bridge （Owner: takuya.ogawa）
- IAP module修正完了後、連携を確認
- `deferredState` → LIFFに `PENDING` エラーコードで正常伝達の検証
- ①のリリースタイミングに合わせてデプロイを調整

### ③ CP（Playco）ガイド
**ワークアラウンド（開発修正前）**:
- コンビニ決済QRが閉じられた際に「決済失敗」ポップアップを非表示にする
- Webhookで決済完了を検知 → LINE OAメッセージでユーザーに完了通知

**修正後**:
- `IAP_MODULE_ERROR` のうち `PENDING` ケースを別途ハンドリング
- 「コンビニでお支払い完了後、アイテムが付与されます」UIへ切り替え

### ④ 追加作業
- [ ] コンビニ決済利用の他CP影響確認（事業部門と協力）
- [ ] LIFF SDK文書更新 — PENDING状態の定義とCPハンドリングガイド（LIFFチーム/DevRel担当）
- [ ] QAテスト設計 — 実際のコンビニ収納環境の再現が難しいためCP beta環境の活用を検討
- [ ] Jira subtaskまたはlinked issueの連携（①②開発作業の別チケット化）

## PMアクションポイント

- [ ] Kyle/Khánh に①の開発スケジュール確認
- [ ] takuya.ogewaに②のリリース調整を協議
- [ ] Playcoにワークアラウンドガイドを伝達
- [ ] 事業部門に他CPのコンビニ決済利用有無の確認を依頼
- [ ] 開発スケジュール確定後にQAスケジュールを策定

## 依存関係

- ①Android IAP module完了 → ②LIFF bridge の順序依存性あり。同時デプロイ不可
- CPガイドは①②完了に関係なく即時伝達可能

## 参考リンク

- 🎫 Jira: https://jira.workers-hub.com/browse/LINEPLAN-83295
- 💬 問題発見スレッド: https://group-all-workers-hub.slack.com/archives/C07S5RLGXLL/p1782741659233989?thread_ts=1782106375.779479
