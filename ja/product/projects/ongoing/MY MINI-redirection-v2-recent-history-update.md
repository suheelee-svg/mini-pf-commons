<!-- auto-translated: 2026-07-15 -->
---
name: MY MINI Redirection Ver.2 — Recent History Update
status: QA
target: "26.11.0"
startDate: "2026-06-12"
endDate: ""
pic: 박보경
domain: PLATFORM
expectedImpact: ""
wikiUrl: "https://wiki.workers-hub.com/pages/viewpage.action?pageId=3365002101#:~:text=Appendix%20%2D%20Known%20Limitations"
milestones:
  devStart: "2026-06-15"
  devEnd: "2026-06-26"
  qaStart: "2026-06-29"
  qaEnd: "2026-07-13"
owner: bokyung-park
last_updated: 2026-07-15
---

## 概要

[Refine Redirection Logic for MINI App History](../done/MY MINI-redirection-v1-history.md)（26.9.0）QA 過程で確認された Known Limitation 2 件のうち、**Known Limitation 1（履歴順位未更新）のみ 26.11.0 で対応**。Known Limitation 2 および Favorite Redirection 拡大などの追加検討事項は [redirection-v2-additional-items.md](./redirection-v2-additional-items.md) で管理。

- Spec Wiki Appendix：https://wiki.workers-hub.com/pages/viewpage.action?pageId=3365002101#:~:text=Appendix%20%2D%20Known%20Limitations

---

## Known Limitation 1：履歴順位未更新

### 現象

キャッシュが残っている MINI アプリを履歴画面から開いて閉じたとき、履歴リストの順位が更新されない（一番上に移動しない）

### 原因

履歴順位更新は LIFF Reload 時に BE サーバーリクエストでトリガーされる構造。キャッシュ復元時は Reload なしで最後のページが復元されるため、BE が利用事実を認識できない。

| ケース | フロー | 順位更新 |
|---|---|---|
| キャッシュなし（既存） | アプリ起動 → LIFF Reload → サーバーリクエスト → BE 認識 → 順位更新 | ✓ |
| キャッシュあり（26.9.0〜） | アプリ起動 → キャッシュ復元（reload なし）→ サーバーリクエストなし → BE 未認識 → 順位更新されない | ✗ |

### 検討中の対応方向

| 案 | 内容 | 必要チーム |
|---|---|---|
| 案 1 | LIFF Browser が別途「利用された」シグナルを BE に送信 | LIFF チーム + MINI PF BE |
| 案 2 | 履歴画面からアプリクリック時に MINI Tab Client が MINI PF BE に直接 API 呼び出し | MINI Tab Client + MINI PF BE |

### 進行状況（2026-06-15）

- morikubo-san、ogawa-san に実装可否を再確認 → **ogawa-san 確認：実装可能** ✓
- **v26.11.0 対応確定**

### 次のアクション

- [ ] 開発チームと 2 案のうち採用方向を確定
- [x] ターゲットバージョン確定：**v26.11.0**

---

## 2026-07-10 進行状況

- サーバー 7/7 リリース完了
- 現在 QA 進行中

---

## Jira

- LINE PLAN：https://jira.workers-hub.com/browse/LINEPLAN-83267
- iOS：https://jira.workers-hub.com/browse/LINEIOS-219830
- Android：https://jira.workers-hub.com/browse/LINEAND-224380

---

## 議論スレッド

- MY MINI Redirection 追加対応共有スレッド：https://group-workers-hub.slack.com/archives/C0AK2BBRAAD/p1781242405381509?thread_ts=1781242072.837029&cid=C0AK2BBRAAD
- 6/15 対応方向確認スレッド：https://group-workers-hub.slack.com/archives/C08P8RNNJLE/p1781487458866109?thread_ts=1780898399.456399&cid=C08P8RNNJLE

## 参考リンク

- Follow-Up Actions Wiki：https://wiki.workers-hub.com/display/CommunicationCompany/MY+MINI+Redirection+Logic_Follow-Up+Actions
- Spec Wiki（Known Limitations Appendix）：https://wiki.workers-hub.com/pages/viewpage.action?pageId=3365002101#:~:text=Appendix%20%2D%20Known%20Limitations
- 元プロジェクトファイル：[refine-redirection-logic-for-mini-app-history.md](../done/MY MINI-redirection-v1-history.md)

_最終更新：2026-07-10_
