<!-- auto-translated: 2026-07-20, updated: 2026-07-20 -->
---
title: "Favorite Nudge PRD"
owner: yongmin-kim
commons_last_updated: 2026-07-20
name: Favorite Nudge
status: IN PROGRESS
target: "26.14.0"
startDate: "2026-06-12"
endDate: "2026-10-20"
pic: 김용민
domain: UX
expectedImpact: "日間 Favorite 純増 ~10万件 (暫定)"
wikiUrl: "https://wiki.workers-hub.com/display/CommunicationCompany/LINE+MINI+PF+-+Favorite+Nudge"
milestones:
  kickoff: "2026-06-19"
  designStart: "2026-06-16"
  designEnd: "2026-06-30"
  devStart: "2026-07-27"
  devEnd: "2026-08-07"
  qaStart: "2026-08-14"
  qaEnd: "2026-08-28"
  release: "2026-08-31"
  abtStart: "2026-09-28"
  # Wiki Schedule 基準で同期 (2026-07-02). 旧値: devStart=7/14, devEnd=8/11, qaStart=8/13, qaEnd=8/27
---

## 関連ドキュメント

- 📄 [スペック Wiki](https://wiki.workers-hub.com/display/CommunicationCompany/LINE+MINI+PF+-+Favorite+Nudge)
- 📄 [デザイン Wiki](https://wiki.workers-hub.com/display/CommunicationCompany/260601+Favorite+Nudge)
- 🎨 [iOS Design Guide (Figma)](https://www.figma.com/design/AlLMcRJA9yqCgzKEOqaUTH/-MUX-1546--LINE-MINI-App--Favorite-Nudge)
- 🎨 [Android Design Guide (Figma)](https://www.figma.com/design/bmeWSSIOpLZXvCswMqbOhg/-MUX-1547--LINE-MINI-App--Favorite-Nudge)
- 📊 [ABT Design Draft (유진님)](https://wiki.workers-hub.com/display/linecpo/20260520+MINI+Favorite+Nudge+AB+Test+Design)
- 🎫 [Plan Ticket: LINEPLAN-82448](https://jira.workers-hub.com/browse/LINEPLAN-82448)
- 🎫 [WALLETPLAN-873](https://jira.workers-hub.com/browse/WALLETPLAN-873) (ミニタブチーム用、경진님 作成)
- 📄 [Impact Analysis Wiki](https://wiki.workers-hub.com/display/linecpo/20260421+MINI+PF+-+Favorite+Nudge+Impact+Analysis)
- 📄 [Non-triggering cases (Open Questions)](https://wiki.workers-hub.com/display/frontier/%28Open+Questions%29+Non-triggering+cases)
- 📄 [LINE Touch Motion スペック](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4156460554)

---

## 1. 背景と目的

Favorite の quality add を増やし、Favorite 追加後のオンボーディング体験を改善して実際の再訪問へとつなげ、MINI 全体のセッション増加に貢献。

- Net Active Favorite: 880K (26.04.12 基準)
- **Favorite ユーザー再訪問率: 77.6% vs 全体平均 44.8% (+32.8%p)**
- 現在は機能価値を実感する前に離脱するユーザーが多く、Favorite 追加後に実際の再進入へと十分につながっていない
- したがって必要なのは単純に Favorite add を増やすことではなく、**意味のある Favorite add を増やして実際の再起動につなげること**

**Goal**

| 区分 | 内容 |
|------|------|
| UX Goal | ユーザーが Favorite を追加したい時点で素早く追加できる |
| Product Goal | quality add (追加後の維持率・再使用率が高い) の増加 |
| Business Goal | Favorite ベースの再訪問で MINI 全体のセッション数を増加 |

## 2. 機能要件

### 2.1 トリガー条件

**Scope**

| Category | Scope | Note |
|----------|-------|------|
| Country / Region | JP only | — |
| LINE App Version | 26.14.0 | — |
| OS / Device | iOS, Android | — |
| MINI App | `MINI_FAVORITE = ON` のすべての MINI/LIFF アプリ | LIFF Feature flag 基準 |
| Supported Mode | Landscape ✓ / Accessibility ✓ / Dark mode ✓ / Theme ✗ | — |

**Final Triggers**

| # | Trigger | 条件 | Estimated Reach |
|---|---------|------|----------------|
| T1 | repeat_use | クライアントローカル history 範囲内、7 日以内に同一 MINI アプリを 2 回以上訪問後に終了。訪問カウント基準: セッション単位; multi tab 切り替えを含む、LIFF A→B→A 切り替えは除外 | 1,195,701 user×app (全体比 44%) |
| T2 | history_reentry | History 経路を通じて再進入後に終了 | 298,503 user×app (全体比 11%) |
| T3 | category_task | カテゴリ別タスク完了後に終了 | Backlog |
| T4~T6 | search_entry / share_action / add_to_home | — | **Deprioritize** (各 0.2~0.8%) |

- T1 threshold: 2 回以上 (2026-05-18 유진님 分析結果)
- T1 期間: 7 日以内 (2026-05-18 유진님 分析結果)
- T4~T6 除外確定 (2026-05-11 分析)
- **Non-triggering cases 合意 (2026-06-30)**: Android swipe dismiss を含むトリガー O。既存の "close button only" → "swipe dismiss 含む" に変更。Reach 再算定およびスペック Wiki 反映が必要

**Evaluation Timing**

MINI app **終了イベント**発生時に判定:
- Close button click (全セッションの約 51%)
- Android: swipe down = Close button と同じく終了イベントとして判定
- Back 操作(1st page 戻る)および `liff.closeWindow()` JS は**未含** (追跡容易性および測定一貫性の目的)

**Exclusion 条件**

| Case | Description | Config key | Default |
|------|-------------|-----------|---------|
| 該当 MINI がすでに Favorite に登録されている場合 | 該当 MINI 表示禁止 | — | — |
| Add 後に Remove した場合 | 同一 MINI **720 時間** (30 日) 再表示禁止 | `remove_cooldown_hours` | 720 |
| Favorite Nudge を Dismiss した場合 | 同一 MINI **336 時間** (14 日) 再表示禁止 (Not Now クリック基準)。Android back button も同様に処理 | `dismiss_cooldown_hours` | 336 |
| 背景タブ / 画面離脱 | dismiss 処理なし — 表示回数未消化、次のタイミングで再表示 | — | — |
| ユーザーあたり同一 MINI の表示制限 | 最大 2 回。2 回とも dismiss した場合は以降永久除外 | `per_app_lifetime_cap` | 2 |
| 当日すでに Favorite Nudge が表示された場合 | 同一ユーザー同一日付で最大 1 回。日付基準: 最終表示時点から 24 時間以内 (深夜 0 時基準ではない) | `per_duration_nudge_cap` | 1 |
| Secondary device (Android Secondary) / iPad | MINI Tab 未対応デバイス — Nudge 非表示 | — | — |
| `MINI_FAVORITE = OFF` のアプリ | LIFF feature flag 基準で Favorite 機能が無効化されたアプリ — Nudge 対象外 | — | — |

**Config Key (Trigger Design)**

| Config key | Type | Default | Description |
|-----------|------|---------|-------------|
| `enable_repeat_use_trigger` | bool | true | T1 repeat_use ON/OFF |
| `repeat_use_min_count` | int | 2 | T1 繰り返し使用最小回数 |
| `enable_history_trigger` | bool | true | T2 history_reentry ON/OFF |
| `remove_cooldown_hours` | int | 720 | Remove 後の該当アプリ再表示禁止期間 |
| `dismiss_cooldown_hours` | int | 336 | Not Now クリック基準の再表示禁止期間 |
| `per_app_lifetime_cap` | int | 2 | アプリあたり生涯最大表示回数 |
| `per_duration_nudge_cap` | int | 1 | 当日最大表示回数 (rolling 24h、深夜 0 時基準ではない) |

### 2.2 UX フロー

**Solution 方向**

| 項目 | 内容 |
|------|------|
| Nudge popup | MINI App 終了時点に **Full Screen オーバーレイ** (フルスクリーン単一タイプ確定、2026-06-19) |
| Post-add feedback | Favorite 追加完了後に MINI Tab へ即時ランディング (Draft A 採用) |
| Favorite Add Snackbar | 既存 Action menu 経路 Toast → Snackbar 交換 (MINI Tab Landing ボタン含む) — ABT 除外範囲、Deferred |

**Post-add モーション**

- Mini tab client 実装: **LINE Touch Motion と同じ** (参照: [LINE Touch Motion スペック](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4156460554))
- URL scheme:
  - Unique ID 取得可能: `https://line[-beta|-rc].me/nv/minitab/mymini2?highlight_app={UNIQUE_ID}` → モーション演出
  - Unique ID 取得不可: `https://line[-beta|-rc].me/nv/minitab/mymini2` → MyMini 移動のみ、モーション未表示
- Unique ID 形式: `v1_<liffId>_<basicSearchId>` (issueLiffView 経由で提供)

**Unique ID 取得可否**

| MINI App タイプ | 取得可能率 |
|--------------|--------------|
| Membership | 100% |
| Shopcard | 99.47% |
| **Coupon** | **3.22%** ← OA 経由クーポンは basicSearchId 未含ケースが多数 |

- OA Liff はお気に入り非対応 → Fav Nudge 対象外。範囲外確定 (2026-06-30)

**Android 動作**

- 戻るボタン: Dismiss 処理確定 (2026-06-30、윤정님 異論なし)。dismiss_cooldown 適用。スペック Wiki 反映完了

**Error Case (確定、2026-07-01)**

| # | Case | Spec |
|---|------|------|
| 1 | お気に入り追加 API 失敗 (ネットワーク/サーバーエラー) | エラーポップアップ表示 + Nudge ポップアップ維持 + retry なし。[確認] タップ時: エラーポップアップを閉じ、Nudge ポップアップ維持。メッセージ: "お気に入り登録に失敗しました。もう一度お試しください。" |
| 2 | API 呼び出し中 (Loading) | 基本ローディング表示。disabled 中は重複タップ不可。5 秒以上継続時に Cancel ボタン表示 (iOS/Android 共通)。Cancel タップ時: ローディング中断、お気に入り追加ボタンに戻る (retry 可) |

**LINE Touch × Favorite Nudge 優先順位**

Favorite Nudge 条件に同時該当する場合は **Favorite Nudge 優先** (確定、경진님 同意、2026-05-27)

| # | Case | Behavior |
|---|------|----------|
| 1 | Fav Nudge 条件該当 + **Add Favorite** クリック | Favorite 追加 → MINI Tab 移動 + 追加した Favorite アプリをハイライトモーション |
| 2 | Fav Nudge 条件該当 + **Dismiss** クリック | Favorite 未追加 → LINE Touch 発動 → MINI Tab 移動 + Recent アプリをハイライトモーション |
| 3 | Fav Nudge 条件未該当 (LINE Touch 単独) | LINE Touch 発動 → MINI Tab 移動 + Recent アプリをハイライトモーション |

### 2.3 UI スペック

- **フルスクリーン単一タイプ**確定 (2026-06-19 キックオフ) — UI タイプは ABT 検証対象外
- 文言: "MY MINI" → "Apps tab" 変更確定 (MINI タブ上部 UI 改善により MY MINI 領域削除に伴う反映)
- Dark mode: ✗ (非対応) / Landscape: ✓ (対応) / Accessibility: ✓
- デザイン担当: ~~이지연 san~~ → **주윤정님** (2026-06-09 以降変更)。Accessibility 検収含む。締め切り: 6/30

**XLT 文言 (EN 基準)**

| # | EN |
|---|----|
| Message | "Use this MINI App often? Add it to Favorites." |
| Sub | "Add it to Favorites and access it faster from Apps tab next time." |
| CTA 1 | "Add to Favorite" |
| CTA 2 | "Not now" |

### 2.4 ポリシー

- LINE Touch × Favorite Nudge 優先順位: **Favorite Nudge 優先**確定 (경진님 同意、2026-05-27)
- ESC Config vs LIFF Admin: ESC 確定 (Configlet: `mini_favorite_nudge`)
- エラーケース処理 (確定、2026-07-01): エラーポップアップ + ローディング disabled 方式。スペック Wiki 反映完了

## 4. ESC Config

**Configlet**: `mini_favorite_nudge`

| # | Config Key | Type | Default | 用途 |
|---|-----------|------|---------|------|
| 1 | `function.mini_favorite_nudge.repeat_use` | Boolean | false | Exp1 — C: ログのみ / T1: Nudge 表示 |
| 2 | `function.mini_favorite_nudge.history_reentry` | Boolean | false | Exp2 — C: ログのみ / T1: Nudge 表示 |
| 3 | `function.mini_favorite_nudge.enable_repeat_use_trigger` | Boolean | true | T1 repeat_use トリガー ON/OFF |
| 4 | `function.mini_favorite_nudge.repeat_use_min_count` | int | 2 | T1 繰り返し使用最小回数 |
| 5 | `function.mini_favorite_nudge.enable_history_trigger` | Boolean | true | T2 history_reentry トリガー ON/OFF |
| 6 | `function.mini_favorite_nudge.remove_cooldown_hours` | int | 720 | Remove 後の再表示禁止期間 (時間) |
| 7 | `function.mini_favorite_nudge.dismiss_cooldown_hours` | int | 336 | Not Now クリック後の再表示禁止期間 (時間) |
| 8 | `function.mini_favorite_nudge.per_app_lifetime_cap` | int | 2 | アプリあたり生涯最大表示回数 |
| 9 | `function.mini_favorite_nudge.per_duration_nudge_cap` | int | 1 | 当日最大表示回数 (rolling 24h) |

**段階別状態**

| Config Key | AA Test | AB Test (C) | AB Test (T1) | Rollout |
|-----------|---------|------------|--------------|---------|
| `repeat_use` | false | false | **true** | true |
| `history_reentry` | false | false | **true** | true |

**ESC 条件 (未定項目含む)**
- APP_TYPE: iOS, ANDROID (iOSIPAD, ANDROIDSECONDARY 除外 — MINI Tab 未対応)
- APP_VERSION: >= {target_version} — 開発工数確認後に確定
- REGION: JP
- LIBRA_ABTEST_GROUP: {Exp1/Exp2 Libra ID} — EPC 実験作成後に発行

**TBD**
- `{target_version}` 開発確認後に確定
- `{Exp1 Libra ID}` / `{Exp2 Libra ID}` — EPC 実験作成後に発行
- "終了時点" に ESC 値を渡す方法の開発確認が必要

## 5. UTS 定義

**最終 UTS イベント (確定、2026-06-30)**: impression / add / dismiss の 3 種
- `favorite_nudge_trigger_evaluated` 削除確定
- LIFF レイヤー帰属確定 (2026-06-19 キックオフ)
- C/T グループ情報: experiment カラム活用 (event params 重複不要)
- UTS ログ設計・Portal 登録: TPM(마루상)担当確定 (2026-05-27)

| Event | Log Name | Trigger Timing | Purpose | Required Params | Target Group |
|-------|----------|---------------|---------|-----------------|--------------|
| Nudge impression | `favorite_nudge_impression` | Nudge ポップアップ表示時 | impression 数およびトリガータイプ分布の測定 | mini_app_id | T group only |
| "Add to Favorites" タップ | `favorite_nudge_add` | Add ボタンタップ時 | nudge → add 転換率 (Primary metric) | mini_app_id | T group only |
| "Not Now" タップ | `favorite_nudge_dismiss` | Dismiss ボタンタップ時 | nudge 離脱率の測定 | mini_app_id | T group only |

> **Android back button UTS cancel 処理方向**: PM 判断後に開発チームへの回答が必要 (오가와상 Q2、未決)

## 6. KPI / 成果測定

| KPI | Baseline | Target |
|-----|----------|--------|
| 日間 Favorite 純増数 | TBD (유진님 分析中) | **~10 万件/日** (暫定、organic add 率控除前) |
| Nudge CTR | TBD | **10%** (Navigation Bar ABT T1 結果 9.35% 参考) |
| Favorite 14 日 remove 率 | TBD | Control 比で悪化なし |

- Net Active Favorite: 880K (26.04.12)、Favorite 保有ユーザー Weekly Retention: **79.31%**
- 計算式: Effective Reach(T1+T2 ~1.5M) × Nudge CTR 10% − Baseline organic add 率

## 6.5 Test Plan (ABT)

**Hypothesis**
- Primary: Favorite nudge に露出されたユーザーは Control グループ比で Favorite add rate が増加
- Secondary (Follow-up): Nudge で発生した Favorite add は Mini app 再使用・再訪問の増加につながる

**Success Metrics**

| Type | Metric | Decision Rule |
|------|--------|--------------|
| Success | Favorite add rate (UU) | Nudge を通じて Favorite add ユーザー比率の上昇を確認 |
| Sub | Favorite 領域進入 DAU | Favorite 追加後の実際の活用ユーザー増加を確認 |
| Sub | Favorite 経路 App CTR | Favorite ショートカットを通じた App 再起動増加を確認 |
| Sub | ユーザーあたり平均 Favorite add 数 | Nudge 露出が数量増加につながるかを確認 |
| Sub | ユーザーあたり平均 Favorite remove 数 | 低品質 add による remove 増加の有無を確認 |
| Guardrail | MINI 全体 DAU / Session | Nudge 導入で全体使用量が減少しないかを確認 |
| Follow-up (P0) | MINI Tab 再訪問率、Favorite 領域再訪問率 | 実際の再訪問につながるかを確認 (Decision Criteria と直結) |

**Libra Setting**

| Category | Experiment 1 (repeat_use) | Experiment 2 (history_reentry) |
|----------|--------------------------|-------------------------------|
| Salt key | `EXPCENTER_abt_favorite_nudge` | `EXPCENTER_abt_favorite_nudge` (共通) |
| Type | ab_test | ab_test |
| Period | 2026-09-28 ~ 2026-10-16 (3 weeks) | 2026-09-28 ~ 2026-10-16 (3 weeks) |
| Number of groups | 2 (C / T) | 2 (C / T) |
| Target user slot | C: 0–119 / T: 120–239 | C: 501–745 / T: 746–990 |

**Decision Criteria** _(2026-07-03 更新、Wiki v185 反映)_

| Stage | Category | Metric | Criteria | Outcome |
|---|---|---|---|---|
| Stage 1 / AB Test → 100% Rollout | Success | Favorite add rate | p < 0.05、uplift AA 後確定 (TBD) | 下記 Scenarios 参照 |
| | co-Success | Favorite App CTR | 方向性上昇 (基準유진님 協議) | 下記 Scenarios 参照 |
| | Guardrail | per-user session | C 比で有意な悪化なし | 悪化時 → リリース保留 |
| Stage 2 / Follow-up Monitoring | P0 | 14 日間の MINI 全体 Session 数 | 方向性確認 | - |
| | P0 | MINI Tab 1 日/7 日以内再訪問率 | 方向性確認 | - |
| | P1 | Favorite 領域 App Click rate (1 日/7 日) | 方向性確認 | - |

**Scenarios**

| Scenario | Decision |
|---|---|
| add rate ↑ + CTR ↑ | 100% Rollout 進行 |
| add rate ↑ + CTR flat | 原因分析後に iteration 検討 |
| add rate ↑ + CTR ↓ | Rollout 保留、原因分析後に iteration |
| add rate ↓ | 勝者なし |

- CTR 基準値未定 (유진님 協議中)

## 7. スケジュール

> 公式ターゲット: **v26.14.0 (暫定)** | Dev: 7/27~8/7 | QA: 8/14~8/28 | Release: ~8/31 | ABT: 9/28~10/16

**Dev & Release**

| Part | Task | 日付 | 担当 | 備考 |
|------|------|------|------|------|
| Plan | Go/No-Go, Kickoff, UTS requirement | 6/19 完了 | Yongmin | — |
| Design | Design guide (Full screen) | ~6/26 | 윤정님 | Accessibility 含む |
| PIA/Legal | PIA / Legal / Patent / Security check | TBD | Yongmin | — |
| DA | Baseline data, ABT Test Design | — | 유진님 | — |
| UTS | UTS spec / portal / PIA | ~7/24 | Maru san | — |
| Plan | ABT design fix, EPC ABT Setting | ~7/24 | Yongmin + 유진님 | — |
| XLT | Key prep + Translation | ~7/24 | Yongmin | — |
| ESC BETA | ESC BETA 作成 + ON 有効化 | Dev 着手前 (~7/24) | Yongmin | 開発中機能確認用 |
| ESC RC | ESC RC 作成 + ON 有効化 | Dev 着手前 (~7/24) | Yongmin | RC ビルド機能確認用 |
| Dev | iOS + Android + Server | 7/27~8/7 | morikubo/Android Dev/onoue | — |
| ESC REAL | ESC REAL 作成 | BETA QA 完了後 | Yongmin | — |
| Prep release | Gray PPT / CS 共有 / Pre-QA / JIRA fix version / Release・Rollback シナリオ | ~8/13 | Yongmin | — |
| QA | 機能/Design/Data/LQA + ESC BETA・RC ON 検証 + ESC OFF 影響確認 | 8/14~8/28 | QA | — |
| Release | Release | ~8/31 | — | ESC=OFF 状態でリリース |

**ABT スケジュール**

| Phase | 日付 | 期間 |
|-------|------|------|
| Release | ~2026-08-31 | — |
| AA Test | 2026-09-14 ~ 09-16 | 3 日 |
| AA Analysis | 2026-09-17 ~ 09-18 | 2 日 |
| AB Test | 2026-09-28 ~ 10-16 | 3 週間 |
| AB Analysis | 2026-10-19 ~ 10-23 | 1 週間 |
| Post-Analysis | 2026-10-26 ~ 11-06 | 2 週間 |

## 8. エッジケース

- **Favorite 不可 MINI アプリの処理**: `MINI_FAVORITE=OFF` のアプリは Nudge 対象外 (Exclusion 条件に含む)
- **Unique ID 取得不可ケース**: モーション非表示(無視)処理 — 最もシンプルで QA 負担が低い
- **お気に入り対応アプリの範囲**: KPI アプリ = Fav 対応全体? ファーストパーティ(LINE ソリティアなど)の含有確認が必要
- **リリース判断基準**: 1 次 AB 結果のみで判断 vs 後続分析(再訪問・Fav 品質)確認後に判断 — 未決
- **MINI Tab reload**: MINI Tab 進入後にアプリを起動してから終了してお気に入りを追加した場合、URL スキームで MINI Tab を再オープンする際に reload が必要かどうか、開発確認が必要 (오노우에상)

## Deferred (Out of ABT Scope)

**Post-add Snackbar** — Action menu 経路を通じて Favorite を追加した場合、既存 Toast → Snackbar に交換
- Snackbar メッセージ: "Added to favorites. You can find it in Apps tab."
- Button: "Go to Apps" → MINI Tab 移動 (Unique ID 取得時にアプリハイライトモーション演出)
- ABT 範囲外。今後別途リリースを検討。

---

## チェックリスト

> 最終更新: 2026-07-01 | 完了時にチェック、新規タスク発生時に追加。今週分は個人 TODO.md に pull。

### 🔴 即時処理 (未決)

- [x] **[유진님] Non-triggering cases 合意確認** — Android swipe dismiss 含むトリガー O で合意完了 (2026-06-30)。スペック反映が必要 (Reach 再算定含む)
- [x] **[오가와상] Q1 エラーケース PM 決定後の回答** — エラーポップアップ + ローディング disabled 方式でスペック確定 (2026-07-01)。Wiki 反映完了、윤정님 UI 作業依頼、오가와상 開発確認依頼中
- [ ] **[오가와상] Q2 Android back button UTS cancel 処理方向** — Dismiss 処理可否の PM 判断後に回答
- [ ] **[유진님] UTS liff_id 結果回答** — 実装可能確認完了、PIA 検討要否を案内
- [x] **[shuhei.nakano] OA Liff 以外の unique ID 取得不可ケースの範囲確認** — OA Liff はお気に入り非対応で Fav Nudge 対象外。課題範囲外確定 (2026-06-30)

### 🟡 Phase 1: Design 完了 (~ 6/30)

- [ ] **デザインガイド完了確認** (윤정님) — Accessibility 検収含む。**Darkmode ガイドを別途追加中 — 7/22 完了予定** (주윤정님 2026-07-16 回答)
- [x] **Android 戻るボタン動作** — Dismiss 処理確定。スペック Wiki 反映完了 (2026-06-30)
- [ ] **スペック Wiki 更新** — Post-add モーション URL scheme、unique ID 方式(`v1_<liffId>_<basicSearchId>`) 反映。Reach 再算定(swipe dismiss 含む)反映
- [ ] **[PIA] 事前検討依頼** — UTS ログ（トリガー条件・クリック行動）の新規収集に該当。`#pia-pm` チャンネル Slack 問い合わせ。**PIA 検討ポイントを開発チーム（Ogawa/Morikubo/Onoue）に共有完了（2026-07-16）— 回答待ち後に PIA 申請可否を判断**
- [x] **[XLT] ポップアップ文言の多言語翻訳依頼** — UXWL-2689 作成、XLT Request Wiki（4453735982）作成、pj-mini-localization 送付完了（2026-07-15）。Key 7/24 / All 7/31。**言語範囲：19 言語全体確定**（2026-07-16、Ted さん MINI PF ポリシー基準）
- [ ] **[デバイス対応] Dark mode 非対応確定** — Full Screen ポップアップ基準、スペック反映完了
- [ ] **[特許/商標権] 検討依頼** — Nudge UI パターン対象、知的財産部への依頼

### 🟡 Phase 2: Dev 準備 (7/1 ~ 7/26)

- [ ] **ABT 構造の最終確定** — 오노우에상の回答受領後 (2 実験同時進行の技術検討)
- [ ] **Config 管理方式の確定** — ESC Configlet `mini_favorite_nudge` 確定。target_version の開発確認が必要
- [x] **UTS トリガー条件ログ** — `favorite_nudge_trigger_evaluated` 削除確定。最終イベント: impression / add / dismiss の 3 種
- [ ] **Favorite 不可 MINI アプリの処理方法の決定**
- [ ] **ベースライン数値の確保** (유진님) — organic add 率、14 日 remove 率、MINI Tab 再訪問率
- [ ] **お気に入り対応アプリ範囲の確認**
- [ ] **リリース判断基準の決定**
- [ ] **유진님 ABT Design Wiki 検討 + PM 意見の伝達**
- [ ] **EPC ABT 申請** (ベースライン受信後) — `#help_experimentcenter` > Request AB test ワークフロー提出
- [ ] **ESC BETA 作成 + ON 有効化** — Dev 着手前 (~7/24)
- [ ] **ESC RC 作成 + ON 有効化** — Dev 着手前 (~7/24)
- [ ] **開発キックオフスペック最終確定 + 共有** — エラーケース全リストアップを含む
- [ ] **[ABT] Test Requirement 文書作成** — Background/Hypothesis/Target User/Key Metric/Schedule
- [ ] **[ABT] Test Design 文書作成** — Sampling rate・SRM level・MDS・有意水準・統計検定力・Success Metric・Guardrail Metric (유진님 協働)
- [ ] **[リリース] リリースシナリオ作成** — Server/App 順序、ESC パブリッシュタイミング含む
- [ ] **[リリース] リリースチームに ESC=OFF 出荷の事実を事前共有** — Gray PPT 提出時に併せて明示
- [ ] **[リリース] ロールバックシナリオ作成**
- [ ] **[セキュリティ] セキュリティコンサルティング依頼**
- [ ] **[事業チーム] グローバル/JP 事業チームとリリース前の最終シンク** (야마사키상等)
- [ ] **[LMP] モニタリング影響確認** — 既存 MINI Tab 指標に ABT の影響がないか事前確認

### ⚪ Phase 3: Dev (7/27 ~ 8/7)

- [ ] **EPC CMS 実験詳細スペック入力** — Libra V1 / LINE Application(ESC) 設定、C/T1/T2 各 10%、UTS 連結
- [ ] **ESC Config 設定** — AA Test 準備用 Control/T 同一値入力 (repeat_use=false、history_reentry=false)
- [ ] **開発進行ブロッカーのモニタリング**
- [ ] **[JIRA] Fix version 確認および Plan BTS 更新**
- [ ] **Pre-QA (Beta)** — Beta 配布後にスペック・XLT・デザインの課題を直接確認
- [ ] **[ABT] モニタリングダッシュボード構築確認** (유진님)
- [ ] **[セキュリティ] セキュリティ検収依頼**
- [ ] **ESC REAL 作成** — BETA QA 完了後

### ⚪ Phase 4: QA (8/14 ~ 8/28)

- [ ] **QA シナリオ準備** — トリガー条件(T1/T2)別、エラー、エッジケース
- [ ] **AA Test 運営** — ESC 同一値設定(false)、最低 3 日間運営後に結果確認
- [ ] **QA 完了確認**
- [ ] **QA 依頼メール送信** — LIFF ベースのため別途依頼が必要
- [ ] **LQA** (UXLT チーム)
- [ ] **Data QA** — UTS ログの正常収集確認 (impression/add/dismiss)
- [ ] **デザイン QA 完了確認**
- [ ] **ESC BETA/RC ON 状態の検証**
- [ ] **ESC OFF 状態の影響確認** — 既存機能への影響がないか

### ⚪ Phase 5: ABT & Release (9/1~)

- [ ] **AB Test 開始** — ESC repeat_use / history_reentry T グループ = true に変更 (9/28)
- [ ] **AB Test 運営** — 3 週間 (9/28~10/16)、中間結果のモニタリング
- [ ] **Final Approver 承認取得後にリリース決定**
- [ ] **リリース後の後続分析** — MINI Tab 再訪問率、Favorite 領域再訪問率 (P0 Blocking)
- [ ] **CS/運営/PR 事前共有**
- [ ] **SRM 確認**
- [ ] **Test break モニタリング**
- [ ] **AB Test 終了処理** — Libra Inactive → ESC Config OFF
- [ ] **最終レポート作成** (DA、유진님)

## 進行ログ

_最終確認: 2026-07-15_

- **2026-07-15**: XLT 翻訳依頼完了 — UXWL-2689 作成、XLT Request Wiki（4453735982、[LINE MINI app] 配下）作成（6 つのキー：ポップアップメイン/サブ/CTA Add/CTA Dismiss＋エラーメッセージ/確認ボタン）、スペック Wiki UXLT 行を更新（v198）、pj-mini-localization チャンネルへ送付完了。デッドライン：Key 7/24 / All 7/31

- **2026-07-03**: Decision Criteria 内部議論完了 (경민님 協働)。co-Success として Favorite App CTR 追加、Stage 2 Follow-up Monitoring に変更 (pass/fail 基準なしで方向性モニタリングのみ)、Scenarios テーブル追加。Wiki v185 反映完了。유진님 に変更内容を共有し CTR 基準値の協議を依頼
- **2026-07-01**: [오가와상] Q1 エラーケース — エラーポップアップ + ローディング disabled 方式でスペック確定。Wiki 反映完了、윤정님 UI 作業依頼、오가와상 開発確認依頼中
- **2026-06-30**: Non-triggering cases 合意完了 (유진님) — Android swipe dismiss 含むトリガー O。Reach 再算定およびスペック Wiki 反映が必要
- **2026-06-30**: Android 戻るボタン Dismiss 処理確定 (윤정님 異論なし)。スペック Wiki 反映完了
- **2026-06-30**: OA Liff 以外の unique ID 取得不可ケース — OA Liff はお気に入り非対応で Fav Nudge 対象外確定 (shuhei.nakano)
- **2026-06-29**: ESC=OFF 状態でリリース、ABT 開始時に ON 変更方式を追加 (遅延オープン基準追加)
- **2026-06-19**: キックオフ完了 — 大きな課題なし。26.14.0 を維持。UI タイプはフルスクリーン単一確定。UTS LIFF レイヤー帰属確定
- **2026-06-16**: Post-add モーションの動作方式確定 (Jeff san × 경진님) — LINE Touch Motion と同じ。Unique ID 方式 `v1_<liffId>_<basicSearchId>` 暫定確定
- **2026-06-11**: 日本チーム(야마사키상・오카모토상・타니구치상)への共有完了。特異事項なし
- **2026-06-09~11**: ターゲット 26.13.0 → 26.14.0 変更 (6/9 MINI Tab Bi-weekly)。UI タイプをフルスクリーン vs センターポップアップに変更 (ハーフモーダル除外)
- **2026-06-04**: UI デザイン完了 (지연님、Full Screen / Half Modal の 2 タイプ)。Stakeholder への共有完了
- **2026-05-27**: LINE Touch Motion MTG — Favorite Nudge post-add feedback を Touch Motion と同一パターンで再利用する方向を確定。Unique ID 取得可否は 오노우에상 確認予定
- **2026-05-27**: UTS ログ設計・Portal 登録は TPM(마루상)担当確定。LINE Touch × Favorite Nudge 優先順位 — Favorite Nudge 優先確定 (경진님 同意)
- **2026-05-26**: ESC Config 構造確定 (유진님 レビュー) — 独立実験 2 個方式。UTS ログ 3 種確定 (impression/add/dismiss)
- **2026-05-19**: Onoue san — "Libra で十分、EPC の特別機能が不要なら Libra で" との意見。EPC vs Libra の最終決定は保留
- **2026-05-18**: T1 条件確定 — 7 日以内 2 回以上 (유진님 分析結果)。ABT 構造変更を検討中
- **2026-05-13**: EPC Operator 権限申請完了 (`#help_experimentcenter`)
- **2026-05-11**: 유진님 DA 分析結果受領。T1/T2 Primary 確定、T4/T5/T6 除外推奨

### 引き継ぎ履歴 (2026-05-28~06-12)

> 📋 [引き継ぎ Wiki](https://wiki.workers-hub.com/display/CommunicationCompany/Product+2-A+-+Handover+-+26.05.28~06.12)

| Task | 結果 |
|------|------|
| 유진님 DA 分析回答確認 | ✅ T1 threshold 分析 + ベースライン数値は復帰後に処理 |

## 関連 Slack 議論

| 日付 | 内容 | リンク |
|------|------|------|
| 2026-05-18 | T1 条件確定 (7 日以内 2 回) + ABT 構造の議論 | [pj-miniplatform_browser](https://group-workers-hub.slack.com/archives/C08EQC9QZRD/p1779087765561889?thread_ts=1776386998.936899) |
| 2026-05-20 | 開発チーム ESC Config の命名規則 + UTS スペックの議論 | [team-mini_platform](https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1779271776370789?thread_ts=1776999890.346869) |
| 2026-05-27 | UTS design 마루상 確認 — impression/add/dismiss ログ設計 | [team-mini_platform](https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1779790251822659) |
| 2026-06-04 | UI 共有および UX フィードバック — フルスクリーン/ハーフモーダルオプション、ツールチップ削除・センターポップアップ検討 | [C08DKSGGEES](https://group-workers-hub.slack.com/archives/C08DKSGGEES/p1780281258390809?thread_ts=1780281040.502219) |
| 2026-06-04 | ミニタブチーム日程問い合わせ (경진님) — 26.13.0 暫定ターゲット共有 | [pj-minipf_minitab](https://group-workers-hub.slack.com/archives/C08P8RNNJLE/p1780537504800939) |
| 2026-06-09 | MINI Tab Bi-weekly — ターゲット 26.13.0 → 26.14.0 変更確定 | — |
| 2026-06-09~11 | UI タイプ確定 (フルスクリーン vs センターポップアップ)、デザインガイド依頼 | [C08DKSGGEES](https://group-workers-hub.slack.com/archives/C08DKSGGEES/p1780281040502219) |
| 2026-06-11 | 日本チームへの共有完了 — 特異事項なし | [C08DKSGGEES](https://group-workers-hub.slack.com/archives/C08DKSGGEES/p1781143518704159) |
