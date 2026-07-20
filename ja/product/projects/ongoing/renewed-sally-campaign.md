<!-- auto-translated: 2026-07-20 -->
---
name: Renewed Sally Campaign
status: QA
target: "26.13.0"
startDate: "2026-05-12"
endDate: "2026-08-01"
pic: 박보경
domain: PLATFORM
expectedImpact: "Daily MINI Mission 連携により MINI Tab → MINI App への流入増加"
wikiUrl: "https://wiki.workers-hub.com/pages/viewpage.action?pageId=3633675032"
milestones:
  devStart: "2026-07-13"
  devEnd: "2026-07-27"
  qaStart: "2026-07-28"
  qaEnd: "2026-08-24"
owner: bokyung-park
last_updated: 2026-07-20
---

## 目的

MINI Tab Sally Campaign のリニューアルに合わせ、新規 Daily Mission（MINI Tab 経由での MINI App 訪問）連携のための MINI PF BE Spec の再検討および実装。

---

## 背景

Sally Campaign は MINI Tab で定期的に運営しているスタンプ型キャンペーンで、MINI App は 2026 年 4 月（202604-1）に初めて参加。  
当時の連携のために MINI PF BE Spec が実装されており、関連 Spec は[既存 MINI Sally Campaign Spec Wiki](https://wiki.workers-hub.com/pages/viewpage.action?pageId=3633675032)に記載。

その後 Wallet Planning（장소라、JP）がキャンペーン構造のリニューアルを進め、新規 MINI App ミッション方式についての MINI PF 側の連携検討依頼。
> Slack 議論スレッド：https://group-workers-hub.slack.com/archives/C08P8RNNJLE/p1778560009904859?thread_ts=1777273307.507299

---

## リニューアルキャンペーンの変更事項

| 項目 | 既存（202604-1） | リニューアル後 |
|---|---|---|
| キャンペーン運営サイクル | 月 2 回（各 15 日） | 月 1 回 |
| MINI ミッション方式 | 事前に指定された特定 MINI App の訪問 | 任意の MINI App を 1 つ訪問（Daily Mission） |
| ミッショントリガー | スタンプ N 回目に特定アプリを訪問 | 当日 MINI Tab 経由で最初に訪問した MINI App でチェック |
| 既存 MINI ミッション | — | Weekly Mission の 1 つとして維持 |

---

## 新規 MINI ミッション Spec（Daily Mission）

- **ミッション内容**：MINI Tab 経由で任意の MINI App を 1 つ訪問するとミッション参加と認定
- **ミッションサイクル**：1 日 1 回
- **1st party / 3rd party の区別なし**
- **チェック方法**：当日 MINI Tab 経由で最初に訪問した MINI App があるかどうかを確認

### 連携必要事項

MINI PF から「MINI Tab 経由での MINI App 訪問履歴」を Wallet Campaign BE に渡す API 連携の新規開発が必要。
- 既存 202604-1 MINI Sally Campaign Spec 方式をベースに MINI PF Spec を再定義予定
- UX フロー確定版：Wallet Planning 側 Campaign Spec Wiki を参照

### MINI PF Dev. Feasibility 確認結果（2026-05-14）

| 項目 | 結論 |
|---|---|
| MINI Tab 経由の検知 | `liff.utm_medium` の活用で検知可能。MINI Tab の実装もすでに準拠中 |
| Daily Mission 連携方式 | **Option A 採用** — MINI Tab 経由 MINI App オープン時に常に Wallet Campaign サーバーにユーザー情報を送信（Option B：mid 伝達はリスクが高く不採用） |
| API Traffic | max rps 基準で 100 未満で問題なし（Wallet Campaign Server 側も問題ないと予想） |
| Weekly Mission | 既存 Spec をそのまま使用可能 |
| 追加検討必要 | MINI App Home（2nd depth）、Editors Pick などの進入経路の区別が必要 → utm_medium で対応可能 |

---

## 進行計画

| 期間 | 内容 |
|---|---|
| 2026-05-12 〜 今週 | 박보경（MINI PF PIC）：Spec Wiki の具体化 → 完了 |
| 今週 〜 | MINI PF Dev. との feasibility 確認完了 → Wallet 側と Spec 合意 MTG 必要 |
| 2026-05 中旬 〜 07 初旬 | 開発進行（Wallet Tab 側スケジュール基準） |
| 2026-07 | QA |
| 2026-12 | サービスオープン目標 |

## 2026-05-21 状況

- Wallet 側の開発検討進行中
- 来週中に検討結果が出れば全体開発スケジュール確認予定（Wallet 側 PM と確認済み）

## 2026-05-29 状況

- MINI Tab 側（장소라님、한솔님）の開発検討がまだ進行中
- 보경님が**来週中に spec 検討結果を共有するよう**依頼完了 → MINI Tab 側が確認中、スケジュール調整が必要な場合は別途連絡予定
- Slack：https://group-workers-hub.slack.com/archives/C08P8RNNJLE/p1780035077869889?thread_ts=1778657964.009709&cid=C08P8RNNJLE

## 2026-06-01 状況

- **Daily Mission 連携方式の最終確定：Option A（API Call 方式）**
  - WalletCampaign BE（문범우님、한솔님）の内部検討結果、Kafka 導入は今回のスケジュール上は困難という結論
  - 既存の提案通り MINI App オープン時の API Call 方式で進行（TPS ~100 は WalletCampaign サーバーで受け入れ可能を確認）
  - Kafka は今後 TPS 増加で対応が難しいレベルになった場合に別スケジュールで検討予定
- **6/5（金）13:30〜14:30 MTG 予定**：MINI PF Dev. と WalletCampaign BE 間の実装認識の合わせ
  - 参加：보경님、onoue-san、소라님、문범우님、한솔님
- Slack：https://group-workers-hub.slack.com/archives/C08P8RNNJLE/p1780290291534599?thread_ts=1778657964.009709&cid=C08P8RNNJLE

## 2026-06-05 MTG まとめ（MINI PF Dev. × WalletCampaign BE）

参加：보경님、onoue-san、소라님、문범우님、한솔님

### 方向確定
- Kafka 導入はスケジュール問題で今回は不可 → **Option A（API Call 方式）最終確定**

### API Spec / Traffic
- 平常時 TPS 約 15、OA 送信時 peak 約 100
- 長期的トラフィック問題の有無は追加検討予定
- 工数が大きくないため、スケジュール内での実装が可能と判断

### Sequence
- MINI App 訪問 → MINI PF が Wallet に API 呼び出し
- Wallet にて当日のミッション参加可否 + 進行中のキャンペーン有無を validation
- 重複訪問時も API Call は常に発生 → Wallet が duplicate response code で返す
- **MINI PF は Wallet response の値を使用する必要なし** — キャンペーン状態情報は LIFF Server で不要のため response を返さなくてよい

### Weekly + Daily API 呼び出し
- **2 つの API をそれぞれ別々に呼び出す**方式で進行
- ミッションリストから進入するフローのため重複呼び出しが発生しても問題なし

### Daily Mission UTM 処理
- Wallet campaign サーバーは parameter 処理を行わない
- Daily Mission 参加処理条件：UTM parameter 確認 → MINI Tab 経由確認 → MINI PF が Wallet に request
- Daily Mission は MINI Tab 経由アクセス時のみ MINI PF が Wallet に呼び出すことで両者の認識が一致

### Daily Mission は subEventId を受け取らない（確定）

### Server Down 時の影響範囲
- MINI PF から Wallet API 呼び出し中に server down が発生した場合、MINI App の起動に影響がないよう**非同期呼び出しで処理**（別 API で分離）

### スケジュール
- 한솔님経由で最終確定予定
- 目標：**2026-07-25**

_最終確認：2026-07-10_

---

## 2026-06-12 状況

### MINI PF 開発スケジュール確定

Wallet Planning（장소라님）の共有を基準に全体スケジュールを確定：

| 項目 | スケジュール |
|---|---|
| Wallet Campaign BE 開発完了 | ~2026-07-27 |
| MINI PF BETA 反映目標 | ~2026-06-26 |
| MINI PF REAL 反映目標 | **2026-08-26**（MINI Tab スケジュール遅延により変更） |
| Wallet QA（全キャンペーンフロー） | 2026-07-28 〜 2026-08-24 |
| リリース | **2026-08-27**（Wallet リリーススケジュール変更） |
| 実際のキャンペーン運営開始 | 2026-09-01 |

- MINI PF QA：MINI PF 内部的に BE 動作確認（Wallet 側の別途サポート不要）
- Wallet QA 期間中に問題が発生した場合、MINI PF Dev. で対応
- Dev. 側スケジュール確認後 wiki 更新予定
- Slack：https://group-workers-hub.slack.com/archives/C08P8RNNJLE/p1781256808047649?thread_ts=1778657964.009709&cid=C08P8RNNJLE

### UTM パラメータに関する追加確認事項（Wallet Planning からの問い合わせ）

Wallet Planning（소라님チーム）から以下 2 件の問い合わせ → 開発者の確認が必要：

**Q1. Trending Now（2-depth）進入時の UTM 維持可否**
- Trending Now 自体に別途 parameter はなし
- MINI Tab キャンペーン URL 経由での進入時に `liff.utm_medium` が 2-depth でも維持されるかどうかの確認が必要
- Spec：MINI Tab 経由 → 2-depth 含む任意の画面からの MINI App クリック時に参加と認定（보경님が Spec Wiki に明記済み）
- **→ MINI PF Dev. に動作確認の依頼が必要**

**Q2. Wallet Tab Mini モジュール経由の旧バージョンユーザーのトラッキング不可可否**
- MINI Tab = Wallet Tab の前提のもと、キャンペーン URL を通じて MINI Tab に進入していない場合、MID などの識別子なしでは別途トラッキング不可
- Edge case として Spec Wiki に追記が必要
- さらに Wallet Tab Mini モジュールで utm_medium = "wallet" が同様にセットされるかも確認が必要（意図しない参加処理の防止）
- Slack：https://group-workers-hub.slack.com/archives/C08P8RNNJLE/p1781254620920779?thread_ts=1781254584.776179&cid=C08P8RNNJLE

## 2026-06-29 状況

### MINI PF サーバー作業 Beta デプロイ完了

| 項目 | 当初スケジュール | 実際 |
|---|---|---|
| MINI PF BETA 反映 | ~2026-06-26 | **2026-06-22 完了**（スケジュール前倒し） |
| MINI PF REAL 反映 | ~2026-07-27 | **~2026-07-09 予定**（スケジュール前倒し） |

## 2026-07-10 進行状況

- MINI PF サーバーサイド Beta デプロイ完了（6/22）
- MINI PF QA：`ONLY_DEV_TEST` 設定で QA チームの確認対象外（前回の Sally Campaign と同じ方式を確認）
  - 関連 Jira：LIFF-1463、LIFF-1465
- 現在 Wallet Tab 側の QA 進行中 — 問題発生時は MINI PF 側で対応待機中
- **MINI PF / LIFF Server REAL デプロイ：8/26 に変更**（MINI Tab スケジュール遅延により Wallet リリースが 8/27 に変更されたことに伴い）
- Slack：https://group-workers-hub.slack.com/archives/C08P8RNNJLE/p1783659033252529?thread_ts=1778657964.009709&cid=C08P8RNNJLE

---

## 2026-07-15 状況

### Universal Search 経由ユーザーのキャンペーン参加範囲の検討 → **Scope 除外に確定**

- MINI Tab 開発者（suchino-san）が Universal Search チームに UTM parameter 追加実装の検討を依頼
  - 現在 Universal Search 経由のアクセスには UTM parameter がなく、キャンペーン参加処理が不可な状態
- Universal Search 開発者から「SLM で LIFF URL に UTM を付ければ対応可能」という意見が先に出たが、suchino-san が以下の理由で不可を確認：
  1. Universal Search は MINI Tab 以外の Talk Tab 等でも動作 → SLM で UTM を一括で付けると MINI Tab 以外の経路のユーザーもキャンペーン対象になってしまう（MINI Tab だけに付けるロジックを SLM が実装不可）
  2. SLM は Abyss 検索エンジンを Universal Search Server が直接呼び出す構造 → SLM 側で query parameter を追加する こと自体が構造的に困難
- **結論：Universal Search 経由ユーザーは Sally Campaign のスコープ外**
  - 対応するには Universal Search サーバー/クライアント側で「MINI Tab からの検索リクエスト」であることを検知して UTM を付ける別途作業が必要だが、今回のキャンペーンスケジュール内の対応範囲外と判断
- 보경님が Search PM に背景を共有済み（cc. 소정님）
- Slack: https://group-workers-hub.slack.com/archives/C08P98ADE8Y/p1784104395929499?thread_ts=1784102733.538979&cid=C08P98ADE8Y


## 参考リンク

| 区分 | URL |
|---|---|
| 既存 MINI Sally Campaign Spec（202604-1） | https://wiki.workers-hub.com/pages/viewpage.action?pageId=3633675032 |
| リニューアル MINI PF Spec Wiki | https://wiki.workers-hub.com/pages/viewpage.action?pageId=4109829517 |
| リニューアルキャンペーン Spec（Wallet Planning、JP） | https://wiki.workers-hub.com/pages/viewpage.action?pageId=1688948687 |
| 新規 Mini Mission フロー（Wallet Planning、JP） | https://wiki.workers-hub.com/pages/viewpage.action?pageId=4047463690 |
| Slack 議論スレッド（장소라 → 보경） | https://group-workers-hub.slack.com/archives/C08P8RNNJLE/p1778560009904859?thread_ts=1777273307.507299&cid=C08P8RNNJLE |
| Slack 議論スレッド（보경 → MINI PF Dev.） | https://group-workers-hub.slack.com/archives/C08P8RNNJLE/p1778657964009709 |
