<!-- auto-translated: 2026-07-16 -->
---
owner: kyungmin-chune
last_updated: 2026-07-15
title: OA LIFF お気に入り対応 — PM Feasibility 分析
scope: liff-server
last-reviewed: 2026-06-24
author: kyungmin (auto-generated via Repo Manager engineering scan)
---

# OA LIFF お気に入り対応 — PM Feasibility 分析

## 背景

現在のお気に入り(Favorites)機能は通常の MINI App(`liffId` 基準)のみ対応。OA LIFF 3種 (OA Coupon、Membership、Shop Card) は `basicSearchId` で識別される OA(Official Account) 単位のアプリであり、お気に入り適用の技術的可否を検討する。

---

## 現在のアーキテクチャ概要

### お気に入り (Favorites) データモデル

**テーブル**: `favorite` (MySQL、専用 datasource)

| カラム | 型 | 備考 |
|------|------|------|
| `favorite_id` | BIGINT (PK, auto-increment) | |
| `mid` | VARCHAR(33) | ユーザー LINE MID |
| `liff_id` | VARCHAR | LIFF App ID |
| `relative_url` | VARCHAR (nullable) | Phase 1 未使用、予約フィールド |
| `created_at` | DATETIME | |
| `updated_at` | DATETIME | |

- **ユニーク制約**: `(mid, liff_id)` の組み合わせが識別キー
- **インデックス**: `idx_mid_liff_id` (`countByMidForUpdate` クエリの `FORCE INDEX` ヒントで明示使用)
- **`basicSearchId` なし**: DB スキーマ、Service、Handler の全レイヤーで `basicSearchId` 未使用
- **最大件数**: `app.favorite.maxFavoritesPerUser` (デフォルト 500)
- **対応リージョン**: JP のみ (`LIFF_FAVORITE_FEATURE_SUPPORTED_REGION`)

**主要ファイル**:
- `server/src/main/kotlin/storage/db/favorite/FavoriteRepository.kt`
- `server/src/main/kotlin/service/FavoriteService.kt`
- `server/src/main/kotlin/thrift/handler/FavoriteHandler.kt`

### Favorites Thrift API

```
getFavoriteData(GetFavoriteDataRequest)  → GetFavoriteDataResponse
storeFavoriteData(StoreFavoriteDataRequest)
```

両 API とも `targetUrl` (liff.me 永久リンク) を受け取り、サーバーが `permanentLinkService.extractLiffIdOrThrow(targetUrl)` で `liffId` を抽出。**`basicSearchId` パラメーターなし。**

### Feature Flag ゲーティング

`isFavoriteAllowed` 条件 (LiffViewRequestHandler.kt:782–786):
1. リージョン = JP
2. LIFF エンティティに `MINI_FAVORITE` (dbCode: `"MF"`) Feature Flag が設定されている
3. モジュールモードでない
4. ビュータイプがお気に入り許可

OA LIFF は別経路 (`OaLiffHistoryService`) で処理されており、`MINI_FAVORITE` フラグチェックが適用されない。

---

## OA LIFF アーキテクチャ (History 基準)

OA LIFF は `basicSearchId` または `botMid` で進入し、History 機能のみ現在特別処理されている。

### データフロー

```
クライアント → POST /-/test/oa-liff-history
  {userMid, basicSearchId (または botMid), liffId, url}
    ↓
OaLiffHistoryService.sendOaLiffUsageEvent()
  basicSearchId → oaInternalDataRepository.findByBasicSearchId()
               → botMid 解決 (write 時点で変換、basicSearchId は保存しない)
    ↓
Kafka OaLiffUsageEvent {userMid, botMid, liffId, url}
    ↓
Decaton Processor → Redis MiniHistory {liffId, url, botMid}
```

### `basicSearchId` の役割

- `oa_internal_data` テーブルで `botMid` の公開代替識別子
- クライアントに `botMid`(個人情報) の代わりに `basicSearchId` を公開
- App Suggestion の de-dupe キー: `"oa-liff:${bot.basicSearchId}"`
- 同じ OA を異なる `liffId` でアクセスしても 1 つの History 項目に統合

### `oa_internal_data` テーブル

| フィールド | 備考 |
|------|------|
| `botMid` (PK) | OA 識別子 |
| `bot_metadata` (JSON) | `basicSearchId`、`displayName`、`statusMessage`、`profileImageUrl`、`isProhibit` を含む |

**注意**: `findByBasicSearchId()` クエリに DB インデックスなし (コードコメントに "slow, for test purposes only" と明記)。

**主要ファイル**:
- `server/src/main/kotlin/service/OaLiffHistoryService.kt`
- `server/src/main/kotlin/service/MiniAppSuggestionService.kt`
- `server/src/main/kotlin/storage/db/liff/OaInternalDataRepository.kt`
- `common/redis/src/main/kotlin/repository/MiniHistoryRepository.kt`

---

## Feasibility 判断

### 可否

**技術的には可能だが、相当なスキーマ・サービス変更が必要。**

現在のお気に入りと OA LIFF History は独立したアーキテクチャ。両機能を連携するには複数レイヤーの変更が必要。

### 必要な変更

| レイヤー | 変更内容 | 難易度 |
|--------|----------|--------|
| **DB スキーマ** | `favorite` テーブルに `basic_search_id` カラム追加；ユニーク制約を `(mid, liff_id, basic_search_id)` に変更 (または OA 専用テーブル分離) | 中 |
| **`FavoriteRepository`** | `existsByMidAndLiffId`、`deleteByMidAndLiffId` クエリに `basicSearchId` パラメーター追加 | 低 |
| **`FavoriteService`** | `addFavorite`、`removeFavorite`、`isUserLiffFavorite` シグネチャに `basicSearchId?: String` 追加 | 低 |
| **`FavoriteHandler` (Thrift)** | `targetUrl` から `liffId` のみ抽出する現在方式 → OA LIFF の場合 `basicSearchId` も一緒に受け取る方式にプロトコル変更 | 中 |
| **`MiniAppSuggestionService`** | FAVORITE タイプの `buildSuggestion` 経路に OA LIFF 分岐追加 — `basicSearchId` で `botMid` 解決後 `AppSuggestion.Bot` 生成 | 中 |
| **Feature Flag** | OA LIFF お気に入り専用 Feature Flag 追加 (または `MINI_FAVORITE` フラグ再利用) | 低 |
| **`oa_internal_data` インデックス** | `basicSearchId` へのお気に入り追加/確認経路ができる場合、`bot_metadata.basicSearchId` インデックス必須 — 現在なし | 中 |

### リスクと考慮事項

1. **インデックスなしの basicSearchId 検索 (High Risk)**: `findByBasicSearchId()` にインデックスなし。お気に入り追加/確認 API はユーザーアクションで直接呼ばれるため、パフォーマンス問題が発生しうる。**インデックス追加またはカラム分離が必須。**

2. **OA LIFF liffId の 1:N 関係**: 同じ OA(botMid) に複数の liffId がマッピングされることがある。History では `basicSearchId` で de-dupe 処理しているが、お気に入りでも同じ de-dupe ポリシーが必要かを決定する必要がある。

3. **Thrift プロトコル変更**: `GetFavoriteDataRequest` / `StoreFavoriteDataRequest` への新規フィールド追加は下位互換だが、クライアント(LINE App) で `basicSearchId` も送信するよう変更が必要 → iOS/Android リリース日程連動。

4. **`relative_url` フィールドの活用可能性**: `relative_url` は現在 Phase 1 未使用の予約フィールド。OA LIFF URL の保存に再利用可能かを検討する余地がある。

5. **`MINI_FAVORITE` Feature Flag**: 現在は LIFF エンティティ基準。OA LIFF にはこのフラグがない可能性が高いため、OA LIFF お気に入り許可を別途ゲーティングで管理する必要がある場合がある。

---

## PM 結論

| 項目 | 内容 |
|------|------|
| **技術的可否** | 可能 (アーキテクチャ拡張が必要) |
| **工数規模推定** | Server 中規模 (スキーママイグレーション含む 2〜3 Sprint) + クライアント変更必要 |
| **ブロッカー** | ① クライアントで `basicSearchId` をお気に入り API で伝達するサポート ② `oa_internal_data` basicSearchId インデックス |
| **事前決定必要** | OA LIFF のお気に入り単位を `basicSearchId`(OA 単位) にするか `liffId`(アプリ単位) にするか |
| **参考 History 実装** | `OaLiffHistoryService.kt` — basicSearchId → botMid 変換パターンが再利用可能 |
