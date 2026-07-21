<!-- auto-translated: 2026-07-21 -->
---
title: MY MINI Redirection Ver.3 — トップページ UX
owner: bokyung-park
last_updated: 2026-07-21
status: IN PROGRESS
domain: PLATFORM
target: "TBD"
startDate: "2026-06-12"
endDate: ""
---

## 関連ドキュメント

- Follow-Up Actions Wiki: https://wiki.workers-hub.com/display/CommunicationCompany/MY+MINI+Redirection+Logic_Follow-Up+Actions
- Spec Wiki (Known Limitations Appendix): https://wiki.workers-hub.com/pages/viewpage.action?pageId=3365002101#:~:text=Appendix%20%2D%20Known%20Limitations
- DISABLE_MULTI_TAB opt-out ドキュメント: https://wiki.workers-hub.com/display/lppp/Opt+out+of+Multi-tab+feature
- トップページ復帰 UX 案 Wiki: https://wiki.workers-hub.com/pages/viewpage.action?pageId=4347908235
- PM 検討 Wiki (項目 2): https://wiki.workers-hub.com/pages/viewpage.action?pageId=4385343276
- Add to Home リサーチ結果: https://wiki.workers-hub.com/display/productux/Research+Result+-+MINI+App+Browsing

---

## 1. 背景と目的

[Refine Redirection Logic for MINI App History](../done/MY MINI-redirection-v1-history.md) (26.9.0) 以降、追加検討が必要な項目。Known Limitation 1（履歴順位更新）は 26.11.0 で別途対応中。

Feasibility 確認完了後、ターゲットバージョンを決定予定。

## 2. 機能要件

### 2.1 Known Limitation 2 — DISABLE_MULTI_TAB=true アプリ非対応

**方針 (2026-06-16 確定)**: Verified MINI 中 `DISABLE_MULTI_TAB=true` サービスが 3 件のみでユーザー影響が極めて限定的 → 26.11.0 対応除外。今後の対象拡大時に再対応。

### 2.2 トップページに戻れる UI/UX の追加検討

**UX 案内部検討 (2026-06-23)**: 案 C（Action Menu に「Return to Top Page」項目追加）を採択。
- 画面複雑度の増加なし、様々な場面に汎用的活用可能、非侵襲的

**Tooltip ポリシー内部議論結果 (2026-07-01)**:
- Flow 1（MY MINI Redirection 発生時に Tooltip 表示）のみ採択、Flow 2 除外
- 表示回数: ユーザーあたり初回 1 回のみ
- バージョン範囲: リリースバージョン基準 2 バージョン後は非表示（例: 26.11.0 → 26.14.0+ 非表示）
- Tooltip 終了: 画面どこかタップで消去（LIFF Tooltip spec 準拠）

**Dev. Feasibility 要請送付 (2026-07-03)**: naoki.morikubo san、takuya.ogawa san に Overlay UI + Action Menu ボタン追加を要請

**UI 検討結果受領 (2026-07-20、スラ様)**:
- Overlay メニュー数 5 件以下への削減可能かどうか確認要請（PM 回答必要）
- トップページアイコン: UXLT メニュー名に MINI 含む場合は Icon_A、難しければ Icon_B を提案

### 2.3 除外サービス対象ロジック追加

CP が opt-out 可能な専用 LIFF feature 新設方向。Feasibility: 1 sprint 以内に完了可能（onoue-san、2026-06-19 確認）。

## 進行ログ

- **6/16** 項目 1 (DISABLE_MULTI_TAB) 方針確定 — 26.11.0 対応除外
- **6/23** 項目 2 UX 案内部検討完了。案 C（Action Menu）採択決定
- **7/1** Tooltip ポリシー内部議論完了（Flow 1 / 初回 1 回決定）
- **7/3** Dev. Feasibility 要請送付。takuya.ogawa san ボタン動作 + Overlay UI 質問受領 → 回答方向確定
- **7/20** UI 検討結果受領（スラ様）。Overlay メニュー数削減可否 + Icon 確認要請
