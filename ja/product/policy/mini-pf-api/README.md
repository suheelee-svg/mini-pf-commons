---
title: "MINI Tab - Specification 사양 자산화"
owner: Jean.sjkim
last_updated: 2026-06-17
name: "MINI Tab - Specification"
status: "release"
category: "mini-pf-api"
wikiurl: "https://wiki.workers-hub.com/pages/viewpage.action?pageId=3172045214"
---
<!-- auto-translated: 2026-07-06 -->


# MINI Tab - Specification 仕様の資産化

## 0. Source Anchor

| 項目 | 内容 |
| --- | --- |
| Topic | `MINI Tab - Specification` / `MINI Tab Phase1` / `Featured MINI` / `My MINI` / `History Redirect` |
| Parent Source | `pageId=3172045214` / `https://wiki.workers-hub.com/pages/viewpage.action?pageId=3172045214` |
| Parent の役割 | MINI Tab 関連のモジュール仕様、LP 運営、キャンペーン連動、後続改善が集まったコンテナページ |
| 整理基準 | Wallet-side の全体仕様ではなく `MINI PF が実際に準備または制御すべき条件` を中心に direct child page を再構成 |
| 文書の目的 | MINI Tab のモジュール別詳細仕様と運営手順を `機能/モジュール基準` で素早く検索する |

## 1. Feature Map

| 区分 | Source Page | 役割 | コア仕様軸 |
| --- | --- | --- | --- |
| Core Spec | `MINI Tab Phase 1_MINI PF's CBC & BE Requirements` | Phase1 基準文書 | General Setting、Notice、My MINI、Featured MINI、Trending Now |
| Core Spec | `MINI Internal API Integration Guide` | 内部 API 連動ガイド | categories API、Athenz auth |
| Core Spec | `MINI Tab_(26/03) Featured MINI_2nd Depth Landing Page` | 2-depth LP 運営仕様 | LP Contents、LIFF 設定、go-live handoff |
| Core Spec | `MINI Tab_(26/03) Sally Campaign_MINI PF Support` | Sally v1 連動 | `subEventId`、POST API、edge case |
| Core Spec | `MINI Tab_(26/04) Refine Redirection Logic for MINI App History` | My MINI history の改善 | last viewed restore、BE injection、PIA guardrail |
| Planning | `MINI Tab_(26/XX) Sally Campaign Renewal_MINI PF Support` | 次期キャンペーン | `liff.utm_medium`、daily mission、option review |
| Supplemental Backfill | `MINI Home - LIFF Features` | MINI Home / MINI Tab Feature Flag 運営整理 | `MINI_HISTORY_PAGE`、`MINI_FAVORITE`、`MINI_RANKING`、`DISABLE_MULTI_TAB` |

## 2. Feature Files

| Feature | File | コアキーワード |
| --- | --- | --- |
| Phase1 Module Baseline | [01-phase1-module-baseline.md](01-phase1-module-baseline.md) | `MINI Notice`, `My MINI`, `Featured MINI`, `Trending Now` |
| Internal API Integration | [02-internal-api-integration.md](02-internal-api-integration.md) | `internal api`, `Athenz`, `categories` |
| Featured MINI Landing Page | [03-featured-mini-landing-page.md](03-featured-mini-landing-page.md) | `Landpress`, `Channel Portal`, `LIFF Admin`, `See More` |
| Sally Campaign v1 | [04-sally-campaign-v1.md](04-sally-campaign-v1.md) | `subEventId`, `POST API`, `3001`, `consent` |
| History Redirection | [05-history-redirection.md](05-history-redirection.md) | `liff.preferCachedInstance`, `OA LIFF`, `12時間`, `PIA` |
| Sally Campaign Renewal | [06-sally-renewal.md](06-sally-renewal.md) | `liff.utm_medium`, `daily mission`, `weekly mission` |
| MINI Home LIFF Features | [mini-home-liff-features.md](mini-home-liff-features.md) | `MINI_HISTORY_PAGE`, `MINI_FAVORITE`, `MINI_RANKING`, `DISABLE_MULTI_TAB` |

## 3. 詳細仕様要約

### Feature 1. MINI Tab Phase1 Module Baseline

#### 2.1 シナリオスコープ

| 項目 | 内容 |
| --- | --- |
| シナリオ / 機能 | MINI Tab Phase1 で MINI PF が準備すべき共通モジュール仕様 |
| 目的 | Wallet Tab ベースの画面で MINI モジュールをどのようなデータ/運営方式で表示するかを定義 |
| 関連機能 | General Setting / MINI Notice / My MINI / Featured MINI / Trending Now |
| 関連パス / ページ | MINI Tab 1-depth / 2-depth / Wallet CMS / MINI API |
| 関連プラットフォーム / Surface | JP / Wallet Tab -> MINI Tab |
| 優先順位 | `P0` |

#### 2.2 Spec Index

| Path | Page / Surface | Spec No | 項目 | 備考 |
| --- | --- | --- | --- | --- |
| General Setting | Module common | `001` | データソース / metadata fallback / 運営フロー | CMS + MINI API |
| MINI Notice | Notice banner | `002` | MINI API + Wallet CMS デュアルオペレーション | API 失敗時は hide |
| My MINI | History / Favorite / Recommendation | `003` | モジュール構成と重複排除の優先順位 | Favorite > History > Recommendation |
| Featured MINI | Featured cards | `004` | card / button / shuffle ポリシー | 1st depth |
| Trending Now | Ranking / category tabs | `005` | ranking number / DAU 基準 / title rule | Ranking tab 特化 |

#### Spec 001. 共通データソースと metadata fallback

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | MINI Tab 共通モジュールデータ |
| ユーザーアクション / トリガー | MINI Tab が各モジュールデータを読み込む |
| 基本動作 | モジュールの title は Phase1 から `Wallet CMS Setting` を基準に管理し、MINI PF は内部 API と CMS 連携をサポート |
| ポリシー | カテゴリの編集は承認 workflow なしで即時反映、変更履歴はサーバーの access log で最大 1 年間追跡 |
| 例外 / エラー | metadata が空の場合は fallback の優先順位に従い、名前/説明/カテゴリ/バッジのソースがフィールドごとに異なる |
| XLT / Message | 名前/説明は言語 fallback を適用 |
| 備考 / History | app name は最新仕様で `DPP -> i18n -> fallback` の順で、description は実質的に i18n fallback に依存 |

#### Spec 002. MINI Notice デュアルオペレーション

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | MINI Notice module |
| ユーザーアクション / トリガー | MINI Tab 進入時に notice module を参照 |
| 基本動作 | Wallet CMS が一般 notice と MINI API notice のどちらをソースにするか切り替えることができ、MINI API のレスポンスがあればそのまま表示 |
| ポリシー | icon size `20x20`、text limit `18 W`、超過時は ellipsis、URL がある場合のみ arrow を表示 |
| 例外 / エラー | MINI API error または endpoint 未設定時は notice module 自体を非表示 |
| XLT / Message | alt text は API payload に含める必要がある |
| 備考 / History | API payload は `appName / text / url / iconUrl` 構造、personalization が必要な場合は cache `0` で運営 |

#### Spec 003. My MINI モジュールの構成と優先順位

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | My MINI |
| ユーザーアクション / トリガー | ユーザーが MINI Tab で My MINI エリアを確認 |
| 基本動作 | Wallet family service、Sally promotion slot、promotional MINI、history/favorites MINI、fallback wallet shortcut を組み合わせて表示 |
| ポリシー | UI 構成の優先順位は `Recommendation > Favorite > History`、API dedupe の優先順位は `Favorite > History > Recommendation` |
| 例外 / エラー | MINI history/favorites がない場合は Wallet family service を表示 |
| XLT / Message | なし |
| 備考 / History | family service が MINI App に移行しても Wallet shortcut と重複表示されないように BE flag filtering が必要 |

#### Spec 004. Featured MINI 1-depth ポリシー

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | Featured MINI cards |
| ユーザーアクション / トリガー | Featured MINI module への進入 |
| 基本動作 | 1st depth banner は LP Contents ベースで管理し、カードリストは MINI API で提供 |
| ポリシー | banner shuffle は `1 日 1 回`、card list shuffle は `1 時間 1 回`、ボタン表示の ON/OFF は MINI Tab CMS がすべてのカードに一括適用 |
| 例外 / エラー | internal release は button OFF / landing URL なし、real release はすべての URL 準備後にのみ button ON |
| XLT / Message | なし |
| 備考 / History | image は LP Contents、URL は LIFF Admin/Channel 設定で運営する構造 |

#### Spec 005. Trending Now / Ranking Tab

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | Trending Now / Ranking tab |
| ユーザーアクション / トリガー | ユーザーが Trending Now に進入するか tab を切り替え |
| 基本動作 | Ranking tab は前日の DAU 基準の上位 20 件の MINI を自動表示し、ranking number は Ranking tab でのみ表示 |
| ポリシー | cutoff は `JST 4:00 AM`、other tabs は `1 時間 1 回 shuffle`、Ranking tab では service badge を非表示にしてランキングの可読性を優先 |
| 例外 / エラー | description のない MINI が DAU 急上昇で Ranking に表示される可能性あり |
| XLT / Message | `26.2.0` から Ranking tab の title は `Daily top trends`、その他は `Trending Now` |
| 備考 / History | 後続バージョンで Ranking の最大表示数を 50 件に拡大、fallback/XLT ルールの強化を検討 |

### Feature 2. MINI Internal API Integration

#### 2.3 シナリオスコープ

| 項目 | 内容 |
| --- | --- |
| シナリオ / 機能 | Wallet 等の内部サービスが MINI データを呼び出すための内部 API 連動 |
| 目的 | カテゴリ/コンテンツデータを MINI PF サーバーからプログラム的に提供 |
| 関連機能 | Categories API / Internal consumer auth |
| 関連パス / ページ | Internal API / Wallet Tab |
| 関連プラットフォーム / Surface | Internal Service Developers |
| 優先順位 | `P0` |

#### 2.4 Spec Index

| Path | Page / Surface | Spec No | 項目 | 備考 |
| --- | --- | --- | --- | --- |
| Endpoint | Internal API | `001` | categories API request contract | `lang / region / maxCategories ...` |
| Auth | Athenz | `002` | domain / group の伝達方式 | env 別の値を区別 |
| Consumer | Internal Service | `003` | 使用対象と用途 | Wallet 等の内部サービス専用 |

#### Spec 001. Categories API contract

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | `GET /internal/mini/categories` |
| ユーザーアクション / トリガー | Wallet のような内部サービスが MINI カテゴリのリストをリクエスト |
| 基本動作 | `lang`、`region`、`maxCategories`、`maxApps`、`appsLowerLimit`、`analyticsTag` の組み合わせでカテゴリとアプリのリストを照会 |
| ポリシー | 汎用パブリック API ではなく、内部サービス呼び出し用の contract として管理 |
| 例外 / エラー | なし |
| XLT / Message | なし |
| 備考 / History | API spec portal に定義された内部 endpoint を基準に連動 |

#### Spec 002. Athenz 認証ルール

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | Athenz authorization |
| ユーザーアクション / トリガー | API consumer が dev/prod 権限をリクエスト |
| 基本動作 | 呼び出しサービスは dev/prod それぞれの Athenz `domain` と `group` の値を MINI PF に渡す必要がある |
| ポリシー | 例: local/beta は `line-wallet-server.dev`、real/staging は `line-wallet-server.prod` 系で分割 |
| 例外 / エラー | env 別の group 名も beta/release で区別される |
| XLT / Message | なし |
| 備考 / History | internal API guide は連動前に domain/group の伝達を前提条件としている |

#### Spec 003. 内部サービスの消費範囲

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | Internal service integration |
| ユーザーアクション / トリガー | Wallet Tab 等が MINI のカテゴリ/コンテンツを読み込もうとする場合 |
| 基本動作 | 内部サービスが MINI App の categories と contents をプログラム的に照会できるようにガイドを提供 |
| ポリシー | target audience は internal service developers |
| 例外 / エラー | 外部公開用ではないため、外部の consumer は範囲外 |
| XLT / Message | なし |
| 備考 / History | ガイド文書は active draft 状態で運営 |

### Feature 3. Featured MINI 2-depth Landing Page

#### 2.5 シナリオスコープ

| 項目 | 内容 |
| --- | --- |
| シナリオ / 機能 | Featured MINI の 2-depth LP を Landpress + LIFF で運営 |
| 目的 | Wallet 1-depth カードが伝えきれない価値説明を 2-depth LP で補強し、CTR を改善 |
| 関連機能 | PickUp LP / Seasonal LP / LIFF setup / Wallet CMS handoff |
| 関連パス / ページ | Featured MINI -> `See More` / LP Contents / Channel Portal / LIAM |
| 関連プラットフォーム / Surface | JP / MINI Tab |
| 優先順位 | `P0` |

#### 2.6 Spec Index

| Path | Page / Surface | Spec No | 項目 | 備考 |
| --- | --- | --- | --- | --- |
| LP Scope | 2-depth LP | `001` | LP の種別と運営範囲 | PickUp / Seasonal |
| Contents Model | Landpress Contents | `002` | miniapps -> sections -> tabs -> pages | タブのないページも tabs が必要 |
| LIFF Setting | Channel Portal / Dev Console / LIAM | `003` | LIFF の作成と Feature Flag の設定 | 3 ステップすべてが必要 |
| Go Live | Wallet CMS | `004` | pageId と最終 URL の handoff | `See More` ON |

#### Spec 001. LP の種別と運営範囲

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | Featured MINI 2-depth LP |
| ユーザーアクション / トリガー | ユーザーが Featured MINI カードのランディングページに移動 |
| 基本動作 | `PickUp LP（常設）` と `Seasonal LP（特設）` の 2 種類を運営 |
| ポリシー | JP を優先サポート、ENG 対応は訪問者比率に対して運営コストが大きいため基本範囲ではない |
| 例外 / エラー | なし |
| XLT / Message | ページごとに個別コンテンツを登録 |
| 備考 / History | Wallet Tab の低 CTR を補完するための LP 導入の目的が明確 |

#### Spec 002. Landpress Contents 構造

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | Landpress Contents |
| ユーザーアクション / トリガー | CBD/PM/FE が LP コンテンツを構成 |
| 基本動作 | `miniapps / carousels` を先に作成し、それを `sections -> tabs -> pages` の順に relation field で組み合わせてページを完成させる |
| ポリシー | 実際のタブ UI がないページでも、システム構造上 `tabs` container は必ず作成する必要がある |
| 例外 / エラー | Landscape では `A / D3 / D4` モジュールは非対応のため、同じ内容を別のモジュールに置き換える必要がある |
| XLT / Message | LP contents に直接入力 |
| 備考 / History | 最終ページ作成後は relation field の接続を再確認する必要がある |

#### Spec 003. LIFF の作成と Admin 設定

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | Channel Portal / LINE Developers / LIAM Hub LIFF Admin |
| ユーザーアクション / トリガー | LP を実際の LIFF URL として開通 |
| 基本動作 | `Channel Portal -> Dev Console -> LIFF Admin` の 3 ステップを順番に完了させることで実際の LP URL が発行可能 |
| ポリシー | `Full-Flex`、`Profile only`、`Module mode OFF`、`FORCED_MINI_ACTIVITY_SUPPORT=OFF`、`MINI_HISTORY_PAGE=OFF`、`Landing Page Mode=ON`、`Landing Page Env=PC-Web`、`Adaptable Color Schemes=ON` |
| 例外 / エラー | `TRUSTED_DOMAIN` の設定が抜けるとヘッダーのサブタイトル（URL）の非表示が壊れる可能性あり |
| XLT / Message | なし |
| 備考 / History | LIFF Admin の承認は通常 2〜3 日かかる |

#### Spec 004. Go-live handoff

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | LP Contents publish / Wallet CMS |
| ユーザーアクション / トリガー | 実際の REAL release の準備 |
| 基本動作 | CBD が REAL contents を publish して `pageId` を確認し、FE が配布した LIFF ID と組み合わせて最終 URL を作成し、Wallet PM が CMS に登録 |
| ポリシー | 最終 URL の形式は `https://liff.line.me/<LIFF_ID>?pageId=<pageId>` |
| 例外 / エラー | pageId または LIFF endpoint が合わない場合は See More ボタンは開くが実際のページは接続されない |
| XLT / Message | なし |
| 備考 / History | go-live の最後のアクションは Wallet CMS での `See More` ボタン ON |

### Feature 4. Sally Campaign v1 Support

#### 2.7 シナリオスコープ

| 項目 | 内容 |
| --- | --- |
| シナリオ / 機能 | Sally Campaign で MINI への進入をミッション完了として処理 |
| 目的 | Sally からの流入を MINI DAU の増加につなげ、Wallet reward システムと連動 |
| 関連機能 | URL parameter / participation API / consent pass-through |
| 関連パス / ページ | Sally page -> MINI App / Family Service |
| 関連プラットフォーム / Surface | JP / Wallet -> MINI |
| 優先順位 | `P0` |

#### 2.8 Spec Index

| Path | Page / Surface | Spec No | 項目 | 備考 |
| --- | --- | --- | --- | --- |
| Inflow | Campaign URL | `001` | `subEventId` ベースの流入判別 | 存在する場合は campaign inflow |
| Mission Completion | Consent / Access | `002` | ミッション完了の定義 | URL handoff 基準 |
| Participation API | Wallet API | `003` | POST のみ使用、duplicate は 3001 | GET チェックを削除 |
| Edge Cases | Error / timeout / invalid id | `004` | 例外処理 | 1008 / 1012 等 |

#### Spec 001. Campaign inflow の判別

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | Sally -> MINI URL |
| ユーザーアクション / トリガー | ユーザーが Sally campaign で MINI をタップ |
| 基本動作 | URL に `liff.campaign_sub_event_id={mission ID}` がある場合は campaign inflow と見なす |
| ポリシー | MINI PF は `subEventId` を変更せずに抽出して Wallet Participation API に渡す |
| 例外 / エラー | `subEventId` がない場合は natural inflow として処理 |
| XLT / Message | なし |
| 備考 / History | `subEventType = MINI_APP_MISSION` 基準を使用 |

#### Spec 002. Mission 完了の定義

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | Consent screen / MINI のメインページ |
| ユーザーアクション / トリガー | ユーザーが consent を通過して MINI に進入 |
| 基本動作 | MINI App は `1) consent 同意 2) target URL が LINE Client に正常に渡された時点` を完了と見なす |
| ポリシー | すでに consent をしているユーザーは同意画面をスキップしても `subEventId` さえあれば同様に POST トリガー |
| 例外 / エラー | 実際の最初の画面レンダリングは MINI PF BE が確認できないため、完了判断基準から除外 |
| XLT / Message | なし |
| 備考 / History | Family Service は consent なしで URL handoff のみで完了処理 |

#### Spec 003. Participation API の呼び出し

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | Wallet Mission Participate API |
| ユーザーアクション / トリガー | ミッション完了条件の充足 |
| 基本動作 | MINI PF は別途の GET 事前確認なしに直接 Wallet の POST participation API を呼び出す |
| ポリシー | Wallet が duplicate を自己判定し、`3001` レスポンスは MINI PF で重複参加として無視 |
| 例外 / エラー | duplicate でない場合は Wallet が stamp / point を付与 |
| XLT / Message | なし |
| 備考 / History | 「参加有無照会 GET」は最終仕様から削除 |

#### Spec 004. Edge Case の処理

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | Campaign participation |
| ユーザーアクション / トリガー | consent 後の drop、timeout、invalid id、multi-device |
| 基本動作 | consent 後に URL handoff まで成功した場合は画面レンダリングを追跡できなくても success として処理 |
| ポリシー | timeout/error で main screen への進入が失敗した場合は未完了、refresh 後に成功した場合は完了 |
| 例外 / エラー | expired campaign=`1008`、invalid `subEventId`=`1012` は natural inflow 扱い、同一 MID の multi-device は duplicate 扱い |
| XLT / Message | なし |
| 備考 / History | v1 は Wallet server が duplication と eligibility を最終判断 |

### Feature 5. MINI App History Redirection Logic

#### 2.9 シナリオスコープ

| 項目 | 内容 |
| --- | --- |
| シナリオ / 機能 | My MINI History から最後に閲覧したページへ復帰 |
| 目的 | Top page へのリセットを減らし、タスクの継続性を維持 |
| 関連機能 | last viewed restore / BE parameter injection / PIA guardrail |
| 関連パス / ページ | MINI Tab `Your MINI Apps` history |
| 関連プラットフォーム / Surface | MINI Tab 1-depth / LIFF Browser |
| 優先順位 | `P0` |

#### 2.10 Spec Index

| Path | Page / Surface | Spec No | 項目 | 備考 |
| --- | --- | --- | --- | --- |
| Redirect Scope | My MINI history | `001` | 12 時間以内の active instance への復帰 | no cache の場合は top page |
| Server Injection | MINI PF BE | `002` | `liff.preferCachedInstance=true` を追加 | client URL の変更なし |
| Guardrail | OA LIFF / LIFF context | `003` | OA 除外 + client-side block | PIA に基づく |
| Limitation | Context-dependent MINI | `004` | table order / offline の例外 | 別途 CP 対応が必要 |

#### Spec 001. 12 時間以内の last viewed restore

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | My MINI History |
| ユーザーアクション / トリガー | ユーザーが history で特定の MINI を再度開く |
| 基本動作 | active `WebView instance` が生きていれば最後に閲覧したページへ復帰し、なければ top page に fallback |
| ポリシー | 基本判断基準は `12 時間以内の active instance` |
| 例外 / エラー | 12 時間が経過した場合や cache がより早く消えた場合は top page に復帰 |
| XLT / Message | なし |
| 備考 / History | table-order のようにコンテキスト依存度の高い MINI は別途 UX 課題を残す可能性あり |

#### Spec 002. サーバー主導の parameter injection

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | MINI PF BE / History API |
| ユーザーアクション / トリガー | MINI Tab が history list をリクエスト |
| 基本動作 | MINI Tab client は標準 URL を呼び出し、MINI PF BE がレスポンス URL に `liff.preferCachedInstance=true` を inject |
| ポリシー | app version に関わらず parameter が付く可能性があるが、`liff.` prefix のため CP コンテンツには影響しないと判断 |
| 例外 / エラー | older version でも redundant parameter が追加されるだけで機能エラーを引き起こさない前提 |
| XLT / Message | なし |
| 備考 / History | client 修正案よりも server-side inject 案が柔軟性と運営性を理由に採用 |

#### Spec 003. PIA-driven guardrail

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | OA LIFF / generic LIFF / Client redirect |
| ユーザーアクション / トリガー | redirect/session resume の条件が満たされたように見える場合 |
| 基本動作 | OA LIFF は BE filtering で除外し、client は LIFF context を検知した場合に redirect/session-resume parameter を無視 |
| ポリシー | `Backend parameter presence` はトリガー候補にすぎず、最終的な許容条件ではない |
| 例外 / エラー | Coupon / ShopCard / Membership のような OA LIFF は shared LIFF ID でブランドミスマッチの危険があるため restore を禁止 |
| XLT / Message | なし |
| 備考 / History | `Case A: parameter O + LIFF -> block`、`Case B: parameter O + non-LIFF -> allow` |

#### Spec 004. 範囲外のケース

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | Context-dependent MINI |
| ユーザーアクション / トリガー | table-order / offline-context MINI を history で再度開く |
| 基本動作 | active instance がない場合は top page に fallback |
| ポリシー | このような MINI は CP が別途の代替ランディングページを提供することで UX が完成する |
| 例外 / エラー | known MINI category 基準で約 6% 程度であり、全体の UX 改善効果への影響は限定的と判断 |
| XLT / Message | なし |
| 備考 / History | Wallet / MINI PF / PIA の alignment を前提に進行 |

### Feature 6. Sally Campaign Renewal

#### 2.11 シナリオスコープ

| 項目 | 内容 |
| --- | --- |
| シナリオ / 機能 | MINI Tab からの流入を Daily Mission と見なす次期 Sally Campaign |
| 目的 | Wallet 主導の進入だけでなく、MINI Tab 自体の inflow をミッション化 |
| 関連機能 | `liff.utm_medium`、daily mission、weekly mission |
| 関連パス / ページ | MINI Tab -> MINI / Wallet Campaign |
| 関連プラットフォーム / Surface | JP / `2026/08〜` 検討 |
| 優先順位 | `P1` |

#### 2.12 Spec Index

| Path | Page / Surface | Spec No | 項目 | 備考 |
| --- | --- | --- | --- | --- |
| Daily Mission | MINI Tab inflow | `001` | `liff.utm_medium` で inflow を識別 | `subEventId` なし |
| Daily Mission | Option Review | `002` | Option A 推奨 | Wallet dedupe が担当 |
| Weekly Mission | Previous Sally flow | `003` | 既存の `subEventId + POST` を維持 | 26/03 仕様を再利用 |
| Open Points | Campaign planning | `004` | まだ未定の条件 | in progress |

#### Spec 001. Daily Mission inflow の識別

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | MINI Tab inflow |
| ユーザーアクション / トリガー | ユーザーが MINI Tab で任意の MINI App を開く |
| 基本動作 | MINI PF は `liff.utm_medium` を見て MINI Tab からの流入かどうかを識別 |
| ポリシー | `subEventId` のない Daily Mission では `utm_medium` が primary signal |
| 例外 / エラー | どのモジュールまでを MINI Tab inflow と見なすかはまだ scope review が必要 |
| XLT / Message | なし |
| 備考 / History | Daily Mission は「当日の初回訪問」を核心基準として検討中 |

#### Spec 002. Option A 推奨案

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | Daily Mission API flow |
| ユーザーアクション / トリガー | Daily Mission の条件充足 |
| 基本動作 | Option A は MINI Tab inflow の場合に参加有無の事前確認なしで Wallet Campaign Server を常に呼び出す |
| ポリシー | Wallet server が MID 基準で dedupe と eligibility を担当 |
| 例外 / エラー | non-participant まで API を呼び出すのでトラフィックは増えるが、新しい MID list API の設計/PIA が不要というメリットが大きい |
| XLT / Message | なし |
| 備考 / History | 文書上 `MINI PF - Recommended` と表示されている案 |

#### Spec 003. Weekly Mission は既存 Sally を再利用

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | Weekly Mission |
| ユーザーアクション / トリガー | Wallet が指定した weekly mission MINI へのアクセス |
| 基本動作 | `subEventId` を受け取って POST participation API を呼び出す既存の 26/03 Sally flow をそのまま再利用 |
| ポリシー | consent/access の定義、duplicate 3001 の処理、invalid id/expired の handling はすべて既存仕様に従う |
| 例外 / エラー | なし |
| XLT / Message | なし |
| 備考 / History | Renewal 文書でも weekly mission は "same as previous Sally Campaign" と明記 |

#### Spec 004. まだ未定の条件

| 区分 | 内容 |
| --- | --- |
| 関連ページ / Surface | Renewal planning |
| ユーザーアクション / トリガー | 仕様確定前の検討 |
| 基本動作 | open point が確定するまでは planning 状態で維持 |
| ポリシー | どのモジュールが campaign access か、Daily Mission 用の `subEventId` 構造、Daily/Weekly を同時に充足した場合の処理ロジックが残っている |
| 例外 / エラー | なし |
| XLT / Message | なし |
| 備考 / History | `pageId=4109829517` はまだ進行中の検討文書 |

## 4. Descendant Index

| 分類 | タイトル | pageId | 役割 |
| --- | --- | --- | --- |
| Direct Spec | MINI Internal API Integration Guide | `3472517338` | internal API ガイド |
| Direct Spec | MINI Tab Phase 1_MINI PF's CBC & BE Requirements | `2982655401` | Phase1 基準文書 |
| Direct Spec | MINI Tab_(26/03) Featured MINI_2nd Depth Landing Page | `3530166269` | Featured MINI 2-depth LP |
| Direct Spec | MINI Tab_(26/03) Sally Campaign_MINI PF Support | `3633675032` | Sally v1 連動 |
| Direct Spec | MINI Tab_(26/04) Refine Redirection Logic for MINI App History | `3365002101` | history redirect |
| Direct Spec | MINI Tab_(26/XX) Sally Campaign Renewal_MINI PF Support | `4109829517` | Sally renewal |
| Supplemental Source | MINI Home - LIFF Features | `3903843089` | MINI Home / MINI Tab Feature Flag 運営 |
| Support | MINI PF_Release History (15.18.0~26.3.0) | `4221883664` | リリース履歴 |
| Support | Featured MINI_Contents & URLs | `3858340339` | Featured MINI URL インベントリ |
| Support | 26/04_PIA Details regarding MY MINI History Redirection Logic | `4105833219` | history redirect PIA の詳細 |
| Support | MINI PF's Release Analysis_for Feature Updates on MINI Tab | `4105837459` | 機能アップデートの成果 |
| Support | 26/03 MINI App Sally Campaign_Result Analysis | `4099874648` | Sally の結果分析 |
| Support | Featured MINI_CBD Management | `3852540640` | CBD 運営管理 |
| Support | Featured MINI_Enhancement | `3858357761` | Featured MINI の後続改善 |
| Support | Phase 2_Wallet Tab = MINI Tab - Schedule discussion | `3165263452` | Phase2 スケジュール議論 |

## 5. Completed Project Notes

| Source Project | File | 基準 |
| --- | --- | --- |
| Featured MINI - LIFF Transition Spec | [featured-mini-liff-transition-spec.md](featured-mini-liff-transition-spec.md) | done `RELEASE` 文書 backfill |
| Featured MINI V.1 | [featured-mini-v1.md](featured-mini-v1.md) | done `RELEASE` 文書 backfill |
| Featured MINI V.2 | [featured-mini-v2.md](featured-mini-v2.md) | done `RELEASE` 文書 backfill |
| History Expansion for LIFF 5 | [history-expansion-liff-5.md](history-expansion-liff-5.md) | done `RELEASE` 文書 backfill |
| History page on feature flag unification | [history-page-on-feature-flag-unification.md](history-page-on-feature-flag-unification.md) | done `RELEASE` 文書 backfill |
| History scope expansion - Phase 1 | [history-scope-expansion-phase-1.md](history-scope-expansion-phase-1.md) | done `RELEASE` 文書 backfill |
| MINI AOA update | [mini-aoa-update.md](mini-aoa-update.md) | done `RELEASE` 文書 backfill |
| Ranking Tab_Expanding MINI Apps | [ranking-tab-expanding-mini-apps.md](ranking-tab-expanding-mini-apps.md) | done `RELEASE` 文書 backfill |
| Ranking Tab Filter-out Logic | [ranking-tab-filter-out-logic.md](ranking-tab-filter-out-logic.md) | done `RELEASE` 文書 backfill |
| Sally Campaign MINI App ミッション対応 | [sally-campaign-mini-support.md](sally-campaign-mini-support.md) | done `RELEASE` 文書 backfill |
| TH Wallet MINI Module | [th-wallet-mini-module.md](th-wallet-mini-module.md) | done `RELEASE` 文書 backfill |
