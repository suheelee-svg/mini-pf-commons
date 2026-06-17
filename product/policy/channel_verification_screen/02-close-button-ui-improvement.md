---
title: "Close Button UI Improvement on the Consent Screen"
owner: Jean.sjkim
last_updated: 2026-06-17
name: "Close Button UI Improvement on the Consent Screen"
status: "active"
category: "channel_verification_screen"
wikiurl: "https://wiki.workers-hub.com/pages/viewpage.action?pageId=4281703616"
---

# Close Button UI Improvement on the Consent Screen

## 0. Quick Reference

| 항목 | 내용 |
| --- | --- |
| Parent Folder | `channel_verification_screen` |
| Primary Source | `pageId=4281703616` |
| Related Existing Spec | [01-skip-channel-verification-screen.md](01-skip-channel-verification-screen.md) |
| Primary Wiki Link | `https://wiki.workers-hub.com/pages/viewpage.action?pageId=4281703616` |
| Related Wiki | `pageId=4211309448`, `pageId=4099874648`, `pageId=2342273350` |
| Target / Release | Native `26.11.0`, MINI PF Server `202607/F`, Login Web Server `N/A` |
| Jira | `LINEPLAN-83166`, `LIFF-1432`, `LIFF-1441` |
| Keywords | `close button`, `Cancel`, `consent screen`, `function.liff.consentscreen_ui_enabled`, `Feature Flag`, `ESC`, `26.11.0`, `loginv21.button.cancel` |
| 목적 | 권한 동의 화면에서 Native `X` 버튼으로 콘텐츠 확인 전 이탈하는 흐름을 줄이고, 닫기 동작을 Web 콘텐츠와 함께 노출되는 `Cancel` 흐름으로 옮기는 기준을 남기기 |

## 1. Scenario Scope

| 항목 | 내용 |
| --- | --- |
| 시나리오 / 기능 | Consent screen close button UI improvement |
| 목적 | 권한 동의 화면 이탈률을 줄이고 동의 전환율과 OA 친구 추가율 개선 근거 확보 |
| 관련 페이지 | Channel comprehensive agreement screen / incremental agreement screen / consent screen close UI |
| 관련 플랫폼 / Surface | Native close button / Login Web FE Cancel / LIFF Server / MINI PF Server |
| 우선순위 | `P0` |

## 2. Spec Index

| Path | Page / Surface | Spec No | 항목 | 비고 |
| --- | --- | --- | --- | --- |
| UI Change | Consent screen | `001` | Native `X`에서 Web `Cancel`로 닫기 UI 이동 | 콘텐츠 호출 후 노출 |
| ESC | ESC rollout control | `002` | `function.liff.consentscreen_ui_enabled` 제어 | default OFF |
| Feature Flag | LIFF App unit control | `003` | subWindow close button 표시 제어 | 대상 LIFF App 한정 |
| Owner Split | Native / LIFF Server / Login Web FE / ESC / Feature Flag | `004` | 파트별 담당 영역 | `spec_status.md` 기준 보강 |
| Release Order | LIFF Server / Native / Login Web FE | `005` | 배포 완료 전 As-Is 유지 | ESC / Feature Flag 마지막 ON |
| KPI | Consent funnel / OA friend add | `006` | CVR, 이탈률, OA 친구 추가율 분석 | JP only |

## 3. Detailed Specs

### Spec 001. Consent screen close UI 변경

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | 권한 동의 화면 / channel verification consent screen |
| 유저 액션 / 트리거 | 유저가 권한 동의 화면에 진입 |
| 기본 동작 | As-Is는 Native `X` 버튼이 Web 콘텐츠 호출 전에도 상시 노출 |
| 정책 | To-Be는 Web 콘텐츠 호출과 함께 Login Web FE의 `Cancel` 버튼을 노출 |
| 예외 / 에러 | 하단 `Cancel` 준비 전 Native `X`만 제거하면 유저가 화면을 닫기 어려워지는 UX 리스크 존재 |
| XLT / Message | `loginv21.button.cancel` |
| 비고 / History | UTS log는 기존 close click event를 그대로 사용하고, 별도 신규 로그 구현 없음 |

#### As-Is / To-Be

| 항목 | As-Is | To-Be |
| --- | --- | --- |
| UI | 우측 상단 `X` 버튼 | `Cancel` 아이콘 / 버튼 |
| 구현 | Native | Login Web FE |
| 노출 형식 | 권한 동의 콘텐츠 호출 완료 전에도 상시 노출 | 권한 동의 콘텐츠 호출과 함께 표시 |
| XLT | N/A | `loginv21.button.cancel` |

### Spec 002. ESC rollout control

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | ESC / consent screen UI 변경 |
| 유저 액션 / 트리거 | 운영자가 UI 변경 적용 범위를 ON/OFF 또는 sampling으로 제어 |
| 기본 동작 | `function.liff.consentscreen_ui_enabled=false`면 기존 UI, `true`면 변경 UI 적용 |
| 정책 | Feature Flag와 LIFF FE / MINI PF Server 배포 완료 전까지 ESC는 `OFF` 상태로 `26.11.0` 배포 |
| 예외 / 에러 | 이슈 발생 시 sampling으로 UI 영향 범위 조정 후 단계적 확대 |
| XLT / Message | 없음 |
| 비고 / History | 현재 포괄 동의는 JP 한정이므로 TW/TH 확대 시 country 조건 추가 필요 |

#### ESC key

| Key ID | Purpose | Type | Value | Condition |
| --- | --- | --- | --- | --- |
| `function.liff.consentscreen_ui_enabled` | 권한 동의 화면 UI 변경 ON/OFF 제어 | Boolean | `True`: To-Be 적용 / `False`: As-Is 적용 | `APP_TYPE: IOS, IOSIPAD, ANDROID, ANDROIDSECONDARY`, `APP_VERSION >= 26.11.0`, `REGION: JP` |
| `function.liff.consentscreen_ui_enabled` + sampling | UI 영향 범위 조정 | Sampling | 예: `consent_screen, 0.01, 0` | 위 조건 + sampling |

### Spec 003. Feature Flag for LIFF App unit control

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | LIFF App 단위 subWindow close button |
| 유저 액션 / 트리거 | 대상 LIFF App에서 권한 관리 / 추가 동의 화면이 subWindow로 열림 |
| 기본 동작 | Feature Flag default는 `OFF`, Native가 구현한 `X` 버튼 표시를 유지 |
| 정책 | Feature Flag는 배포 완료 후 ESC와 함께 가장 마지막에 ON |
| 예외 / 에러 | 일반 subWindow 기능 전체가 아니라 권한 관리 화면 / 추가 동의 화면 LIFF App만 대상 |
| XLT / Message | 없음 |
| 비고 / History | 관리 단위는 LIFF Feature 기반, LIFF App 단위 ON/OFF 설정 |

#### Scope

| 구분 | 대상 여부 | 내용 |
| --- | --- | --- |
| 권한 관리 화면 / 추가 동의 화면 LIFF App | 대상 | Native `X` 버튼 표시 ON/OFF 제어 |
| 일반 subWindow 사용 LIFF App | 비대상 | 범용 subWindow 기능은 유지 |

### Spec 004. Part owner split

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Native subWindow / LIFF Server / Login Web Page(FE) / ESC / Feature Flag |
| 유저 액션 / 트리거 | 권한 동의 화면 진입, close button 표시 제어, 운영 ON/OFF 전환 |
| 기본 동작 | 이번 변경은 `LIFF Server`, `Native`, `Login Web Page(FE)` 작업이 맞물려 동작 |
| 정책 | `LIFF App(FE)`와 `Login Web Server` 수정은 이번 범위에 포함하지 않음 |
| 예외 / 에러 | 하단 `Cancel` 준비 전 Native `X`만 숨기면 유저가 취소할 방법이 줄어들 수 있음 |
| XLT / Message | `loginv21.button.cancel` |
| 비고 / History | `/Users/user/aiwork/md/2026/Close Button UI Improvement on Consent Screen/spec_status.md`의 `파트별 담당 영역` 기준 |

#### 담당 영역

| 파트 | 담당 영역 | 배포 / 일정 메모 | 확인 포인트 |
| --- | --- | --- | --- |
| `Native` | `subWindow`의 우측 상단 `X` 닫기 버튼 제공. 이번 변경에서는 권한 동의 화면에서 이 버튼의 표시 / 비표시 제어 필요 | `26.11.0` 클라이언트 배포 기준 | Web 콘텐츠 호출 전 `X` 버튼이 상시 노출되는 흐름을 줄이는 것이 1차 문제 해결 포인트 |
| `LIFF Server` | `subWindow` 내 close button 표시 여부를 제어하기 위한 서버 측 수정 범위 | `LIFF-1432`, 현재 `202607/F(07/13)`. 필요 시 `06/M(06/25)` 조정 가능 의견 있음 | Feature Flag ID, default value, LIFF App 단위 적용 조건 확정 필요 |
| `Login Web Page(FE)` | 권한 동의 Web 화면 안의 하단 `Cancel` 버튼과 관련 UI 담당 | FE 담당 범위. Login Web Server 수정은 N/A | `Cancel` 버튼 노출, XLT `loginv21.button.cancel`, 기존 click event 사용 여부 확인 필요 |
| `추가 동의 LIFF App(FE)` | 권한 동의 화면이 적용되는 LIFF App 단위 | Slack 확인 기준 이번에는 LIFF App(FE) 수정 없음 | Feature Flag 적용 대상이지만, App FE 코드 변경은 이번 범위에 포함하지 않음 |
| `Login Web Server` | 서버 측 Login Web 수정 영역 | 최신 위키 기준 `N/A`, Slack에서도 별도 수정 불필요로 확인 | `LIFF-1441`은 N/A로 관리 |
| `ESC` | UI 변경 적용 범위 제어. 문제가 생기면 영향 범위를 빠르게 줄이기 위한 rollout 장치 | `26.11.0` 클라이언트 배포와 LIFF Server 준비 완료 이후 ON | ESC가 제어하는 정확한 대상과 ON/OFF 운영 주체 확인 필요 |
| `Feature Flag` | 권한 동의 화면에서 Native가 제공하는 우측 상단 `X` 닫기 버튼의 표시 / 비표시 제어 | 배포 완료 후 마지막 단계에서 ON | default value는 OFF가 안전한 전제 |

### Spec 005. Release order and rollout rule

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | LIFF Server / Native / Login Web FE / ESC / Feature Flag |
| 유저 액션 / 트리거 | 각 컴포넌트 release와 운영 ON 전환 |
| 기본 동작 | LIFF Server, Native, Login Web FE가 모두 배포되기 전까지 As-Is 유지 |
| 정책 | ESC와 Feature Flag는 모든 배포가 끝난 뒤 마지막에 ON |
| 예외 / 에러 | 앱 심사나 배포 중 이슈 발생 시 sampling 축소, 이슈 대응 후 주 단위 단계적 확대 |
| XLT / Message | `loginv21.button.cancel` |
| 비고 / History | Native `26.11.0` 배포 100% 완료 후, 2026-07-14 이후 ON 전환 추정 |

#### Release order

| 순서 | Component | Date / Target | ESC | Feature Flag |
| --- | --- | --- | --- | --- |
| `1` | LIFF Server / 추가 동의 LIFF App | `202607/F` | `OFF` | `OFF` |
| `2` | Native | `26.11.0` | `OFF` | `OFF` |
| `3` | LIFF Login Web FE | `202607/F` | `OFF` | `OFF` |
| `4` | ESC / Feature Flag ON | Native 26.11.0 100% 배포 이후 | `ON` | `ON` |

### Spec 006. KPI and release effect check

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Consent funnel / release effect analysis |
| 유저 액션 / 트리거 | To-Be UI 적용 전후 지표 비교 |
| 기본 동작 | UI 변경 도입 전 1개월과 도입 후 1개월을 비교 |
| 정책 | 대상 국가는 JP, OS는 iOS / Android |
| 예외 / 에러 | as-is / to-be 기간은 release 기준으로 확정 필요 |
| XLT / Message | 없음 |
| 비고 / History | DA에서 release effect 분석과 OASIS dashboard 확인 예정 |

#### KPI

| KPI | 지표 | 가설 | Baseline |
| --- | --- | --- | --- |
| Primary | 권한 동의 전환률 CVR | 닫기 버튼을 하단 선택 흐름으로 옮기면 화면이 일회성 팝업처럼 보이는 인식이 줄어 동의 가능성이 높아짐 | 약 `2~5%` |
| Primary | 권한 동의 이탈률 | Web 콘텐츠 호출 전 Native 닫기 버튼을 제어하면 콘텐츠 확인 전 이탈이 줄어듦 | 약 `95~98%` 이탈 |
| Primary | OA 친구 추가율 | 즉시 닫기 쉬운 구조를 줄이면 OA 친구 추가 목적 확인 가능성이 높아짐 | 약 `14%`, 목표 `19%` |
| Secondary | 닫기 버튼 클릭률 | 우측 상단 X처럼 반사적으로 닫는 흐름이 줄어 클릭률 감소 예상 | TBD |

### Spec 007. Supported scope and open questions

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Region / Device / Service Type / LIFF Type / Native mode |
| 유저 액션 / 트리거 | 적용 범위와 QA scope를 정할 때 |
| 기본 동작 | JP 우선 적용 |
| 정책 | TW/TH는 향후 PIA 검토 후 포괄 동의 확장 시 동일 UI 적용 희망 |
| 예외 / 에러 | iPad / Tablet, landscape, dark mode, accessibility 등 support matrix 값은 추가 확인 필요 |
| XLT / Message | 없음 |
| 비고 / History | Accessibility는 문서상 `N/A (UI Changes)`로 표기되어 있으나, close fallback 관점에서는 별도 확인 필요 |

## 4. Related Notes

- category hub: [README.md](README.md)
- existing base spec: [01-skip-channel-verification-screen.md](01-skip-channel-verification-screen.md)
- primary wiki: `https://wiki.workers-hub.com/pages/viewpage.action?pageId=4281703616`
- related primary wiki: `https://wiki.workers-hub.com/pages/viewpage.action?pageId=4211309448`
- Jira: `LINEPLAN-83166`, `LIFF-1432`, `LIFF-1441`
---

## 日本語訳

> 多国籍チームで参照しやすいように追加した日本語訳です。仕様判断では、上部の原文と最新の担当チーム確認を優先してください。

# Close Button UI Improvement on the Consent Screen

## 0. Quick Reference

|アイテム|コンテンツ|
| --- | --- |
| Parent Folder | `channel_verification_screen` |
| Primary Source | 「pageId = 4281703616」|
| Related Existing Spec | [01-skip-channel-verification-screen.md]（01-skip-channel-verification-screen.md）|
| Primary Wiki Link | `https://wiki.workers-hub.com/pages/viewpage.action?pageId=4281703616` |
| Related Wiki | 「pageId = 4211309448」、「pageId = 4099874648」、「pageId = 2342273350」
|ターゲット/リリース| Native `26.11.0`、MINI PF Server `202607 / F`、Login Web Server `N / A` |
| Jira | 「LINEPLAN-83166」、「LIFF-1432」、「LIFF-1441」
|キーワード「close button」、「Cancel」、「consent screen」、「function.liff.consentscreen_ui_enabled」、「Feature Flag」、「ESC」、「26.11.0」、「loginv21.button.cancel」
|目的|アクセス許可画面でネイティブ `X`ボタンを使用してコンテンツを確認する前に終了するフローを減らし、閉じるアクションをWebコンテンツと共に公開される `Cancel`フローに移動する基準を残します。

## 1. Scenario Scope

|アイテム|コンテンツ|
| --- | --- |
|シナリオ/機能| Consent screen close button UI improvement | REVOLVE
|目的|特権同意画面の離脱率を減らし、同意コンバージョン率とOA友達の追加率を改善する根拠を確保
|関連ページ| Channel comprehensive agreement screen / incremental agreement screen / consent screen close UI |
|関連プラットフォーム/ Surface | Native close button / Login Web FE Cancel / LIFF Server / MINI PF Server | REVOLVE
|優先順位「P0」|

## 2. Spec Index| Path | Page / Surface | Spec No |アイテム|備考
| --- | --- | --- | --- | --- |
| UI Change | Consent screen | `001` | Native `X`からWeb `Cancel`に閉じるUIを移動するコンテンツ呼び出し後の露出
| ESC | ESCロールアウトコントロール| `002` | `function.liff.consentscreen_ui_enabled`制御| default OFF |
| Feature Flag | LIFFアプリユニットコントロール| `003` | subWindow close button表示制御|ターゲットLIFFアプリ限定|
| Owner Split | Native / LIFF Server / Login Web FE / ESC / Feature Flag | `004` |パート別担当エリア| `spec_status.md`基準補強|
| Release Order | LIFF Server / Native / Login Web FE | `005` |展開が完了する前にAs-Isを維持するESC / Feature Flag最後のON |
| KPI | Consent funnel / OA friend add | `006` | CVR、直帰率、OA友達追加率分析| JPのみ|

## 3. Detailed Specs

### Spec 001. Consent screen close UIの変更

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface |権限同意画面 / channel verification consent screen |
|ユーザーアクション/トリガーユーザーが権限同意画面に入る
|基本動作As-IsはNative `X`ボタンがWebコンテンツを呼び出す前でも常時公開
|ポリシー| To-BeはWebコンテンツ呼び出しでLogin Web FEの `Cancel`ボタンを公開
|例外/エラー|下の `Cancel`準備前にNative `X`だけを削除すると、ユーザーが画面を閉じることが難しくなるUXリスク存在
| XLT /メッセージ| `loginv21.button.cancel` |
|備考/歴史UTS logは既存のclose click eventをそのまま使用します。

#### As-Is/To-Be

|アイテム| As-Is | To-Be |
| --- | --- | --- |
| UI |右上の「X」ボタン| 「キャンセル」アイコン/ボタン|
|実装|ネイティブLogin Web FE |
|露出フォーマット権限同意コンテンツの呼び出しが完了する前でも常時公開権限同意コンテンツ呼び出しで表示|
| XLT | N / A | `loginv21.button.cancel` |

### Spec 002. ESC ロールアウト制御|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | ESC / consent screen UIの変更
|ユーザーアクション/トリガーオペレータがUI変更の適用範囲をON / OFFまたはsamplingに制御
|基本動作`function.liff.consentscreen_ui_enabled=false`の場合は既存のUI、 `true`の場合は変更UIを適用します。
|ポリシー| Feature FlagとLIFF FE / MINI PF Serverの展開が完了するまで、ESCは `OFF`状態に `26.11.0`を展開します。
|例外/エラー|問題発生時のサンプリングによるUI影響範囲の調整後の段階的な拡大
| XLT /メッセージ|なし
|備考/歴史現在、包括同意はJP限定なのでTW/TH拡大時の国条件追加が必要

#### ESCキー

|キーID | Purpose |タイプ| Value | Condition |
| --- | --- | --- | --- | --- |
| `function.liff.consentscreen_ui_enabled` |権限同意画面UI変更ON / OFF制御| Boolean | `True`：To-Be適用/ `False`：As-Is適用| 「APP_TYPE：IOS、IOSIPAD、ANDROID、ANDROIDSECONDARY」、「APP_VERSION> = 26.11.0」、「REGION：JP」|
| `function.liff.consentscreen_ui_enabled` + sampling | UI影響範囲の調整Sampling |例： `consent_screen、0.01、0` |上記の条件+サンプリング|

### Spec 003. Feature Flag for LIFF App unit control

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | LIFFアプリユニットsubWindow close button |
|ユーザーアクション/トリガーターゲットLIFFアプリで権限管理/追加同意画面がsubWindowで開きます。
|基本動作Feature Flag defaultは`OFF`、Nativeが実装した`X`ボタン表示を維持
|ポリシー| Feature Flagはデプロイ完了後にESCで最後にON
|例外/エラー|通常のsubWindow機能全体ではなく、権限管理画面/追加同意画面LIFFアプリのみ対象|
| XLT /メッセージ|なし
|備考/歴史管理単位はLIFF Featureベース、LIFF App単位ON/OFF設定

#### Scope

|区分対象かどうかコンテンツ|
| --- | --- | --- |
|権限管理画面/追加同意画面LIFFアプリ|ターゲット| Native `X`ボタン表示ON / OFF制御|
|一般的なサブウィンドウを使用するLIFFアプリ|非対象|ユニバーサルサブウィンドウ機能は維持

### Spec 004. Part owner split|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | Native subWindow / LIFF Server / Login Web Page(FE) / ESC / Feature Flag | REVOLVE
|ユーザーアクション/トリガー権限同意画面に入る、クローズボタン表示制御、操作ON / OFF切り替え
|基本動作今回の変更は `LIFF Server`, `Native`, `Login Web Page(FE)` 操作がかみ合って動作
|ポリシー| 「LIFF App（FE）」と「Login Web Server」の変更はこの範囲に含まれていません。
|例外/エラー|下の `Cancel`準備前にNative `X`だけを隠すと、ユーザーがキャンセルする方法が減る可能性があります。
| XLT /メッセージ| `loginv21.button.cancel` |
|備考/歴史「/Users/user/aiwork/md/2026/Close Button UI Improvement on Consent Screen/spec_status.md」の「パート別担当領域」に基づく

####担当エリア

|パーツ担当エリア|配布/スケジュールメモ|確認ポイント
| --- | --- | --- | --- |
| `Native` | `subWindow`の右上の`X`閉じボタンを提供。この変更では、権限同意画面でこのボタンの表示/非表示制御が必要です。 `26.11.0`クライアント配布基準| Webコンテンツを呼び出す前に `X`ボタンが常時公開されるフローを減らすことが主なトラブルシューティングポイント|
| `LIFFサーバー` | `subWindow`私のクローズボタンを表示するかどうかを制御するためのサーバー側の変更範囲「LIFF-1432」、現在「202607/F(07/13)」。必要に応じて`06/M（06/25）`調整可能なコメントがあります| Feature Flag ID、default value、LIFF App Unit
| `Login Web Page（FE）` |権限同意Web画面内の下部の「Cancel」ボタンと関連UI担当| FE担当範囲。 Login Web Serverの変更はN / A | `Cancel`ボタン露出、XLT `loginv21.button.cancel`、既存のclick eventを使用するかどうかを確認する必要があります。
| 「追加同意LIFFアプリ（FE）」|権限同意画面が適用されるLIFFアプリユニット| Slack確認基準今回はLIFF App（FE）は修正されていません。 Feature Flag適用対象ですが、App FEコードの変更はこの範囲に含まれていません。
| `Login Web Server` |サーバー側のLogin Web変更領域|最新のWiki基準 `N / A`、Slackでも別途修正不要で確認「LIFF-1441」はN / Aで管理
| 「ESC」| UI変更カバレッジコントロール。問題が発生した場合の影響範囲をすばやく減らすためのロールアウト装置`26.11.0`クライアントの展開とLIFFサーバーの準備完了後にON | ESCが制御する正確なターゲットとON / OFF操作プリンシパルを確認する必要があります。
| 「Feature Flag」|権限同意画面でNativeが提供する右上の `X`閉じるボタンの表示/非表示制御|展開完了後の最後のステップでON | default valueはOFFが安全な前提

### Spec 005. Release order and rollout rule|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | LIFF Server / Native / Login Web FE / ESC / Feature Flag |
|ユーザーアクション/トリガー各コンポーネントリリースと運用オン切り替え
|基本動作LIFF Server、Native、およびLogin Web FEがすべて展開されるまでAs-Isを維持する
|ポリシー| ESCとFeature Flagは、すべての展開が終わった後、最後にON |
|例外/エラー|アプリの審査や配布中に問題が発生したときにサンプリングを縮小し、問題に対応した後の週単位の段階的な拡大
| XLT /メッセージ| `loginv21.button.cancel` |
|備考/歴史Native `26.11.0`配布100％完了後、2026-07-14以降のON遷移推定

#### Release order

|注文| Component |日付/ターゲット| ESC | Feature Flag |
| --- | --- | --- | --- | --- |
| 「1」| LIFFサーバー/追加同意LIFFアプリ| 「202607 / F」| 「OFF」| 「OFF」|
| 「2」|ネイティブ「26.11.0」| 「OFF」| 「OFF」|
| 「3」| LIFF Login Web FE | 「202607 / F」| 「OFF」| 「OFF」|
| `4` | ESC / Feature Flag ON | Native 26.11.0 100％展開以降「ON」| 「ON」|

### Spec 006. KPI and release effect check

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | Consent funnel / release effect analysis |
|ユーザーアクション/トリガーTo-Be UI適用前後の指標比較
|基本動作UI変更導入前1ヶ月と導入後1ヶ月を比較
|ポリシー|対象国はJP、OSはiOS / Android |
|例外/エラー| as-is / to-beの期間はreleaseに基づいて確定する必要があります。
| XLT /メッセージ|なし
|備考/歴史DAでリリース効果分析とOASISダッシュボードを確認する

#### KPI

| KPI |指標仮説Baseline |
| --- | --- | --- | --- |
| Primary |権限同意コンバージョン率CVR |閉じるボタンを下の選択フローに移動すると、画面がワンタイムポップアップのように見える認識が減り、同意の可能性が高くなります。約「2〜5％」
| Primary |権限同意の離脱率Webコンテンツを呼び出す前にネイティブを閉じるボタンを制御すると、コンテンツの確認前の出口が減ります。約「95〜98％」出口|
| Primary | OA友達追加率|すぐに閉じやすい構造を減らすと、OA友達の追加目的を確認する可能性が高くなります。約「14％」、目標「19％」
| Secondary |閉じるボタンクリック率|右上のXのように反射的に閉じる流れが減少し、クリック率が低下する見込みTBD |

### Spec 007. Supported scope and open questions|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface |リージョン/デバイス/サービスタイプ/LIFFタイプ/ネイティブモード|
|ユーザーアクション/トリガーカバレッジとQAスコープを決定するとき|
|基本動作JP優先適用|
|ポリシー| TW / THは、今後のPIAレビュー後の包括同意の拡張時に同じUI適用を希望
|例外/エラー| iPad / Tablet、landscape、dark mode、accessibilityなどsupport matrix値は追加確認が必要
| XLT /メッセージ|なし
|備考/歴史Accessibilityは文書上「N/A（UI Changes）」と表記されているが、close fallbackの観点からは別途確認が必要

## 4. Related Notes

- category hub: [README.md](README.md)
- existing base spec: [01-skip-channel-verification-screen.md](01-skip-channel-verification-screen.md)
- primary wiki: `https://wiki.workers-hub.com/pages/viewpage.action?pageId=4281703616`
- related primary wiki: `https://wiki.workers-hub.com/pages/viewpage.action?pageId=4211309448`
- Jira：「LINEPLAN-83166」、「LIFF-1432」、「LIFF-1441」
