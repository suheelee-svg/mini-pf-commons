<!-- auto-translated: 2026-06-26 -->

---
title: OA LIFF お気に入り対応 — PM Feasibility 分析
scope: liff-server
last-reviewed: 2026-06-24
author: kyungmin (auto-generated via Repo Manager engineering scan)
---

# OA LIFF お気に入り対応 — PM Feasibility 分析

## 背景

現在、お気に入り（Favorites）機能は通常の MINI App（`liffId` 基準）のみ対応。OA LIFF 3種（OA Coupon、Membership、Shop Card）は `basicSearchId` で識別される OA（Official Account）単位のアプリであり、お気に入りの適用可否を技術的に検討した。

---

## 現在のアーキテクチャ概要

### お気に入り（Favorites）データモデル

**テーブル**: `favorite`（MySQL、別datasource）

| カラム | 型 | 備考 |
|------|------|------|
| `favorite_id` | BIGINT (PK, auto-increment) | |
| `mid` | VARCHAR(33) | ユーザー LINE MID |
| `liff_id` | VARCHAR | LIFF App ID |
| `relative_url` | VARCHAR (nullable) | Phase 1 未使用、予約フィールド |
| `created_at` | DATETIME | |
| `updated_at` | DATETIME | |

- **ユニーク制約**: `(mid, liff_id)` の組み合わせが識別キー
- **インデックス**: `idx_mid_liff_id`（`countByMidForUpdate` クエリの `FORCE INDEX` ヒントで明示使用）
- **`basicSearchId` なし**: DBスキーマ・Service・Handler の全レイヤーで `basicSearchId` 未使用
- **最大件数**: `app.favorite.maxFavoritesPerUser`（デフォルト 500）
- **対応リージョン**: JP のみ（`LIFF_FAVORITE_FEATURE_SUPPORTED_REGION`）

**主要ファイル**:
- `server/src/main/kotlin/storage/db/favorite/FavoriteRepository.kt`
- `server/src/main/kotlin/service/FavoriteService.kt`
- `server/src/main/kotlin/thrift/handler/FavoriteHandler.kt`

### Favorites Thrift API

```
getFavoriteData(GetFavoriteDataRequest)  → GetFavoriteDataResponse
storeFavoriteData(StoreFavoriteDataRequest)
```

両 API とも `targetUrl`（liff.me 永久リンク）を受け取り、サーバーが `permanentLinkService.extractLiffIdOrThrow(targetUrl)` で `liffId` を抽出。**`basicSearchId` パラメーターなし。**

### Feature Flag ゲーティング

`isFavoriteAllowed` 条件（LiffViewRequestHandler.kt:782–786）:
1. リージョン = JP
2. LIFF エンティティに `MINI_FAVORITE`（dbCode: `"MF"`）フィーチャーフラグが設定済み
3. モジュールモードではない
4. ビュータイプがお気に入り許可

OA LIFF は別経路（`OaLiffHistoryService`）で処理されており、`MINI_FAVORITE` フラグチェックが適用されない。

---

## OA LIFF アーキテクチャ（History 基準）

OA LIFF は `basicSearchId` または `botMid` で遷移し、History 機能においてのみ現在特別処理されている。

### データフロー

```
クライアント → POST /-/test/oa-liff-history
  {userMid, basicSearchId (または botMid), liffId, url}
    ↓
OaLiffHistoryService.sendOaLiffUsageEvent()
  basicSearchId → oaInternalDataRepository.findByBasicSearchId()
               → botMid 解決（write 時点で変換、basicSearchId は保存しない）
    ↓
Kafka OaLiffUsageEvent {userMid, botMid, liffId, url}
    ↓
Decaton Processor → Redis MiniHistory {liffId, url, botMid}
```

### `basicSearchId` の役割

- `oa_internal_data` テーブルにおける `botMid` の公開代替識別子
- クライアントに `botMid`（個人情報）の代わりに `basicSearchId` を公開
- App Suggestion の重複排除キー: `"oa-liff:${bot.basicSearchId}"`
- 同じ OA を異なる `liffId` でアクセスしても、1つの History 項目に統合

### `oa_internal_data` テーブル

| フィールド | 備考 |
|------|------|
| `botMid` (PK) | OA 識別子 |
| `bot_metadata` (JSON) | `basicSearchId`、`displayName`、`statusMessage`、`profileImageUrl`、`isProhibit` を含む |

**注意**: `findByBasicSearchId()` クエリに DB インデックスなし（コードコメントに "slow, for test purposes only" と明記）。

**主要ファイル**:
- `server/src/main/kotlin/service/OaLiffHistoryService.kt`
- `server/src/main/kotlin/service/MiniAppSuggestionService.kt`
- `server/src/main/kotlin/storage/db/liff/OaInternalDataRepository.kt`
- `common/redis/src/main/kotlin/repository/MiniHistoryRepository.kt`

---

## Feasibility 判断

### 可否

**技術的には可能だが、スキーマ・サービスの大幅な変更が必要。**

現在、お気に入りと OA LIFF History は独立したアーキテクチャ。2つの機能を連携させるには複数レイヤーの変更が必要。

### 必要な変更内容

| レイヤー | 変更内容 | 難易度 |
|--------|----------|--------|
| **DB スキーマ** | `favorite` テーブルに `basic_search_id` カラム追加；ユニーク制約を `(mid, liff_id, basic_search_id)` に変更（または OA 専用テーブル分離） | 中 |
| **`FavoriteRepository`** | `existsByMidAndLiffId`、`deleteByMidAndLiffId` クエリに `basicSearchId` パラメーター追加 | 低 |
| **`FavoriteService`** | `addFavorite`、`removeFavorite`、`isUserLiffFavorite` のシグネチャに `basicSearchId?: String` 追加 | 低 |
| **`FavoriteHandler`（Thrift）** | `targetUrl` から `liffId` のみ抽出する現在の方式 → OA LIFF の場合は `basicSearchId` も併せて受け渡すプロトコル変更 | 中 |
| **`MiniAppSuggestionService`** | FAVORITE タイプの `buildSuggestion` 経路に OA LIFF 分岐を追加 — `basicSearchId` で `botMid` を解決後に `AppSuggestion.Bot` を生成 | 中 |
| **Feature Flag** | OA LIFF お気に入り専用フィーチャーフラグの追加要否を決定（または `MINI_FAVORITE` フラグ再利用） | 低 |
| **`oa_internal_data` インデックス** | `basicSearchId` 経由のお気に入り追加・確認経路が生じる場合、`bot_metadata.basicSearchId` インデックスが必須 — 現在なし | 中 |

### リスクおよび考慮事項

1. **インデックスなしの basicSearchId 照会（High Risk）**: `findByBasicSearchId()` にインデックスなし。お気に入り追加・確認 API はユーザーアクションで直接呼び出されるため、パフォーマンス問題が発生しうる。**インデックス追加またはカラム分離が必須。**

2. **OA LIFF liffId の 1:N 関係**: 同一 OA（botMid）に複数の liffId がマッピングされうる。History では `basicSearchId` で重複排除しているが、お気に入りでも同じ重複排除ポリシーが必要かどうかの決定が必要。

3. **Thrift プロトコル変更**: `GetFavoriteDataRequest` / `StoreFavoriteDataRequest` への新フィールド追加は後方互換可能だが、クライアント（LINE App）側が `basicSearchId` も併せて送信するよう変更が必要 → iOS/Android リリーススケジュールの連携が必要。

4. **`relative_url` フィールドの活用可能性**: `relative_url` は現在 Phase 1 未使用の予約フィールド。OA LIFF URL の格納に転用できるか検討の余地あり。

5. **`MINI_FAVORITE` フィーチャーフラグ**: 現在は LIFF エンティティ基準。OA LIFF はこのフラグが設定されていない可能性が高いため、OA LIFF お気に入りの許可制御を別ゲーティングで管理する必要があるかもしれない。

---

## PM 結論

| 項目 | 内容 |
|------|------|
| **技術的可否** | 可能（アーキテクチャ拡張が必要） |
| **工数規模推定** | サーバー中規模（スキーママイグレーション含め 2〜3 Sprint）＋クライアント変更が必要 |
| **ブロッカー** | ① クライアントで `basicSearchId` をお気に入り API に渡すサポート ② `oa_internal_data` basicSearchId インデックス |
| **先行決定が必要** | OA LIFF のお気に入り単位を `basicSearchId`（OA 単位）にするか `liffId`（アプリ単位）にするか |
| **参考 History 実装** | `OaLiffHistoryService.kt` — basicSearchId → botMid 変換パターンを再利用可能 |
