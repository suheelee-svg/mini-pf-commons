<!-- auto-translated: 2026-07-16 -->
---
title: "Support for OA-LIFF Dedup Removal in MyMINI"
owner: Jean.sjkim
last_updated: 2026-07-15
name: "Support for OA-LIFF Dedup Removal in MyMINI"
status: "release"
category: "mini-pf-api"
wikiurl: "https://wiki.workers-hub.com/pages/viewpage.action?pageId=3889025008"
---

# Support for OA-LIFF Dedup Removal in MyMINI

## 0. クイックリファレンス

| 項目 | 内容 |
| --- | --- |
| Source Project File | [support-for-oa-liff-dedup-removal-in-mymini.md](/Users/user/mini-pm-docs/팀공통/projects/done/support-for-oa-liff-dedup-removal-in-mymini.md) |
| Category Hub | [README.md](README.md) |
| Category | `mini-pf-api` |
| Related Core Spec | [05-history-redirection.md](05-history-redirection.md) |
| Related Release Note | [history-scope-expansion-phase-1.md](history-scope-expansion-phase-1.md) |
| Target / Release | `26.11.0` |
| Primary Source | `2026_JP_Mini Tab_MyMINI - Improvement_v26.11.0` (`pageId=3889025008`, latest checked `v349`) |
| Jira | `LIFF-1422` |
| Release Analysis | `-` |
| Expected Impact | OA-LIFF 重複ロジック削除後に全 OA-LIFF アクセス履歴表示環境をサポート |
| Keywords | `OA-LIFF dedup`、`LIFF ID x botMID`、`My MINI history`、`LIFF-1422`、`coupon`、`shopcard`、`membership`、`Kafka`、`26.11.0` |

## 1. シナリオスコープ

| 項目 | 内容 |
| --- | --- |
| シナリオ / 機能 | My MINI History で同一 OA 配下の OA-LIFF アクセス履歴を dedup せず個別履歴として表示 |
| 目的 | `Coupon`、`ShopCard`、`Membership` など同じ OA 配下の複数 OA-LIFF を使用したユーザーの実際のアクセス履歴を隠さない |
| 関連ページ / Surface | MINI Tab / My MINI / History / Recently used / OA-LIFF |
| 関連データフロー | ユーザー LIFF 操作 -> OA サーバー API 呼び出し -> Kafka 送信 -> MINI Tab History 表示 |
| 状態 | `RELEASE` / target `26.11.0` / done backfill note |

## 2. Spec Index

| Path | Page / Surface | Spec No | 項目 | 備考 |
| --- | --- | --- | --- | --- |
| History Display | My MINI History / OA-LIFF | `001` | `LIFF ID x botMID` 基準の最新 1 件表示 dedup 削除 | 全 OA-LIFF アクセス履歴を表示 |
| Data Flow | OA server API / Kafka / MINI Tab | `002` | History 記録イベントはフロント画面進入ではなく OA サーバー API 呼び出し時点基準 | 新規保存構造追加ではない |
| Scope Boundary | MyMINI API update / LIFF-1422 | `003` | 直接スコープと対象外スコープを分離 | UI labeling / Favorites / Multi-tab 除外 |
| SaaS MINI Note | OA-linked MINI operation | `004` | `SaaS MINI` は concept-only 運用メモとして維持 | 一般 MINI App 基準処理 |
| Release / QA | 26.11.0 release band | `005` | Design / Dev / QA 日程と回答基準を整理 | `LIFF-1422` 連携 |

## 3. 詳細仕様

### Spec 001. OA-LIFF History dedup 削除

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | My MINI History / OA-LIFF |
| ユーザーアクション / トリガー | ユーザーが同じ OA 配下の `Coupon`、`ShopCard`、`Membership` など複数の OA-LIFF を使用 |
| 基本動作 | As-Is では `LIFF ID x botMID` が同じであれば最新 1 件のみ表示 |
| ポリシー | To-Be では同じ OA 配下の OA-LIFF アクセス履歴も個別に表示し、dedup で非表示にしない |
| 例外 / エラー | `3rd-party LINE Login Channel LIFF` は今回のスコープから除外する方向で整理 |
| XLT / Message | なし |
| 備考 / History | Phase 1 では可読性のために dedup を適用していたが、`26.11.0` では実際のアクセス履歴保存を優先 |

#### As-Is / To-Be

| 項目 | As-Is | To-Be |
| --- | --- | --- |
| OA-LIFF History 表示基準 | `LIFF ID x botMID` が同じであれば最新 1 件のみ表示 | 同じ OA 配下の OA-LIFF アクセス履歴も個別表示 |
| 同一 OA 配下の複数サービス | 最新アクセスした 1 個のみ残る | 各アクセス履歴が残る |
| 区分方法 | dedup で重複削減 | dedup 削除 + 識別情報で種別区分 |
| 画面目的 | 可読性優先 | 実際のアクセス履歴保存優先 |

### Spec 002. History 記録イベントとデータフロー

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | OA server API / Kafka / MINI Tab History |
| ユーザーアクション / トリガー | ユーザーが OA-LIFF でサーバー呼び出しが発生する機能を利用 |
| 基本動作 | History 生成はフロント画面進入ではなく `OA サーバー API 呼び出し` を基準として理解 |
| ポリシー | データフローは `ユーザー LIFF 操作 -> OA サーバー API 呼び出し -> Kafka 送信 -> MINI Tab History 表示` で整理 |
| 例外 / エラー | dedup 削除箇所が API レベルか応答後フィルターレベルかは実装確認ポイントとして残す |
| XLT / Message | なし |
| 備考 / History | 今回の案件は新規データをさらに集めるよりも既存 dedup フィルター削除と表示ポリシー整理に近い |

### Spec 003. 実装スコープと対象外の分離

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | MyMINI API update / `LIFF-1422` |
| ユーザーアクション / トリガー | 企画、開発、QA、OA 事業チームが OA-LIFF history 表示基準を確認 |
| 基本動作 | `LIFF-1422` は My MINI API Updates on LINE `v26.11.0` の Server チケットとして管理 |
| ポリシー | 今回のポリシー基準は `OA-LIFF dedup 削除`、`識別情報伝達`、`仕様変更背景整理` に集中 |
| 例外 / エラー | `labeling UI`、`Favorites`、`Multi-tab`、`2 depth 編集`、`MY MINI Redirection Logic`、`Favorite エリアスコープ拡大`、`Top ページ移動 UX 案` は直接スコープではない |
| XLT / Message | なし |
| 備考 / History | `2026-05-19` 開発回答では工数が大きくないという判断が共有された |

### Spec 004. `SaaS MINI` 運用メモ

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | OA-linked MINI operation / My MINI policy |
| ユーザーアクション / トリガー | SaaS MINI 言及により dedup 削除スコープが拡大するか確認する場合 |
| 基本動作 | 飲食・美容 SaaS MINI はまず `一般 MINI App 基準処理` として整理 |
| ポリシー | `SaaS MINI` は今回の dedup 削除課題の直接実装スコープではなく、OA 連携アプリ処理文脈の concept-only note として維持 |
| 例外 / エラー | 重複アプリ名はまれな例外として known issue レベルのメモのみ維持 |
| XLT / Message | なし |
| 備考 / History | スコープが不必要に大きく見えないよう、運用ポリシーメモと直接実装スコープを分離 |

### Spec 005. Release band と回答基準

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | `26.11.0` MyMINI update / QA calendar |
| ユーザーアクション / トリガー | リリース状態、QA スコープ、関係者 Q&A を確認 |
| 基本動作 | `26.11.0` 基準 Design、Dev、QA 日程に合わせて管理 |
| ポリシー | リリース後の質問には `3rd-party LIFF 除外 + OA-LIFF 含む + dedup 削除 + 識別情報伝達` を基準回答として使用 |
| 例外 / エラー | Phase 2 で検討していた broader dedup removal、backfill、mapping は ROI 問題で中断した経緯のみ説明 |
| XLT / Message | なし |
| 備考 / History | Source Updated At `2026-07-15 RELEASE 状態切り替え` |

#### Release タイムライン

| Phase | Period | Note |
| --- | --- | --- |
| Policy / Design alignment | `2026-05-12~2026-06-12` | 3rd-party LIFF 除外、OA-LIFF 含む、dedup 削除方向の再整理 |
| Dev | `2026-06-15~2026-06-26` | `LIFF-1422` 基準 My MINI API update |
| QA | `2026-06-29~2026-07-13` | `26.11.0` release band QA |
| Release tracking | `2026-07-15` | done + policy backfill note 反映 |

## 4. 関連メモ

- source project: [support-for-oa-liff-dedup-removal-in-mymini.md](/Users/user/mini-pm-docs/팀공통/projects/done/support-for-oa-liff-dedup-removal-in-mymini.md)
- category hub: [README.md](README.md)
- related core spec: [05-history-redirection.md](05-history-redirection.md)
- related release note: [history-scope-expansion-phase-1.md](history-scope-expansion-phase-1.md)
- primary wiki: `https://wiki.workers-hub.com/pages/viewpage.action?pageId=3889025008`
- Jira: `LIFF-1422`
- release summary: `26.11.0` で同じ OA 配下の OA-LIFF アクセス履歴を dedup で非表示にせず、実際の使用履歴を個別 history として表示する方向で My MINI API 表示ポリシーを整理する
