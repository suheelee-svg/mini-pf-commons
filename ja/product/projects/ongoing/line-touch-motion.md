<!-- auto-translated: 2026-07-15 -->
---
name: "LINE Touch Motion"
status: "PLAN"
target: "26.15.0"
startDate: ""
endDate: ""
pic: "천경민"
domain: "PLATFORM"
expectedImpact: "LINE Touch(NFC)経由でMINI App起動後に閉じる際、My MINIハイライトアニメーションで再訪誘導 — Touch流入経路識別を含む"
expectedImpact_ja: "LINE Touch(NFC)経由でMINI App起動後に閉じる際、My MINIハイライトアニメーションで再訪誘導 — Touch流入経路識別を含む"
expectedImpact_en: "Improve revisit rate by showing My MINI highlight animation after closing LINE Touch-launched MINI Apps — includes Touch entry-path identification"
wikiUrl: "https://wiki.workers-hub.com/pages/viewpage.action?pageId=4156460554"
milestones:
  devStart: ""
  devEnd: ""
  qaStart: ""
  qaEnd: ""
owner: kyungmin-chune
last_updated: 2026-07-15
---

> 実務 PM: 장소라 (MINI Tab チーム) — 企画全般リード、MINI PF 仕様を含む PRD 作成担当
> MINI PF PM: 천경민 — MINI PF 開発リソースフォローアップ (My MINI Improvement と同じ役割構造)
> Slack メインスレッド: https://group-workers-hub.slack.com/archives/C08P8RNNJLE/p1779756122574109

LINE Touch(NFC タグ)経由で MINI App を起動した際、アプリを閉じると Mini Tab My MINI セクションに遷移し、該当アプリのハイライトアニメーションを再生する機能。MINI PF サーバー/LIFF サーバーの作業が必要なため、MINI PF リソース投入予定。

---

## 関連ドキュメント

| ドキュメント | URL |
|------|-----|
| 企画 Wiki | https://wiki.workers-hub.com/pages/viewpage.action?pageId=4156460554 |
| Scheme URL & Sequence 定義 | https://wiki.workers-hub.com/pages/viewpage.action?pageId=4256501513 |
| Jira (WALLETPLAN-857) | https://jira.workers-hub.com/browse/WALLETPLAN-857 |
| Jira (WALLETPLAN-889) | https://jira.workers-hub.com/browse/WALLETPLAN-889 |
| iOS: LINEIOS-220632 | https://jira.workers-hub.com/browse/LINEIOS-220632 |
| Android: LINEAND-224977 | https://jira.workers-hub.com/browse/LINEAND-224977 |

---

## 1. 背景と目的

LINE Touch(NFC タグ)で MINI App を起動したユーザーがアプリを閉じる際、My MINI セクションに自動遷移して該当アプリのハイライトアニメーションを再生することで再訪問を誘導する。

## 2. 機能要件

### 2.1 Scheme URL 定義

Mini app browser → Mini Tab 遷移時に使用する URL:

```
https://line.me/nv/minitab/mymini2?[highlight=<UNIQUE_ID>]&[focus=<TYPE>]
```

| パラメータ | 必須 | 説明 |
|---------|---------|------|
| `highlight` | 任意 | My MINI 内の該当アプリの unique ID (`v1_{liff_id}_{basicSearchId}` 形式)。存在する場合はハイライトアニメーションを再生。`highlight` と `focus` が同時に存在する場合は `highlight` が優先、`focus` は無視 |
| `focus` | 任意 | フォーカスするカードタイプ (`history` / `favorite` / `recommendation`)。該当カードが存在する場合、そのカードにスクロール |

> unique ID 認識不可のケース: `focus=history` を渡して recent card にフォーカス

### 2.2 適用範囲

- **適用対象**: OA LIFF (クーポン、ショップカード、メンバーシップ) — LINE Profile LIFF 除外
- **MINI_HISTORY_PAGE flag なしのアプリ**: Touch で起動後に閉じると Mini Tab 移動なしでブラウザを閉じる (LIFF FE 処理)
- **CRM Plus**: 適用除外確定

### 2.3 OA LIFF Unique ID 認識可能率 (現在基準)

| OA タイプ | basicSearchId 認識可能率 |
|--------|--------------------------|
| クーポン | **3.22%** (ほとんど認識不可) |
| ショップカード | **99.47%** |
| メンバーシップ | **100%** |

→ クーポンは unique ID 認識不可ケースがほとんど → `focus=history` フォールバック適用

### 2.4 Touch 経由識別の課題 (議論中)

Universal Link の特性により Touch イベントが 3 つのパターンに分岐。全 Touch イベントの約 10% がパターン 2・3 に該当 (iOS は約 20%):

| パターン | MINI 側 Touch 識別 |
|------|-----------------|
| 1. LINE App 直接起動 | ✅ 可能 |
| 2. ブラウザ起動 → LINE App 自動起動 | ❌ 不可 |
| 3. LIFF LP 表示 → ユーザー操作で起動 | ❌ 不可 |

**現在の議論方向** (2026-07-09 오카모토상 提案):
- Touch server が LIFF URL に `liff.*` 予約語パラメータを追加する方向を検討
- `liff.*` ネームスペースは CP 開発者使用禁止の予約語 → LY 内部使用可能
- パターン 2、3 は Touch server でサーバーサイド判別可能 → 選択的な param 付与可能 (Touch 開発チーム確認)
- param の詳細仕様は MINI 側が定義して Sequence Wiki に記載予定

## 3. MINI PF 作業範囲

### 3.1 確定した作業

**LIFF サーバー — `MINI_HISTORY_PAGE` thrift マッピング追加 (工数小)**

`MINI_HISTORY_PAGE` フラグ(`dbCode = "MHP"`)はすでにサーバー内部に存在しているが FE に渡されていない状態。
`LiffNativeFeature` enum に `thriftValue` がないためであり、`LiffViewResponse.features` に含めるには 2 つの変更が必要:

1. Thrift プロトコル (`LiffFeature` enum) — `MINI_HISTORY_PAGE` 値追加
2. `LiffNativeFeature.kt` — `MINI_HISTORY_PAGE` に thriftValue マッピング追加
   ```kotlin
   // Before
   MINI_HISTORY_PAGE(dbCode = "MHP")
   // After
   MINI_HISTORY_PAGE(LiffFeature.MINI_HISTORY_PAGE, dbCode = "MHP")
   ```

この変更後、FE(LIFF)は `features` 配列で `MINI_HISTORY_PAGE` の有無を確認し、close 時の MINI Tab 移動可否を分岐できる。

> Thrift プロトコル変更が含まれるため iOS/AOS クライアントの互換性確認が必要 (오노우에상等サーバー開発チーム担当)

### 3.2 Touch 経由識別 (MINI PF サーバー関与なし)

Slack スレッド(2026-05-28) および開発チーム確認により以下の事実が確定:
- **LINE Touch 側変更不要** — LIFF ブラウザがネイティブ context で Touch 流入を直接検知
- **MINI PF サーバー関与なし** — 流入検知は LIFF ブラウザ(FE)レイヤーのみで処理
- 例外: universal link 経由ケース(全体の~10%)は query param 補完検討中 (LINE Touch チーム — 未確定)

## 4. スケジュール

| ターゲット | 状態 |
|------|------|
| 26.15.0 | 確定 (2026-07-08 Go 決定) — 開発詳細スケジュール TBD |

## 5. リスクと課題

- **Touch チームとの説明ミーティング未実施**: LINE Touch PdM が全体仕様説明の場を要求中
- **param 仕様未定**: MINI 側が以下 2 点を定義する必要あり (2026-07-10 나카무라상 要求)
  1. MINI app browser が Touch server から受け取りたい param 名/値
  2. パターン 1〜3 すべてまたはパターン 2、3 のみに param が必要かどうか

---

## 進行ログ

| 日付 | 内容 | Slack |
|------|------|------|
| 2026-07-15 | MINI PF サーバー作業範囲確定: `MINI_HISTORY_PAGE` thrift マッピング追加 (FE 渡し用)。Touch 流入検知は LIFF ブラウザレイヤーのみ、MINI PF サーバー無関係を確認 | — |
| 2026-07-10 | 나카무라상が MINI 側に param 仕様定義を要求 (Sequence Wiki に記載) | [スレッド](https://group-workers-hub.slack.com/archives/C08P8RNNJLE/p1783650474799309?thread_ts=1779756122.574109&cid=C08P8RNNJLE) |
| 2026-07-09 | 오카모토상が `liff.*` 予約語 param 使用方向を提案 | [スレッド](https://group-workers-hub.slack.com/archives/C08P8RNNJLE/p1783560170742549?thread_ts=1779756122.574109&cid=C08P8RNNJLE) |
| 2026-07-08 | **Go 確定** — 오카모토상: "工数が小さく LIFF Browser→MINI Tab 遷移ロジックの再利用可能性がある"と判断。MINI Tab PM が MINI PF 仕様を含む PRD 作成担当 | [スレッド](https://group-workers-hub.slack.com/archives/C08P8RNNJLE/p1783501353547379?thread_ts=1780992677.052109&cid=C08P8RNNJLE) |
| 2026-07-07 | 장소라님が 26.15.0 進行可否確認を要求 | [スレッド](https://group-workers-hub.slack.com/archives/C08P8RNNJLE/p1783402272860549?thread_ts=1780992677.052109&cid=C08P8RNNJLE) |
| 2026-07-03 | Universal Link 10% 識別不可の課題を公論化 — Touch PdM が全 Touch イベントの 10% は MINI 側が Touch 経由識別不可であることを指摘 | [スレッド](https://group-workers-hub.slack.com/archives/C08P8RNNJLE/p1783064574954789?thread_ts=1779756122.574109&cid=C08P8RNNJLE) |
