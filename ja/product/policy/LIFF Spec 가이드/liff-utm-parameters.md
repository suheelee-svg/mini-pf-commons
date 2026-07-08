<!-- auto-translated: 2026-06-24 -->

# LIFF UTMパラメーターの整理

> 元のWiki: https://wiki.workers-hub.com/pages/viewpage.action?spaceKey=dpp&title=LIFF+-+LIFF+UTM+Parameters  
> 最終確認: 2026-06-04 | Wiki ID: 2845004450

---

## 概要

LIFFへの流入経路を把握し、施策の効果を測定するために使用するURLパラメーター。  
LIFFサーバーがLIFF URLから`liff.utm_xxx`パラメーターを取得し、**サーバーサイドログ**として収集する。

- パラメータープレフィックス: `liff.utm_*` (LIFFチーム独自パラメーター — 一般的な`utm_*`とは別)
- 適用対象: LIFFおよびMINI App

---

## パラメーターの定義

| パラメーター | 必須 | 自由設定 | 説明 | 許容値の例 |
|---|---|---|---|---|
| `liff.utm_source` | ✅ | ❌ リストからのみ選択 | 流入元 (どこから来たのか) | `line`, `yahoo`, `meta`, `tiktok`, `mercari`, `amoad`, `criteo`, `gain`, `gda`, `gongcha`, `i-mobile`, `line_paid`, `smartnews`, `teads`, `facebook` など |
| `liff.utm_medium` | ✅ | ❌ リストからのみ選択 | 流入媒体・サーフェス (どの経路か) | `minitab`, `wallet`, `home`, `universal_search`, `lad`, `oa`, `talk`, `display`, `email`, `social`, `video`, `referral`, `point_offerwall`, `yda`, `ytop` など |
| `liff.utm_campaign` | ❌ | ✅ 自由設定 | キャンペーンのタイトル | `cpa-launchapp_250910`, `mini_inflow-monitoring-from-wallet` |
| `liff.utm_content` | ❌ | ✅ 自由設定 | サーフェス詳細 (下位領域の区分) | `app-suggestions_history`, `categories_1`, `mini_oa`, `recommendations_top-slot` |
| `liff.utm_term` | ❌ | ✅ 自由設定 | キーワード | (自由) |
| `liff.utm_team` | ❌ | ❌ チーム名登録必要 | 分析担当チームの識別 (衝突防止) | `mini`, `minimkt`, `mini_poc` |

> `utm_source`、`utm_medium`、`utm_team` の新規値追加時は→ `#help-liff-mini` チャンネルへリクエスト
> 既存のパラメーターにvalueのみ追加する場合、LIFFサーバー実装作業はないが、値が無秩序に増えないようにLIFFチームの確認と管理表の担当TRチームとの共有が必要である。

---

## パラメーターの役割の理解

### 階層構造

```
source  (プラットフォーム/ブランド — どこから)
  └─ medium   (サーフェス/チャンネル — その中のどの経路か)
       └─ campaign  (施策単位 — どのキャンペーン/イベントか)
            └─ content  (詳細スロット/位置 — 画面内のどこに位置するか)
```

### source と medium の区分

- **source** = プラットフォーム・ブランド単位。LINEアプリそのものか(`line`)、有料広告か(`line_paid`)、外部プラットフォームか(`yahoo`、`meta`)
- **medium** = そのプラットフォーム内でのサーフェス・チャンネルタイプ。どのタブ/機能を経由したか (`wallet`, `minitab`, `oa`, `lad`)

| source | medium | 意味 |
|---|---|---|
| `line` | `wallet` | LINEアプリ → Wallet Tab 経由 |
| `line` | `minitab` | LINEアプリ → MINI Tab 経由 |
| `line` | `universal_search` | LINEアプリ → Universal Search 経由 |
| `line` | `oa` | LINEアプリ → OA 経由 |
| `line_paid` | `lad` | LINE有料広告 → LAD 紙面経由 |
| `line_paid` | `wallet` | LINE有料広告 → Wallet 紙面経由 |
| `yahoo` | `yda` | Yahoo → YDA 広告経由 |

### source・medium は構造的固定値、campaign は運用的変動値

| パラメーター | 性格 | 誰が設定 | 変更頻度 |
|---|---|---|---|
| `source`, `medium` | チャンネルタイプ — 経路構造自体 | 開発時に一度設定 | ほとんど変わらない |
| `campaign` | 施策単位 — どのキャンペーンで来たか | マーケターが施策ごとに直接定義 | 施策ごとに新しく生成 |
| `content` | 画面内の詳細スロット/位置 | 開発時に設定 | モジュール構成変更時 |

実際の例:
```
line → wallet → sallycp_260530         → (null)
line → wallet → game_theme_癒やし特集   → JP+MINI_ThemeModule_A_6029
line → oa     → richmenu_260410        → minioa
```

→ `wallet`は固定。その中で**どの施策で来たか**を`campaign`で区分。新しい施策ごとにマーケターがcampaign値を新たに作成しURLに付加。

---

## ネーミング規則

- **小文字のみ**使用、許可文字: `[a-z0-9_-]`
- `-` (ハイフン): 単語区切り (例: `app-suggestions`, `point-offerwall`)
- `_` (アンダースコア): 階層・フィールド区分 (例: `app-suggestions_history`)
- 先頭/末尾の`-`/`_`禁止、連続して`--`/`__`禁止
- URLエンコード必須 (URLクエリパラメーターとして送信)
- Universal Search流入は`liff.utm_medium=universal_search`で整理。2026-06-02 Slack確認基準、既存のネーミングルールに違和感がなく使用可能というLIFFチームのコメントがあった。

**良い例:**
```
liff.utm_content=app-suggestions_history   → App Suggestionsサーフェスのhistoryスロット
liff.utm_campaign=mini_inflow-monitoring-from-wallet
liff.utm_medium=point-offerwall
liff.utm_medium=universal_search
```

**悪い例:**
```
mini__inflow
_wallet / wallet_
app--suggestions_history
```

---

## URL例

```
https://miniapp.line.me/xxxxx
  ?liff.utm_source=line
  &liff.utm_medium=wallet
  &liff.utm_campaign=cpa-launchapp_250910
  &liff.utm_content=app-suggestions_history
  &liff.utm_team=minimkt
```

Universal Search流入例:
```
https://miniapp.line.me/xxxxx
  ?liff.utm_source=line
  &liff.utm_medium=universal_search
  &liff.utm_team=mini
```

---

## 実際に使用中のUTMパラメーター (主要サーフェス)

| サービス / 流入経路 | utm_source | utm_medium | utm_team | utm_content |
|---|---|---|---|---|
| Wallet Tab > カテゴリー > アプリ | `wallet-tab:categories` | (null) | (null) | (null) |
| Wallet Tab > History / Recommend App | `wallet-tab:app-suggestions` | (null) | (null) | (null) |
| MINI App Home (MINI Tab > 2nd depth) | `line` | `mini_app_home` | (null) | `{カテゴリーprefix}_{categoryId}` |
| LINE Universal Search > MINI App/LIFF | `line` | `universal_search` | `mini` | (必要に応じて自由設定) |

---

## データ保存方法

- **収集主体**: LIFFサーバー (liff URLから`liff.utm_xxx`パラメーターをパース)
- **保存場所**: LIFFイベントログ (サーバーサイドログ)
  - 2025/09以降: `liff.utm_source`、`liff.utm_medium`、`liff.utm_campaign` → LIFFイベントログに出力
  - その後: `liff.utm_content`、`liff.utm_term`、`liff.utm_team`を追加出力 (LIFF-934, LIFF-920)
- **value追加方式**:
  - Wiki管理表に記載された値がそのままログに出力される構造で、既存のパラメーターvalue追加だけではLIFFサーバー実装作業は必要ない。
  - 技術的には任意の値の使用は可能だが、管理の乱立を防ぐためLIFFチームの確認後に管理表に反映する。
  - 特定の`トークルーム`由来であることが識別される情報が含まれない限り、過去PIA協議の基準をもとに通信秘密の観点で追加の懸念は低いとされている。
- **アクセス方法**: `liff_pro.liff_event_log_minimum_columns` テーブル
  - セッションパラメーターとしてパースされるのは`liff.utm_*` プレフィックスが付いたパラメーター
  - ⚠️ `liff.utm_source=line&liff.utm_medium=wallet` 形式はLIFFサーバー専用で、**UTSでセッションパラメーターとしてパースされない**場合がある (ボギョンさんW23スクラム確認)

---

## LIFFサーバーログ vs UTS — テーブル比較

| | LIFFサーバーログ | UTS |
|---|---|---|
| テーブル | `liff_pro.liff_event_log_minimum_columns` | `liff.uts_line_liff_v2_pi_filtered` |
| 収集主体 | LIFFサーバー | クライアント(アプリ) |
| いつ捕捉されるか | LIFFが開かれたときHTTPリクエスト時 | アプリ内画面遷移・アクション発生時 |
| 何を見るか | "どこで開かれたか" (エントリーポイント) | "ユーザーがどの経路で移動したか" (ナビゲーションフロー) |
| 経路把握方法 | URLに付いた`liff.utm_*`パラメーター | 前の画面の`screen_name` (リファラー) |
| UTMパラメーター | ✅ 確認される | ✖️ 確認されない (`liff.utm_*`未パース) |
| KPI公式テーブル | ✅ (セッション/MAU算出基準) | ✖️ |

### UTM方式とUTS方式の違い

- **LIFFサーバーログ (`liff.utm_*`)**: URLにパラメーターが明示的に付いている場合のみ確認される。パラメーターがないとnull。**実装主体はURLを生成するクライアント** (パラメーターをURLに付加する作業)。
- **UTS**: クライアントコードに直接ロギングロジックを挿入する方式。画面遷移時に前の`screen_name`をリファラーとして自動記録。パラメーターがなくても経路追跡可能だが、KPI公式テーブルと数値が一致しない。

→ **この課題の方針**: KPI数値と一致させるために`liff.utm_*`方式 (LIFFサーバーログ) を正として採用。UTSは使用しない。

---

## 実装履歴

| 日付 | 内容 | Jira |
|---|---|---|
| 2025/07/22 | LIFFサーバーにUTMパラメーター適用 (`liff.utm_source`) | LIFF-718 |
| 2025/09 | イベントログに`utm_source`, `utm_medium`, `utm_campaign` 出力 | LIFF-897 |
| 2025/09~ | イベントログに`utm_content`, `utm_term`, `utm_team` 追加出力 | LIFF-934, LIFF-920 |
| 2026/01 | MINI App HomeのLIFF URLにUTMパラメーター追加 | LIFF-1060 |
| 2026/06/02 | Universal Search流入測定用`liff.utm_medium=universal_search`追加案確認。一緒に使用する値は`liff.utm_source=line`, `liff.utm_team=mini`で整理 | Slack `team-mini_platform` thread |

---

## 関連文書

- [FY26 KPI統一 — UTMパラメーター一元化状況](../../../kyungmin/projects/プロジェクト-FY26-KPI-統一.md) (ギョンミン ローカル)
- [バックログ — Track MINI App Launch Path via UTM](../../backlog/platform/track-mini-app-launch-path-via-utm.md)
- LIFF UTMパラメーター基本ルール (LIFFチーム公式): https://wiki.workers-hub.com/display/dpp/LIFF+-+LIFF+UTM+Parameters
- liff.utmパラメーター設定状況 (サーフェス別実際の設定値管理表): https://wiki.workers-hub.com/pages/viewpage.action?pageId=4065226180
- ミニアプリ起動経路現状整理 (CBD作成, 流入経路別UTM取得状況): https://wiki.workers-hub.com/pages/viewpage.action?pageId=4025872209
- リファラー精度の問題: https://wiki.workers-hub.com/pages/viewpage.action?pageId=3533729017
- 新規値追加リクエスト: `#help-liff-mini` チャンネル
- Universal Search値追加議論: https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1780394474624199?thread_ts=1770286169.897089&cid=C08G6L1FFUJ
- LIFF UTMネーミングルール: https://wiki.workers-hub.com/display/dpp/LIFF+-+LIFF+UTM+Parameters+-+Rule
- PIA/DD参考: https://wiki.workers-hub.com/pages/viewpage.action?pageId=2911997015

---

## 実データ状況の参考 (2026-05-30基準)

> 詳細数値およびクエリ: [utm-parameter-distribution.md](../../データ-分析/쿼リ/kyungmin/utm-parameter-distribution.md)

### UTM付与率 — **全体の約1%のみUTMあり**

| utm_source | 比率 |
|---|---|
| (null — UTMなし) | **99.0%** |
| `line_paid` | 0.56% |
| `line` | 0.44% |
| `yahoo` 他 | ~0% |

### utm_medium の分布 (UTMありセッション中)

| utm_medium | 比率 | 説明 |
|---|---|---|
| `wallet` | **94%** | Wallet Tab流入 |
| `minitab` | 3.2% | MINI Tab直接流入 |
| `lad` | 1.0% | LINE広告(LAD) |
| `mini_app_home` | 0.4% | MINI App Home 2nd depth |
| `oa` | 0.3% | OA(Official Account) |
| `yda`、`email`、`display` など | ~0% | |

### utm_team (UTMありセッション中)

| utm_team | 比率 |
|---|---|
| (null) | 99.4% |
| `minimkt` | 0.6% |
| `mini_poc` | ~0% |

### 主なcontent値のパターン

- `app-suggestions_history` / `app-suggestions_favorite` — Wallet > App Suggestionsスロット
- `categories_{id}` — Wallet > カテゴリー別
- `recommended_{slot}` — MINI App Home推薦スロット
- `JP+MINI_ThemeModule_A/B_{id}` — Themeモジュール
- `featured_mini_lp`, `minioa`, `bannercarousel_top` など

### 主なcampaignパターン

- `sallycp_{YYMMDD}` — Sallyキャンペーン日付別 (`line_paid` × `minimkt`)
- `game_theme_{タイトル}` — ゲームテーマ特集モジュール
- `richmenu_{YYMMDD}` — OAリッチメニュー
- `{ゲーム名}-line-{os}` — LADゲーム広告 (`mini_poc`)
- `carousel_{メディア}{YYMM}` — Walletキャロセルバナー

### ⚠️ 非標準値実在確認

Wiki許容リストにない値が実データに存在:  
`offline`, `lp`, `print`, `poigeoa`, `Yahoo`(大文字小文字の誤り)
