---
title: "Support for Liquid Glass"
owner: Jean.sjkim
last_updated: 2026-06-17
name: "Support for Liquid Glass"
status: "release"
category: "mini-app-browser"
wikiurl: "https://jira.workers-hub.com/browse/LINEPLAN-82782"
---

# Support for Liquid Glass

## 0. Quick Reference

| 항목 | 내용 |
| --- | --- |
| Source Project File | [liquid-glass-support.md](/Users/user/mini-pm-docs/팀공통/projects/done/liquid-glass-support.md) |
| Category Hub | [README.md](README.md) |
| Category | `mini-app-browser` |
| Related Core Spec | - |
| Target / Release | `26.8.0` |
| Date Range | `2026-05-13 ~ 2026-05-28` |
| Primary Link | `https://jira.workers-hub.com/browse/LINEPLAN-82782` |
| Release Analysis | - |
| Expected Impact | Liquid Glass 강제 적용 이슈의 조기 식별과 QA 영향 범위 정렬 |
| Keywords | `liquid glass`, `iOS`, `browser UI`, `compatibility` |

## 1. Scenario Scope

| 항목 | 내용 |
| --- | --- |
| 시나리오 / 기능 | Liquid Glass compatibility support for MINI browser UI |
| 목적 | Liquid Glass 강제 적용 대응 범위와 현재 RELEASE 상태를 빠르게 재확인하기 위한 기준 문서 |
| 관련 페이지 / Surface | iOS UI / Header / Browser chrome / QA |
| 관련 범위 | Region: JP / TW / TH / Supported Device: iOS SP, iPad Primary Login, iPad Secondary Login |
| 상태 | `RELEASE` / target `26.8.0` / done backfill note |

## 2. Spec Index

| Path | Page / Surface | Spec No | 항목 | 비고 |
| --- | --- | --- | --- | --- |
| Source Section | iOS UI / Header / Browser chrome / QA | `001` | `대응 범위` | Liquid Glass 강제 적용 / Common 수정 영향 범위 불명확 상태 / 영향 지면과 확인 포인트 정리 상태 |
| Source Section | iOS UI / Header / Browser chrome / QA | `002` | `검증 포인트` | 공통 수정 영향 / Common 팀 변경 결과가 MINI App surface에 미치는 영향 확인 필요 |
| Source Section | iOS UI / Header / Browser chrome / QA | `003` | 지원 범위 / 롤아웃 조건 | 지원 지역: JP / TW / TH |
| Source Section | iOS UI / Header / Browser chrome / QA | `004` | 현재 확인 포인트 | Common 수정 영향 범위 결과 정리 필요 |
| Source Section | iOS UI / Header / Browser chrome / QA | `005` | 현재 기준으로 알아둬야 할 미확정 사항 | 영향 지면 최종 리스트 |
| Source Section | iOS UI / Header / Browser chrome / QA | `006` | 적용 범위 / 비대상 | Region: JP / TW / TH |
| Source Section | iOS UI / Header / Browser chrome / QA | `007` | 문제점 | 강제 적용 후 실제 영향 지면과 문제 발생 범위가 아직 완전히 정리되지 않은 상태 |

## 3. Detailed Specs

### Spec 001. `대응 범위`

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | iOS UI / Header / Browser chrome / QA |
| 유저 액션 / 트리거 | Liquid Glass compatibility support for MINI browser UI 범위 기능을 정리하거나 확인할 때 |
| 기본 동작 | Liquid Glass 강제 적용 / Common 수정 영향 범위 불명확 상태 / 영향 지면과 확인 포인트 정리 상태 |
| 정책 | Permission Setting Cancel 버튼 / native layer 구현 영향 범위 확인 필요 상태 / 예외 범위 포함 여부 확인 상태 / JP / TW / TH 대상 대응 |
| 예외 / 에러 | 없음 |
| XLT / Message | 없음 |
| 비고 / History | target `26.8.0` |

#### Source Highlights

| 항목 | As-Is | To-Be |
| --- | --- | --- |
| `Liquid Glass 강제 적용` | `Common 수정 영향 범위 불명확 상태` | `영향 지면과 확인 포인트 정리 상태` |
| `Permission Setting Cancel 버튼` | `native layer 구현 영향 범위 확인 필요 상태` | `예외 범위 포함 여부 확인 상태` |

#### `지원 스코프`

- `JP / TW / TH 대상 대응`
- `iOS SP 및 iPad Primary / Secondary Login 대상 대응`
- `Full View / Full-Flex View 기준 확인`

### Spec 002. `검증 포인트`

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | iOS UI / Header / Browser chrome / QA |
| 유저 액션 / 트리거 | Liquid Glass compatibility support for MINI browser UI 범위 기능을 정리하거나 확인할 때 |
| 기본 동작 | 공통 수정 영향 / Common 팀 변경 결과가 MINI App surface에 미치는 영향 확인 필요 |
| 정책 | 지면별 확인 / 영향 지면과 예외 지면 분리 정리 필요 / QA 연결 / 26.8.0 RELEASE 이후 영향 범위와 예외 지면 모니터링 필요 |
| 예외 / 에러 | QA 연결 / 26.8.0 RELEASE 이후 영향 범위와 예외 지면 모니터링 필요 |
| XLT / Message | 없음 |
| 비고 / History | target `26.8.0` |

#### Source Highlights

| 항목 | 내용 |
| --- | --- |
| `공통 수정 영향` | `Common 팀 변경 결과가 MINI App surface에 미치는 영향 확인 필요` |
| `지면별 확인` | `영향 지면과 예외 지면 분리 정리 필요` |
| `QA 연결` | `26.8.0 RELEASE 이후 영향 범위와 예외 지면 모니터링 필요` |

### Spec 003. 지원 범위 / 롤아웃 조건

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | iOS UI / Header / Browser chrome / QA |
| 유저 액션 / 트리거 | 배포 시점, rollout 조건, 후속 운영 이력을 확인할 때 |
| 기본 동작 | 지원 지역: JP / TW / TH |
| 정책 | 지원 디바이스: iOS SP, iPad Primary / Secondary Login / 지원 View: Full View, Full-Flex View |
| 예외 / 에러 | 없음 |
| XLT / Message | 없음 |
| 비고 / History | target `26.8.0` |

#### Source Highlights

- `지원 지역: JP / TW / TH`
- `지원 디바이스: iOS SP, iPad Primary / Secondary Login`
- `지원 View: Full View, Full-Flex View`
- `26.8.0 RELEASE 반영 후 영향 범위 결과 정리 필요`

### Spec 004. 현재 확인 포인트

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | iOS UI / Header / Browser chrome / QA |
| 유저 액션 / 트리거 | Liquid Glass compatibility support for MINI browser UI 범위 기능을 정리하거나 확인할 때 |
| 기본 동작 | Common 수정 영향 범위 결과 정리 필요 |
| 정책 | Jira workflow는 In Progress지만 rollout tracking은 26.8.0 / RELEASE로 정렬해 둔 상태 / roadmap / local project status의 26.8.0 / RELEASE 정합성은 맞췄고, rele… |
| 예외 / 에러 | 없음 |
| XLT / Message | 없음 |
| 비고 / History | target `26.8.0` |

#### Source Highlights

- `Common 수정 영향 범위 결과 정리 필요`
- `Jira workflow는 In Progress`지만 rollout tracking은 `26.8.0 / RELEASE`로 정렬해 둔 상태
- `roadmap / local project status`의 `26.8.0 / RELEASE` 정합성은 맞췄고, release 후 이슈 결과 정리 필요
- `지면별 예외 범위와 native 영향 포함 여부 재확인 필요`

### Spec 005. 현재 기준으로 알아둬야 할 미확정 사항

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | iOS UI / Header / Browser chrome / QA |
| 유저 액션 / 트리거 | Liquid Glass compatibility support for MINI browser UI 범위 기능을 정리하거나 확인할 때 |
| 기본 동작 | 영향 지면 최종 리스트 |
| 정책 | native layer 예외 처리 상세 / 릴리즈 후 follow-up 순서와 담당 분배 |
| 예외 / 에러 | 없음 |
| XLT / Message | 없음 |
| 비고 / History | target `26.8.0` |

#### Source Highlights

- `영향 지면 최종 리스트`
- `native layer 예외 처리 상세`
- `릴리즈 후 follow-up 순서와 담당 분배`

### Spec 006. 적용 범위 / 비대상

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | iOS UI / Header / Browser chrome / QA |
| 유저 액션 / 트리거 | Liquid Glass compatibility support for MINI browser UI 범위 기능을 정리하거나 확인할 때 |
| 기본 동작 | Region: JP / TW / TH |
| 정책 | Supported Device: iOS SP, iPad Primary Login, iPad Secondary Login / View: Full View, Full-Flex View |
| 예외 / 에러 | 없음 |
| XLT / Message | 없음 |
| 비고 / History | target `26.8.0` |

#### Source Highlights

- `Region: JP / TW / TH`
- `Supported Device: iOS SP, iPad Primary Login, iPad Secondary Login`
- `View: Full View, Full-Flex View`
- `LIFF Browser > See More > Permission Setting의 Cancel 버튼은 native layer 구현 영향 범위 포함`
- `Android 범위는 현재 primary source 기준 비대상`

### Spec 007. 문제점

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | iOS UI / Header / Browser chrome / QA |
| 유저 액션 / 트리거 | 기존 동작의 pain point나 제약을 검토할 때 |
| 기본 동작 | 강제 적용 후 실제 영향 지면과 문제 발생 범위가 아직 완전히 정리되지 않은 상태 |
| 정책 | Common 수정 결과를 MINI App 관점에서 다시 확인해야 하는 상태 / native layer 구현 영역과 Common 변경점이 함께 얽혀 있어 단순 문서 확인만으로 범위 확정이 어려운 상태 |
| 예외 / 에러 | 없음 |
| XLT / Message | 없음 |
| 비고 / History | target `26.8.0` |

#### Source Highlights

### 1. `영향 범위 확인 필요`

- `강제 적용 후 실제 영향 지면과 문제 발생 범위가 아직 완전히 정리되지 않은 상태`
- `Common 수정 결과를 MINI App 관점에서 다시 확인해야 하는 상태`

### 2. `릴리즈 후 의존성 지속`

- `native layer 구현 영역과 Common 변경점이 함께 얽혀 있어 단순 문서 확인만으로 범위 확정이 어려운 상태`
- `현재 status는 RELEASE지만 세부 영향 범위 결과 정리는 여전히 진행 중인 상태`

## 4. Related Notes

- category hub: [README.md](README.md)
- source project: [liquid-glass-support.md](/Users/user/mini-pm-docs/팀공통/projects/done/liquid-glass-support.md)
- related core spec: -
- primary wiki: `https://jira.workers-hub.com/browse/LINEPLAN-82782`
- release analysis: -
- release summary: -
- jira: -
---

## 日本語訳

> 多国籍チームで参照しやすいように追加した日本語訳です。仕様判断では、上部の原文と最新の担当チーム確認を優先してください。

# Support for Liquid Glass

## 0. Quick Reference

|アイテム|コンテンツ|
| --- | --- |
| Source Project File | [liquid-glass-support.md](/Users/user/mini-pm-docs/팀공통/projects/done/liquid-glass-support.md) |
| Category Hub | [README.md]（README.md）|
|カテゴリ| `mini-app-browser` |
| Related Core Spec | - |
|ターゲット/リリース| `26.8.0` |
| Date Range | 「2026-05-13〜2026-05-28」|
| Primary Link | 「https://jira.workers-hub.com/browse/LINEPLAN-82782」
| Release Analysis | - |
| Expected Impact | Liquid Glass強制適用問題の早期識別とQA影響範囲の整列
|キーワード`liquid glass`、`iOS`、`browser UI`、`compatibility` |

## 1. Scenario Scope

|アイテム|コンテンツ|
| --- | --- |
|シナリオ/機能| Liquid Glass compatibility support for MINI browser UI |
|目的| Liquid Glass強制適用対応範囲と現在のRELEASE状態を迅速に再確認するための基準文書
|関連ページ/ Surface | iOS UI / Header / Browser chrome / QA |
|関連範囲| Region: JP / TW / TH / Supported Device: iOS SP、iPad Primary Login、iPad Secondary Login |
|状態`RELEASE`/target `26.8.0`/done backfill note |

## 2. Spec Index| Path | Page / Surface | Spec No |アイテム|備考
| --- | --- | --- | --- | --- |
|ソースセクション| iOS UI / Header / Browser chrome / QA | `001` | 「対応範囲」| Liquid Glass 強制適用 / Common 修正 影響範囲 不明確状態 / 影響
|ソースセクション| iOS UI / Header / Browser chrome / QA | `002` | 「検証ポイント」|共通修正の影響/共通チームの変更結果がMINIアプリの表面に与える影響を確認する必要があります。
|ソースセクション| iOS UI / Header / Browser chrome / QA | `003` |サポート範囲/ロールアウト条件|サポートエリア：JP / TW / TH |
|ソースセクション| iOS UI / Header / Browser chrome / QA | `004` |現在の確認ポイント共通修正影響範囲結果クリーンアップが必要
|ソースセクション| iOS UI / Header / Browser chrome / QA | `005` |現在の基準として知っておくべき未確定事項影響床の最終リスト|
|ソースセクション| iOS UI / Header / Browser chrome / QA | `006` |適用範囲/非対象|地域：JP / TW / TH |
|ソースセクション| iOS UI / Header / Browser chrome / QA | `007` |問題強制適用後の実際の影響

## 3. Detailed Specs

### Spec 001. `対応範囲`

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | iOS UI / Header / Browser chrome / QA |
|ユーザーアクション/トリガーLiquid Glass compatibility support for MINI browser UIスコープ機能をクリーンアップまたは確認するとき
|基本動作Liquid Glass 強制適用 / Common 修正 影響範囲 不明確状態 / 影響
|ポリシー| Permission Setting Cancel ボタン / native layer 実装 影響範囲確認 必要状態 / 例外範囲を含めるか確認状態 / JP / TW / TH 対象対応
|例外/エラー|なし
| XLT /メッセージ|なし
|備考/歴史target `26.8.0` |

#### Source Highlights

|アイテム| As-Is | To-Be |
| --- | --- | --- |
| 「Liquid Glass強制適用」 「共通修正影響範囲不明状態」 「影響地面と確認ポイント整理状態」
| 「Permission Setting Cancelボタン」 `native layer実装の影響範囲を確認する必要がある状態` | 「例外範囲が含まれているかどうかを確認するステータス」

#### `サポートスコープ`

- 「JP/TW/TH対象対応」
- 「iOS SPおよびiPad Primary / Secondary Loginターゲット対応」
- 「Full View / Full-Flex View基準の確認」

### Spec 002. 「検証ポイント」|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | iOS UI / Header / Browser chrome / QA |
|ユーザーアクション/トリガーLiquid Glass compatibility support for MINI browser UIスコープ機能をクリーンアップまたは確認するとき
|基本動作共通修正の影響/共通チームの変更結果がMINIアプリの表面に与える影響を確認する必要があります。
|ポリシー|地面別の確認/影響
|例外/エラー| QA接続/ 26.8.0 RELEASE以降の影響範囲と例外地上監視が必要
| XLT /メッセージ|なし
|備考/歴史target `26.8.0` |

#### Source Highlights

|アイテム|コンテンツ|
| --- | --- |
| 「共通修正の影響」 「Commonチームの変更結果がMINI App surfaceに与える影響を確認する必要がある」
| 「地面別確認」 「影響のある地面と例外の地面分離のクリーンアップが必要」
| 「QA接続」| 「26.8.0 RELEASE以降の影響範囲と例外地上監視が必要」

### Spec 003. サポート範囲/ロールアウト条件

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | iOS UI / Header / Browser chrome / QA |
|ユーザーアクション/トリガー配布時点、ロールアウト条件、その後の運用履歴を確認するとき
|基本動作サポートエリア：JP / TW / TH |
|ポリシー|サポートデバイス：iOS SP、iPad Primary / Secondary Login /サポートView：Full View、Full-Flex View |
|例外/エラー|なし
| XLT /メッセージ|なし
|備考/歴史target `26.8.0` |

#### Source Highlights

- 「サポートエリア：JP / TW / TH」
- 「サポートデバイス：iOS SP、iPad Primary / Secondary Login」
- 「サポートView：Full View、Full-Flex View」
- `26.8.0 RELEASE反映後の影響範囲の結果クリーンアップが必要`

### Spec 004. 現在の確認ポイント

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | iOS UI / Header / Browser chrome / QA |
|ユーザーアクション/トリガーLiquid Glass compatibility support for MINI browser UIスコープ機能をクリーンアップまたは確認するとき
|基本動作共通修正影響範囲結果クリーンアップが必要
|ポリシー| Jira workflowはIn Progressですが、rollout trackingは26.8.0 / RELEASEにソートしておいた状態 / roadmap / local project statusの26.8.0 / RELEASE整合性は合って、rele… |
|例外/エラー|なし
| XLT /メッセージ|なし
|備考/歴史target `26.8.0` |

#### Source Highlights- 「共通修正影響範囲結果クリーンアップが必要」
- `Jira workflowはIn Progress`がrollout trackingは`26.8.0/RELEASE`でソートしておいた状態
- `roadmap/local project status`の`26.8.0/RELEASE`の整合性は合っており、release後の問題結果の整理が必要
- 「地面固有の例外範囲とネイティブ影響を含めるかどうかを再確認する必要がある」

### Spec 005. 現在の基準として知っておくべき未確定事項

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | iOS UI / Header / Browser chrome / QA |
|ユーザーアクション/トリガーLiquid Glass compatibility support for MINI browser UIスコープ機能をクリーンアップまたは確認するとき
|基本動作影響床の最終リスト|
|ポリシー|ネイティブレイヤー例外処理の詳細/リリース後のフォローアップ順序と担当配布|
|例外/エラー|なし
| XLT /メッセージ|なし
|備考/歴史target `26.8.0` |

#### Source Highlights

- 「影響地面最終リスト」
- `native layer例外処理の詳細`
- 「リリース後のフォローアップ順序と担当の配布」

### Spec 006. 適用範囲/非対象

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | iOS UI / Header / Browser chrome / QA |
|ユーザーアクション/トリガーLiquid Glass compatibility support for MINI browser UIスコープ機能をクリーンアップまたは確認するとき
|基本動作地域：JP / TW / TH |
|ポリシー| Supported Device: iOS SP, iPad Primary Login, iPad Secondary Login / View: Full View, Full-Flex View |
|例外/エラー|なし
| XLT /メッセージ|なし
|備考/歴史target `26.8.0` |

#### Source Highlights

- `Region: JP / TW / TH`
- 「Supported Device: iOS SP、iPad Primary Login、iPad Secondary Login」
- `View: Full View, Full-Flex View`
- 「LIFF Browser> See More> Permission SettingのCancelボタンには、ネイティブレイヤーの実装影響範囲が含まれています」
- 「Androidの範囲は現在のプライマリソースベースの非ターゲット」

### Spec 007. 問題|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | iOS UI / Header / Browser chrome / QA |
|ユーザーアクション/トリガー既存の動作のペインポイントまたは制約を確認するとき
|基本動作強制適用後の実際の影響
|ポリシー|共通修正の結果をMINIアプリの観点から再確認する必要があるステータス/ネイティブレイヤ実装領域と共通変更点が一緒に絡み合っているため、単純な文書を確認するだけでは範囲確定が困難です。
|例外/エラー|なし
| XLT /メッセージ|なし
|備考/歴史target `26.8.0` |

#### Source Highlights

### 1. 「影響範囲の確認が必要」

- 「強制適用後の実際の影響地面と問題発生範囲がまだ完全に整理されていない状態」
- 「共通修正結果をMINIアプリの観点から再確認する必要がある状態」

### 2. 「リリース後の依存関係の継続」

- `native layer実装領域とCommon変更点が一緒に絡み合っており、単純文書確認だけで範囲確定が難しい状態`
- 「現在のステータスはRELEASEですが、詳細な影響範囲の結果のクリーンアップはまだ進行中です」

## 4. Related Notes

- category hub: [README.md](README.md)
- source project: [liquid-glass-support.md](/Users/user/mini-pm-docs/팀공통/projects/done/liquid-glass-support.md)
- related core spec: -
- primary wiki: `https://jira.workers-hub.com/browse/LINEPLAN-82782`
- release analysis: -
- release summary: -
- jira: -
