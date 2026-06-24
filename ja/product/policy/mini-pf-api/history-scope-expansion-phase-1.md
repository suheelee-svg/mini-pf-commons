<!-- auto-translated: 2026-06-24 -->

---
title: "History Scope Expansion (Phase 1)"
owner: Jean.sjkim
last_updated: 2026-06-17
name: "History Scope Expansion (Phase 1)"
status: "release"
category: "mini-pf-api"
wikiurl: "https://wiki.workers-hub.com/pages/viewpage.action?pageId=3656773685"
---

# History Scope Expansion (Phase 1)

## 0. クイックリファレンス

| 項目 | 内容 |
| --- | --- |
| Source Project File | [history-scope-expansion-phase-1.md](/Users/user/mini-pm-docs/팀공통/projects/done/history-scope-expansion-phase-1.md) |
| Category Hub | [README.md](README.md) |
| Category | `mini-pf-api` |
| Related Core Spec | [05-history-redirection.md](05-history-redirection.md) |
| Target / Release | `26.3.0` |
| Date Range | ` ~ ` |
| Primary Link | `https://wiki.workers-hub.com/pages/viewpage.action?pageId=3656773685` |
| Release Analysis | `https://wiki.workers-hub.com/pages/viewpage.action?pageId=3762299360` |
| Expected Impact | LIFF 32件 + OA LIFF 3種のHistory露出拡張 |
| Keywords | `history scope expansion`, `phase 1`, `LIFF`, `OA LIFF` |

## 1. シナリオスコープ

| 項目 | 内容 |
| --- | --- |
| シナリオ / 機能 | My MINI history scope expansion phase 1 |
| 目的 | 完了したHistory Scope Expansion Phase 1の最終方針と運営メモを見やすく残すための保管文書 |
| 関連ページ / Surface | My MINI / History / LIFF / OA LIFF |
| 関連範囲 | LIFF 32件とOA LIFF 3種のMINI Tab露出方針整理範囲 / Feature Flag基盤の露出と新規データのみ活用するNo backfill方針範囲 |
| 状態 | `RELEASE` / target `26.3.0` / done backfill note |

## 2. スペックインデックス

| Path | Page / Surface | Spec No | 項目 | 備考 |
| --- | --- | --- | --- | --- |
| Source Section | My MINI / History / LIFF / OA LIFF | `001` | Phase 1 基本方針 | Retroactive processing of past data X |
| Source Section | My MINI / History / LIFF / OA LIFF | `002` | Feature Flag 方針 | MINI_HISTORY_PAGE / LIFF / MINI usage history 保存およびhistory関連listing制御 |
| Source Section | My MINI / History / LIFF / OA LIFF | `003` | Feature Flag 組み合わせ毎の表示結果 | 両方のflagがONの場合、MINI Tab表示 |
| Source Section | My MINI / History / LIFF / OA LIFF | `004` | History 表示方針 | 同じOAのMINI Appが複数存在する場合、UIの最終MINI app 1件のみ露出方針 |
| Source Section | My MINI / History / LIFF / OA LIFF | `005` | Feature Flag 一括適用リクエスト | 事前に選定したLIFFリストのflag OFF -> ON一括変更基盤MINI Tab露出運営シナリオを含む |
| Source Section | My MINI / History / LIFF / OA LIFF | `006` | Low Version Support | 低バージョンのLIFFID unique ID仮定自身のdedupeロジックによる1-depthと2-depth違うhistory露出問題 |
| Source Section | My MINI / History / LIFF / OA LIFF | `007` | Data Source | OA Name / OA name |
| Source Section | My MINI / History / LIFF / OA LIFF | `008` | 支援範囲 / リリース | LIFF 32件のMINI Tab表示候補を含む |
| Source Section | My MINI / History / LIFF / OA LIFF | `009` | 現在基準で記憶するポイント | このページのPhase 1 final specとrelease後の運営メモが混在した文書性格 |
| Source Section | My MINI / History / LIFF / OA LIFF | `010` | 適用範囲 / 非対象 | LIFF 32件とOA LIFF 3種のMINI Tab露出方針整理範囲 |
| Source Section | My MINI / History / LIFF / OA LIFF | `011` | プロジェクト効果分析要約 | Project: History Scope Expansion (Phase 1) |
| Source Section | My MINI / History / LIFF / OA LIFF | `012` | 続く決定事項 (2026-05-13) | 3rd Party LIFFヒストリー除外方針公式確定: ヤマサキさん(MINI Tab PO) + オカモトさん合意完了 |

## 3. 詳細スペック

### Spec 001. Phase 1 基本方針

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | My MINI / History / LIFF / OA LIFF |
| ユーザーアクション / トリガー | 該当機能の動作規則や運営方針を設計・検討するとき |
| 基本動作 | Retroactive processing of past data X |
| 方針 | 即ち、Phase 1の過去データ追求適用除外方針 / PIA視点の過去履歴利用承認未取得によるfeature flag後の新規生成データのみ画面露出対象方針 |
| 例外 / エラー | 即ち、Phase 1の過去データ追求適用除外方針 |
| XLT / Message | なし |
| 備考 / History | target `26.3.0` / OA-LIFF CTR 1.8% (リリース直後3.9%)、MINI未使用クリックユーザー3.9K; 新規接点は確認されたがKPI改善は限定的 |

#### Source Highlights

- `Retroactive processing of past data X`
- 即ち、Phase 1の過去データ追求適用除外方針
- PIA視点の過去履歴利用承認未取得によるfeature flag後の新規生成データのみ画面露出対象方針
- 過去記録保持時にも非露出状態維持基本方針

### Spec 002. Feature Flag 方針

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | My MINI / History / LIFF / OA LIFF |
| ユーザーアクション / トリガー | 該当機能の動作規則や運営方針を設計・検討するとき |
| 基本動作 | MINI_HISTORY_PAGE / LIFF / MINI usage history 保存およびhistory関連listing制御 |
| 方針 | FORCED_MINI_ACTIVITY_SUPPORT / MINI Tab露出許可制御 / 基本露出条件 / 両方のflagがONの場合のみMINI Tabに表示 |
| 例外 / エラー | なし |
| XLT / Message | なし |
| 備考 / History | target `26.3.0` / OA-LIFF CTR 1.8% (リリース直後3.9%)、MINI未使用クリックユーザー3.9K; 新規接点は確認されたがKPI改善は限定的 |

#### Source Highlights

| 項目 | 方針 |
| --- | --- |
| `MINI_HISTORY_PAGE` | LIFF / MINI usage history 保存およびhistory関連listing制御 |
| `FORCED_MINI_ACTIVITY_SUPPORT` | MINI Tab露出許可制御 |
| 基本露出条件 | 両方のflagがともに`ON`のときMINI Tabに表示 |

#### 運営メモ

- 文書後半更新では運営効率化のため`MINI_HISTORY_PAGE`中心にhistory保存とdisplayを共に管理する方向も記録状態
- `FORCED_MINI_ACTIVITY_SUPPORT`はON/OFF反映時点が即座でない場合もあるためproduction反映タイミングに注意が必要という運営メモが残存状態
- 逆に`MINI_HISTORY_PAGE`は即座反映方向に整理状態

### Spec 003. Feature Flag 組み合わせ毎の表示結果

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | My MINI / History / LIFF / OA LIFF |
| ユーザーアクション / トリガー | release後の成果と影響度を確認するとき |
| 基本動作 | 両方のflagがONの場合、MINI Tabに表示 |
| 方針 | MINI_HISTORY_PAGE OFF時、過去データ残存有無に関わらず基本No history処理 / FORCED_MINI_ACTIVITY_SUPPORT OFF時、表示権限不在とNo display permission状態 |
| 例外 / エラー | なし |
| XLT / Message | なし |
| 備考 / History | target `26.3.0` / OA-LIFF CTR 1.8% (リリース直後3.9%)、MINI未使用クリックユーザー3.9K; 新規接点は確認されたがKPI改善は限定的 |

#### Source Highlights

- 両方のflagが`ON`のときMINI Tabに表示
- `MINI_HISTORY_PAGE` `OFF`時、過去データ残存有無に関わらず基本`No history`処理
- `FORCED_MINI_ACTIVITY_SUPPORT` `OFF`時、表示権限不在と`No display permission`状態
- どちらかの`ON -> OFF`転換時、MINI TabおよびRecently Used即時非露出
- 既存データ非削除維持と方針・flag再開時再利用可能メモ

### Spec 004. History 表示方針

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | My MINI / History / LIFF / OA LIFF |
| ユーザーアクション / トリガー | My MINI history scope expansion phase 1 範囲機能を整理または確認するとき |
| 基本動作 | 同じOA系列MINI App多数存在時、UIの最終MINI app 1件のみ露出方針 |
| 方針 | 各CP単位保存・管理およびOA基準代表entry 1件のみ露出するUI方向 / 1つのOA以下に複数資産を組み合わせるGroup ID定義要請 |
| 例外 / エラー | なし |
| XLT / Message | なし |
| 備考 / History | target `26.3.0` / OA-LIFF CTR 1.8% (リリース直後3.9%)、MINI未使用クリックユーザー3.9K; 新規接点は確認されたがKPI改善は限定的 |

#### Source Highlights

#### ユースケース 1. 一つのOAが複数のOA assetを持つ場合

- 同じOA系列MINI App多数存在時、UIの`最終MINI app 1件`のみ露出方針
- 各CP単位保存・管理およびOA基準代表entry 1件のみ露出するUI方向
- 一つのOA以下に複数資産を組み合わせる`Group ID`定義要請
- アイコンは`OA icon`、名前は`OA name`のみ露出する方針で整理状態
- データ基準`LIFFID × botMID`組み合わせ、同一bot基準で複数LIFF組み合わせ存在時、最も最近の履歴1件のみ露出方針

#### ユースケース 2. 一つのOAが複数のLIFFサービスを持つ場合

- `Starbucks Membership`、`Starbucks Order`のように同一OA以下に複数のLIFFサービスが存在する場合、各LIFF별露出方針
- 該当ケースの重複除去未適用方針
- OAとLIFFの間に明示的linkage dataがないため、別途グループ化データ収集は困難という点も文書に明記状態

### Spec 005. Feature Flag 일괄 적용 요청

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | My MINI / History / LIFF / OA LIFF |
| ユーザーアクション / トリガー | My MINI history scope expansion phase 1 範囲機能を整理または確認するとき |
| 基本動作 | 事前に選定したLIFFリストのflag OFF -> ON一括変更基盤MINI Tab露출運営シナリオを含む |
| 方針 | 追加開発なしのLIFF即時露出目的 / 少量時TRチーム支援、大量時MINI PF BEチームbulk update方式が適している運営メモ |
| 例外 / エラー | なし |
| XLT / Message | なし |
| 備考 / History | target `26.3.0` / OA-LIFF CTR 1.8% (リリース直後3.9%)、MINI未使用クリックユーザー3.9K; 新規接点は確認されたがKPI改善は限定的 |

#### Source Highlights

- 事前に選定したLIFFリストのflag `OFF -> ON` 一括変更基盤MINI Tab露出運営シナリオを含む
- 追加開発なしのLIFF即時露出目的
- 少量時TRチーム支援、大量時MINI PF BEチームbulk update方式が適している運営メモ

### Spec 006. Low Version Support

| 区分 | 내용 |
| --- | --- |
| 関連ページ / Surface | My MINI / History / LIFF / OA LIFF |
| ユーザーアクション / トリガー | My MINI history scope expansion phase 1 範囲機能を整理または確認するとき |
| 基本動作 | 
低バージョンのLIFFID unique ID 携自dedupeロジックにより1-depthと2-depthの異なるhistory露出問題 |
| 方針 | 対応方向三つ / ユーザー対象最新版アップデート誘導 |
| 例外 / エラー | なし |
| XLT / Message | なし |
| 備考 / History | target `26.3.0` / OA-LIFF CTR 1.8% (リリース直後3.9%)、MINI未使用クリックユーザー3.9K; 新規接点は確認されたがKPI改善は限定的 |

#### Source Highlights

- 低バージョンのLIFFID unique ID 携自dedupeロジックにより1-depthと2-depthの異なるhistory露出問題
- 対応方向三つ
- ユーザー対象最新版アップデート誘導
- MINI PFがAPIに`apps > id`値を追加し識別性向上
- MINI Tabの既存`target_id`反映基盤各item固有値処理

### Spec 007. データソース

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | My MINI / History / LIFF / OA LIFF |
| ユーザーアクション / トリガー | My MINI history scope expansion phase 1 範囲機能を整理または確認するとき |
| 基本動作 | OA Name / OA name |
| 方針 | OA Image / OA profile / OA URL / OA URL |
| 例外 / エラー | なし |
| XLT / Message | OA Description / OA status message |
| 備考 / History | target `26.3.0` / OA-LIFF CTR 1.8% (リリース直後3.9%)、MINI未使用クリックユーザー3.9K; 新規接점は確認されたがKPI改善は限定적 |

#### Source Highlights

| 区分 | 値 |
| --- | --- |
| OA Name | OA name |
| OA Image | OA profile |
| OA URL | OA URL |
| OA Description | OA status message |
| LIFF Name | Developer ConsoleのChannel Name |
| LIFF Image | Developer ConsoleのChannel Icon |
| LIFF URL | Developer Console登録URL |
| LIFF Description | 現在別途データなし |

#### データソースメモ

- OA DescriptionのOAアカウント所有者Admin System直接登録状態メッセージ使用
- LIFF description別途データ欠如確認状態

### Spec 008. 지원 범위 / 릴리즈

| 区分 | 내용 |
| --- | --- |
| 関連ページ / Surface | My MINI / History / LIFF / OA LIFF |
| ユーザーアクション / トリガー | 配布時点、rollout条件、後続運営履歴を確認するとき |
| 基本動作 | LIFF 32件のMINI Tab表示候補に含む |
| 方針 | OA LIFF (Family Service)は OA Coupon, OA ShopCard, OA Membership 3種が明記状態 / 対象セクション My MINI (Recently Used), Featured MINI, Recommended for y… |
| 例外 / エラー | マニュアルの OA LIFF release, LIFF Release (5 item), QA Verification Report などの運営後続メモ累積状態 |
| XLT / Message | なし |
| 備考 / History | target `26.3.0` / OA-LIFF CTR 1.8% (リリース直後3.9%)、MINI未使用クリックユーザー3.9K; 新規接点は確認されたがKPI改善は限定적 |

#### Source Highlights

### 対象範囲

- `LIFF 32件`のMINI Tab表示候補に含む
- `OA LIFF (Family Service)`は `OA Coupon`, `OA ShopCard`, `OA Membership` 3種が明記状態
- 対象セクション `My MINI (Recently Used)`, `Featured MINI`, `Recommended for you`
- 地域表 `JP`, `TW`, `TH` 含む状態およびグローバル拡張必要時、`traffic impact` 評価対策可能メモ残存状態

### リリースメモ

- Platform開発、QA、Release流れが文書に整理状態
- バックログ基準完了プロジェクト表には`26.3.0`, `'26.03`, `RELEASE` に記録状態
- マニュアルの `OA LIFF release`, `LIFF Release (5 item)`, `QA Verification Report` などの運営後続メモ累積状態

### Spec 009. 現在基準で記憶するポイント

| 区분 | 내용 |
| --- | --- |
| 関連ページ / Surface | My MINI / History / LIFF / OA LIFF |
| ユーザーアクション / トリガー | My MINI history scope expansion phase 1 範囲機能を整理または確認するとき |
| 基本動作 | このページの Phase 1 final spec と release 以後の運営メモが混在した文書性格 |
| 方針 | Phase 2 は現在別途ウィキで分離管理されていると文書に直接記載状態 / 再確認優先対象 Phase 1 方針, display policy, feature flag, low-version support |
| 例外 / エラー | 運営中に追加された LIFF release, QA verification, feature flag update メモの後続変更痕跡性格 |
| XLT / Message | なし |
| 비고 / History | target `26.3.0` / OA-LIFF CTR 1.8% (リリース直後3.9%)、MINI未使用クリックユーザー3.9K; 新規접점은 확인됐지만 KPI 개선은 제한적 |

#### Source Highlights

- このページの `Phase 1 final spec` と `release 以後の運営メモ` 混在文書性格
- `Phase 2` は現在別途ウィキで分離管理されていると文書に直接記載状態
- 再確認優先対象 `Phase 1 方針`, `display policy`, `feature flag`, `low-version support`
- 運営中に追加された `LIFF release`, `QA verification`, `feature flag update` メモ後続変更痕跡性格

### Spec 010. 적용 범위 / 비대상

| 区分 | 내용 |
| --- | --- |
| 関連ページ / Surface | My MINI / History / LIFF / OA LIFF |
| ユーザーアクション / トリガー | My MINI history scope expansion phase 1 범위 기능을 정리하거나 확인할 때 |
| 기본동작 | LIFF 32件と OA LIFF 3종の MINI Tab 표시 정책 정리 범위 |
| 방침 | Feature Flag 基盤 노출과 신규 데이터만 활용하는 No backfill 방침 범위 / Phase 2 backfill과 dropped mapping 확장은 別途위키 / 후속 검토 범위 |
| 例외 / エラー | Phase 2 backfill과 dropped mapping 확장은 別途ウィキ / 후속검토범위 |
| XLT / Message | なし |
| 비고 / History | target `26.3.0` / OA-LIFF CTR 1.8% (출시 직후 3.9%), MINI 미사용 클릭 유저 3.9K; 신규 접점은 확인됐지만 KPI 개선은 제한적 |

#### Source Highlights

- `LIFF 32件`과 `OA LIFF 3种`의 MINI Tab 노출 정책 정리 범위
- `Feature Flag` 基盤 노출과 신규 데이터만 활용하는 `No backfill` 방침 범위
- `Phase 2` backfill과 dropped mapping 확장은 別途 위키 / 후속 검토 범위
- 완료 프로젝트라 일정과 support 값 일분 운영 메모 수준 보호된 상태

### Spec 011. 프로젝트 효과 분석 요약

| 区분 | 내용 |
| --- | --- |
| 関連페이지 / Surface | My MINI / History / LIFF / OA LIFF |
| ユーザーアクション / トリガー | release 후 성과와 영향도를 확인할 때 |
| 기본동작 | Project: History Scope Expansion (Phase 1) |
| 방침 | Analysis Source: [2026-04][App Update] MINI / History Expansion in My MINI Phase 1 (pageId=3762299360, Data Insight) / Primary Spec: LINE M… |
| 例외 / エラー | 이번 릴리즈는 서비스 타입 기준 History 노출 커버리지 확대는 달성했지만, 이를 명확한 KPI 개선으로 연결짓기에는 효과가 제한적이었다. |
| XLT / Message | なし |
| 비고 / History | target `26.3.0` / OA-LIFF CTR 1.8% (출시 직후 3.9%), MINI 미사용 클릭 유저 3.9K; 신규 접점은 확인됐지만 KPI 개선은 제한적 |

#### Source Highlights

- Project: `History Scope Expansion (Phase 1)`
- Analysis Source: `[2026-04][App Update] MINI | History Expansion in My MINI Phase 1` (`pageId=3762299360`, `Data Insight`)
- Primary Spec: `LINE MINI PF_MINI Tab History Expansion - Specification` (`pageId=3656773685`)
- Comparison Period: `Before 2026-03-11~03-31` vs `After 2026-04-02~04-21`
- Analysis Scope: `JP / Android only` (`iOS` omitted due to data issues)
- Added: `2026-05-11`

### 한줄 결론

- 이번 릴리즈는 `서비스 타입 기준 History 노출 커버리지 확대`는 달성했지만, 이를 `명확한 KPI 개선`으로 연결짓기에는 효과가 제한적이었다.
- 다만 `OA-LIFF`의 실제 신규 접점에서 작용하고 `MINI` 미사용 유저 접점 확장 가능성을 일부 보여준 점은 약한 긍정 신호로 볼 수 있다.

### 달성된 부분

- 기존 `History` の 제외 대상이었던 `OA Coupon`, `OA ShopCard`, `OA Membership`이 기록/노출 대상에 포함되며 서비스 타입 기준 커버리지가 확대되었다.
- `OA-LIFF` の After 기간 일 평균 `View user 5.5%`, `Click user 2.6%`가 확인되어 실제 사용 로그 기준 신규 접점에서 작동했다.
- `Mini_History CTR`은 일 평균 `+0.3%p`, `My MINI > Mini CTR`도 `+0.3%p`로 표면적인 개선 신호가 있었다.
- `OA-LIFF` click 유저 중 `MINI` 미사용 유저 비중은 `8.9%`로 기존 `MINI 3.2%`보다 높아, 신규 유저 접점 확장 가능성을 일부 보여줬다.
- Release 직 후 `OA-LIFF CTR`이 `3.9%`まで 나타나 초기 관심 반응 자체は 확인됐습니다。

### 제한된 부분

- `OA-LIFF CTR`은 일 평균 `1.8%`로 기존 `LIFF 3.3%`, `MINI 3.9%`보다 낮았다。
- `OA-LIFF CTR`은 `2026-04-01 3.9% -> 2026-04-21 1.3%`로 빠르게 하락해 반응 유지력이 약하다。
- `Mini_History CTR`은 일 평균 기준 `냐 청 하룡 - 당 마침 - 바 졤 が데 째 지고, period total 기준 `-0.4%p`라 일관된 개선으로 보기는 어렵다.
- `OA-LIFF` click 유저 중 `MINI` 미사용 유저의 절대 규모는 `3.9K`로 작아 신규 유입 기여度는 제한적이다。
- `3rd Party LIFF`도 보조 확인 기준 일별 `View user 30~50명`, `Click user 5명 미만` 수준으로 매우 작아 상위 KPI에 의미 있는 영향을 주기 어려운 규모였다.
- 상위 KPI 개선도 확인되지 않았다: `My MINI 전체 CTR -0.6%p`, `MINI AU -0.3%`.

### 종 합 해석

- 이번 Phase 1은 `무엇을 Historyに 포함할 수 있는か`の範囲拡大試行であったが、 `실제 클릭 확대`와 `활성 유저 증가`まで 연결되어하지 못했다.
- `3rd Party LIFF` 역시トラフィック規模가 미미하고 Phase 1 전체 효과를説明하는主要影響要因とは 볼 수 없다。
- 따라서 `커버리지 拡大`와 `신규 접점 가능성`은 확인했지만、 `의미 있는 성과`로 보기 위해서는露出 우선순위와 대상 서비스 최적화 같은향후調整の必要がある。

### 회의 공유용 3줄

- `OA-LIFF`を `History`に含めることで서비스 タイプ基準露出可払地は広がったが。
- 다만 `OA-LIFF`와 `3rd Party LIFF` 모두 상上 KPIを大きく影響させる积の한 반응規模は確認되지 않았다。
- 즉, `신규 접점 가능성`은 확인됐지만 `确いな KPIs のインパクト`로 보기には難しかった 결과です。

### Spec 012. 후속 결정 사항 (2026-05-13)

| 구분 | 내용 |
| --- | --- |
| 関連ページ / Surface | My MINI / History / LIFF / OA LIFF |
| ユーザーアクション / 트리거 | My MINI history scope expansion phase 1 범위 기능을 정리하거나 확인할 때 |
| 기본 동작 | 3rd Party LIFF ヒストリー 除外政策公式確定: ヤマサキサン(MINI Tab PO) + オカモトサン同意完了 |
| 방침 | Phase 1 분석 결과 トラフィック 비율이 미미해 KPI 임팩트 없이 데이터로 확인됨 / - CP 데이터 동의 미 취득 + Apple 심사 リスク도 추가 자료 |
| 例外 / エラー | 3rd Party LIFF ヒストリー 除外 政策公式確定: ヤマサキサン(MINI Tab PO) + オ카モトサン同意完了 |
| XLT / Message | なし |
| 비고 / History | target `26.3.0` / OA-LIFF CTR 1.8% (リリース直後3.9%)、MINI 미사용 클릭 유저 3.9K; 신규 접점 은 확인됐지만 KPI 개선은 제한적 |

#### Source Highlights

- **3rd Party LIFF ヒストリー 除外 政策 公式確定**: ヤマサ키サン(MINI Tab PO) + オ카モトサン同意完了
  - Phase 1 분석 결과 トラフィック 사이즈が 미미해 KPI 탁 아타와 نیست 与されない리지 тәс 고이主道ワソイ또 한유원 静페드 의로 任命되지 않음을 유力 지요 버중 이고 인한 이와 및 
  - Giá lịch NA HDD 간에 地อ H IMày タム値이 큰를하게る시, `リ겂코개ρα地`한 매복 일럼가 나올 전외 가, 듣은 신분 확인 필회利금リір 바르 導르 偏측 불, 관련 홍이 피판상 偏道 고점 등들 출학 인 
  - 커부 이크가 "M 고을리우", 하 स 7상낭 메モタ브내름, 의지된 定プレ자급 소정님, 2024-09-09

## 4. 관련 화면

- category hub: `[README.md](README.md)`
- source project: `[history-scope-expansion-phase-1.md](/Users/user/mini-pm-docs/팀共通/projects/done/history-scope-expansion-phase-1.md)`
- related core spec: `[05-history-redirection.md](05-history-redirection.md)`
- primary wiki: `https://wiki.workers-hub.com/pages/viewpage.action?pageId=3656773685`
- release analysis: `https://wiki.workers-hub.com/pages/viewpage.action?pageId=3762299360`
- release summary: OA-LIFF степень доля1.8%; (리리드 サ 围로 채뉴 데이릴 통이 다노 바기, MINI 미사용 클릭 유저 3.9K; 신규 접점은 확인됐지만 KPI 개선은 제한적
- jira: -
---

## 日本語訳

> 多国籍チームで参照しやすいように追加した日本語要約です。仕様判断では、上部の原文と最新の担当チーム確認を優先してください。

### 概要

History Scope Expansion Phase 1 の最終方針、feature flag 条件、OA LIFF 表示方針、low-version support をまとめた保管用 spec note です。

### 確認ポイント

- 対象 Surface は My MINI、History、LIFF、OA LIFF です。
- Phase 1 は過去データの retroactive processing を行わず、feature flag 後に新規生成された history data だけを表示対象にします。
- `MINI_HISTORY_PAGE` は history 保存および history listing 制御、`FORCED_MINI_ACTIVITY_SUPPORT` は MINI Tab 表示許可を制御します。
- 2つの flag がともに ON の場合のみ MINI Tab に表示されます。
- 同じ OA 配下に複数 MINI App/OA asset がある場合、UI では代表 entry の扱いに注意が必要です。
- 小規模な flag 一括変更は TR team support、大量変更は MINI PF BE bulk update が適しています。
- low version では LIFF ID unique 前提の dedupe により、1-depth と 2-depth の history 表示差分が発生する可能性があります。
- target は `26.3.0` で、OA-LIFF CTR は release 直後 `3.9%` から `1.8%` として記録されています。