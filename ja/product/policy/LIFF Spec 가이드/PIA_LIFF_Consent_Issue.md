<!-- auto-translated: 2026-06-24 -->

# PIA Issue: LIFF CP 정보이용 동의 미취득 문제

## 参照文書
- **PIA整理Wiki**: https://wiki.workers-hub.com/pages/viewpage.action?pageId=4105833219
- **PIA相談Slack**: https://group-workers-hub.slack.com/archives/C060CRYGM0V/p1778550444736359?thread_ts=1777357425.641329&cid=C060CRYGM0V
- **Dev.議論Thread**: https://group-workers-hub.slack.com/archives/C08P8RNNJLE/p1778552090844329?thread_ts=1776911111.898189&cid=C08P8RNNJLE
- **Product 2-aチームThread**: https://group-workers-hub.slack.com/archives/C0AK2BBRAAD/p1778550813368329
- **最初に発見された契機**: MY MINI History Redirection Logic spec (pageId=3365002101)

---

## 現在の結論 (2026-05)

### 1) MY MINI LIFF 5種
- **Flag OFFで対応可能** → 実務上問題なし
- 別途PIA未実施だったがspec out確定で解消

### 2) Redirection
- **LIFFをロジックから除外して進めれば問題なし**
- MINI App(ミニアプリ)のみ`liff.preferCachedInstance=true`適用対象として進める

### 3) 未解決の課題 — MultiTab
- RedirectionでPIAが問題にした基準: **"特定CPと通信した文脈を含むデータを使用しているか"**
- morikubo-san(Dev.)の確認結果: **MultiTabも内部的にLIFF ID + cached instance識別子(session IDに相当する値)をマッチング**してキャッシュ存在の判断及び再開を実施
- よって、Redirectionと同様のロジックがMultiTabにも存在し、**MultiTabでLIFFセッションを表示することが同じPIA基準で問題になる可能性がある**
- Seki-san(PIA担当)も"MultiTabの詳細はまだ追いきれていない"と認める → **未確認状態**

---

## 核心問題の要約

**LIFFのCP(Content Provider)から"通信の秘密"に関する同意を全く取得していない状態。**

### PIA判断基準 (Seki-san, 2026-05確認)
- データがどこで生成されたか(client vs. server)は判断基準では**ない**
- **"特定通信(ユーザー↔CP)と連携して使用されたデータか"**が基準
  - 例: "このユーザーがスターバックスLIFFで最後に見たページ" = 特定通信と連携 → 通信の秘密に該当
  - 例: プロフィールのユーザーID = 特定通信と未連携 → 通信の秘密に非該当
- Session IDがclient生成かserver生成かにかかわらず、**そのデータが特定CPとの通信文脈を含む場合**規制対象

### LIFF接続フローでの境界線 (Seki-san, 2026-05追加確認)

morikubo-sanが提案したLIFF接続フローに基づきSeki-sanが境界線を明確化:

```
1. ユーザーがLINE app内でLIFF URLタップ
2. LINE appがURLをパース → LIFF IDを抽出
3. LIFF IDでLYサーバーにLIFFアプリの設定をリクエスト
4. entryURL取得
5. entryURLをWebViewにロード
6. ユーザーがCPコンテンツを利用
```

> **通信の秘密境界線はStep 1と2の間**

| Step | LYの役割 | 通信の秘密 |
|------|--------|-----------|
| 1 (LYページでタップ) | 通信の**当事者** | 非該当 (やや攻撃的解釈だが許容) |
| 2以降 (LIFF ID抽出 ~ CP接続) | 通信の**媒介者** | **該当** |

### 実装方式とPIA判断の関係 (2026-05追加確認)

- **サーバーにユーザー接続履歴が保存され機能に活用** → 確実にNG (例外適用不可)
- **Client内部にのみ閉じたデータを活用** → リスクあり、社内調整・意思決定が必要 (MultiTabの前例)
- Seki-san発言: *"接続履歴URLがClient内にのみ保存されLYサーバーに送信されない性質なら — 可能性は一定部分ある (個人的には高いと思うが確約不可)"*

→ 現在RedirectionがNGである直接的な理由は**MY MINI History自体がLYサーバーに保存されたユーザー接続履歴**であり、BEがその履歴に基づいてパラメータを注入する構造であるため。

### 開発実装観点チェックポイント (LIFF関連機能企画時)

> **"この機能が動作するために、ユーザーがどのLIFF(CP)に接続したかをLYが知る必要があるか？"**

- **YES + サーバーにデータ存在** → 確実にNG、PIA検討必須
- **YES + Clientにのみ閉じている** → MultiTabのように社内調整プロセス必要
- **NO** → 原則問題なし

---

## 同意状況

| 対象 | CP同意 | 備考 |
|------|--------|------|
| MINI App (ミニアプリ) | **O** (取得済み) | 全てのMINI Appで処理可能 |
| LIFF | **X** (未取得) | CP同意なし → 原則的に不可 |
| to-Cユーザー (LIFF) | 混在 | 同意したユーザーにのみ提供可能 |

---

## PIA最終判断 (Seki-san, 2025-05)

- **MINI App**: 全体的に実施可能
- **LIFF**:
  - to-Cユーザーが同意した場合 → 当該ユーザーにのみ提供可能
  - to-Cユーザーが同意しない場合 → 提供不可

---

## FeatureごとのPIA対応履歴

| Feature | PIA結果 | 通信の秘密該当 | 通過/NG根拠 |
|---------|---------|--------------|-----------|
| MY MINI LIFF 5種 (Phase 1) | N/A (未実施) | — | 単純表示でアクティブな処理なしとして処理 |
| MY MINI LIFF Backfill (Phase 2) | DONE ✅ | O | 別途PIA実施、通過 |
| OA LIFF (クーポン/ショーカード/メンバーシップ) | DONE ✅ | 該当なし | LY自社面(自社面) → 通信当事者条件未達 |
| MultiTab | DONE ✅ | O (URL等4データ) | クライアント内でのみ保管、LYサーバー未送信 → 侵害なし |
| MY MINI Redirection | NG ❌ | O | LIFF CP同意未取得 + 特定通信文脈データ使用 |

---

## MultiTabとRedirectionの比較

| # | | Multi Tab | MY MINI Redirection |
|---|---|-----------|-------------------|
| 1 | **機能目的** | "このWebViewが今開かれているか" (アプリ状態管理) | "ユーザーがこのCPに最後にどこにいたか" (接続履歴復元) |
| 2 | 識別子 | WebView Instance Reference (OSメモリポインタ) | LIFF Session ID (クライアント内部生成、サーバー未連携) |
| 3 | **マッチングに使われるLIFF ID出所** | クライアント内部 (今開かれているタブ) | **LYサーバーに保存されたユーザー接続履歴** |
| 4 | マッチング処理位置 | クライアント | クライアント |
| 5 | 通信の秘密該当データ存在 | ✅ URL, スクリーンショット | ✅ LIFF URL (接続履歴) |
| 6 | 端末内閉じられた例外適用 | ✅ クライアント内でのみ保管 → 例外適用可能 | ❌ 出所が既にLYサーバー |
| 7 | **"ユーザーがCPに接続した事実"をLYが活用しているか** | ❌ 知らなくても動作 | ✅ **知っていないと動作しない** |
| 8 | PIA結果 | ⚠️ リスク考慮し社内調整で通過 | ❌ NG |

> **核心論点:** morikubo-sanは"マッチング処理位置(クライアント)"が同じなので同一だと主張したが、PIAは"マッチングに使われるデータの出所"が異なると判断。クライアントで処理してもその材料がLYサーバー履歴由来であればNG。

> ※ Dev.(morikubo-san)確認: MultiTabも内部的にLIFF ID + cached instance識別子マッチングを実行。ただしそのLIFF IDはクライアント内部(現在開いているタブ)から取得するもので、LYサーバー履歴基盤ではない。
> ※ MultiTabは"リスクを含む社内調整・意思決定を経て通過"したものであり、完全にクリーンなケースではない。Seki-sanはMultiTab詳細をまだ完全に確認できていない状態(「まだ追いきれていない」) → ③番再検討予定。

---

## 解決方向 (PIA提案)

1. **LIFF CPからの同意を新たに取得** (日本ミニアプリ事業部管理領域)
2. **同意取得対象/Flowのみ技術的に許可**、未取得経路は遮断 + 監査体制構築

---

## MINI PFに与える影響

**この問題はLIFF ID/Session IDを活用するすべてのMINI PF specに共通制約として影響する。**

今後以下のようなspec企画時に必ずLIFF含有をまず確認しなければならない:
- セッション/状態復元関連機能
- LIFF ID基盤個人化/フィルタリングロジック
- LIFF Session情報を参照するBE処理

**企画段階チェック質問:**
> "この機能が動作するために、ユーザーがどのLIFF(CP)に接続したかをLYが知る必要があるか？"
- YES + LYサーバーに履歴データ存在 → **即座にPIA検討必要、高い確率でNG**
- YES + クライアント内にのみ閉じている → **社内調整プロセス必要 (MultiTab前例参考)**
- NO → 原則問題なし

---

## 関連Jira
- PRIVACY-3635 (Smart Gate申請時自動生成、現在Close予定)
- CONSULTINGDD-279
