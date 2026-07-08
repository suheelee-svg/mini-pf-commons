---
title: "policy Keyword Index"
owner: Jean.sjkim
last_updated: 2026-06-17
---
<!-- auto-translated: 2026-07-06 -->


# policy Keyword Index
この文書は `キーワード -> 説明 -> ショートカット` の順で整理した検索用インデックスだ。

- まずこのファイルで用語を探し、該当する feature ファイルに進めばよい。
- `rg` で探す場合は `キーワード / alias` 列の文字列をそのまま使ってよい。
- 正本の確認が必要な場合は、同じ `category` の原本プロジェクト文書を `projects/` または `done/` で再確認する。
- このインデックスのパスとセクションは YAML `category` 値である `mini-app-browser`、`mini-pf-api`、`mini-universal-search`、`channel_verification_screen` に合わせて整理してある。
- `mini-pf-api` は category の名前で、実務的には MINI Tab 系列のスペック群を意味する。
- 番号付きの core spec と `done` で backfill された release note を合わせてインデックス化する。

## Category Quick Links

| category | 説明 | ショートカット |
| --- | --- | --- |
| `mini-app-browser` | browser / multi-tab / favorite / navigation / minimize | [mini-app-browser/README.md](mini-app-browser/README.md) |
| `mini-pf-api` | MINI Tab / internal API / featured / history / Sally | [mini-pf-api/README.md](mini-pf-api/README.md) |
| `mini-universal-search` | search entry / result / wallet search / roadmap | [mini-universal-search/README.md](mini-universal-search/README.md) |
| `channel_verification_screen` | consent screen / channel verification / comprehensive agreement / close button | [channel_verification_screen/README.md](channel_verification_screen/README.md) |

## mini-app-browser

| キーワード / alias | 参照内容 | ショートカット |
| --- | --- | --- |
| `multi-tab`, `action sheet`, `snapshot`, `webview instance`, `clear all`, `DISABLE_MULTI_TAB` | Multi-tab v1 基本ポリシー、保存/復帰、削除/empty | [01-multi-tab-v1.md](mini-app-browser/01-multi-tab-v1.md) |
| `favorite`, `bookmark`, `see more`, `limit exceeded`, `500個制限`, `action menu` | Favorite サポート範囲、action menu の折り畳み、toast、例外 | [02-favorite-action-menu.md](mini-app-browser/02-favorite-action-menu.md) |
| `phase1.5`, `screenshot`, `discovery CTA`, `header count`, `15.20.0`, `15.21.0` | マルチタブ リリース後の品質改善 | [03-phase15-quality.md](mini-app-browser/03-phase15-quality.md) |
| `navigation bar`, `ABT`, `T1`, `T2`, `See More`, `Libra`, `experiments` | Navigation Bar A/B Test | [04-navigation-bar-abt.md](mini-app-browser/04-navigation-bar-abt.md) |

## Minimize

| キーワード / alias | 参照内容 | ショートカット |
| --- | --- | --- |
| `minimize A`, `running mini`, `minimize`, `floating icon`, `transition message`, `close button`, `center-right` | minimize アイコン UI と running の概念 | [05-minimize-A-running-mini-entry-point.md](mini-app-browser/05-minimize-A-running-mini-entry-point.md) |
| `minimize B`, `tooltip`, `wallet tab`, `MINI_HISTORY_PAGE`, `function.liff.wallettab_mini_tooltip`, `FAB` | Wallet-tab 案内 tooltip の表示/運用条件 | [06-minimize-B-contextual-tooltip.md](mini-app-browser/06-minimize-B-contextual-tooltip.md) |
| `minimize C`, `audio`, `background`, `tab switch`, `mute`, `unmute`, `26.2.0` | MINI オーディオポリシーの統一 | [07-minimize-C-audio-policy.md](mini-app-browser/07-minimize-C-audio-policy.md) |
| `LIFF minimize`, `IAB minimize`, `SuspendableV2`, `DISABLE_MINIMIZE`, `cancel flow`, `permission dialog`, `swipe down` | legacy minimize の基盤、gesture 移行、edge case、Android permission | [minimize-browser-reopen.md](mini-app-browser/minimize-browser-reopen.md) |

## mini-app-browser release notes

| キーワード / alias | 参照内容 | ショートカット |
| --- | --- | --- |
| `dark mode`, `darkmode`, `action menu popup`, `adaptable color scheme`, `header theme`, `26.8.0` | Header と Action Menu Popup の dark mode 調整 release note | [darkmode-actionsheet.md](mini-app-browser/darkmode-actionsheet.md) |
| `full-flex view`, `floating view`, `pilot test`, `game mini app`, `darktranslucent`, `module_mode off`, `game session analysis`, `category session`, `session time`, `20.1分`, `2.12` | Game MINI App Full-Flex pilot / floating view ルールとカテゴリ別セッション baseline | [full-flex-view-mini-app.md](mini-app-browser/full-flex-view-mini-app.md) |
| `liquid glass`, `glass`, `iOS`, `browser UI`, `browser chrome`, `compatibility` | Liquid Glass 対応範囲と QA 影響チェック | [liquid-glass-support.md](mini-app-browser/liquid-glass-support.md) |
| `T1 rollout`, `Full-Flex View`, `Family Service`, `ESC cleanup`, `26.7.0`, `navigation rollout` | Navigation ABT winner を運用ルールとして rollout した文書 | [navigation-abt-implementation.md](mini-app-browser/navigation-abt-implementation.md) |

## mini-pf-api

| キーワード / alias | 参照内容 | ショートカット |
| --- | --- | --- |
| `MINI Notice`, `My MINI`, `Featured MINI`, `Trending Now`, `Ranking tab`, `metadata fallback` | MINI Tab Phase1 baseline modules | [01-phase1-module-baseline.md](mini-pf-api/01-phase1-module-baseline.md) |
| `internal api`, `categories`, `Athenz`, `domain`, `group`, `analyticsTag` | MINI Internal API 連携 | [02-internal-api-integration.md](mini-pf-api/02-internal-api-integration.md) |
| `featured mini`, `landing page`, `Landpress`, `Channel Portal`, `LIFF Admin`, `pageId`, `See More` | Featured MINI 2段階 LP 運用 | [03-featured-mini-landing-page.md](mini-pf-api/03-featured-mini-landing-page.md) |
| `sally`, `subEventId`, `participation API`, `POST`, `3001`, `1008`, `1012`, `consent` | Sally Campaign v1 | [04-sally-campaign-v1.md](mini-pf-api/04-sally-campaign-v1.md) |
| `history redirection`, `liff.preferCachedInstance`, `preferCachedInstance`, `OA LIFF`, `12時間`, `PIA` | My MINI History 復帰ロジック | [05-history-redirection.md](mini-pf-api/05-history-redirection.md) |
| `sally renewal`, `liff.utm_medium`, `daily mission`, `weekly mission`, `Option A` | Sally Campaign renewal | [06-sally-renewal.md](mini-pf-api/06-sally-renewal.md) |
| `MINI Home`, `MINI Tab`, `MINI_HISTORY_PAGE`, `MINI_FAVORITE`, `MINI_RANKING`, `FORCED_MINI_ACTIVITY_SUPPORT`, `DISABLE_MULTI_TAB` | MINI Home / MINI Tab 関連 LIFF Feature Flag の運用基準 | [mini-home-liff-features.md](mini-pf-api/mini-home-liff-features.md) |

## mini-pf-api release notes

| キーワード / alias | 参照内容 | ショートカット |
| --- | --- | --- |
| `LIFF transition`, `toast`, `dev console`, `featured mini transition` | Featured MINI LIFF transition 時の toast/app name 問題対応 | [featured-mini-liff-transition-spec.md](mini-pf-api/featured-mini-liff-transition-spec.md) |
| `LP page tool`, `LPC`, `featured mini v1`, `click uplift`, `landing page tool` | Featured MINI LP Page tool v1 の成果と背景 | [featured-mini-v1.md](mini-pf-api/featured-mini-v1.md) |
| `featured mini v2`, `landscape`, `backend update`, `maintenance`, `LPC` | Featured MINI v2 後続 spec update | [featured-mini-v2.md](mini-pf-api/featured-mini-v2.md) |
| `history expansion`, `LIFF 5`, `My MINI`, `coverage`, `3rd party liff` | My MINI history のカバレッジ拡張と LIFF 5件追加 | [history-expansion-liff-5.md](mini-pf-api/history-expansion-liff-5.md) |
| `history_page_on`, `MINI_HISTORY_PAGE`, `feature flag`, `on/off control`, `flag unification` | History/Favorite/Recommendation 制御用 Feature Flag の一元化 | [history-page-on-feature-flag-unification.md](mini-pf-api/history-page-on-feature-flag-unification.md) |
| `history scope expansion`, `phase 1`, `OA LIFF`, `LIFF history`, `history phase 1` | History scope expansion phase 1 の範囲と後続決定 | [history-scope-expansion-phase-1.md](mini-pf-api/history-scope-expansion-phase-1.md) |
| `AOA`, `landing URL`, `rich menu`, `version split`, `26.2.0` | AOA Rich Menu A ボタンの MINI Tab ランディング更新 | [mini-aoa-update.md](mini-pf-api/mini-aoa-update.md) |
| `ranking tab`, `top 50`, `trending now`, `DAU exposure`, `20 to 50` | Ranking Tab の表示数を 20 件から 50 件に拡張した release note | [ranking-tab-expanding-mini-apps.md](mini-pf-api/ranking-tab-expanding-mini-apps.md) |
| `filter-out`, `ranking tab`, `exposure control`, `maintenance`, `ranking filter` | Ranking Tab filter-out logic maintenance note | [ranking-tab-filter-out-logic.md](mini-pf-api/ranking-tab-filter-out-logic.md) |
| `sally campaign`, `mission`, `MINI support`, `campaign`, `subEventId support` | Sally campaign の MINI mission サポート release note | [sally-campaign-mini-support.md](mini-pf-api/sally-campaign-mini-support.md) |
| `TH wallet`, `mini module`, `wallet`, `regional rollout`, `thai wallet` | TH Wallet MINI module rollout note | [th-wallet-mini-module.md](mini-pf-api/th-wallet-mini-module.md) |

## mini-universal-search

| キーワード / alias | 参照内容 | ショートカット |
| --- | --- | --- |
| `search order`, `Service -> MINI App`, `Home tab search`, `Chat tab search`, `recent search`, `JP 15.16.0` | Search entry のブランディングと表示順序 | [01-search-entry-branding-order.md](mini-universal-search/01-search-entry-branding-order.md) |
| `search result`, `MINI icon`, `verified icon`, `SLM`, `MINI App tab`, `LINE Service mixed` | Search result phase1 のルール | [02-search-result-phase1.md](mini-universal-search/02-search-result-phase1.md) |
| `Wallet tab search`, `MINI Home search`, `entry collection off`, `sub-tab off`, `local DB`, `recent search sync` | MINI-only search surfaces | [03-mini-only-search-surfaces.md](mini-universal-search/03-mini-only-search-surfaces.md) |
| `phase1`, `phase2`, `phase3`, `new API`, `OA info`, `darkmode icon`, `recommend logic` | Universal Search roadmap / constraint | [04-roadmap-and-constraints.md](mini-universal-search/04-roadmap-and-constraints.md) |

## mini-universal-search release notes

| キーワード / alias | 参照内容 | ショートカット |
| --- | --- | --- |
| `MINI API migration`, `SLM migration`, `search sync`, `data sync`, `universal search api` | Universal Search の MINI API 移行と同期構造 | [universal-search-mini-api-migration.md](mini-universal-search/universal-search-mini-api-migration.md) |

## channel_verification_screen

| キーワード / alias | 参照内容 | ショートカット |
| --- | --- | --- |
| `skip channel verification`, `channel consent simplification`, `comprehensive agreement`, `SKIP_CHANNEL_VERIFICATION_SCREEN`, `SUBWINDOW_OPEN`, `splash screen`, `incremental agreement`, `openid` | 既存 MINI App 権限同意画面の skip 構造、包括同意、splash、追加同意、DevCenter 設定 | [01-skip-channel-verification-screen.md](channel_verification_screen/01-skip-channel-verification-screen.md) |
| `close button`, `Cancel`, `consent screen`, `function.liff.consentscreen_ui_enabled`, `Feature Flag`, `ESC`, `26.11.0`, `loginv21.button.cancel`, `LINEPLAN-83166` | 権限同意画面の Native X ボタンを Login Web FE Cancel フローに変更する 26.11.0 変更仕様 | [02-close-button-ui-improvement.md](channel_verification_screen/02-close-button-ui-improvement.md) |

## README Quick Links

| エリア | 説明 | ショートカット |
| --- | --- | --- |
| Browser 全体 | Multi-tab / Favorite / Navigation 全般 | [mini-app-browser/README.md](mini-app-browser/README.md) |
| MINI Tab 全体 | module / LP / Sally / history redirect 全般 | [mini-pf-api/README.md](mini-pf-api/README.md) |
| Search 全体 | PRD / phase1 / wallet search / roadmap 全般 | [mini-universal-search/README.md](mini-universal-search/README.md) |
| 権限同意画面全体 | Channel verification / comprehensive agreement / close button | [channel_verification_screen/README.md](channel_verification_screen/README.md) |
