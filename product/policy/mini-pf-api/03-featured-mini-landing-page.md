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

| 항목 | 내용 |
| --- | --- |
| Parent Folder | `mini-pf-api` |
| Primary Source | `pageId=3530166269` |
| Related Support | `3858340339`, `3852540640`, `3858357761` |
| Keywords | `featured mini`, `landing page`, `Landpress`, `Channel Portal`, `LIFF Admin`, `See More`, `pageId` |
| 목적 | Featured MINI의 2-depth LP 운영 절차와 설정값을 따로 찾기 |

## 1. Scenario Scope

| 항목 | 내용 |
| --- | --- |
| 시나리오 / 기능 | Featured MINI의 2-depth landing page 운영 |
| 목적 | Wallet 1-depth 카드에서 부족한 가치 설명을 LP로 보강해 CTR과 인지도를 높임 |
| 관련 기능 | PickUp LP / Seasonal LP / LIFF setting / Wallet CMS handoff |
| 관련 경로 / 페이지 | Featured MINI -> See More |
| 관련 플랫폼 / Surface | JP / MINI Tab |
| 우선순위 | `P0` |

## 2. Spec Index

| Path | Page / Surface | Spec No | 항목 | 비고 |
| --- | --- | --- | --- | --- |
| LP Scope | 2-depth LP | `001` | LP 유형과 지원 범위 | PickUp / Seasonal |
| Contents Model | Landpress Contents | `002` | Builder / Relation 구조 | tabs 필수 |
| LIFF Setting | Channel Portal / Dev Console / LIAM | `003` | LIFF 개통 절차 | 3단계 |
| Go Live | Wallet CMS | `004` | pageId + LIFF URL handoff | See More ON |

## 3. Detailed Specs

### Spec 001. LP 유형과 지원 범위

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Featured MINI LP |
| 유저 액션 / 트리거 | Featured MINI 카드에서 LP 진입 |
| 기본 동작 | `PickUp LP(상설)`와 `Seasonal LP(특설)` 두 유형을 운영 |
| 정책 | JP 우선 지원, ENG는 방문자 비중 대비 운영 공수가 커서 기본 범위가 아님 |
| 예외 / 에러 | 없음 |
| XLT / Message | 페이지별 콘텐츠 등록 |
| 비고 / History | Wallet Tab만으로는 설명이 부족하다는 문제 의식에서 시작 |

### Spec 002. Landpress Contents 구조

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Landpress Contents |
| 유저 액션 / 트리거 | CBD/PM/FE가 콘텐츠를 생성 |
| 기본 동작 | `miniapps / carousels -> sections -> tabs -> pages` 순으로 relation field를 연결해 페이지를 완성 |
| 정책 | 실제 탭 UI가 없어도 시스템 구조상 `tabs` container는 반드시 생성해야 함 |
| 예외 / 에러 | Landscape에서 `A / D3 / D4` module 미지원 |
| XLT / Message | LP Contents에 직접 등록 |
| 비고 / History | 최종 page 생성 후 relation field 재점검이 필요 |

### Spec 003. LIFF 개통 절차

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Channel Portal / Developers / LIAM Hub |
| 유저 액션 / 트리거 | LP를 실제 URL로 개통 |
| 기본 동작 | `Channel Portal -> Dev Console -> LIFF Admin` 순으로 3단계를 완료해야 함 |
| 정책 | `Full-Flex`, `Profile only`, `Module mode OFF`, `FORCED_MINI_ACTIVITY_SUPPORT=OFF`, `MINI_HISTORY_PAGE=OFF`, `Landing Page Mode=ON`, `Landing Page Env=PC-Web`, `Adaptable Color Schemes=ON` |
| 예외 / 에러 | `TRUSTED_DOMAIN` 누락 시 header subtitle(URL) 숨김 동작이 깨질 수 있음 |
| XLT / Message | 없음 |
| 비고 / History | approval은 보통 2~3일 소요 |

### Spec 004. Go-live handoff

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | LP Contents publish / Wallet CMS |
| 유저 액션 / 트리거 | REAL release 준비 |
| 기본 동작 | CBD가 REAL contents를 publish하고 `pageId`를 확인, FE의 LIFF ID와 조합해 최종 URL을 만들고 Wallet PM이 CMS에 등록 |
| 정책 | 최종 URL은 `https://liff.line.me/<LIFF_ID>?pageId=<pageId>` 형식 |
| 예외 / 에러 | pageId/endpoint 불일치 시 See More만 열리고 페이지는 연결되지 않음 |
| XLT / Message | 없음 |
| 비고 / History | Wallet CMS에서 See More를 ON하는 것이 최종 go-live 단계 |

## 4. Related Notes

- `pageId=3858340339`: Featured MINI contents & URLs
- `pageId=3852540640`: CBD management
- `pageId=3858357761`: enhancement notes
---

## 日本語訳

> 多国籍チームで参照しやすいように追加した日本語訳です。仕様判断では、上部の原文と最新の担当チーム確認を優先してください。

# Featured MINI 2-depth Landing Page

## 0. Quick Reference

|アイテム|コンテンツ|
| --- | --- |
| Parent Folder | `mini-pf-api` |
| Primary Source | 「pageId = 3530166269」|
| Related Support | 「3858340339」、「3852540640」、「3858357761」
|キーワード「featured mini」、「landing page」、「Landpress」、「Channel Portal」、「LIFF Admin」、「See More」、「pageId」
|目的| Featured MINIの2-depth LP操作手順と設定値を別々に探す

## 1. Scenario Scope

|アイテム|コンテンツ|
| --- | --- |
|シナリオ/機能| Featured MINIの2-depth landing page運営|
|目的| Wallet 1-depthカードで価値の低い説明をLPで補強し、CTRと認知度を高める
|関連機能| PickUp LP / Seasonal LP / LIFF setting / Wallet CMS handoff | REVOLVE
|関連パス/ページ| Featured MINI -> See More |
|関連プラットフォーム/ Surface | JP / MINI Tab |
|優先順位「P0」|

## 2. Spec Index

| Path | Page / Surface | Spec No |アイテム|備考
| --- | --- | --- | --- | --- |
| LP Scope | 2-depth LP | `001` | LPタイプとサポート範囲| PickUp / Seasonal |
|コンテンツモデル| Landpress Contents | `002` | Builder / Relation構造| tabs必須|
| LIFF設定| Channel Portal / Dev Console / LIAM | `003` | LIFF開通手順|ステップ3 |
| Go Live | Wallet CMS | `004` | pageId + LIFF URL handoff | See More ON |

## 3. Detailed Specs

### Spec 001. LPタイプとサポート範囲

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | Featured MINI LP |
|ユーザーアクション/トリガーFeatured MINIカードからLPに入る
|基本動作「PickUp LP（常設）」と「Seasonal LP（特設）」の2種類を運営
|ポリシー| JP優先支援、ENGは訪問者の比重に対する運用工数が大きく、基本範囲ではありません。
|例外/エラー|なし
| XLT /メッセージ|ページ別コンテンツ登録|
|備考/歴史Wallet Tabだけでは説明が足りないという問題意識から始まり

### Spec 002. Landpress Contents構造|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | Landpress Contents |
|ユーザーアクション/トリガーCBD / PM / FEがコンテンツを生成する
|基本動作`miniapps / carousels -> sections -> tabs -> pages`の順にrelation fieldをリンクしてページを完成
|ポリシー|実際のタブUIがなくても、システム構造上 `tabs` containerは必ず生成する必要があります。
|例外/エラー| Landscapeの「A / D3 / D4」モジュール未サポート|
| XLT /メッセージ| LPコンテンツに直接登録|
|備考/歴史最終ページ作成後にrelation fieldを再確認する必要があります。

### Spec 003. LIFF開通手続き

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | Channel Portal / Developers / LIAM Hub |
|ユーザーアクション/トリガーLPを実際のURLに開きます。
|基本動作`Channel Portal -> Dev Console -> LIFF Admin`の順にステップ3を完了する必要があります。
|ポリシー| 「Full-Flex」、「Profile only」、「Module mode OFF」、「FORCED_MINI_ACTIVITY_SUPPORT = OFF」、「MINI_HISTORY_PAGE = OFF」、「Landing Page Mode = ON」、「Landing Page Env = PC-Web」、「Adaptable Color Schemes = ON」
|例外/エラー| 「TRUSTED_DOMAIN」が見つからないと、ヘッダーサブタイトル（URL）の非表示動作が壊れる可能性があります。
| XLT /メッセージ|なし
|備考/歴史approvalは通常2〜3日かかります。

### Spec 004. Go-live handoff

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | LP Contents publish / Wallet CMS |マウサー
|ユーザーアクション/トリガーREAL releaseの準備
|基本動作CBDがREAL contentsをpublishして`pageId`を確認し、FEのLIFF IDと組み合わせて最終URLを作成し、Wallet PMがCMSに登録
|ポリシー|最終的なURLは `https://liff.line.me/<LIFF_ID>?pageId=<pageId>`フォーマット|
|例外/エラー| pageId / endpoint不一致の場合はSee Moreのみが開き、ページはリンクされていません。
| XLT /メッセージ|なし
|備考/歴史Wallet CMSでSee MoreをONすることが最終的なgo-liveステップ

## 4. Related Notes

- `pageId=3858340339`: Featured MINI contents & URLs
- `pageId=3852540640`: CBD management
- `pageId=3858357761`: enhancement notes
