<!-- auto-translated: 2026-06-24 -->

---
title: "History Expansion (LIFF 5件追加)"
owner: Jean.sjkim
last_updated: 2026-06-17
name: "History Expansion (LIFF 5件追加)"
status: "release"
category: "mini-pf-api"
wikiurl: "https://wiki.workers-hub.com/display/CommunicationCompany/LINE+MINI+PF_MINI+Tab+History+Expansion+-+Specification"
---

# History Expansion (LIFF 5件追加)

## 0. Quick Reference

| 項目 | 内容 |
| --- | --- |
| Source Project File | [history-expansion-liff-5.md](/Users/user/mini-pm-docs/팀공통/projects/done/history-expansion-liff-5.md) |
| Category Hub | [README.md](README.md) |
| Category | `mini-pf-api` |
| Related Core Spec | [05-history-redirection.md](05-history-redirection.md) |
| Target / Release | `26.5.0` |
| Date Range | `2026-03-01 ~ 2026-04-23` |
| Primary Link | `https://wiki.workers-hub.com/display/CommunicationCompany/LINE+MINI+PF_MINI+Tab+History+Expansion+-+Specification` |
| Release Analysis | `https://wiki.workers-hub.com/display/DataI/%5B2026-05%5D%5BApp+Update%5D+MINI+%7C+History+Expansion+in+My+MINI+Phase+2` |
| Expected Impact | - |
| Keywords | `history expansion`, `My MINI`, `LIFF`, `coverage` |

## 1. Scenario Scope

| 項目 | 内容 |
| --- | --- |
| シナリオ / 機能 | My MINI history coverage expansion for additional LIFF apps |
| 目的 | MY MINI ヒストリーカバレッジ拡大 — OA LIFF 3件に続き追加5件配布 |
| 関連ページ / Surface | My MINI / History / LIFF / Feature Flag |
| 関連範囲 | - |
| 状態 | `RELEASE` / target `26.5.0` / done backfill note |

## 2. Spec Index

| Path | Page / Surface | Spec No | 項目 | 備考 |
| --- | --- | --- | --- | --- |
| Source Section | My MINI / History / LIFF / Feature Flag | `001` | 目的 | MY MINI ヒストリーカバレッジ拡大 — OA LIFF 3件に続き追加5件配布 |
| Source Section | My MINI / History / LIFF / Feature Flag | `002` | リリース | リリース完了: 2026-04-23 |
| Source Section | My MINI / History / LIFF / Feature Flag | `003` | リリース効果分析 | 分析ウィキ: Phase 2 分析ウィキ |
| Source Section | My MINI / History / LIFF / Feature Flag | `004` | 3rd Party LIFF ヒストリー除外方針確定 | 確定日: 2026-05-13 |

## 3. Detailed Specs

### Spec 001. 目的

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | My MINI / History / LIFF / Feature Flag |
| ユーザーアクション / トリガー | My MINI history coverage expansion for additional LIFF apps 範囲機能を整理または確認する時 |
| 基本動作 | MY MINI ヒストリーカバレッジ拡大 — OA LIFF 3件に続き追加5件配布 |
| ポリシー | source section 参照 |
| 例外 / エラー | なし |
| XLT / メッセージ | なし |
| 備考 / History | target `26.5.0` / Mini_History CTR 5.1%(-0.0%p), My MINI CTR 23.5%(-1.2%p), MINI AU 624.8K(-2.6%); LIFF 5種類シェア0.1%と影響制限、サービス追加のみではCTR改善… |

#### Source Highlights

MY MINI ヒストリーカバレッジ拡大 — OA LIFF 3件に続き追加5件配布

### Spec 002. リリース

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | My MINI / History / LIFF / Feature Flag |
| ユーザーアクション / トリガー | 配布時点、rollout条件、後続運営履歴を確認する時 |
| 基本動作 | リリース完了: 2026-04-23 |
| ポリシー | source section 参照 |
| 例外 / エラー | なし |
| XLT / メッセージ | なし |
| 備考 / History | target `26.5.0` / Mini_History CTR 5.1%(-0.0%p), My MINI CTR 23.5%(-1.2%p), MINI AU 624.8K(-2.6%); LIFF 5種類シェア0.1%と影響制限、サービス追加のみではCTR改善… |

#### Source Highlights

- リリース完了: 2026-04-23

### Spec 003. リリース効果分析

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | My MINI / History / LIFF / Feature Flag |
| ユーザーアクション / トリガー | release後の成果と影響度を確認する時 |
| 基本動作 | 分析ウィキ: Phase 2 分析ウィキ |
| ポリシー | 分析基準: JP / Android only, Before 2026-04-02~04-21, After 2026-04-23~05-12 / My MINI > Mini_History CTR: 5.1%, Before比 -0.0%pで有意な変化なし |
| 例外 / エラー | 新規LIFF 5種類CTR: 2.3%; ただし日平均View 4.6K, Click 0.1K, 全体シェア0.1%水準で全体指標の寄与度は限定的 |
| XLT / メッセージ | なし |
| 備考 / History | target `26.5.0` / Mini_History CTR 5.1%(-0.0%p), My MINI CTR 23.5%(-1.2%p), MINI AU 624.8K(-2.6%); LIFF 5種類シェア0.1%と影響制限、サービス追加のみではCTR改善… |

#### Source Highlights

- 分析ウィキ: [Phase 2 分析ウィキ](https://wiki.workers-hub.com/display/DataI/%5B2026-05%5D%5BApp+Update%5D+MINI+%7C+History+Expansion+in+My+MINI+Phase+2)
- 分析基準: `JP / Android only`, `Before 2026-04-02~04-21`, `After 2026-04-23~05-12`
- `My MINI > Mini_History CTR`: `5.1%`, Before比 `-0.0%p`で有意な変化なし
- 新規 `LIFF 5種類` CTR: `2.3%`; ただし日平均 `View 4.6K`, `Click 0.1K`, 全体シェア`0.1%`水準で全体指標の寄与度は限定的
- `My MINI` 全体CTR: `23.5%`, Before比 `-1.2%p`
- `MINI AU`: 日平均 `624.8K`, Before比 `-2.6%`
- 示唆: サービス追加のみでは `My MINI CTR` 改善に限界があり、その後は露出構造やクリック誘導方式の改善など他のアプローチが必要

### Spec 004. 3rd Party LIFF ヒストリー除外方針確定

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | My MINI / History / LIFF / Feature Flag |
| ユーザーアクション / トリガー | 該当機能の動作ルールや運営方針を設計・検討する時 |
| 基本動作 | 確定日: 2026-05-13 |
| ポリシー | 決定: 3rd Party LIFF(LINE Login Channel 基盤 LIFF)を MINI Tab ヒストリーから除外 / 同意: 山崎氏(MINI Tab PO) + 岡本氏同意完了 |
| 例外 / エラー | 決定: 3rd Party LIFF(LINE Login Channel 基盤 LIFF)を MINI Tab ヒストリーから除外 |
| XLT / メッセージ | なし |
| 備考 / History | target `26.5.0` / Mini_History CTR 5.1%(-0.0%p), My MINI CTR 23.5%(-1.2%p), MINI AU 624.8K(-2.6%); LIFF 5種類シェア0.1%と影響制限、サービス追加のみではCTR改善… |

#### Source Highlights

- **確定日**: 2026-05-13
- **決定**: 3rd Party LIFF(LINE Login Channel 基盤 LIFF)を MINI Tab ヒストリーから除外
- **同意**: 山崎氏(MINI Tab PO) + 岡本氏同意完了
- **根拠**: ① CPデータ同意未取得 ② Apple審査リスク ③ 上位KPIに有意な影響を与えにくいトラフィック規模 (Phase 1 分析: View user 30~50名/日, Click user 5名未満/日)
- Phase 1 分析で確認した5件(LIFF #7/#12/#20/#21/#25) Feature Flag OFF 完了 (小林さん)

_最終確認: 2026-05-19_

## 4. Related Notes

- category hub: [README.md](README.md)
- source project: [history-expansion-liff-5.md](/Users/user/mini-pm-docs/팀공통/projects/done/history-expansion-liff-5.md)
- related core spec: [05-history-redirection.md](05-history-redirection.md)
- primary wiki: `https://wiki.workers-hub.com/display/CommunicationCompany/LINE+MINI+PF_MINI+Tab+History+Expansion+-+Specification`
- release analysis: `https://wiki.workers-hub.com/display/DataI/%5B2026-05%5D%5BApp+Update%5D+MINI+%7C+History+Expansion+in+My+MINI+Phase+2`
- release summary: Mini_History CTR 5.1%(-0.0%p), My MINI CTR 23.5%(-1.2%p), MINI AU 624.8K(-2.6%); LIFF 5種類シェア0.1%と影響制限、サービス追加のみではCTR改善限界確認
- jira: -
---

## 日本語訳

> 多国籍チームで参照しやすいように追加した日本語要約です。仕様判断では、上部の原文と最新の担当チーム確認を優先してください。

### 概要

My MINI history の対象範囲を追加 LIFF 5件へ広げた release note です。OA LIFF 3件に続く coverage expansion として整理されています。

### 確認ポイント

- 対象 Surface は My MINI、History、LIFF、Feature Flag です。
- リリース完了日は `2026-04-23` です。
- 効果分析では Mini_History CTR `5.1%`、My MINI CTR `23.5%`、MINI AU `624.8K` が記録されています。
- 追加 LIFF 5件の比率は全体の約 `0.1%` で、単純なサービス追加だけでは CTR 改善効果は限定的と判断されています。
- `2026-05-13` に 3rd Party LIFF は MINI Tab history から除外する方針が合意されています。