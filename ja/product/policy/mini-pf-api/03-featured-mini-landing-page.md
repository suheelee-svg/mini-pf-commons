<!-- auto-translated: 2026-06-24 -->

---
title: "Featured MINI 2-depth Landing Page"
owner: Jean.sjkim
last_updated: 2026-06-17
name: "MINI Tab - Specification"
status: "release"
category: "mini-pf-api"
wikiurl: "https://wiki.workers-hub.com/pages/viewpage.action?pageId=3530166269"
---

# Featured MINI 2-depth Landing Page

## 0. Quick Reference

|アイテム|コンテンツ|
| --- | --- |
| Parent Folder | `mini-pf-api` |
| Primary Source | `pageId=3530166269` |
| Related Support | `3858340339`, `3852540640`, `3858357761` |
|キーワード| `featured mini`, `landing page`, `Landpress`, `Channel Portal`, `LIFF Admin`, `See More`, `pageId` |
|目的| Featured MINIの2-depth LP操作手順と設定値を別々に探す|

## 1. Scenario Scope

|アイテム|コンテンツ|
| --- | --- |
|シナリオ/機能| Featured MINIの2-depth landing page運営|
|目的| Wallet 1-depthカードで価値の低い説明をLPで補強し、CTRと認知度を高める|
|関連機能| PickUp LP / Seasonal LP / LIFF setting / Wallet CMS handoff |
|関連パス/ページ| Featured MINI -> See More |
|関連プラットフォーム/ Surface | JP / MINI Tab |
|優先順位| `P0` |

## 2. Spec Index

| Path | Page / Surface | Spec No |アイテム|備考|
| --- | --- | --- | --- | --- |
| LP Scope | 2-depth LP | `001` | LPタイプとサポート範囲| PickUp / Seasonal |
|コンテンツモデル| Landpress Contents | `002` | Builder / Relation構造| tabs必須|
| LIFF設定| Channel Portal / Dev Console / LIAM | `003` | LIFF開通手順| 3段階 |
| Go Live | Wallet CMS | `004` | pageId + LIFF URL handoff | See More ON |

## 3. Detailed Specs

### Spec 001. LPタイプとサポート範囲

|区分|コンテンツ|
| --- | --- |
|関連ページ/ Surface | Featured MINI LP |
|ユーザーアクション/トリガー| Featured MINIカードからLPに入る|
|基本動作| `PickUp LP(常設)`と`Seasonal LP(特設)`の2種類を運営|
|ポリシー| JP優先支援, ENGは訪問者の比重に対する運用工数が大きく基本範囲ではない|
|例外/エラー| なし |
| XLT /メッセージ| ページ別コンテンツ登録|
|備考/歴史| Wallet Tabだけでは説明が足りないという問題意識から始まる|

### Spec 002. Landpress Contents構造

|区分|コンテンツ|
| --- | --- |
|関連ページ/ Surface | Landpress Contents |
|ユーザーアクション/トリガー| CBD/PM/FEがコンテンツを生成|
|基本動作| `miniapps / carousels -> sections -> tabs -> pages`の順にrelation fieldを接続してページを完成|
|ポリシー| 実際のタブUIがなくてもシステム構造上`tabs` containerは必ず生成する必要がある|
|例外/エラー| Landscapeで`A / D3 / D4`モジュール未対応|
| XLT /メッセージ| LP Contentsに直接登録|
|備考/歴史| 最終ページ作成後にrelation field再確認が必要|

### Spec 003. LIFF開通手続き

|区分|コンテンツ|
| --- | --- |
|関連ページ/ Surface | Channel Portal / Developers / LIAM Hub |
|ユーザーアクション/トリガー| LPを実際のURLで開通|
|基本動作| `Channel Portal -> Dev Console -> LIFF Admin`の順に3段階を完了する必要がある|
|ポリシー| `Full-Flex`, `Profile only`, `Module mode OFF`, `FORCED_MINI_ACTIVITY_SUPPORT=OFF`, `MINI_HISTORY_PAGE=OFF`, `Landing Page Mode=ON`, `Landing Page Env=PC-Web`, `Adaptable Color Schemes=ON`|
|例外/エラー| `TRUSTED_DOMAIN`が不足するとheader subtitle(URL)の非表示動作が壊れる可能性がある|
| XLT /メッセージ| なし |
|備考/歴史| 承認は通常2～3日要する|

### Spec 004. Go-live handoff

|区分|コンテンツ|
| --- | --- |
|関連ページ/ Surface | LP Contents publish / Wallet CMS |
|ユーザーアクション/トリガー| REAL release準備|
|基本動作| CBDがREAL contentsを公開し`pageId`を確認, FEのLIFF IDと組み合わせて最終URLを作成しWallet PMがCMSに登録|
|ポリシー| 最終URLは`https://liff.line.me/<LIFF_ID>?pageId=<pageId>`フォーマット|
|例外/エラー| pageId/endpointの不一致の場合See Moreのみ開いてページは接続されない|
| XLT /メッセージ| なし |
|備考/歴史| Wallet CMSでSee MoreをONすることが最終go-liveステップ|

## 4. Related Notes

- `pageId=3858340339`: Featured MINI contents & URLs
- `pageId=3852540640`: CBD management
- `pageId=3858357761`: enhancement notes