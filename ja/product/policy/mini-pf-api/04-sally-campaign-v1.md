---

title: "Sally Campaign v1 Support" owner: Jean.sjkim last_updated: 2026-06-17 name: "MINI Tab - Specification" status: "release" category: "mini-pf-api" wikiurl: "https://wiki.workers-hub.com/pages/viewpage.action?pageId=3633675032"

---
<!-- auto-translated: 2026-06-24 -->


# Sally Campaign v1 サポート

## 0. Quick Reference

| アイテム | コンテンツ |
| --- | --- |
| Parent Folder | `mini-pf-api` |
| Primary Source | `pageId=3633675032` |
| キーワード | `sally`, `subEventId`, `participation API`, `POST`, `3001`, `1008`, `1012`, `consent` |
| 目的 | Sally v1でMINIの流入をミッション完了として扱うためのルールを単独の文書として見つける |

## 1. Scenario Scope

| アイテム | コンテンツ |
| --- | --- |
| シナリオ / 機能 | Sally Campaign MINI mission 連動 |
| 目的 | Sallyの流入をMINI DAUの増加とウォレットリワード支払いにリンクする |
| 関連機能 | URL parameter / POST participation API / consent pass-through |
| 関連パス / ページ | Wallet Sally page -> MINIアプリ/ファミリーサービス |
| 関連プラットフォーム / Surface | JP |
| 優先順位 | `P0` |

## 2. Spec Index

| Path | Page / Surface | Spec No | アイテム | 備考 |
| --- | --- | --- | --- | --- |
| Inflow | Campaign URL | `001` | `subEventId`ベースのインフロー判別 | パラメータの有無 |
| Mission Completion | Consent / Access | `002` | 完了定義 | URLハンドオフ基準 |
| Participation API | Wallet API | `003` | POST only / duplicate 3001 | GETを削除 |
| Edge Cases | エラーハンドリング | `004` | timeout / invalid id / multi-device | コードベース |

## 3. Detailed Specs

### Spec 001. Campaign inflow 判別

| 区分 | コンテンツ |
| --- | --- |
| 関連ページ / Surface | Sally -> MINI URL |
| ユーザーアクション / トリガー | ユーザーがSally campaignでMINIをタップ |
| 基本動作 | URLに `liff.campaign_sub_event_id={mission ID}`が含まれている場合は、campaign inflowと見なされます |
| ポリシー | MINI PFはパラメータを変更せずに抽出してWallet APIに渡します |
| 例外 / エラー | `subEventId`がない場合は自然インフロー |
| XLT / メッセージ | なし |
| 備考 / 歴史 | `subEventType = MINI_APP_MISSION`前提 |

### Spec 002. Mission完了定義

| 区分 | コンテンツ |
| --- | --- |
| 関連ページ / Surface | Consent screen / MINIメインページ |
| ユーザーアクション / トリガー | ユーザーがconsentを通過し、MINIに入る |
| 基本動作 | MINIアプリは `1)consent同意 2)ターゲットURLがLINE Clientに正常に配信された時点`を完了と見ます |
| ポリシー | すでにconsentを終えたユーザーは、同意画面がなくても`subEventId`だけあれば同じようにPOSTを送る |
| 例外 / エラー | 実際の最初の画面レンダリングはMINI PF BEが不明であるため、完了判断基準から除外されます |
| XLT / メッセージ | なし |
| 備考 / 歴史 | Family ServiceはconsentなしでURL handoffのみで完了 |

### Spec 003. Participation API 呼び出し

| 区分 | コンテンツ |
| --- | --- |
| 関連ページ / Surface | Wallet Mission Participate API |
| ユーザーアクション / トリガー | ミッション完了条件を満たす |
| 基本動作 | 辞書GETチェックなしでWalletのPOST participation APIを呼び出す |
| ポリシー | Walletがデュプリケートを決定し、`3001`はMINI PFが重複して無視されます |
| 例外 / エラー | 重複していない場合、ウォレットはスタンプ/ポイントを与えます |
| XLT / メッセージ | なし |
| 備考 / 歴史 | “Check Participated GET”は最終仕様から削除 |

### Spec 004. Edge case

| 区分 | コンテンツ |
| --- | --- |
| 関連ページ / Surface | Campaign participation |
| ユーザーアクション / トリガー | consent後drop、timeout、invalid id、マルチデバイスアクセス |
| 基本動作 | consent後にURL handoffまで成功すると、画面レンダリングを確認できなくてもsuccessで処理 |
| ポリシー | timeout/errorでmain screenエントリに失敗した場合は未完了、refresh後に成功すると完了 |
| 例外 / エラー | expired campaign=`1008`, invalid `subEventId`=`1012` は natural inflow, 同じ MID の multi-device は duplicate |
| XLT / メッセージ | なし |
| 備考 / 歴史 | Wallet serverがエリジビリティとデュプリケーションの最終判断主体 |