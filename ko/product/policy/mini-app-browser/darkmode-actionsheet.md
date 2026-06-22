---
title: "DarkMode Support for ActionSheet"
owner: Jean.sjkim
last_updated: 2026-06-17
name: "DarkMode Support for ActionSheet"
status: "release"
category: "mini-app-browser"
wikiurl: "https://wiki.workers-hub.com/pages/viewpage.action?pageId=4082420533"
---

# DarkMode Support for ActionSheet

## 0. Quick Reference

| 항목 | 내용 |
| --- | --- |
| Source Project File | [darkmode-actionsheet.md](/Users/user/mini-pm-docs/팀공통/projects/done/darkmode-actionsheet.md) |
| Category Hub | [README.md](README.md) |
| Category | `mini-app-browser` |
| Related Core Spec | - |
| Target / Release | `26.8.0` |
| Date Range | `2026-04-20 ~ 2026-06-09` |
| Primary Link | `https://wiki.workers-hub.com/pages/viewpage.action?pageId=4082420533` |
| Release Analysis | - |
| Expected Impact | LIFF Browser 기준 Header·Action Menu Popup dark mode 정책 일원화 |
| Keywords | `dark mode`, `header`, `action menu popup`, `adaptable color scheme` |

## 1. Scenario Scope

| 항목 | 내용 |
| --- | --- |
| 시나리오 / 기능 | LIFF Browser Header / Action Menu Popup dark mode support |
| 목적 | Header와 Action Menu Popup의 dark mode 기준을 릴리즈 후에도 다시 확인할 수 있도록 남기는 기준 문서 |
| 관련 페이지 / Surface | Header / Action Menu Popup / LIFF Browser |
| 관련 범위 | LIFF Browser Header와 Action Menu Popup color policy 정리 범위 / Compact / Tall / Full / Full-Flex와 MINI / Family / Legacy 등 영향 범위 검토 |
| 상태 | `RELEASE` / target `26.8.0` / done backfill note |

## 2. Spec Index

| Path | Page / Surface | Spec No | 항목 | 비고 |
| --- | --- | --- | --- | --- |
| Source Section | Header / Action Menu Popup / LIFF Browser | `001` | Color mode 판단 정책 | Header / Popup 관계 / 서로 다른 mode로 표시될 가능성 있음 / 항상 동일한 mode로 표시 |
| Source Section | Header / Action Menu Popup / LIFF Browser | `002` | As-Is / To-Be 동작 차이 | LIFF Browser = Light / Header / Popup 모두 Light일 수 있음 / Header Light, Po… |
| Source Section | Header / Action Menu Popup / LIFF Browser | `003` | 적용 범위와 디자인 가이드 | Region / Device / View Type / Service Type matrix / 표는 존재 / 실제 support … |
| Source Section | Header / Action Menu Popup / LIFF Browser | `004` | 지원 범위 / 롤아웃 조건 | 현재 추적 기준 타겟 버전 v26.8.0 |
| Source Section | Header / Action Menu Popup / LIFF Browser | `005` | 현재 확인 포인트 | 현재 문서/운영 추적 상태는 RELEASE로 정렬했고, 기존 scrum 메모는 QA f/up, 26.8.0 Dev 완료 이력으로… |
| Source Section | Header / Action Menu Popup / LIFF Browser | `006` | 현재 기준으로 알아둬야 할 미확정 사항 | region / device / view type / service type 별 support matrix 값 공란 |
| Source Section | Header / Action Menu Popup / LIFF Browser | `007` | 적용 범위 / 비대상 | LIFF Browser Header와 Action Menu Popup color policy 정리 범위 |
| Source Section | Header / Action Menu Popup / LIFF Browser | `008` | 문제점 | Action Menu Popup이 단말 dark mode만 단독으로 따라가면 Header와 Popup의 표시 mode가 불일치 … |

## 3. Detailed Specs

### Spec 001. Color mode 판단 정책

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Header / Action Menu Popup / LIFF Browser |
| 유저 액션 / 트리거 | 해당 기능의 동작 규칙이나 운영 정책을 설계·검토할 때 |
| 기본 동작 | Header / Popup 관계 / 서로 다른 mode로 표시될 가능성 있음 / 항상 동일한 mode로 표시 |
| 정책 | 판단 기준 / 단말 dark mode 영향으로 Popup이 단독 동작 가능 / LIFF Browser adaptable color scheme 결과 기준으로 함께 동작 / UX 결과 / 한 화면 안에 light/dark 혼재 가능 / LIFF Bro… |
| 예외 / 에러 | 없음 |
| XLT / Message | 없음 |
| 비고 / History | target `26.8.0` |

#### Source Highlights

| 항목 | As-Is | To-Be |
| --- | --- | --- |
| Header / Popup 관계 | 서로 다른 mode로 표시될 가능성 있음 | 항상 동일한 mode로 표시 |
| 판단 기준 | 단말 dark mode 영향으로 Popup이 단독 동작 가능 | `LIFF Browser adaptable color scheme` 결과 기준으로 함께 동작 |
| UX 결과 | 한 화면 안에 light/dark 혼재 가능 | LIFF Browser 전체 컨텍스트와 일관성 유지 |

#### 핵심 정책

- 기준의 단말 system dark mode 배제와 `LIFF Browser adaptable color scheme 적용 결과` 고정
- LIFF Browser `Light` 표시 시 Header와 Action Menu Popup의 `Light` 일괄 적용
- LIFF Browser `Dark` 표시 시 Header와 Action Menu Popup의 `Dark` 일괄 적용

### Spec 002. As-Is / To-Be 동작 차이

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Header / Action Menu Popup / LIFF Browser |
| 유저 액션 / 트리거 | LIFF Browser Header / Action Menu Popup dark mode support 범위 기능을 정리하거나 확인할 때 |
| 기본 동작 | LIFF Browser = Light / Header / Popup 모두 Light일 수 있음 / Header Light, Popup Light |
| 정책 | LIFF Browser = Dark / Header / Popup 불일치 가능 / Header Dark, Popup Dark / 현재 문서의 문제 제기 Header는 light, Popup은 dark 형태의 모드 분리 가능성 |
| 예외 / 에러 | 없음 |
| XLT / Message | 없음 |
| 비고 / History | target `26.8.0` |

#### Source Highlights

| 항목 | As-Is | To-Be |
| --- | --- | --- |
| `LIFF Browser = Light` | Header / Popup 모두 Light일 수 있음 | Header `Light`, Popup `Light` |
| `LIFF Browser = Dark` | Header / Popup 불일치 가능 | Header `Dark`, Popup `Dark` |

#### 정리 메모

- 현재 문서의 문제 제기 `Header는 light, Popup은 dark` 형태의 모드 분리 가능성
- To-Be 핵심의 light/dark 무관 `Header와 Popup 동일 mode` 묶음 정책

### Spec 003. 적용 범위와 디자인 가이드

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Header / Action Menu Popup / LIFF Browser |
| 유저 액션 / 트리거 | LIFF Browser Header / Action Menu Popup dark mode support 범위 기능을 정리하거나 확인할 때 |
| 기본 동작 | Region / Device / View Type / Service Type matrix / 표는 존재 / 실제 support 값은 비어 있음 |
| 정책 | Design / 기존 design guideline 사용 / iOS / Android 가이드 링크 명시 / LIFF / non-LIFF / scope 항목 존재 / 지원 여부는 아직 표에 기입되지 않음 |
| 예외 / 에러 | support 칸 공란에 따른 실제 지원 범위 확정 문서 판단 보류 상태 |
| XLT / Message | 없음 |
| 비고 / History | target `26.8.0` |

#### Source Highlights

| 항목 | 현재 문서 상태 | 메모 |
| --- | --- | --- |
| Region / Device / View Type / Service Type matrix | 표는 존재 | 실제 support 값은 비어 있음 |
| Design | 기존 design guideline 사용 | iOS / Android 가이드 링크 명시 |
| LIFF / non-LIFF | scope 항목 존재 | 지원 여부는 아직 표에 기입되지 않음 |

#### 범위 메모

- 위키의 `JP/TW/TH`, `Android/iOS/iPad/DT`, `Compact/Tall/Full/Full-Flex`, `Verified/Unverified/Legacy/Family Service/Other 3rd Party`, `LIFF/non-LIFF(IAB)` 범위 표 존재
- support 칸 공란에 따른 실제 지원 범위 확정 문서 판단 보류 상태

### Spec 004. 지원 범위 / 롤아웃 조건

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Header / Action Menu Popup / LIFF Browser |
| 유저 액션 / 트리거 | 배포 시점, rollout 조건, 후속 운영 이력을 확인할 때 |
| 기본 동작 | 현재 추적 기준 타겟 버전 v26.8.0 |
| 정책 | 일정 PLAN ~ 2026-04-10, Design ~ 2026-04-17, Dev 2026-04-20~2026-05-08, QA 2026-05-13~2026-05-28 / region / device / view type / service type… |
| 예외 / 에러 | region / device / view type / service type / LIFF-non-LIFF 기준 scope matrix 존재, support 값 공란 상태 |
| XLT / Message | 없음 |
| 비고 / History | target `26.8.0` |

#### Source Highlights

- 현재 추적 기준 타겟 버전 `v26.8.0`
- 일정 `PLAN ~ 2026-04-10`, `Design ~ 2026-04-17`, `Dev 2026-04-20~2026-05-08`, `QA 2026-05-13~2026-05-28`
- region / device / view type / service type / LIFF-non-LIFF 기준 scope matrix 존재, support 값 공란 상태
- 실제 롤아웃 범위는 `v26.8.0 RELEASE 반영` 기준으로 보관하되 support matrix는 계속 미확정 상태

### Spec 005. 현재 확인 포인트

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Header / Action Menu Popup / LIFF Browser |
| 유저 액션 / 트리거 | LIFF Browser Header / Action Menu Popup dark mode support 범위 기능을 정리하거나 확인할 때 |
| 기본 동작 | 현재 문서/운영 추적 상태는 RELEASE로 정렬했고, 기존 scrum 메모는 QA f/up, 26.8.0 Dev 완료 이력으로 해석하는 상태 |
| 정책 | current scrum 기준 실제 개발은 완료로 적혀 있어 release 후 회귀 이슈와 빌드 readiness 추적이 핵심 확인 포인트 / 지원 범위 표 존재, support 값 공란으로 인한 region / device / LIFF type별 … |
| 예외 / 에러 | 지원 범위 표 존재, support 값 공란으로 인한 region / device / LIFF type별 최종 범위 미명확 상태 |
| XLT / Message | 없음 |
| 비고 / History | target `26.8.0` |

#### Source Highlights

- 현재 문서/운영 추적 상태는 `RELEASE`로 정렬했고, 기존 scrum 메모는 `QA f/up`, `26.8.0 Dev 완료` 이력으로 해석하는 상태
- current scrum 기준 실제 개발은 완료로 적혀 있어 release 후 회귀 이슈와 빌드 readiness 추적이 핵심 확인 포인트
- 지원 범위 표 존재, support 값 공란으로 인한 region / device / LIFF type별 최종 범위 미명확 상태
- `Action Menu Popup 외 Header 영향 범위`의 2026-04-27 주간 메모 확인 기록과 실제 영향 범위의 QA 케이스 연결 필요
- 개발 특이사항은 없다고 적혀 있지만, 정책 변경 영향이 `Compact / Full / Full-Flex` 전체에 어떻게 반영되는지는 명시가 더 필요

### Spec 006. 현재 기준으로 알아둬야 할 미확정 사항

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Header / Action Menu Popup / LIFF Browser |
| 유저 액션 / 트리거 | LIFF Browser Header / Action Menu Popup dark mode support 범위 기능을 정리하거나 확인할 때 |
| 기본 동작 | region / device / view type / service type 별 support matrix 값 공란 |
| 정책 | QA 결과 세부 로그는 본문에 아직 완전히 반영되지 않은 상태 / 위키 본문에 별도 History 섹션이 없어 언제 어떤 판단이 바뀌었는지 문서만으로는 완전 복원하기 어려움 |
| 예외 / 에러 | region / device / view type / service type 별 support matrix 값 공란 |
| XLT / Message | 없음 |
| 비고 / History | target `26.8.0` |

#### Source Highlights

- region / device / view type / service type 별 support matrix 값 공란
- QA 결과 세부 로그는 본문에 아직 완전히 반영되지 않은 상태
- 위키 본문에 별도 `History` 섹션이 없어 언제 어떤 판단이 바뀌었는지 문서만으로는 완전 복원하기 어려움
- 실제 release 후 이슈 여부는 별도 모니터링이 필요한 상태

### Spec 007. 적용 범위 / 비대상

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Header / Action Menu Popup / LIFF Browser |
| 유저 액션 / 트리거 | LIFF Browser Header / Action Menu Popup dark mode support 범위 기능을 정리하거나 확인할 때 |
| 기본 동작 | LIFF Browser Header와 Action Menu Popup color policy 정리 범위 |
| 정책 | Compact / Tall / Full / Full-Flex와 MINI / Family / Legacy 등 영향 범위 검토 / 기기 전체 테마 정책 개편이나 non-LIFF 전면 정책은 직접 구현 밖 범위 |
| 예외 / 에러 | support matrix 공란은 추가 확인 필요 상태 |
| XLT / Message | 없음 |
| 비고 / History | target `26.8.0` |

#### Source Highlights

- `LIFF Browser Header`와 `Action Menu Popup` color policy 정리 범위
- `Compact / Tall / Full / Full-Flex`와 `MINI / Family / Legacy` 등 영향 범위 검토
- 기기 전체 테마 정책 개편이나 `non-LIFF` 전면 정책은 직접 구현 밖 범위
- support matrix 공란은 추가 확인 필요 상태

### Spec 008. 문제점

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Header / Action Menu Popup / LIFF Browser |
| 유저 액션 / 트리거 | 기존 동작의 pain point나 제약을 검토할 때 |
| 기본 동작 | Action Menu Popup이 단말 dark mode만 단독으로 따라가면 Header와 Popup의 표시 mode가 불일치 가능성 |
| 정책 | 대표적으로 Header는 light인데 Popup만 dark로 보이는 혼재 UI가 발생 가능성 / 동일 화면 내 light/dark 혼재에 따른 시각적 일관성과 사용성 신뢰 저하 |
| 예외 / 에러 | 없음 |
| XLT / Message | 없음 |
| 비고 / History | target `26.8.0` |

#### Source Highlights

### 1. Header와 Popup이 서로 다른 mode로 보일 수 있음

- Action Menu Popup이 단말 dark mode만 단독으로 따라가면 Header와 Popup의 표시 mode가 불일치 가능성
- 대표적으로 Header는 light인데 Popup만 dark로 보이는 혼재 UI가 발생 가능성
- 동일 화면 내 light/dark 혼재에 따른 시각적 일관성과 사용성 신뢰 저하

### 2. 기준이 단말 상태와 LIFF Browser 상태 사이에서 흔들림

- 단말 dark mode와 LIFF Browser adaptable color scheme 결과의 불일치 가능성
- Popup이 system dark mode를 따라가면 LIFF Browser 전체 컨텍스트와 어긋남 가능성
- 정책 기준 미통일 시 view type과 서비스 타입별 영향 범위 검증 어려움

## 4. Related Notes

- category hub: [README.md](README.md)
- source project: [darkmode-actionsheet.md](/Users/user/mini-pm-docs/팀공통/projects/done/darkmode-actionsheet.md)
- related core spec: -
- primary wiki: `https://wiki.workers-hub.com/pages/viewpage.action?pageId=4082420533`
- release analysis: -
- release summary: -
- jira: -
---

## 日本語訳

> 多国籍チームで参照しやすいように追加した日本語訳です。仕様判断では、上部の原文と最新の担当チーム確認を優先してください。

#DarkMode Support for ActionSheet

## 0. Quick Reference

|アイテム|コンテンツ|
| --- | --- |
| Source Project File | [darkmode-actionsheet.md](/Users/user/mini-pm-docs/팀공통/projects/done/darkmode-actionsheet.md) |
| Category Hub | [README.md]（README.md）|
|カテゴリ| `mini-app-browser` |
| Related Core Spec | - |
|ターゲット/リリース| `26.8.0` |
| Date Range | 「2026-04-20〜2026-06-09」
| Primary Link | `https://wiki.workers-hub.com/pages/viewpage.action?pageId=4082420533` |
| Release Analysis | - |
| Expected Impact | LIFF Browser基準Header・Action Menu Popup dark modeポリシー一元化
|キーワード`dark mode`、`header`、`action menu popup`、`adaptable color scheme` |

## 1. Scenario Scope

|アイテム|コンテンツ|
| --- | --- |
|シナリオ/機能| LIFF Browser Header / Action Menu Popup dark mode support |
|目的| HeaderとAction Menu Popupのダークモード基準をリリース後も再確認できるようにする基準文書
|関連ページ/ Surface | Header / Action Menu Popup / LIFF Browser | REVOLVE
|関連範囲| LIFF Browser Header、Action Menu Popup color policy クリーンアップ範囲 / Compact / Tall / Full / Full-Flex、MINI / Family / Legacyなど影響範囲のレビュー
|状態`RELEASE`/target `26.8.0`/done backfill note |

## 2. Spec Index| Path | Page / Surface | Spec No |アイテム|備考
| --- | --- | --- | --- | --- |
|ソースセクション| Header / Action Menu Popup / LIFF Browser | REVOLVE `001` |カラーモード判断ポリシー|ヘッダー/ポップアップ関係/異なるモードで表示される可能性あり/常に同じモードで表示|
|ソースセクション| Header / Action Menu Popup / LIFF Browser | REVOLVE `002` | As-Is / To-Be動作の違いLIFF Browser = Light / Header / Popup すべて Light になることができる / Header Light, Po… |
|ソースセクション| Header / Action Menu Popup / LIFF Browser | REVOLVE `003` |適用範囲とデザインガイド| Region / Device / View Type / Service Type matrix / テーブルは存在 / 実際のsupport … |
|ソースセクション| Header / Action Menu Popup / LIFF Browser | REVOLVE `004` |サポート範囲/ロールアウト条件|現在の追跡基準ターゲットバージョンv26.8.0 |
|ソースセクション| Header / Action Menu Popup / LIFF Browser | REVOLVE `005` |現在の確認ポイント現在の文書/運用追跡ステータスはRELEASEでソートされ、既存のスクラムノートはQA f / up、26.8.0 Dev完了履歴で… |
|ソースセクション| Header / Action Menu Popup / LIFF Browser | REVOLVE `006` |現在の基準として知っておくべき未確定事項region / device / view type / service typeによるsupport matrix値の空白
|ソースセクション| Header / Action Menu Popup / LIFF Browser | REVOLVE `007` |適用範囲/非対象| LIFF Browser HeaderとAction Menu Popup color policyのクリーンアップ範囲|
|ソースセクション| Header / Action Menu Popup / LIFF Browser | REVOLVE `008` |問題Action Menu Popup が端末 dark mode のみ単独で追いつくと Header と Popup の表示 mode が不一致… |

## 3. Detailed Specs

### Spec 001. Color mode 判断ポリシー

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | Header / Action Menu Popup / LIFF Browser | REVOLVE
|ユーザーアクション/トリガー該当機能の動作規則や運営方針を設計・検討するとき
|基本動作ヘッダー/ポップアップ関係/異なるモードで表示される可能性あり/常に同じモードで表示|
|ポリシー|判断基準 / 端末 dark mode 影響で Popup が単独動作可能 / LIFF Browser adaptable color scheme 結果基準で一緒に動作 / UX 結果 / 1 画面内に light/dark 混在可能 / LIFF Bro… |
|例外/エラー|なし
| XLT /メッセージ|なし
|備考/歴史target `26.8.0` |#### Source Highlights

|アイテム| As-Is | To-Be |
| --- | --- | --- |
| Header / Popup関係|異なるモードで表示される可能性があります。常に同じモードで表示|
|判断基準端末ダークモードの影響でポップアップ単独で動作可能「LIFF Browser adaptable color scheme」結果に基づいて動作
| UX結果| 1画面にライト/ダークを混在させることができます。 LIFFブラウザ全体のコンテキストと一貫性を維持

####コアポリシー

- 基準の端末システムダークモード排除と「LIFF Browser adaptable color scheme適用結果」固定
- LIFF Browser `Light`表示時 HeaderとAction Menu Popupの `Light` 一括適用
- LIFF Browser `Dark`表示時 HeaderとAction Menu Popupの `Dark` 一括適用

### Spec 002. As-Is/To-Be 動作の違い

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | Header / Action Menu Popup / LIFF Browser | REVOLVE
|ユーザーアクション/トリガーLIFF Browser Header / Action Menu Popup dark mode support スコープ機能を整理または確認するとき
|基本動作LIFF Browser = Light / Header / PopupはすべてLightです。/​​ Header Light、Popup Light |
|ポリシー| LIFF Browser = Dark / Header / Popup 不一致可能 / Header Dark, Popup Dark / 現在の文書の問題
|例外/エラー|なし
| XLT /メッセージ|なし
|備考/歴史target `26.8.0` |

#### Source Highlights

|アイテム| As-Is | To-Be |
| --- | --- | --- |
| 「LIFF Browser = Light」| Header / PopupはすべてLightにすることができます。 Header `Light`、Popup `Light` |
| 「LIFF Browser = Dark」|ヘッダー/ポップアップ不一致可能| Header `Dark`、Popup `Dark` |

#### 整理メモ

- 現在の文書の問題提起 `Headerはlight、Popupはdark`型のモード分離可能
- To-Be コアの light/dark 無関係 `Header と Popup 同じ mode` 束縛ポリシー

### Spec 003. 適用範囲とデザインガイド|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | Header / Action Menu Popup / LIFF Browser | REVOLVE
|ユーザーアクション/トリガーLIFF Browser Header / Action Menu Popup dark mode support スコープ機能を整理または確認するとき
|基本動作Region/Device/View Type/Service Type matrix/テーブルは存在/実際のsupport値は空です。
|ポリシー|デザイン/既存のデザインガイドラインを使用する/ iOS / Androidガイドリンクを指定/ LIFF / non-LIFF / scopeエントリが存在/サポートされているかどうかはまだテーブルに記載されていません。
|例外/エラー| supportカーン空欄による実際のサポート範囲の確認文書の判断保留状態
| XLT /メッセージ|なし
|備考/歴史target `26.8.0` |

#### Source Highlights

|アイテム|現在の文書ステータスメモ
| --- | --- | --- |
|地域/デバイス/ビュータイプ/サービスタイプマトリックス|表は存在実際のsupport値は空です。
|デザイン|既存のデザインガイドラインを使用するiOS / Androidガイドリンクを指定
| LIFF / non-LIFF |スコープアイテム存在|サポートされているかどうかはまだ表に記載されていません。

#### 範囲メモ

- Wikiの「JP/TW/TH」、「Android/iOS/iPad/DT」、「Compact/Tall/Full/Full-Flex」、「Verified/Unverified/Legacy/Family Service/Other 3rd Party」、「LIFF/non-LIFF(IAB)」の範囲表存在
- support カーン空欄による実際支援範囲確定文書判断保留状況

### Spec 004. サポート範囲/ロールアウト条件

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | Header / Action Menu Popup / LIFF Browser | REVOLVE
|ユーザーアクション/トリガー配布時点、ロールアウト条件、その後の運用履歴を確認するとき
|基本動作現在の追跡基準ターゲットバージョンv26.8.0 |
|ポリシー|スケジュール PLAN ~ 2026-04-10, Design ~ 2026-04-17, Dev 2026-04-20~2026-05-08, QA 2026-05-13~2026-05-28 / region / device / view type / service type… |
|例外/エラー| region/device/view type/service type/LIFF-non-LIFF 基準 scope matrix 存在、support
| XLT /メッセージ|なし
|備考/歴史target `26.8.0` |

#### Source Highlights- 現在の追跡基準ターゲットバージョン `v26.8.0`
- スケジュール「PLAN〜2026-04-10」、「Design〜2026-04-17」、「Dev 2026-04-20~2026-05-08」、「QA 2026-05-13~2026-05-28」
- region/device/view type/service type/LIFF-non-LIFF 基準 scope matrix 存在、support 値 空白状態
- 実際のロールアウト範囲は `v26.8.0 RELEASE 反映` 基準で保持するが support matrix は未確定状態

### Spec 005. 現在の確認ポイント

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | Header / Action Menu Popup / LIFF Browser | REVOLVE
|ユーザーアクション/トリガーLIFF Browser Header / Action Menu Popup dark mode support スコープ機能を整理または確認するとき
|基本動作現在の文書/運用追跡ステータスはRELEASEで並べ替えられており、既存のスクラムノートはQA f / up、26.8.0 Dev完了履歴として解釈されます。
|ポリシー| current scrum基準 実際の開発は完了と書かれており、release後回帰問題とビルドreadinessトレースがコア確認ポイント/サポート範囲表存在、support値空欄によるregion/device/LIFF type別… |
|例外/エラー|サポート範囲テーブルの存在、support値の空白によるregion / device / LIFFタイプによる最終範囲未明状態|
| XLT /メッセージ|なし
|備考/歴史target `26.8.0` |

#### Source Highlights

- 現在のドキュメント/運用追跡ステータスは `RELEASE` でソートし、既存のスクラムメモは `QA f/up`, `26.8.0 Dev 完了` 履歴と解釈する状態
- current scrum基準 実際の開発は完了と記されており、release後に回帰問題とビルドreadiness追跡がコア確認ポイント
- サポート範囲表存在、support値空欄によるregion/device/LIFF type別最終範囲未明状態
- 「Action Menu Popup その他 Header 影響範囲」の2026-04-27週間メモ確認記録と実際の影響範囲のQAケース接続が必要
- 開発特異事項はないと書かれているが、政策変更の影響が「Compact / Full / Full-Flex」全体にどのように反映されるかを明示する必要がある

### Spec 006. 現在の基準として知っておくべき未確定事項|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | Header / Action Menu Popup / LIFF Browser | REVOLVE
|ユーザーアクション/トリガーLIFF Browser Header / Action Menu Popup dark mode support スコープ機能を整理または確認するとき
|基本動作region / device / view type / service typeによるsupport matrix値の空白
|ポリシー| QA結果詳細ログは、本文にまだ完全に反映されていない状態/ Wiki本体に別途Historyセクションがないため、いつどのような判断が変わったのか文書だけでは完全に復元するのが難しい
|例外/エラー| region / device / view type / service typeによるsupport matrix値の空白
| XLT /メッセージ|なし
|備考/歴史target `26.8.0` |

#### Source Highlights

- region/device/view type/service type による support matrix 値空白
- QA結果の詳細ログは、本文にまだ完全に反映されていません
- Wiki本体に別途「History」セクションがないので、いつどんな判断が変わったのか文書だけでは完全に復元するのが難しい
- 実際のリリース後の問題は別途監視が必要

### Spec 007. 適用範囲/非対象

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | Header / Action Menu Popup / LIFF Browser | REVOLVE
|ユーザーアクション/トリガーLIFF Browser Header / Action Menu Popup dark mode support スコープ機能を整理または確認するとき
|基本動作LIFF Browser HeaderとAction Menu Popup color policyのクリーンアップ範囲|
|ポリシー| Compact / Tall / Full / Full-FlexやMINI / Family / Legacyなどの影響範囲のレビュー
|例外/エラー| support matrix 空欄は追加確認が必要です。
| XLT /メッセージ|なし
|備考/歴史target `26.8.0` |

#### Source Highlights

- 「LIFF Browser Header」と「Action Menu Popup」カラーポリシーの整理範囲
- Compact/Tall/Full/Full-Flex、MINI/Family/Legacyなどの影響範囲のレビュー
- デバイス全体のテーマポリシーの改編や「non-LIFF」のフロントポリシーは直接実装外の範囲
- support matrix 空欄は追加確認が必要な状態

### Spec 008. 問題|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | Header / Action Menu Popup / LIFF Browser | REVOLVE
|ユーザーアクション/トリガー既存の動作のペインポイントまたは制約を確認するとき
|基本動作Action Menu Popup が端末 dark mode のみ単独で追いつくと Header と Popup の表示 mode が不一致の可能性
|ポリシー|代表的には、Headerはlightですが、Popupのみdarkに見える混在UIが発生する可能性
|例外/エラー|なし
| XLT /メッセージ|なし
|備考/歴史target `26.8.0` |

#### Source Highlights

### 1. HeaderとPopupが異なるモードで見えることがある

- Action Menu Popupが端末 dark modeのみ単独で進むとHeaderとPopupの表示モードが不一致可能性
- 代表的にHeaderはlightなのにPopupだけdarkに見える混在UIが発生可能性
- 同一画面内のlight/dark混在による視覚的一貫性とユーザビリティ信頼低下

### 2. 基準が端末状態とLIFF Browser状態の間で揺れ

- ターミナルダークモードとLIFFブラウザアダプティブカラースキーム結果の不一致の可能性
- Popupがsystem dark modeに従うと、LIFF Browser全体のコンテキストとずれる可能性
- ポリシー基準未統一時のview typeとサービスタイプ別影響範囲検証困難

## 4. Related Notes

- category hub: [README.md](README.md)
- source project: [darkmode-actionsheet.md](/Users/user/mini-pm-docs/팀공통/projects/done/darkmode-actionsheet.md)
- related core spec: -
- primary wiki: `https://wiki.workers-hub.com/pages/viewpage.action?pageId=4082420533`
- release analysis: -
- release summary: -
- jira: -
