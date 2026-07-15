<!-- auto-translated: 2026-07-15 -->
---
name: MY MINI Redirection Ver.4 — Favorite Redirection
status: TBD
target: "TBD"
startDate: ""
endDate: ""
pic: 박보경
domain: PLATFORM
expectedImpact: ""
wikiUrl: "https://wiki.workers-hub.com/display/CommunicationCompany/MY+MINI+Redirection+Logic_Follow-Up+Actions"
prdUrl: ""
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

- Follow-Up Actions Wiki：https://wiki.workers-hub.com/display/CommunicationCompany/MY+MINI+Redirection+Logic_Follow-Up+Actions
- Spec Wiki（Known Limitations Appendix）：https://wiki.workers-hub.com/pages/viewpage.action?pageId=3365002101#:~:text=Appendix%20%2D%20Known%20Limitations
- Favorite Redirection MINI Tab 意見確認：https://group-workers-hub.slack.com/archives/C08P8RNNJLE/p1781754555.645359
- Favorite Redirection Feasibility 確認：https://group-workers-hub.slack.com/archives/C08P8RNNJLE/p1781761043.701919

---

## 1. 背景と目的

[Refine Redirection Logic for MINI App History](../done/MY MINI-redirection-v1-history.md)（26.9.0）以降、Favorite 領域への Redirection 拡大を検討。Feasibility 確認完了後に進行可否およびターゲットバージョンを決定予定。

進行可否：**TBD** — MINI Tab JP 側（Takahashi-san）のカテゴリー別懸念事項の整理待ち。

## 2. 機能要件

### 2.1 Favorite 領域 Redirection 拡大

**概要**

現在 MY MINI History 領域にのみ適用されている Redirection ロジック（セッション維持時に最後のページを復元）を **MY MINI Favorite 領域にも同様に適用**。

- CBD 意見：Favorite にも適用されればユーザー利便性が拡大
- 1st depth / 2nd depth ともに同一 API でサービング → Favorite された MINI App でセッションが生きている場合（最大約 12 時間）、MY MINI 1st/2nd depth 表示以上の redirection 対象

**MINI Tab 側確認（2026-06-19）**

- 소정님：異議なし ✓
- jennifer（지현）님：異議なし、1st/2nd depth の範囲確認 ✓
- 경민님（경진님経由）：Takahashi-san も問題ないとの意見 ✓

**MINI Tab JP 側の懸念（2026-06-19、Takahashi-san）**

カテゴリーによってリダイレクション適合性が異なるという意見が提起：

| 区分 | カテゴリー |
|---|---|
| リダイレクション OK | ゲーム、会員証 |
| セッション時間調整必要 | モバイルオーダー（1h）、テーブルオーダー（3h）、処方箋（12h は疑問） |
| リダイレクション NG | キャンペーン/景品、申請/受付 |

提案解決方向：① ジャンル別セッション維持時間の変更、② ジャンル別経過時間による復帰同意ポップアップ

→ **この懸念事項は MINI Tab 側の運営ポリシー判断事項であり、現在 MINI Tab 側の整理待ち**

소정님：「特定ページからホームに移動する Spec も追加予定なので、このタイミングに合わせて機能を入れる方案も考慮可能」

**Feasibility 確認結果（2026-06-19、onoue-san）**

サーバーで URL query parameter を追加するだけで実装可能。Native 修正不要。**1 sprint（2 週間）以内の開発が可能**

**Takahashi-san 追加意見（2026-07-03）**

Dev. Feasibility 依頼後に再言及：
- ジャンル別 Redirection 適合性の差異について懸念を再言及
- 追加提案：「全 Redirect 仕様維持時でも、クリック後に前ページへの復帰同意ポップアップを表示してユーザーが選択できる方案も考慮可能」

---

## チェックリスト

- [x] Feasibility 確認完了（1 sprint 以内に実装可能、onoue-san）
- [x] MINI Tab KR 側の同意確認完了
- [ ] MINI Tab JP 側（Takahashi-san）カテゴリー別懸念事項整理の受領
- [ ] 進行可否確定
- [ ] ターゲットバージョン確定

---

## 進行ログ

- **6/19** Feasibility 確認完了（onoue-san）。MINI Tab KR 側の同意完了。MINI Tab JP 側（Takahashi-san）カテゴリー別懸念提起 — 整理待ち
- **7/3** Takahashi-san からジャンル別懸念の再言及および復帰同意ポップアップの提案を受信

---

## 関連 Slack 議論

- Favorite Redirection MINI Tab 意見確認：https://group-workers-hub.slack.com/archives/C08P8RNNJLE/p1781754555.645359
- Favorite Redirection Feasibility 確認：https://group-workers-hub.slack.com/archives/C08P8RNNJLE/p1781761043.701919
- Dev. Feasibility 依頼 + CBD/UX 議論スレッド（Takahashi-san 再言及）：https://group-workers-hub.slack.com/archives/C08P8RNNJLE/p1783061193230329
