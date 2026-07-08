---
title: "Search Result Phase1"
owner: Jean.sjkim
last_updated: 2026-06-17
name: "Universal search 2025"
status: "release"
category: "mini-universal-search"
wikiurl: "https://wiki.workers-hub.com/pages/viewpage.action?pageId=2462724657"
---
<!-- auto-translated: 2026-06-24 -->


# Search Result Phase1

## 0. Quick Reference

| 項目 | 内容 |
| --- | --- |
| Parent Folder | `mini-universal-search` |
| Primary Source | `pageId=2462724657`, `pageId=2418518201` |
| Keywords | `search result`, `MINI icon`, `verified`, `SLM`, `MINI App tab`, `LINE Service mixed` |
| 目的 | phase1 search resultで実際にユーザーが見るMINI結果のルールを探すこと |

## 1. Scenario Scope

| 項目 | 内容 |
| --- | --- |
| シナリオ / 機能 | Search ResultでMINI結果識別の強化 |
| 目的 | 同じ結果リスト内でMINIをより簡単に区別できるようにする |
| 関連機能 | MINI icon in result / SLM restriction |
| 関連パス / ページ | Search Result / MINI App tab |
| 関連プラットフォーム / Surface | Universal Search |
| 優先順位 | `P0` |

## 2. Spec Index

| Path | Page / Surface | Spec No | 項目 | 備考 |
| --- | --- | --- | --- | --- |
| Result Card | Search result | `001` | MINI icon 追加 | verified only |
| MINI App Tab | SLM result | `002` | phase1 SLM 制約 | LINE Service 一部混在 |

## 3. Detailed Specs

### Spec 001. Search ResultにMINI icon表示

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | Search result card |
| ユーザーアクション / トリガー | ユーザーが検索結果リストを確認 |
| 基本動作 | MINI 結果カードに `thumbnail + name + MINI icon` を一緒に表示 |
| ポリシー | phase1はverified MINIのみサポートするため、iconもverified iconのみ使用 |
| 例外 / エラー | app type 結果は既存のdownload icon維持、LINE ServiceにはMINI icon非適用 |
| XLT / Message | サーバーがXLTメッセージを見てMINIかどうかを判断 |
| 備考 / History | unverified MINI iconはphase2以降に検討 |

### Spec 002. Phase1のSLM制約

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | `MINI App` tab result |
| ユーザーアクション / トリガー | ユーザーがMINI App tabで結果を確認 |
| 基本動作 | phase1はSLM構造をそのまま使用するため、`MINI App` tab内にも一部LINE Serviceが混在する可能性 |
| ポリシー | phase1は`既存MINI Data structure維持 + SLM使用`が前提 |
| 例外 / エラー | キーワードによってはLINE Serviceが結果に混在することもある |
| XLT / Message | なし |
| 備考 / History | phase2でMINIサーバー新APIを導入してこの制約を解消するロードマップ |
---

## 日本語訳

> 多国籍チームで参照しやすいように追加した日本語要約です。仕様判断では、上部の原文と最新の担当チーム確認を優先してください。

### 概要

Search Result で MINI result を識別しやすくする phase1 spec です。

### 確認ポイント

- MINI result card には `thumbnail + name + MINI icon` を表示します。
- phase1 は verified MINI のみ対象のため、icon も verified icon のみ使います。
- app type result は既存 download icon を維持し、LINE Service には MINI icon を適用しません。
- phase1 は既存 SLM structure を使うため、`MINI App` tab 内に一部 LINE Service が混在する可能性があります。
- phase2 では MINI server new API によりこの制約を解消する roadmap です。