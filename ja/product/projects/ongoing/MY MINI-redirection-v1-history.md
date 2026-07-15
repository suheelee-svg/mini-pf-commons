<!-- auto-translated: 2026-07-15 -->
---
name: Refine Redirection Logic for MINI App History
status: RELEASE
target: "26.9.0"
startDate: "2026-04-01"
endDate: "2026-07-21"
pic: 박보경
domain: PLATFORM
expectedImpact: "mini_app_click_session +31K/day (Moderate) ~ +72K/day (Optimistic)"
wikiUrl: "https://wiki.workers-hub.com/pages/viewpage.action?pageId=3365002101"
jira: "https://jira.workers-hub.com/browse/LINEPLAN-82865"
milestones:
  devStart: "2026-05-14"
  devEnd: "2026-05-28"
  qaStart: "2026-05-29"
  qaEnd: "2026-06-12"
owner: bokyung-park
last_updated: 2026-07-15
---

## 目的

MINI Tab History からミニアプリに再進入する際、常に Top Page に戻る現在の仕様を改善し、
セッションが生きているミニアプリはユーザーが最後に見ていたページを復元する

## Expected Impact

| # | KPI | Scenario | Est. Uplift (Daily) |
|---|---|---|---|
| 1 | mini_app_click_session | Moderate | +31,758 / day |
|   |                        | Optimistic | +72,590 / day |
| 2 | mini tab session       | Moderate | +246,766 / day |
|   |                        | Optimistic | +616,916 / day |

---

## Spec 概要

### 対象範囲

| # | 領域 | ランディング | 備考 |
|---|---|---|---|
| 1-1 | MINI Tab History — MINI App（Legacy MINI 含む） | **最後に閲覧したページ** | セッションが生きている場合 |
| 1-2 | MINI Tab History — OA LIFF（Coupon / ShopCard / Membership） | **Top Page** | 同一 LIFF ID を複数 OA が共有 → Brand 間キャッシュ衝突防止 |
| 1-3 | MINI Tab History — LIFF | **Top Page** | LIFF CP 同意未取得（PIA 制約） |
| 2 | Featured MINI Apps | Top Page | 対象外 |
| 3 | Trending Now | Top Page | 対象外 |

### 実装方式（Option 2-2 採用）

- **MINI PF BE** が History API レスポンスに `liff.preferCachedInstance=true` パラメータを URL に注入
- MINI Tab Client は標準 URL 呼び出しのみ実施（クライアント修正なし）
- LIFF Browser がパラメータを検知 → アクティブな WebView Instance を検索
  - Found：最後に閲覧したページを復元
  - Not found / 期限切れ：Top Page へ Fallback

---

## PIA 状況

### 結論（2026-05 確定）

| # | 課題 | 結論 | 次のアクション |
|---|---|---|---|
| 1 | MY MINI LIFF 5 種表示 | Flag OFF で対応可能 → 実務上問題なし | Yamasaki-san・Okamoto-san と MINI Tab での LIFF 除外コンセンサス確認 |
| 2 | Redirection — LIFF | LIFF をロジックから除外すれば問題なし | コンセンサス確認後 LIFF 除外方向で Spec 確定 |
| 3 | MultiTab — LIFF session 表示 | 未解決、別途議論必要 | Okamoto-san と別途議論後に進行 |

### 今後の進行 Step

1. **[Step 1]** Yamasaki-san・Okamoto-san を対象に **MINI Tab での LIFF 除外**コンセンサスを合わせる
2. **[Step 2]** コンセンサス確認後 **Redirection から LIFF 除外**方向で Spec 確定
3. **[Step 3]** MultiTab の LIFF session 表示問題 → **Okamoto-san と別途議論**後に進行

---

### PIA 判断基準（Seki-san 確認、2026-05）

- データがどこで生成されたか（client vs. server）は判断基準**ではない**
- **「特定の通信（ユーザー↔CP）と紐付いて使用されたデータか否か」**が基準
  - 例：「このユーザーがスターバックス LIFF で最後に見たページ」= 特定通信に紐付く → 通信の秘密に該当
- MINI App は CP 同意取得済み → 全実装可能
- LIFF は to-C ユーザー同意なしでは提供不可

| 対象 | CP 同意 | 処理可否 |
|---|---|---|
| MINI App（ミニアプリ） | **O** 取得済み | 可能 |
| LIFF | **X** 未取得 | 不可 |

### 1 次 PIA レビュー（ゴールデンウィーク前）

- LIFF CP の**通信の秘密**関連同意未取得の問題を確認
- 核心課題：`liff.preferCachedInstance=true` により LIFF ID ↔ LIFF Session ID のマッピングが発生し、これは CP 同意なしに通信関連メタデータを処理することに該当

### Client Dev. 議論経緯

- Client Dev.（morikubo-san）反論：「判定処理がクライアント内のみで行われ、LY サーバーに新たに送信される情報はない → Multi Tab と同様に問題ないのでは？」
- 確認結果：
  - Multi Tab：WebView Instance の OS メモリポインタ使用 → 通信と無関係な内部識別子 → OK
  - Redirection：「このユーザーがこの CP のどのページにいたか」という**特定通信コンテキストデータ**を使用 → NG
  - morikubo-san も「MultiTab も内部的に LIFF ID + cached instance 識別子のマッチングを実施」と確認 → MultiTab 課題（Step 3）に連結
- Dev. 議論スレッド：https://group-workers-hub.slack.com/archives/C08P8RNNJLE/p1778552090844329?thread_ts=1776911111.898189&cid=C08P8RNNJLE

### LIFF 8 種表示 PIA 状況

- MY MINI の LIFF 5 種（→最終確認必要）表示について CBD/biz/ope 側**全員 PIA 検討未実施**を確認
- Flag OFF で実務上解消

- 詳細：[PIA_LIFF_Consent_Issue.md](../MINI%20PF/PIA_LIFF_Consent_Issue.md)
- PIA 相談 Slack：https://group-workers-hub.slack.com/archives/C060CRYGM0V/p1778550444736359?thread_ts=1777357425.641329&cid=C060CRYGM0V

---

## 参考リンク

- Spec Wiki：https://wiki.workers-hub.com/pages/viewpage.action?pageId=3365002101
- PIA まとめ Wiki：https://wiki.workers-hub.com/pages/viewpage.action?pageId=4105833219
- PIA 相談 Slack：https://group-workers-hub.slack.com/archives/C060CRYGM0V/p1778550444736359?thread_ts=1777357425.641329&cid=C060CRYGM0V
- Dev. 議論スレッド：https://group-workers-hub.slack.com/archives/C08P8RNNJLE/p1778552090844329?thread_ts=1776911111.898189&cid=C08P8RNNJLE
- Product 2-a チームスレッド：https://group-workers-hub.slack.com/archives/C0AK2BBRAAD/p1778550813368329

## 2026-05-20 CBD MTG

- 5/20 09:00 MTG にて Redirection Logic のスコープについて CBD 側と sync
- Table Order やオフライン経由で流入するユーザーが空画面を見るケースは今回のアジェンダの意図とやや合わないため、別途 agenda として後日議論予定
- CBD にて Table Order 系 MINI App について確認・調査中

## 2026-05-21 Abuse RA 完了

- Abuse Risk Assessment 完了
- RA Wiki：[2026-05-21 ABUSERA-513 MINI PF_MY MINI History Redirection Logic](https://wiki.workers-hub.com/display/techstgy/2026-05-21+ABUSERA-513+MINI+PF_MY+MINI+History+Redirection+Logic)

## 2026-05-27 セッション生存時間確認および Server Dev. 作業漏れ問題

### セッション（キャッシュインスタンス）生存時間確認

- morikubo-san 確認結果：**基本的に初回起動時点から 12 時間後にキャッシュ破棄**
- ただし、以下のケースでは 12 時間より短くキャッシュが消滅する可能性あり：
  - ユーザーが Multi Tab 画面からキャッシュされたタブを直接削除する場合
  - ユーザーが短期間に 10 個以上の MINI を表示する場合（キャッシュインスタンス上限 10 個）
- Wiki の「12 時間」記載は維持（デフォルト値基準）、ただし例外ケースが存在することを認識

### Server Dev. 作業漏れ → 即時着手、スケジュールへの影響なし

- QA チーム（オノウエ san）が `liff.preferCachedInstance=true` パラメータの **Server 側 URL 付与実装チケットを見つけられなかった**
- 確認結果：Server Dev.（onoue san）が PIA 検討中と誤解して未着手の状態だった
- onoue san が即時開発着手を確認および Jira チケット作成：[LIFF-1405](https://jira.workers-hub.com/browse/LIFF-1405)
- スケジュールに大きな問題なし（Native 手動パラメータ付与で QA 並行可能）
- Slack：https://group-workers-hub.slack.com/archives/C08P8RNNJLE/p1779860161752529?thread_ts=1776911111.898189&cid=C08P8RNNJLE

_最終確認：2026-05-27_

---

## QA 中の課題（2026-06-04）

### 現象

キャッシュが残っている MINI アプリを履歴画面からクリックして開き → 閉じたとき、**履歴リストの順位が更新されない**（一番上に移動しない）

- 対象：MINI Tab > MY MINI アプリ / もっと見る / 最近の記録（`lineb://nv/miniapphome/youractivity`）
- reload が発生するケース（キャッシュ破棄後起動、Action Menu「更新」など）は正常に順位更新される

### 原因分析

現在の履歴順位更新は LIFF Reload 発生時にサーバーリクエストでトリガーされる構造。今回の機能導入によりキャッシュのあるアプリは reload なしで最後のページが復元されるため、BE が「このアプリが利用された」ことを認識できず順位更新が発生しない。

| ケース | フロー |
|---|---|
| キャッシュなし（As-Is） | MINI App 起動 → LIFF Reload → LIFF サーバーリクエスト → BE 認識 → 履歴順位更新 |
| キャッシュあり（現在 QA 中） | MINI App 起動 → キャッシュ復元（reload なし）→ LIFF サーバーリクエストなし → BE 未認識 → 履歴順位更新されない |

### 対応方向検討（2026-06-04〜05）

履歴順位更新 + 最後のページ復元の**両立を前提**に以下 2 案を検討。

- **案 1**：キャッシュ復元はそのまま行いつつ、LIFF Browser が別途「このアプリが利用された」シグナルを BE に送信（LIFF チーム + MINI PF BE 修正必要）
- **案 2**：履歴画面からアプリクリック時、MINI Tab Client が MINI PF BE に「利用済み」API を直接呼び出す（LIFF チーム依存なし、ただしクリック時点基準）

- 関連 Slack：https://group-workers-hub.slack.com/archives/C08P8RNNJLE/p1780562962599869?thread_ts=1780561383.032979&cid=C08P8RNNJLE

### PV カウント議論結果（2026-06-05）

- PV（`issueLiffView` 呼び出し）カウント可否を検討した結果、**カウントしない方向**で結論
- 根拠：
  - KPI である `mini_app_click_session` は Native click イベント基盤で集計 → キャッシュ復元の有無に関わらず既にカウントされる → 影響なし
  - MultiTab 切り替え / Minimize 復元時も PV カウントなし → 同一動作に合わせることが一貫性あり
- MUX チーム（イガイン）意見：MY MINI History からの再進入はユーザーが履歴を通じて**意図的に再進入**したものであり、MultiTab/Minimize のフォーカス切り替えとは異なるため履歴順位更新を推奨

### 最終結論（2026-06-05）— **案 2（MultiTab 同一動作）で 26.9.0 リリース**

QA 期間内に専用 API 開発スケジュールを確保することが困難であるという開発チームの確認を受け、以下の方針で確定。

| 区分 | 内容 |
|---|---|
| 26.9.0 リリース仕様 | キャッシュ復元時に履歴順位更新**なし**（MultiTab と同一動作） |
| 以降の対応 | MY MINI / MINI Tab 全体 UX フロー再検討後に履歴順位更新を一括アップデート |

- 企画意図（セッションが生きているとき最後のページを復元）は Spec Wiki 記載内容と同一であり変更なし
- 履歴順位更新改善は UX レビュー完了後に別スケジュールで進行
- 関連 Slack：https://group-workers-hub.slack.com/archives/C08P8RNNJLE/p1780647319991799?thread_ts=1780561383.032979&cid=C08P8RNNJLE

---

## QA Sign Off（2026-06-12）

- QA 正常完了および Sign Off 確認
- Known Limitation（`DISABLE_MULTI_TAB=true` アプリ非対応）の明記完了
- 26.9.0 リリース準備完了 → **READY TO RELEASE**

_最終確認：2026-06-12_

---

## 効果分析データ参考事項（2026-07-01）

### データソース確認

- **MINI App Session（MY MINI history 経由）**：`line_minitab_pro.mini_session_from_minitab`（`utm_content = 'app-suggestions_history'`）
  - 基盤テーブル：`liff_pro.liff_event_log_minimum_columns`（`LiffView Start` イベント）
- **Click（1-depth / 2-depth）**：`line_minitab.uts_line_minitab_v2`
  - 1-depth：`event_category='my_mini'`、`target_id LIKE '1depth%'`
  - 2-depth：`event_category='my_mini_seemore'`、`target_id LIKE '2depth%'`

### 核心課題：キャッシュ復元ケースは session にカウントされない

LIFF Dev チーム確認結果（2026-07-01）：

- **キャッシュ復元時** → `issueLiffView` 自体が呼び出されず `LiffView Start` ログ**未記録**
- **キャッシュなしで Top Page fallback 時** → `LiffView Start` 記録される
- **MINI Tab history 以外の進入点**（他のタブ、OA など）→ キャッシュ未使用のため記録される

→ Redirection V1 効果が大きいほど `mini_session_from_minitab` 基準の session 数が逆に減って見える構造。**session 減少 = 効果なしではない可能性あり。**

### リリース前後の数値状況（単純前後比較、曜日補正なし）

| 区間 | 26.9.0 比率 | session_history 日平均 | click_1depth 日平均 | click_2depth 日平均 |
|---|---|---|---|---|
| Pre（6/1〜6/15） | ~0% | 613K | 1,048K | 327K |
| Post（6/23〜6/28） | 44〜95% | 594K（-3%） | 1,124K（+7%） | 353K（+8%） |

- session -3% は曜日変動幅（~10%）内 → リリース影響と断定不可
- click は小幅増加傾向だが変動範囲内

### 現状

- 効果測定指標の基準をデータチーム（ユジン님）と再協議中
- 関連 Slack：https://group-workers-hub.slack.com/archives/C08EQC9QZRD/p1782880054896589
- 7 月データ 2 週間以上蓄積後に正式な前後比較分析予定

### 内部議論（2026-07-01）

- 機能自体の問題ではなく KPI 測定方式で redirection ケースが抜ける構造であることを内部確認
- 長期的に「redirection が main KPI に貢献したか」への答えが出ない構造になりうる
- **短期対応**：session 以外の他の指標で Redirection 効果を見られる方向をデータチームに検討依頼中

_最終確認：2026-07-01_
