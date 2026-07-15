---
title: "policy Keyword Index"
owner: Jean.sjkim
last_updated: 2026-07-15
---

# policy Keyword Index
이 문서는 `키워드 -> 설명 -> 바로 가기` 순으로 정리한 검색용 인덱스다.

- 먼저 이 파일에서 용어를 찾고, 해당 feature 파일로 들어가면 된다.
- `rg`로 찾을 때는 `키워드 / alias` 열의 문자열을 그대로 써도 된다.
- 정본 확인이 필요하면 같은 `category`의 원본 프로젝트 문서를 `projects/` 또는 `done/`에서 다시 본다.
- 이 인덱스의 경로와 섹션은 YAML `category` 값인 `mini-app-browser`, `mini-pf-api`, `mini-universal-search`, `channel_verification_screen`과 맞춰 두었다.
- `mini-pf-api`는 category 이름이고, 실무적으로는 MINI Tab 계열 스펙 묶음을 뜻한다.
- 번호가 붙은 core spec과 `done`에서 backfill된 release note를 함께 인덱싱한다.

## Category Quick Links

| category | 설명 | 바로 가기 |
| --- | --- | --- |
| `mini-app-browser` | browser / multi-tab / favorite / navigation / minimize | [mini-app-browser/README.md](mini-app-browser/README.md) |
| `mini-pf-api` | MINI Tab / internal API / featured / history / Sally | [mini-pf-api/README.md](mini-pf-api/README.md) |
| `mini-universal-search` | search entry / result / wallet search / roadmap | [mini-universal-search/README.md](mini-universal-search/README.md) |
| `channel_verification_screen` | consent screen / channel verification / comprehensive agreement / close button | [channel_verification_screen/README.md](channel_verification_screen/README.md) |

## mini-app-browser

| 키워드 / alias | 찾을 내용 | 바로 가기 |
| --- | --- | --- |
| `multi-tab`, `action sheet`, `snapshot`, `webview instance`, `clear all`, `DISABLE_MULTI_TAB` | Multi-tab v1 기본 정책, 저장/복귀, 삭제/empty | [01-multi-tab-v1.md](mini-app-browser/01-multi-tab-v1.md) |
| `favorite`, `bookmark`, `see more`, `limit exceeded`, `500개 제한`, `action menu` | Favorite 지원 범위, action menu 접기, toast, 예외 | [02-favorite-action-menu.md](mini-app-browser/02-favorite-action-menu.md) |
| `phase1.5`, `screenshot`, `discovery CTA`, `header count`, `15.20.0`, `15.21.0` | 멀티탭 출시 후 품질 개선 | [03-phase15-quality.md](mini-app-browser/03-phase15-quality.md) |
| `navigation bar`, `ABT`, `T1`, `T2`, `See More`, `Libra`, `experiments` | Navigation Bar A/B Test | [04-navigation-bar-abt.md](mini-app-browser/04-navigation-bar-abt.md) |

## Minimize

| 키워드 / alias | 찾을 내용 | 바로 가기 |
| --- | --- | --- |
| `minimize A`, `running mini`, `minimize`, `floating icon`, `transition message`, `close button`, `center-right` | minimize icon UI와 running 개념 | [05-minimize-A-running-mini-entry-point.md](mini-app-browser/05-minimize-A-running-mini-entry-point.md) |
| `minimize B`, `tooltip`, `wallet tab`, `MINI_HISTORY_PAGE`, `function.liff.wallettab_mini_tooltip`, `FAB` | Wallet-tab 안내 tooltip 노출/운영 조건 | [06-minimize-B-contextual-tooltip.md](mini-app-browser/06-minimize-B-contextual-tooltip.md) |
| `minimize C`, `audio`, `background`, `tab switch`, `mute`, `unmute`, `26.2.0` | MINI 오디오 정책 통일 | [07-minimize-C-audio-policy.md](mini-app-browser/07-minimize-C-audio-policy.md) |
| `LIFF minimize`, `IAB minimize`, `SuspendableV2`, `DISABLE_MINIMIZE`, `cancel flow`, `permission dialog`, `swipe down` | legacy minimize foundation, gesture 전환, edge case, Android permission | [minimize-browser-reopen.md](mini-app-browser/minimize-browser-reopen.md) |

## mini-app-browser release notes

| 키워드 / alias | 찾을 내용 | 바로 가기 |
| --- | --- | --- |
| `dark mode`, `darkmode`, `action menu popup`, `adaptable color scheme`, `header theme`, `26.8.0` | Header와 Action Menu Popup dark mode 정렬 release note | [darkmode-actionsheet.md](mini-app-browser/darkmode-actionsheet.md) |
| `full-flex view`, `floating view`, `pilot test`, `game mini app`, `darktranslucent`, `module_mode off`, `game session analysis`, `category session`, `session time`, `20.1분`, `2.12` | Game MINI App Full-Flex pilot / floating view 규칙과 카테고리별 세션 baseline | [full-flex-view-mini-app.md](mini-app-browser/full-flex-view-mini-app.md) |
| `liquid glass`, `glass`, `iOS`, `browser UI`, `browser chrome`, `compatibility` | Liquid Glass 대응 범위와 QA 영향 점검 | [liquid-glass-support.md](mini-app-browser/liquid-glass-support.md) |
| `T1 rollout`, `Full-Flex View`, `Family Service`, `ESC cleanup`, `26.7.0`, `navigation rollout` | Navigation ABT winner를 운영 규칙으로 rollout한 문서 | [navigation-abt-implementation.md](mini-app-browser/navigation-abt-implementation.md) |
| `close button`, `Cancel`, `consent screen`, `subWindow`, `SUBWINDOW_HIDE_CLOSE_BUTTON`, `function.liff.consentscreen_ui_enabled`, `DenyPermission`, `26.11.0` | 권한 동의 subWindow의 Native X 버튼을 Login Web Page Cancel 흐름으로 옮긴 26.11.0 release note | [close-button-ui-improvement-on-consent-screen.md](mini-app-browser/close-button-ui-improvement-on-consent-screen.md) |

## mini-pf-api

| 키워드 / alias | 찾을 내용 | 바로 가기 |
| --- | --- | --- |
| `MINI Notice`, `My MINI`, `Featured MINI`, `Trending Now`, `Ranking tab`, `metadata fallback` | MINI Tab Phase1 baseline modules | [01-phase1-module-baseline.md](mini-pf-api/01-phase1-module-baseline.md) |
| `internal api`, `categories`, `Athenz`, `domain`, `group`, `analyticsTag` | MINI Internal API 연동 | [02-internal-api-integration.md](mini-pf-api/02-internal-api-integration.md) |
| `featured mini`, `landing page`, `Landpress`, `Channel Portal`, `LIFF Admin`, `pageId`, `See More` | Featured MINI 2-depth LP 운영 | [03-featured-mini-landing-page.md](mini-pf-api/03-featured-mini-landing-page.md) |
| `sally`, `subEventId`, `participation API`, `POST`, `3001`, `1008`, `1012`, `consent` | Sally Campaign v1 | [04-sally-campaign-v1.md](mini-pf-api/04-sally-campaign-v1.md) |
| `history redirection`, `liff.preferCachedInstance`, `preferCachedInstance`, `OA LIFF`, `12시간`, `PIA` | My MINI History 복귀 로직 | [05-history-redirection.md](mini-pf-api/05-history-redirection.md) |
| `sally renewal`, `liff.utm_medium`, `daily mission`, `weekly mission`, `Option A` | Sally Campaign renewal | [06-sally-renewal.md](mini-pf-api/06-sally-renewal.md) |
| `MINI Home`, `MINI Tab`, `MINI_HISTORY_PAGE`, `MINI_FAVORITE`, `MINI_RANKING`, `FORCED_MINI_ACTIVITY_SUPPORT`, `DISABLE_MULTI_TAB` | MINI Home / MINI Tab 관련 LIFF feature flag 운영 기준 | [mini-home-liff-features.md](mini-pf-api/mini-home-liff-features.md) |

## mini-pf-api release notes

| 키워드 / alias | 찾을 내용 | 바로 가기 |
| --- | --- | --- |
| `LIFF transition`, `toast`, `dev console`, `featured mini transition` | Featured MINI LIFF transition 시 toast/app name 이슈 대응 | [featured-mini-liff-transition-spec.md](mini-pf-api/featured-mini-liff-transition-spec.md) |
| `LP page tool`, `LPC`, `featured mini v1`, `click uplift`, `landing page tool` | Featured MINI LP Page tool v1 성과와 배경 | [featured-mini-v1.md](mini-pf-api/featured-mini-v1.md) |
| `featured mini v2`, `landscape`, `backend update`, `maintenance`, `LPC` | Featured MINI v2 후속 spec update | [featured-mini-v2.md](mini-pf-api/featured-mini-v2.md) |
| `history expansion`, `LIFF 5`, `My MINI`, `coverage`, `3rd party liff` | My MINI history 커버리지 확장과 LIFF 5건 추가 | [history-expansion-liff-5.md](mini-pf-api/history-expansion-liff-5.md) |
| `history_page_on`, `MINI_HISTORY_PAGE`, `feature flag`, `on/off control`, `flag unification` | History/Favorite/Recommendation 제어용 feature flag 일원화 | [history-page-on-feature-flag-unification.md](mini-pf-api/history-page-on-feature-flag-unification.md) |
| `history scope expansion`, `phase 1`, `OA LIFF`, `LIFF history`, `history phase 1` | History scope expansion phase 1 범위와 후속 결정 | [history-scope-expansion-phase-1.md](mini-pf-api/history-scope-expansion-phase-1.md) |
| `OA-LIFF dedup`, `LIFF ID x botMID`, `My MINI history`, `LIFF-1422`, `coupon`, `shopcard`, `membership`, `Kafka`, `26.11.0` | My MINI에서 동일 OA 하위 OA-LIFF 접근 이력을 숨기지 않고 모두 표시하도록 dedup을 제거한 26.11.0 release note | [support-for-oa-liff-dedup-removal-in-mymini.md](mini-pf-api/support-for-oa-liff-dedup-removal-in-mymini.md) |
| `AOA`, `landing URL`, `rich menu`, `version split`, `26.2.0` | AOA Rich Menu A 버튼의 MINI Tab 랜딩 업데이트 | [mini-aoa-update.md](mini-pf-api/mini-aoa-update.md) |
| `ranking tab`, `top 50`, `trending now`, `DAU exposure`, `20 to 50` | Ranking Tab 노출 수를 20개에서 50개로 확장한 release note | [ranking-tab-expanding-mini-apps.md](mini-pf-api/ranking-tab-expanding-mini-apps.md) |
| `filter-out`, `ranking tab`, `exposure control`, `maintenance`, `ranking filter` | Ranking Tab filter-out logic maintenance note | [ranking-tab-filter-out-logic.md](mini-pf-api/ranking-tab-filter-out-logic.md) |
| `sally campaign`, `mission`, `MINI support`, `campaign`, `subEventId support` | Sally campaign MINI mission 지원 release note | [sally-campaign-mini-support.md](mini-pf-api/sally-campaign-mini-support.md) |
| `TH wallet`, `mini module`, `wallet`, `regional rollout`, `thai wallet` | TH Wallet MINI module rollout note | [th-wallet-mini-module.md](mini-pf-api/th-wallet-mini-module.md) |

## mini-universal-search

| 키워드 / alias | 찾을 내용 | 바로 가기 |
| --- | --- | --- |
| `search order`, `Service -> MINI App`, `Home tab search`, `Chat tab search`, `recent search`, `JP 15.16.0` | Search entry 브랜딩과 노출 순서 | [01-search-entry-branding-order.md](mini-universal-search/01-search-entry-branding-order.md) |
| `search result`, `MINI icon`, `verified icon`, `SLM`, `MINI App tab`, `LINE Service mixed` | Search result phase1 규칙 | [02-search-result-phase1.md](mini-universal-search/02-search-result-phase1.md) |
| `Wallet tab search`, `MINI Home search`, `entry collection off`, `sub-tab off`, `local DB`, `recent search sync` | MINI-only search surfaces | [03-mini-only-search-surfaces.md](mini-universal-search/03-mini-only-search-surfaces.md) |
| `phase1`, `phase2`, `phase3`, `new API`, `OA info`, `darkmode icon`, `recommend logic` | Universal Search roadmap / constraint | [04-roadmap-and-constraints.md](mini-universal-search/04-roadmap-and-constraints.md) |

## mini-universal-search release notes

| 키워드 / alias | 찾을 내용 | 바로 가기 |
| --- | --- | --- |
| `MINI API migration`, `SLM migration`, `search sync`, `data sync`, `universal search api` | Universal Search의 MINI API 전환과 동기화 구조 | [universal-search-mini-api-migration.md](mini-universal-search/universal-search-mini-api-migration.md) |

## channel_verification_screen

| 키워드 / alias | 찾을 내용 | 바로 가기 |
| --- | --- | --- |
| `skip channel verification`, `channel consent simplification`, `comprehensive agreement`, `SKIP_CHANNEL_VERIFICATION_SCREEN`, `SUBWINDOW_OPEN`, `splash screen`, `incremental agreement`, `openid` | 기존 MINI App 권한 동의 화면 skip 구조, 포괄 동의, splash, 추가 동의, DevCenter 설정 | [01-skip-channel-verification-screen.md](channel_verification_screen/01-skip-channel-verification-screen.md) |
| `close button`, `Cancel`, `consent screen`, `function.liff.consentscreen_ui_enabled`, `Feature Flag`, `ESC`, `26.11.0`, `loginv21.button.cancel`, `LINEPLAN-83166` | 권한 동의 화면의 Native X 버튼을 Login Web FE Cancel 흐름으로 바꾸는 26.11.0 변경 사양 | [02-close-button-ui-improvement.md](channel_verification_screen/02-close-button-ui-improvement.md) |

## README Quick Links

| 영역 | 설명 | 바로 가기 |
| --- | --- | --- |
| Browser 전체 | Multi-tab / Favorite / Navigation 전반 | [mini-app-browser/README.md](mini-app-browser/README.md) |
| MINI Tab 전체 | module / LP / Sally / history redirect 전반 | [mini-pf-api/README.md](mini-pf-api/README.md) |
| Search 전체 | PRD / phase1 / wallet search / roadmap 전반 | [mini-universal-search/README.md](mini-universal-search/README.md) |
| 권한 동의 화면 전체 | Channel verification / comprehensive agreement / close button | [channel_verification_screen/README.md](channel_verification_screen/README.md) |
---

## 日本語訳

> 多国籍チームで参照しやすいように追加した日本語訳です。仕様判断では、上部の原文と最新の担当チーム確認を優先してください。

#policy Keyword Index

この文書は `キーワード -> 説明 -> ショートカット' 順にまとめた検索用インデックスだ。

- まず、このファイルで用語を探して、対応するフィーチャファイルに入るだけです。
- `rg`で見つけるときは `キーワード/alias`列の文字列をそのまま書くこともできる。
- 正規の確認が必要な場合は、同じ `category` の元のプロジェクト文書を `projects/` または `done/` で再度見る。
- このインデックスのパスとセクションは、YAML `category`の値である `mini-app-browser`、 `mini-pf-api`、 `mini-universal-search`、 `channel_verification_screen`と合わせて置いた。
- `mini-pf-api`はcategoryの名前で、実用的にはMINI Tabシリーズの仕様の束を意味します。
- 番号付きのcore specと `done`でbackfillされたrelease noteを一緒にインデックス付けする。

## Category Quick Links

|カテゴリ|説明ショートカット
| --- | --- | --- |
| `mini-app-browser` | browser / multi-tab / favorite / navigation / minimize | [mini-app-browser/README.md](mini-app-browser/README.md) |
| `mini-pf-api` | MINI Tab / internal API / featured / history / Sally | [mini-pf-api/README.md](mini-pf-api/README.md) |
| `mini-universal-search` |検索エントリ/結果/ウォレット検索/ロードマップ| [mini-universal-search/README.md](mini-universal-search/README.md) |
| `channel_verification_screen` | consent screen / channel verification / comprehensive agreement / close button | [channel_verification_screen/README.md](channel_verification_screen/README.md) |

## mini-app-browser|キーワード/alias |検索内容|ショートカット
| --- | --- | --- |
| `multi-tab`、`action sheet`、`snapshot`、`webview instance`、`clear all`、`DISABLE_MULTI_TAB` | Multi-tab v1基本ポリシー、保存/復帰、削除/empty | [01-multi-tab-v1.md]（mini-app-browser/01-multi-tab-v1.md）|
| 「favorite」、「bookmark」、「see more」、「limit exceeded」、「500制限」、「action menu」お気に入りのサポート範囲、アクションメニューの折りたたみ、トースト、例外| [02-favorite-action-menu.md]（mini-app-browser/02-favorite-action-menu.md）|
| 「phase1.5」、「screenshot」、「discovery CTA」、「header count」、「15.20.0」、「15.21.0」マルチタップリリース後の品質改善[03-phase15-quality.md]（mini-app-browser/03-phase15-quality.md）|
| 「ナビゲーションバー」、「ABT」、「T1」、「T2」、「See More」、「Libra」、「experiments」ナビゲーションバーA / Bテスト| [04-navigation-bar-abt.md]（mini-app-browser/04-navigation-bar-abt.md）|

## Minimize|キーワード / エイリアス |コンテンツを見つける |バロゴー |
| ---| ---| ---|
| `A の最小化`、`実行中のミニ`、`最小化`、`フローティング アイコン`、`遷移メッセージ`、`閉じるボタン`、`中央右` |アイコン UI と実行コンセプトを最小化する | [05-minimize-A-running-mini-entry-point.md](mini-app-browser/05-minimize-A-running-mini-entry-point.md) |
| `B の最小化`、`tooltip`、`ウォレット タブ`、`MINI_HISTORY_PAGE`、`function.liff.wallettab_mini_tooltip`、`FAB` |ウォレット タブ ガイド ツールチップ [06-minimize-B-contextual-tooltip.md](mini-app-browser/06-minimize-B-contextual-tooltip.md) |
| `C の最小化`、`オーディオ`、`バックグラウンド`、`タブスイッチ`、`ミュート`、`ミュート解除`、`26.2.0` | MINI オーディオ ポリシー 통일 | [07-minimize-C-audio-policy.md](mini-app-browser/07-minimize-C-audio-policy.md) |
| `LIFF 最小化`、`IAB 最小化`、`SuspendableV2`、`DISABLE_MINIMIZE`、`フローのキャンセル`、`許可ダイアログ`、`下にスワイプ` |レガシー最小化の基礎、ジェスチャー遷移、エッジケース、Android 権限 | [minimize-browser-reopen.md](mini-app-browser/minimize-browser-reopen.md) |

## ミニアプリブラウザのリリースノート|キーワード/alias |検索内容|ショートカット
| --- | --- | --- |
| `dark mode`, `darkmode`, `action menu popup`, `adaptable color scheme`, `header theme`, `26.8.0` |ヘッダーとアクションメニューポップアップダークモードの並べ替えリリースノート| [darkmode-actionsheet.md]（mini-app-browser/darkmode-actionsheet.md）|
| full-flex view、floating view、pilot test、game mini app、darktranslucent、module_mode off、game session analysis、category session、session time、20.1分、2.12 Game MINI App Full-Flex pilot / floating viewルールとカテゴリ別セッションベースライン| [full-flex-view-mini-app.md]（mini-app-browser/full-flex-view-mini-app.md）|
| 「liquid glass」、「glass」、「iOS」、「browser UI」、「browser chrome」、「compatibility」 Liquid Glass対応範囲とQA影響チェック[liquid-glass-support.md]（mini-app-browser/liquid-glass-support.md）|
| 「T1 rollout」、「Full-Flex View」、「Family Service」、「ESC cleanup」、「26.7.0」、「navigation rollout」ナビゲーションABTウィナーを操作ルールとしてロールアウトした文書[navigation-abt-implementation.md]（mini-app-browser/navigation-abt-implementation.md）|

##mini-pf-api| 키워드 / 別名 | 찾을 내용 | 바로 가기 |
| --- | --- | --- |
| `MINI 通知`、`My MINI`、`注目の MINI`、`Trending Now`、`ランキング タブ`、`メタデータ フォールバック` | MINI Tab Phase1 ベースライン モジュール | [01-phase1-module-baseline.md](mini-pf-api/01-phase1-module-baseline.md) |
| `内部 API`、`カテゴリ`、`アテネ`、`ドメイン`、`グループ`、`analyticsTag` | MINI 内部 API の概要 | [02-内部-api-integration.md](mini-pf-api/02-internal-api-integration.md) |
| `注目のミニ`、`ランディング ページ`、`Landpress`、`チャンネル ポータル`、`LIFF Admin`、`pageId`、`See More` |注目の MINI 2 深度 LP 운영 | [03-featured-mini-landing-page.md](mini-pf-api/03-featured-mini-landing-page.md) |
| `sally`、`subEventId`、`参加 API`、`POST`、`3001`、`1008`、`1012`、`同意` |サリー キャンペーン v1 | [04-sally-キャンペーン-v1.md](mini-pf-api/04-sally-キャンペーン-v1.md) |
| `履歴リダイレクト`、`liff.preferCachedInstance`、`preferCachedInstance`、`OA LIFF`、`12시간`、`PIA` |私の MINI の歴史 복귀 로직 | [05-history-redirection.md](mini-pf-api/05-history-redirection.md) |
| `サリーリニューアル`、`liff.utm_medium`、`デイリーミッション`、`ウィークリーミッション`、`オプションA` |サリーキャンペーンリニューアル | [06-sally-renewal.md](mini-pf-api/06-sally-renewal.md) |
| `MINI ホーム`、`MINI タブ`、`MINI_HISTORY_PAGE`、`MINI_FAVORITE`、`MINI_RANKING`、`FORCED_MINI_ACTIVITY_SUPPORT`、`DISABLE_MULTI_TAB` | MINI ホーム / MINI タブ 관련 LIFF 機能フラグ 운영 기준 | [mini-home-liff-features.md](mini-pf-api/mini-home-liff-features.md) |

## mini-pf-api リリースノート|キーワード/alias |検索内容|ショートカット
| --- | --- | --- |
| `LIFF transition`、`toast`、`dev console`、`featured mini transition` | Featured MINI LIFF transition時 toast/app name 問題対応[featured-mini-liff-transition-spec.md]（mini-pf-api/featured-mini-liff-transition-spec.md）|
| 「LP page tool」、「LPC」、「featured mini v1」、「click uplift」、「landing page tool」 Featured MINI LP Page tool v1パフォーマンスと背景|ベクターイラスト| CLIPARTO [featured-mini-v1.md]（mini-pf-api/featured-mini-v1.md）|
| 「featured mini v2」、「landscape」、「backend update」、「maintenance」、「LPC」 Featured MINI v2フォローアップスペックアップデート| [featured-mini-v2.md]（mini-pf-api/featured-mini-v2.md）|
| 「history expansion」、「LIFF 5」、「My MINI」、「coverage」、「3rd party liff」 My MINI historyカバレッジ拡張とLIFF 5件追加| [history-expansion-liff-5.md]（mini-pf-api/history-expansion-liff-5.md）|
| `history_page_on`、`MINI_HISTORY_PAGE`、`feature flag`、`on / off control`、`flag unification` | History/Favorite/Recommendation 制御用 feature flag 一元化[history-page-on-feature-flag-unification.md]（mini-pf-api/history-page-on-feature-flag-unification.md）|
| 「history scope expansion」、「phase 1」、「OA LIFF」、「LIFF history」、「history phase 1」 History scope expansion phase 1 の範囲とその後の決定[history-scope-expansion-phase-1.md]（mini-pf-api/history-scope-expansion-phase-1.md）|
| `AOA`、`landing URL`、`rich menu`、`version split`、`26.2.0` | AOA Rich Menu AボタンのMINI Tabランディングアップデート| [mini-aoa-update.md]（mini-pf-api/mini-aoa-update.md）|
| 「ranking tab」、「top 50」、「trending now」、「DAU exposure」、「20 to 50」 Ranking Tabインプレッション数を20から50に拡張したリリースノート[ranking-tab-expanding-mini-apps.md]（mini-pf-api/ranking-tab-expanding-mini-apps.md）|| `フィルターアウト`、`ランキングタブ`、`露出制御`、`メンテナンス`、`ランキングフィルター` |ランキングタブのフィルタアウトロジックメンテナンスノート | [ランキング タブ フィルターアウト ロジック.md](mini-pf-api/ランキング タブ フィルターアウト ロジック.md) |
| `sally キャンペーン`、`ミッション`、`MINI サポート`、`キャンペーン`、`subEventId サポート` |サリーキャンペーン MINI ミッション 지원 リリースノート | [sally-campaign-mini-support.md](mini-pf-api/sally-campaign-mini-support.md) |
| `TH ウォレット`、`ミニモジュール`、`ウォレット`、`地域展開`、`タイ ウォレット` | TH Wallet MINI モジュールのロールアウト ノート | [th-wallet-mini-module.md](mini-pf-api/th-wallet-mini-module.md) |## ミニユニバーサル検索

| 키워드 / 別名 | 찾을 내용 | 바로 가기 |
| --- | --- | --- |
| `検索順序`、`サービス -> MINIアプリ`、`ホームタブ検索`、`チャットタブ検索`、`最近の検索`、`JP 15.16.0` |検索エントリー 브랜딩과 노출 순서 | [01-search-entry-branding-order.md](mini-universal-search/01-search-entry-branding-order.md) |
| `検索結果`、`MINIアイコン`、`検証済みアイコン`、`SLM`、`MINIアプリタブ`、`LINEサービス混合` |検索結果phase1 규칙 | [02-検索結果フェーズ1.md](ミニユニバーサル検索/02-検索結果フェーズ1.md) |
| `ウォレットタブ検索`、`MINIホーム検索`、`エントリー収集オフ`、`サブタブオフ`、`ローカルDB`、`最近の検索同期` | MINI 専用の検索サーフェス | [03-mini-only-search-surfaces.md](mini-universal-search/03-mini-only-search-surfaces.md) |
| `phase1`、`phase2`、`phase3`、`新しいAPI`、`OA情報`、`ダークモードアイコン`、`推奨ロジック` | Universal Search のロードマップ/制約 | [04-roadmap-and-constraints.md](mini-universal-search/04-roadmap-and-constraints.md) |

## ミニユニバーサル検索リリースノート

| 키워드 / 別名 | 찾을 내용 | 바로 가기 |
| --- | --- | --- |
| `MINI API の移行`、`SLM の移行`、`検索同期`、`データ同期`、`ユニバーサル検索 API` | Universal Search の MINI API を使用する[universal-search-mini-api-migration.md](mini-universal-search/universal-search-mini-api-migration.md) |

## チャンネル検証画面|キーワード/alias |検索内容|ショートカット
| --- | --- | --- |
| `skip channel verification`, `channel consent simplification`, `comprehensive agreement`, `SKIP_CHANNEL_VERIFICATION_SCREEN`, `SUBWINDOW_OPEN`, `splash screen`, `incremental agreement`, `openid` |既存のMINIアプリ権限同意画面スキップ構造、包括同意、スプラッシュ、追加同意、DevCenter設定| [01-skip-channel-verification-screen.md]（channel_verification_screen/01-skip-channel-verification-screen.md）|
| 「close button」、「Cancel」、「consent screen」、「function.liff.consentscreen_ui_enabled」、「Feature Flag」、「ESC」、「26.11.0」、「loginv21.button.cancel」、「LINEPLAN-83166」特権同意画面のNative XボタンをLogin Web FE Cancelフローに変更する26.11.0変更仕様| [02-close-button-ui-improvement.md]（channel_verification_screen/02-close-button-ui-improvement.md）|

## README Quick Links

|エリア|説明ショートカット
| --- | --- | --- |
|ブラウザ全体| Multi-tab / Favorite / Navigation全般| [mini-app-browser/README.md](mini-app-browser/README.md) |
| MINI Tabフル| module / LP / Sally / history redirect全般| [mini-pf-api/README.md](mini-pf-api/README.md) |
|検索全体| PRD / phase1 / wallet search / roadmap全般| [mini-universal-search/README.md](mini-universal-search/README.md) |
|権限同意画面全体| Channel verification/comprehensive agreement/close button | [channel_verification_screen/README.md](channel_verification_screen/README.md) |
