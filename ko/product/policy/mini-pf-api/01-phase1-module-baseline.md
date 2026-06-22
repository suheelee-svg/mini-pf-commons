---
title: "MINI Tab Phase1 Module Baseline"
owner: Jean.sjkim
last_updated: 2026-06-17
name: "MINI Tab - Specification"
status: "release"
category: "mini-pf-api"
wikiurl: "https://wiki.workers-hub.com/pages/viewpage.action?pageId=2982655401"
---

# MINI Tab Phase1 Module Baseline

## 0. Quick Reference

| 항목 | 내용 |
| --- | --- |
| Parent Folder | `mini-pf-api` |
| Primary Source | `pageId=2982655401` |
| Keywords | `MINI Notice`, `My MINI`, `Featured MINI`, `Trending Now`, `Wallet CMS`, `metadata fallback`, `ranking tab` |
| 목적 | MINI Tab Phase1에서 MINI PF가 실제로 준비해야 하는 module baseline을 한 파일에서 찾기 |

## 1. Scenario Scope

| 항목 | 내용 |
| --- | --- |
| 시나리오 / 기능 | MINI Tab Phase1 공통 모듈 구성 |
| 목적 | Wallet Tab 기반 1-depth/2-depth에서 MINI 데이터를 어떻게 노출할지 정의 |
| 관련 기능 | General Setting / Notice / My MINI / Featured MINI / Trending Now |
| 관련 경로 / 페이지 | MINI Tab 1-depth / 2-depth / Wallet CMS / MINI API |
| 관련 플랫폼 / Surface | JP |
| 우선순위 | `P0` |

## 2. Spec Index

| Path | Page / Surface | Spec No | 항목 | 비고 |
| --- | --- | --- | --- | --- |
| General Setting | Module common | `001` | 데이터 source / fallback | CMS + MINI API |
| MINI Notice | Notice module | `002` | API + CMS dual operation | error 시 hide |
| My MINI | History/Favorite/Reco | `003` | 노출 구조와 dedupe | priority 정의 |
| Featured MINI | Featured cards | `004` | card/button/shuffle | 1-depth |
| Trending Now | Ranking/category tabs | `005` | ranking logic / title / badge | Ranking tab 특화 |

## 3. Detailed Specs

### Spec 001. 공통 데이터 소스와 fallback

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | MINI Tab module common |
| 유저 액션 / 트리거 | MINI Tab이 module 데이터를 렌더링 |
| 기본 동작 | module title은 Phase1부터 `Wallet CMS Setting`을 기준으로 관리하고, MINI PF는 내부 API와 CMS 연계를 지원 |
| 정책 | 카테고리 수정은 승인 workflow 없이 즉시 반영, 변경 이력은 server access log로 최대 1년 유지 |
| 예외 / 에러 | metadata가 비어 있으면 fallback 우선순위를 따름 |
| XLT / Message | 이름/설명은 언어 fallback 적용 |
| 비고 / History | app name은 최신 기준에서 `DPP -> i18n -> fallback`, description은 i18n 중심 |

### Spec 002. MINI Notice

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Notice module |
| 유저 액션 / 트리거 | MINI Tab 진입 시 notice 조회 |
| 기본 동작 | Wallet CMS가 일반 notice와 MINI API notice 중 source를 전환하고, MINI API 응답이 있으면 그대로 노출 |
| 정책 | icon `20x20`, text limit `18 W`, URL 있으면 arrow 표시 |
| 예외 / 에러 | MINI API error 또는 endpoint 미설정 시 module 전체를 숨김 |
| XLT / Message | alt text를 API payload에 포함 |
| 비고 / History | personalization이 필요하면 server cache `0` 운영 가능 |

### Spec 003. My MINI

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | My MINI |
| 유저 액션 / 트리거 | 유저가 MINI Tab에서 My MINI를 확인 |
| 기본 동작 | Wallet family service, Sally slot, promotional MINI, history/favorite MINI, fallback wallet shortcut을 조합 노출 |
| 정책 | UI 우선순위는 `Recommendation > Favorite > History`, API dedupe 우선순위는 `Favorite > History > Recommendation` |
| 예외 / 에러 | history/favorites가 없으면 Wallet family service 노출 |
| XLT / Message | 없음 |
| 비고 / History | family service가 MINI로 전환돼도 Wallet shortcut과 중복되지 않게 flag filtering 필요 |

### Spec 004. Featured MINI

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Featured MINI cards |
| 유저 액션 / 트리거 | Featured MINI module 진입 |
| 기본 동작 | 1-depth banner는 LP Contents에서, card list는 MINI API에서 제공 |
| 정책 | banner shuffle은 `1일 1회`, card list shuffle은 `1시간 1회`, button 노출은 CMS ON/OFF를 모든 카드에 일괄 적용 |
| 예외 / 에러 | internal release는 button OFF / landing URL 없음 |
| XLT / Message | 없음 |
| 비고 / History | real release는 모든 URL이 준비될 때만 button ON |

### Spec 005. Trending Now / Ranking Tab

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Trending Now / Ranking tab |
| 유저 액션 / 트리거 | 사용자가 Trending Now에 진입하거나 tab 전환 |
| 기본 동작 | Ranking tab은 전일 DAU 기준 상위 20개 MINI를 자동 노출하고 ranking number는 Ranking tab에서만 보여줌 |
| 정책 | cutoff는 `JST 4:00 AM`, other tabs는 `1시간 1회 shuffle`, Ranking tab은 text badge를 숨김 |
| 예외 / 에러 | description이 없는 MINI도 DAU 급상승 시 노출될 수 있음 |
| XLT / Message | Ranking tab title `Daily top trends`, 그 외 `Trending Now` |
| 비고 / History | 후속 버전에서 50개 확장과 fallback 강화 검토 |

## 4. Related Notes

- `pageId=4221883664`: MINI PF release history
- `pageId=4105837459`: MINI Tab feature update analysis
---

## 日本語訳

> 多国籍チームで参照しやすいように追加した日本語訳です。仕様判断では、上部の原文と最新の担当チーム確認を優先してください。

#MINI Tab Phase1 Module Baseline

## 0. Quick Reference

|アイテム|コンテンツ|
| --- | --- |
| Parent Folder | `mini-pf-api` |
| Primary Source | 「pageId = 2982655401」|
|キーワード「MINI Notice」、「My MINI」、「Featured MINI」、「Trending Now」、「Wallet CMS」、「metadata fallback」、「ranking tab」
|目的| MINI Tab Phase1でMINI PFが実際に準備する必要があるモジュールベースラインを1つのファイルで見つけます。

## 1. Scenario Scope

|アイテム|コンテンツ|
| --- | --- |
|シナリオ/機能| MINI Tab Phase1共通モジュール構成|
|目的| Wallet Tabベースの1-depth / 2-depthでMINIデータを公開する方法を定義します。
|関連機能| General Setting / Notice / My MINI / Featured MINI / Trending Now |
|関連パス/ページ| MINI Tab 1-depth / 2-depth / Wallet CMS / MINI API |
|関連プラットフォーム/ Surface | JP |
|優先順位「P0」|

## 2. Spec Index

| Path | Page / Surface | Spec No |アイテム|備考
| --- | --- | --- | --- | --- |
| General Setting |モジュール共通| `001` |データsource / fallback | CMS + MINI API |
| MINI Notice | Notice module | `002` | API + CMSデュアルオペレーション| error時hide |
| My MINI | History/Favorite/Reco | `003` |露出構造とデデュープpriority定義|
| Featured MINI | Featured cards | `004` | card/button/shuffle | 1-depth |
| Trending Now | Ranking/category tabs | `005` | ranking logic / title / badge | Ranking tab特化|

## 3. Detailed Specs

### Spec 001. 共通データソースとフォールバック

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | MINIタブモジュール共通|
|ユーザーアクション/トリガーMINI Tabがモジュールデータをレンダリングします。
|基本動作module title は Phase1 から `Wallet CMS Setting` に基づいて管理し、MINI PF は内部 API と CMS 連携をサポート
|ポリシー|カテゴリの変更は承認ワークフローなしで即座に反映され、変更履歴はserver access logで最大1年間維持されます。
|例外/エラー| metadataが空の場合、fallbackの優先順位に従います。
| XLT /メッセージ|名前/説明は言語fallbackを適用します。
|備考/歴史app nameは最新の基準で `DPP -> i18n -> fallback`、descriptionはi18n中心

### Spec 002. MINI Notice|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | Notice module |
|ユーザーアクション/トリガーMINI Tabに入ると通知を見る
|基本動作ウォレットCMSが一般的な情報とMINI APIの通知の間でソースを切り替え、MINI APIの応答がある場合はそのまま公開
|ポリシー| icon `20x20`、text limit `18 W`、URLがあればarrowを表示|
|例外/エラー| MINI API errorまたはendpointが設定されていないときにモジュール全体を隠す
| XLT /メッセージ| alt textをAPI payloadに含める
|備考/歴史personalizationが必要な場合はserver cache `0`を操作できます。

### Spec 003. My MINI

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | My MINI |
|ユーザーアクション/トリガーユーザーがMINI TabでMy MINIをチェック
|基本動作Wallet family service, Sally slot, promotional MINI, history/favorite MINI, fallback wallet shortcutを組み合わせ露出
|ポリシー| UI優先順位は `Recommendation> Favorite> History`、API dedupe優先順位は`Favorite> History> Recommendation` |
|例外/エラー| history/favorites がない場合 Wallet family service 露出
| XLT /メッセージ|なし
|備考/歴史family serviceがMINIに切り替えてもWallet shortcutと重複しないようにflag filteringが必要

### Spec 004. Featured MINI

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | Featured MINIカード|
|ユーザーアクション/トリガーFeatured MINI moduleエントリー|
|基本動作1-depth bannerはLP Contentsで、カードリストはMINI APIによって提供されます。
|ポリシー| banner shuffleは「1日1回」、カードリストshuffleは「1時間1回」、button露出はCMS ON/OFFをすべてのカードに一括適用
|例外/エラー| internal release は button OFF/landing URL なし
| XLT /メッセージ|なし
|備考/歴史real releaseは、すべてのURLが準備されている場合にのみbutton ON |

### Spec 005. Trending Now / Ranking Tab|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | Trending Now / Ranking tab |
|ユーザーアクション/トリガーユーザーがTrending Nowに入るかタブを切り替える
|基本動作Ranking tabは前日のDAUベースの上位20個のMINIを自動的に公開し、ranking numberはRanking tabでのみ表示されます。
|ポリシー| cutoffは `JST 4:00 AM`、other tabsは `1時間1回shuffle`、Ranking tabはtext badgeを隠す
|例外/エラー|説明のないMINIもDAUの急上昇時に公開される可能性があります。
| XLT /メッセージ| Ranking tab title `Daily top trends`、その他`Trending Now` |
|備考/歴史後続のバージョンで50の拡張とフォールバック強化を検討

## 4. Related Notes

- `pageId=4221883664`: MINI PF release history
- `pageId=4105837459`: MINI Tab feature update analysis
