---
title: "Navigation ABT Implementation"
owner: Jean.sjkim
last_updated: 2026-06-17
name: "Navigation ABT Implementation"
status: "release"
category: "mini-app-browser"
wikiurl: "https://wiki.workers-hub.com/display/CommunicationCompany/LINE+MINI+PF+-+Navigation+ABT+Implementation"
---

# Navigation ABT Implementation

## 0. Quick Reference

| 항목 | 내용 |
| --- | --- |
| Source Project File | [navigation-abt-implementation.md](/Users/user/mini-pm-docs/팀공통/projects/done/navigation-abt-implementation.md) |
| Baseline Spec | [04-navigation-bar-abt.md](04-navigation-bar-abt.md) |
| Category | `mini-app-browser` |
| Target / Release | `26.7.0` |
| Primary Source | `LINE MINI PF - Navigation ABT Implementation` (`pageId=3777200378`, `v14`) |
| Keywords | `T1 rollout`, `Full-Flex View`, `Family Service`, `See More`, `Close`, `Minimize`, `ESC cleanup` |
| 목적 | Navigation Bar ABT의 승자안 `T1`을 실제 운영 navigation 규칙으로 승격한 rollout 기준 문서 |

## 1. Scenario Scope

| 항목 | 내용 |
| --- | --- |
| 시나리오 / 기능 | Navigation Bar ABT 승자안의 전면 적용 |
| 목적 | `Close`와 `Minimize` 역할을 분리한 `T1` 패턴을 `Full-Flex View / Family Service`까지 확장 |
| 관련 페이지 | Header / Swipe Down / See More / Action Sheet / Multi-tab |
| 관련 플랫폼 / Surface | MINI App / Family Service / Full-Flex View / iOS / Android / iPad |
| 우선순위 | `P0` |

## 2. Spec Index

| Path | Page / Surface | Spec No | 항목 | 비고 |
| --- | --- | --- | --- | --- |
| Winning Pattern | Header / Gesture | `001` | `T1` 구조를 기본 navigation으로 고정 | `Back + See More + Close` |
| Action Relocation | See More / Action Sheet | `002` | 기능 재배치와 menu 구성 | `Minimize`는 header 밖으로 이동 |
| Scope Extension | Full-Flex / Family Service | `003` | ABT 바깥 surface로 확장 | `menu style` 포함 |
| Rollout / Cleanup | ESC / Client code | `004` | 실험 코드 제거와 rollout 기준 | target `26.7.0` |
| Open Points | Support matrix / flag | `005` | release 후에도 남는 운영 확인 포인트 | `TBD` 값 존재 |

## 3. Detailed Specs

### Spec 001. `T1` winning pattern을 기본 navigation으로 적용

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Header / Swipe Down |
| 유저 액션 / 트리거 | `26.7.0` rollout 이후 대상 surface에서 navigation bar를 노출 |
| 기본 동작 | ABT winner인 `T1`을 전체 사용자 기본 구조로 사용 |
| 정책 | header는 `Back + See More + Close`, `Minimize`는 header button이 아니라 `Swipe Down` gesture로 제공 |
| 예외 / 에러 | 하위 앱 버전 호환 범위가 정리되지 않은 surface는 rollout 전 별도 확인 필요 |
| XLT / Message | 기존 `T1` 기준 menu key 체계를 따르되 실험군 분기용 key/branch는 정리 대상 |
| 비고 / History | `C / T2`는 실험 검증용 조합이고, release 이후 운영 기본값에서는 제거 대상 |

#### 적용 후 UI 규칙

| 위치 | 적용 규칙 |
| --- | --- |
| Header left | `Back` |
| Header right | `See More`, `Close` |
| Gesture | `Swipe Down = Minimize` |
| 기본 의도 분리 | `Close = 종료`, `Minimize = 일시 축소`, `See More = 부가 액션 진입` |

### Spec 002. `See More`와 Action Sheet에 기능을 재배치

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | See More / Action Sheet / Multi-tab |
| 유저 액션 / 트리거 | 사용자가 header의 `See More`를 탭 |
| 기본 동작 | `See More`가 Action Sheet 진입점 역할을 하고, header에서 빠진 부가 기능은 Action Sheet로 이동 |
| 정책 | 상단 button은 `Multi-tab + Refresh`, 하단 list는 `Minimize / Share / Add to Home Screen / Bookmark / Settings / Provider Information` 구성 |
| 예외 / 에러 | `Tall`, `Compact`는 Action Sheet 자체를 설정할 수 없어서 동일 구조를 그대로 적용할 수 없음 |
| XLT / Message | label/용어는 [04-navigation-bar-abt.md](04-navigation-bar-abt.md)의 menu key 체계를 기준으로 이어짐 |
| 비고 / History | `Multi-tab` 화면 자체에서는 Action Sheet를 제거하는 방향으로 정리됨 |

#### Action Sheet 구성 기준

| 구역 | 항목 |
| --- | --- |
| Top buttons | `Multi-tab`, `Refresh` |
| Menu list | `Minimize`, `Share`, `Add to Home Screen`, `Bookmark`, `Settings`, `Provider Information` |
| Header에서 내려간 기능 | `Minimize` |
| Header에 남는 기능 | `Close`, `See More` |

### Spec 003. `Full-Flex View / Family Service`로 확장 적용

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Full-Flex View / Family Service / LIFF |
| 유저 액션 / 트리거 | ABT 대상이 아니던 surface에도 동일 navigation rule을 적용 |
| 기본 동작 | ABT에서 검증한 `T1` 구조를 `Family Service`와 `Full-Flex View`에 동일하게 확장 |
| 정책 | `Full-Flex modal mode on = See More 숨김`, `modal mode off = See More 노출` |
| 예외 / 에러 | source 문서의 support matrix가 비어 있어 region/device/type별 실제 지원 범위는 QA/release 직전 재확인 필요 |
| XLT / Message | 기존 header/menu wording을 surface별로 새로 분기하기보다 공통 패턴을 유지하는 방향 |
| 비고 / History | `2026-04-08` 메모에서 `Full-Flex`의 모든 menu style 적용 요청이 반영됨 |

#### Full-Flex 확장 메모

| 항목 | 적용 규칙 |
| --- | --- |
| Service type | `Family Service`까지 확장 |
| LIFF type | `Full-Flex View`까지 확장 |
| Menu style | `lightIcon`, `darkIcon`, `light`, `light_translucent`, `dark_translucent` 모두 검토 대상 |
| Modal mode | `on = See More hide`, `off = See More show` |

### Spec 004. rollout 시점에 실험 코드와 분기 코드를 정리

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | ESC / Client navigation code |
| 유저 액션 / 트리거 | `26.7.0` release 준비 및 rollout |
| 기본 동작 | `T1`을 winner rollout으로 고정하고, `C / T2` 실험 분기와 ESC 기반 제어를 정리 |
| 정책 | 실험 상태가 아니라 운영 기본 navigation 규칙으로 전환하는 것이므로, client 코드에서 `C / T2` 전용 로직 제거가 필요 |
| 예외 / 에러 | lower app version compatibility 전략은 app 개발자와 최종 정렬 필요 |
| XLT / Message | 실험 전용 문자열 분기나 config key는 제거/정리 대상 |
| 비고 / History | source 문서의 핵심 deliverable은 UI redesign 자체보다 `winner rollout + cleanup`에 가까움 |

#### rollout 기준

| 항목 | 기준 |
| --- | --- |
| Winning group | `T1` |
| Target version | `26.7.0` |
| Region note | `TW/TH full rollout 100%` 문구 존재 |
| Cleanup 대상 | `ESC experimental control`, `C/T2 group branch`, legacy test-only code |

### Spec 005. release 이후에도 남는 운영 확인 포인트

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Rollout support matrix / feature flag / checklist |
| 유저 액션 / 트리거 | release 후 영향 범위 점검 또는 후속 spec 질문 |
| 기본 동작 | 문서에 남은 `TBD`와 공란 항목은 운영 reference로 별도 관리 |
| 정책 | `feature flag name`, `release checklist`, `support matrix`는 문서상 확정값이 아니므로 질문 시 단정하지 않음 |
| 예외 / 에러 | region/device/LIFF type별 지원 여부를 이 문서만으로 확정할 수 없음 |
| XLT / Message | 없음 |
| 비고 / History | 이 문서는 rollout 기준서이고, 세부 실험 정의는 [04-navigation-bar-abt.md](04-navigation-bar-abt.md)를 함께 봐야 함 |

## 4. Related Notes

- baseline experiment spec: [04-navigation-bar-abt.md](04-navigation-bar-abt.md)
- source project: [navigation-abt-implementation.md](/Users/user/mini-pm-docs/팀공통/projects/done/navigation-abt-implementation.md)
- primary wiki: `https://wiki.workers-hub.com/display/CommunicationCompany/LINE+MINI+PF+-+Navigation+ABT+Implementation`
- winner selection background: `T1`에서 `Close` 증가, 의도치 않은 `Minimize` 감소, Action Sheet usage 개선 신호 확인
- release summary: Navigation Bar ABT 결과를 `Full-Flex View / Family Service`까지 확대 적용해 UI 일관성을 확보하고 FFV 후속 작업 기반을 마련
---

## 日本語訳

> 多国籍チームで参照しやすいように追加した日本語訳です。仕様判断では、上部の原文と最新の担当チーム確認を優先してください。

# Navigation ABT Implementation

## 0. Quick Reference

|アイテム|コンテンツ|
| --- | --- |
| Source Project File | [navigation-abt-implementation.md](/Users/user/mini-pm-docs/팀공통/projects/done/navigation-abt-implementation.md)|
| Baseline Spec | [04-navigation-bar-abt.md]（04-navigation-bar-abt.md）|
|カテゴリ| `mini-app-browser` |
|ターゲット/リリース| 「26.7.0」|
| Primary Source | 「LINE MINI PF - Navigation ABT Implementation」（「pageId = 3777200378」、「v14」）|
|キーワード「T1 rollout」、「Full-Flex View」、「Family Service」、「See More」、「Close」、「Minimize」、「ESC cleanup」
|目的|ナビゲーションバーABTの勝者の「T1」を実際の運用ナビゲーションルールに昇格したロールアウト基準文書

## 1. Scenario Scope

|アイテム|コンテンツ|
| --- | --- |
|シナリオ/機能|ナビゲーションバーABTの勝者の前面適用|
|目的| 「Close」と「Minimize」の役割を分離した「T1」パターンを「Full-Flex View / Family Service」に拡張
|関連ページ| Header / Swipe Down / See More / Action Sheet / Multi-tab |
|関連プラットフォーム/ Surface | MINI App / Family Service / Full-Flex View / iOS / Android / iPad |
|優先順位「P0」|

## 2. Spec Index

| Path | Page / Surface | Spec No |アイテム|備考
| --- | --- | --- | --- | --- |
|ウィニングパターン| Header / Gesture | `001` | `T1`構造をデフォルトのナビゲーションに固定「Back + See More + Close」|
| Action Relocation | See More / Action Sheet | `002` |機能の再配置とメニューの設定| `Minimize`はヘッダーから移動します。
| Scope Extension |フルフレックス/ファミリーサービス| `003` | ABTの外側の表面に拡張| `menu style`を含む|
| Rollout / Cleanup | ESC /クライアントコード| `004` |実験コードの削除とロールアウト基準| target `26.7.0` |
|オープンポイント|サポートマトリックス/フラグ| `005` |リリース後も残る運用確認ポイント`TBD`値存在|

## 3. Detailed Specs

### Spec 001. `T1` winning patternをデフォルトのナビゲーションとして適用|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface |ヘッド/スイープダウン|
|ユーザーアクション/トリガー`26.7.0`ロールアウト後にターゲットサーフェスでナビゲーションバーを公開
|基本動作ABT Winnerの `T1`をフルユーザーの基本構造として使用
|ポリシー|ヘッダーは `Back + See More + Close`、 `Minimize`はheaderボタンではなく `Swipe Down` gestureで提供
|例外/エラー|サブアプリバージョン互換範囲がクリーンアップされていない surface は rollout 前に別途確認が必要
| XLT /メッセージ|従来の `T1` 基準 menu key スキームに従うが実験群分岐用 key/branch は整理対象
|備考/歴史「C/T2」は実験検証用の組合せであり、release以降の運用デフォルトでは削除対象

#### 適用後のUIルール

|場所適用規則
| --- | --- |
|ヘッドレフト| `Back` |
| Header right | 「See More」、「Close」|
| Gesture | 「Swipe Down = Minimize」
|基本的な意図の分離「Close =終了」、「Minimize =一時的な縮小」、「See More =追加のアクションエントリ」

### Spec 002. `See More`とAction Sheetに機能を再配置

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | See More / Action Sheet / Multi-tab |
|ユーザーアクション/トリガーユーザーがヘッダーの `See More`をタップ
|基本動作「See More」がAction Sheetエントリポイントとして機能し、headerから抜けたアドオンはAction Sheetに移動
|ポリシー|上のボタンは `Multi-tab + Refresh`、下のリストは `Minimize / Share / Add to Home Screen / Bookmark / Settings / Provider Information`
|例外/エラー| `Tall`、`Compact`はAction Sheet自体を設定できないため、同じ構造をそのまま適用できません。
| XLT /メッセージ|ラベル/用語は、[04-navigation-bar-abt.md]（04-navigation-bar-abt.md）のメニューキースキームに基づいています。
|備考/歴史`Multi-tab`画面自体はAction Sheetを削除する方向に整理されています。

#### Action Sheet 構成基準

|ゾーン|アイテム|
| --- | --- |
|トップボタン| `Multi-tab`、`Refresh` |
|メニューリスト| `Minimize`、`Share`、`Add to Home Screen`、`Bookmark`、`Settings`、`Provider Information` |
|ヘッダーから降りた機能`Minimize` |
| Headerに残る機能「Close」、「See More」|

### Spec 003. `Full-Flex View/Family Service`で拡張を適用|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface |フルフレックスビュー/ファミリーサービス/ LIFF |
|ユーザーアクション/トリガーABT対象ではなかったサーフェスにも同じナビゲーションルールを適用
|基本動作ABTで検証した「T1」構造を「Family Service」と「Full-Flex View」に等しく拡張
|ポリシー| 「Full-Flex modal mode on = See Moreを隠す」、「modal mode off = See More露出」
|例外/エラー| sourceドキュメントのsupport matrixが空で、region / device / typeによる実際のサポート範囲はQA / releaseの直前に再確認が必要です。
| XLT /メッセージ|既存のheader / menu wordingをサーフェスごとに新しく分岐するよりも共通パターンを維持する方向
|備考/歴史「2026-04-08」メモに「Full-Flex」のすべてのメニュースタイル適用要求が反映されています。

#### Full-Flex拡張メモ

|アイテム|適用規則
| --- | --- |
|サービスタイプ| 「Family Service」まで拡張
| LIFFタイプ| 「Full-Flex View」まで拡張
|メニュースタイル| `lightIcon`、`darkIcon`、`light`、`light_translucent`、`dark_translucent`すべてレビュー
|モードモード| 「on = See More hide」、「off = See More show」

### Spec 004. ロールアウト時に実験コードと分岐コードを整理

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | ESC / Client navigation code |
|ユーザーアクション/トリガー`26.7.0` release準備とロールアウト|
|基本動作「T1」をウィナーロールアウトで固定し、「C / T2」実験分岐とESCベースの制御を整理
|ポリシー|実験的な状態ではなく、運用のデフォルトのナビゲーションルールに切り替えるので、クライアントコードから `C / T2`専用ロジックを削除する必要があります。
|例外/エラー| lower app version compatibility戦略はapp開発者との最終的なソートが必要
| XLT /メッセージ|実験専用の文字列ブランチまたは設定キーは削除/クリーンアップ
|備考/歴史sourceドキュメントのコアdeliverableはUI redesign自体よりも `winner rollout + cleanup`に近い

#### rollout基準

|アイテム|基準
| --- | --- |
|ウィニンググループ| `T1` |
|ターゲットバージョン| 「26.7.0」|
|地域ノート| 「TW / THフルロールアウト100％」フレーズ存在|
|クリーンアップターゲット| 「ESC experimental control」、「C / T2 group branch」、legacy test-only code |

### Spec 005. リリース後も残る運用確認ポイント|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | Rollout support matrix/feature flag/checklist | REVOLVE
|ユーザーアクション/トリガーリリース後の影響範囲チェックまたはフォローアップスペック質問|
|基本動作文書に残った `TBD` と空欄項目は運用リファレンスで別途管理
|ポリシー| 「feature flag name」、「release checklist」、「support matrix」は文書上の確定値ではないため、質問時に決定しません。
|例外/エラー| region / device / LIFFタイプによってサポートされているかどうかをこの文書だけで確認することはできません。
| XLT /メッセージ|なし
|備考/歴史この文書はロールアウト基準であり、詳細な実験定義は[04-navigation-bar-abt.md]（04-navigation-bar-abt.md）を一緒に見なければなりません。

## 4. Related Notes

- baseline experiment spec: [04-navigation-bar-abt.md](04-navigation-bar-abt.md)
- source project: [navigation-abt-implementation.md](/Users/user/mini-pm-docs/팀공통/projects/done/navigation-abt-implementation.md)
- primary wiki: `https://wiki.workers-hub.com/display/CommunicationCompany/LINE+MINI+PF+-+Navigation+ABT+Implementation`
- winner selection background: `T1`で`Close`増加、意図しない`Minimize`減少、Action Sheet usage改善信号確認
- release summary: Navigation Bar ABT結果を「Full-Flex View / Family Service」まで拡大適用してUIの一貫性を確保し、FFV以降の作業基盤を設ける
