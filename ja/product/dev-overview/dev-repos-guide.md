<!-- auto-translated: 2026-06-24 -->

---
title: MINI PF 開発レポガイド
owner: mini-pf-team
last_updated: 2026-06-23
---

> PMがFeasibilityチェック、企画レビュー、開発チームコミュニケーション時に参照するレポ構造ガイド。
> 各レポの役割とどこで何を確認できるかを整理する。

---

## レポ全体構造の概要

```
┌─────────────────────────────────────────────────────────────────┐
│                        MINI Tab / MINI PF                       │
├───────────────┬──────────────────┬──────────────┬──────────────┤
│  liff-server  │    liff-sdk      │  line-ios    │line-android  │
│  (BE: Kotlin) │  (FE SDK: TS)    │  (iOS:Swift) │  (AOS:Kotlin)│
│               │                  │              │              │
│ REST API 제공 │ JS SDK API 정의  │ MINI Tab UI  │ MINI Tab UI  │
│ 비즈니스 로직 │ 클라이언트 진입점│ iOS 클라이언트│AOS 클라이언트│
└───────────────┴──────────────────┴──────────────┴──────────────┘
```

---

## レポ別詳細

### 1. liff-server (BE)

**Git**: `git.linecorp.com/LIFFSERVER/liff-server`
**언어**: Kotlin (Spring Boot)
**担当 개발 PIC**: Onoue Yoshinori (Server Lead), Uchino Shunsuke, Nakano Shuhei

#### モジュール構造

| モジュール | 役割 |
|------|------|
| `server/` | MINI Tabに提供するREST APIサーバー（メインモジュール） |
| `mini/mini-home-gcs/` | MINIモジュール情報を他のサービスにgRPCで提供するアップストリームサーバー |
| `mini-search-indexer/` | MINIアプリ検索インデキシング |
| `common/` | 共通ユーティリティ |
| `batch/` | バッチ作業 |

#### PMが見るべき主要パス

- **API 진입점**: `server/src/main/kotlin/web/controller/`
  - `MiniInternalApiController.kt` — MINI Tabアプリ推薦/カテゴリー/告知API
  - `LiffInternalApiController.kt` — LIFF内部API
- **ビジネスロジック**: `server/src/main/kotlin/service/`
  - `MiniAppSuggestionService.kt` — お気に入り/訪問履歴/推薦アプリロジック
  - `MiniCategoryService.kt` — カテゴリー別アプリ一覧ロジック
  - `MiniVisitHistoryService.kt` — 訪問履歴の保存/照会

#### Feasibilityチェック時の確認ポイント
- `@ServerInternalAPI` アノテーション: クライアントの直接呼び出し不可、サーバー内部専用API
- `@ServerRestAPI` アノテーション: クライアントが直接呼び出し可能なAPI
- パラメータに `@Min` / `@Max` アノテーション: ハードコーディングされた範囲制約の存在
- `TODO:` コメント: 未実装/一時的実装状態

---

### 2. liff-sdk (FE SDK)

**Git**: `git.linecorp.com/liff/liff-sdk`
**언어**: TypeScript (Lernaモノレポ)
**担当 개발 PIC**: Lee Keunhee (Lead), Kato Keisuke, Hirakida Yosuke, Yamamichi Daichi, Sekiguchi Shu

#### パッケージ構造

`packages/@liff/` の下に機能別パッケージに分離されます。

| パッケージ | 役割 | PM関連度 |
|--------|------|-----------|
| `iap/` | インアプリ課金 (IAP) API | ⭐⭐⭐ |
| `add-to-home-screen/` | ホーム画面に追加 | ⭐⭐⭐ |
| `init/` | LIFF初期化 | ⭐⭐ |
| `get-profile/` | ユーザープロフィールの照会 | ⭐⭐ |
| `send-messages/` | メッセージ送信 | ⭐⭐ |
| `permission/` | 権限リクエスト | ⭐⭐ |
| `native-bridge/` | ネイティブアプリ通信インターフェース | ⭐⭐ |
| `server-api/` | サーバーAPI呼び出しラッパー | ⭐⭐ |
| `permanent-link/` | MINIアプリ永続リンク | ⭐⭐ |
| `scan-code/` | QR/バーコードスキャン | ⭐ |

#### PMが見るべき主要パス

- **公開API 진입점**: 各パッケージの `src/index.ts`
- **実際のロジック**: 各パッケージの `src/*.ts`

#### Feasibilityチェック時の確認ポイント
- `@Experimental` または `@deprecated` アノテーション: 安定性に注意
- `isInClient()` 分岐: LINEアプリ内でのみ動作する機能かどうか
- プラットフォーム別分岐 (`ios`, `android`, `web`): 特定プラットフォーム非対応かどうか

---

### 3. line-ios (iOS 클라이언트)

**Git**: `git.linecorp.com/LINE-Client/line-ios`
**언어**: Swift
**담당 개발 PIC**: Morikubo Naoki (iOS Lead), Ito Kiichi

#### MINI 관련 핵심 경로

| 경로 | 역할 |
|------|------|
| `LineWallet/MiniTab/` | MINI Tab UI全体（メインエントリーポイント） |
| `LineWallet/MiniTab/MyMini2/` | お気に入り/訪問履歴UI（現在のバージョン） |
| `LineWallet/MiniTab/ShortcutMenuV2/` | MINI Tab下部ショートカットメニュー |
| `LineHomeTabServiceList-Resources/MiniAppHistory.xcdatamodeld` | 訪問履歴ローカルデータモデル |

#### 폴더 패턴 (Clean Architecture 구조)

```
{機能}/
  UI/           - ViewController, View, Cell
  Presentation/ - ViewModel, UIState
  BusinessLogic/- UseCase, Service
  Infra/        - Repository, API Client
```

#### Feasibility 체크 시 확인 포인트
- `Infra/WalletApiClient*.swift`: 実際のAPI呼び出し — どのエンドポイントを使用しているか確認
- `BusinessLogic/*UseCase.swift`: ビジネスルール — 制約条件、分岐ロジック
- `Thrift` ファイル: Thriftプロトコル基盤API（一部レガシーインターフェース）

---

### 4. line-android-v2 (Android クライアント)

**Git**: `git.linecorp.com/LINE-Client/line-android-v2`
**언어**: Kotlin
**담당 개발 PIC**: Ogawa Takuya (Android Lead), Baligod John

#### MINI 관련 핵심 경로

| 경로 | 역할 |
|------|------|
| `lib/mini-home-api/` | MINIホーム画面公開インターフェース（APIモジュール） |
| `lib/mini-home-impl/` | MINIホーム画面実装 |
| `lib/minimize-browser-api/` | ミニブラウザー（LIFF）最小化インターフェース |
| `lib/minimize-browser-impl/` | ミニブラウザー実装 |

#### 모듈 패턴 (api/impl 분리)

```
mini-home-api/   ← 外部で使用されるインターフェース定義（ランチャー、データモデル）
mini-home-impl/  ← 実際の実装（UI、サービス、レポジトリ）
```

#### Feasibility 체크 시 확인 포인트
- `*api/` モジュールの `Launcher.kt`: 画面進入方式（どのパラメータで開かれるか）
- `*api/` モジュールのデータクラス: 送受信するデータ構造
- `*impl/` モジュールのサービス/レポジトリ: 実際のAPI呼び出し及びキャッシュ戦略

---

## レポ間データフロー (MINI Tab 기준)

```
ユーザーアクション
    │
    ▼
line-ios / line-android (クライアントUI)
    │  ネイティブアプリ → liff-sdk呼び出し
    ▼
liff-sdk (JS SDK — LIFF WebAppが使用)
    │  HTTP REST呼び出し
    ▼
liff-server (server/)
    │  内部gRPC呼び出し
    ▼
liff-server (mini/mini-home-gcs/)  ← MINIモジュールメタデータ
```

---

## 自動生成APIカタログファイル

MINI PF Repo Managerが週1回自動更新:

| ファイル | 内容 |
|------|------|
| `ko/product/dev-overview/liff-server-overview.md` | liff-server APIカタログ |
| `ko/product/dev-overview/liff-sdk-overview.md` | liff-sdk SDK機能カタログ |
| `ko/product/dev-overview/line-ios-overview.md` | iOS MINI Tab画面/機能構造 |
| `ko/product/dev-overview/line-android-overview.md` | Android MINI Tab画面/機能構造 |