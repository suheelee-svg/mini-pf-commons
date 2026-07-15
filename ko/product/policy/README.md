---
title: "MINI PF policy"
owner: Jean.sjkim
last_updated: 2026-07-15
---

# MINI PF policy
이 폴더는 MINI 관련 사양을 `category` 기준으로 다시 찾기 쉽게 묶어 둔 로컬 knowledge index다.

- 정본은 각 담당자 `projects/` 폴더와 `팀공통/projects/done/`의 프로젝트 `.md`다.
- 이 폴더는 대시보드 소스가 아니라, 기능 사양을 빠르게 다시 찾기 위한 파생 아카이브다.
- Parent page 자체가 비어 있거나 index 역할만 하는 경우가 많아서, 실제 사양은 `direct child spec page`와 오늘 정리한 기능 단위 기준으로 재구성했다.
- 각 category 폴더 안에는 기능별 `.md`를 바로 두고, `README.md`는 허브 역할만 하도록 정리했다.
- 검색어 중심으로 찾을 때는 [KEYWORD-INDEX.md](KEYWORD-INDEX.md)를 먼저 보면 된다.

## 운영 원칙

- 원본 프로젝트 문서에 `category`가 있으면 policy 연결 키로 사용한다.
- `domain`은 MINI 문서 후보를 가늠하는 신호이고, 실제 연결 기준은 `category`다.
- 현재 MINI 관련 권장 `category` 값은 `mini-app-browser`, `mini-pf-api`, `mini-universal-search`, `channel_verification_screen`이다.
- `mini-pf-api`는 이름은 API지만, 실제로는 `MINI Tab`, `Internal API`, `Featured MINI`, `History`, `Sally` 계열을 함께 묶는 category다.
- 완료 문서는 먼저 `done/`에 남기고, 같은 `category`를 통해 policy와 연결한다.

## Category Map

| Parent 주제 | category / folder | Parent Source | 관리 파일 수 | 주요 사양 축 |
| --- | --- | --- | --- | --- |
| 2025 MINI App browser | `mini-app-browser` | `pageId=3652544018` | 13 | `Multi-tab`, `Action Sheet`, `Favorite`, `Navigation Bar`, `Minimize`, `Full-Flex/Floating`, `Consent subWindow close UI` |
| MINI Tab - Specification | `mini-pf-api` | `pageId=3172045214` | 19 | `MINI Tab Phase1`, `Internal API`, `Featured MINI`, `Sally`, `History Redirect`, `OA-LIFF dedup` |
| Universal search 2025 | `mini-universal-search` | `pageId=3670527038` | 5 | `Universal Search Phase1`, `PRD`, `Search Entry/Result`, `MINI Home Search` |
| Channel Verification Screen | `channel_verification_screen` | `pageId=192550064` / `pageId=4281703616` | 2 | `Channel consent simplification`, `Comprehensive agreement`, `Splash`, `Incremental agreement`, `Close button UI` |

## 읽는 순서

- category를 알고 있으면 해당 폴더 `README.md`부터 본다.
- 기능 단위로 바로 들어가고 싶으면 각 폴더의 `Feature Files` 섹션 또는 같은 폴더의 개별 `.md` 파일을 연다.
- `mini-app-browser`에는 Running MINI 관련 `minimize` 상세 문서 `05~07`과 legacy minimize 운영 이력을 정리한 `minimize-browser-reopen.md`가 있다.
- `mini-app-browser`의 release note에는 Game 카테고리 `Full-Flex/Floating View` pilot, 카테고리별 세션 baseline, consent subWindow close UI 변경도 포함한다.
- `mini-pf-api`는 이름과 달리 MINI Tab 전반 스펙 묶음이므로, tab/featured/history/sally 계열은 여기서 찾는다.
- `mini-pf-api`의 OA-LIFF history dedup 제거 기준은 `support-for-oa-liff-dedup-removal-in-mymini.md`에서 먼저 본다.
- `mini-pf-api`의 feature flag 기준이 궁금하면 `mini-home-liff-features.md`에서 `MINI_HISTORY_PAGE / MINI_FAVORITE / MINI_RANKING / DISABLE_MULTI_TAB`를 먼저 본다.
- `channel_verification_screen`은 권한 동의 화면, 채널 동의 간소화, 포괄 동의, 추가 동의, 닫기 버튼 UI 변경을 함께 찾는 category다.
- `channel_verification_screen`에서 기존 동의 구조는 `01-skip-channel-verification-screen.md`, `26.11.0` 닫기 UI 변경은 `02-close-button-ui-improvement.md`를 먼저 본다.
- done에서 backfill된 완료 프로젝트 note는 보통 source basename 기준 파일명으로 추가된다.
- 정책, 예외, XLT, 운영 조건이 궁금하면 각 파일의 `상세 사양 요약` 섹션을 본다.
- 회의, 분석, QA, 릴리즈 이력 같은 보조 페이지는 각 파일 하단 `Descendant Index`에 남겨 두었다.
- 키워드가 먼저 떠오르면 [KEYWORD-INDEX.md](KEYWORD-INDEX.md)에서 검색어로 파일을 찾는다.
---

## 日本語訳

> 多国籍チームで参照しやすいように追加した日本語訳です。仕様判断では、上部の原文と最新の担当チーム確認を優先してください。

#MINI PFポリシー

このフォルダは、MINI関連仕様を `category` 基準で再検索しやすく結びつけたローカル knowledge index だ。

- 正本は各担当者 `projects/` フォルダと `チーム共通/projects/done/` のプロジェクト `.md` だ。
- このフォルダはダッシュボードソースではなく、機能仕様を素早く再検索するための派生アーカイブだ。
- Parent page自体が空であるか、indexの役割だけをする場合が多く、実際の仕様は `direct child spec page`と今日まとめた機能単位基準で再構成した。
- 各categoryフォルダの中には機能別の`.md`を直接置き、`README.md`はハブの役割だけをするようにまとめた。
- 検索語の中心で探すときは、[KEYWORD-INDEX.md](KEYWORD-INDEX.md)を先に見ればよい。

## 運営原則

- 元のプロジェクト文書に `category`がある場合はポリシー接続キーとして使用します。
- `domain`はMINIドキュメント候補を評価する信号であり、実際の接続基準は `category`です。
- 現在、MINI関連の推奨「category」値は「mini-app-browser」、「mini-pf-api」、「mini-universal-search」、「channel_verification_screen」です。
- `mini-pf-api`は名前はAPIだが、実際には `MINI Tab`, `Internal API`, `Featured MINI`, `History`, `Sally`系列を一緒に結ぶcategoryだ。
- 完了文書は最初に `done/` に残し、同じ `category` を介してポリシーと接続する。

## Category Map

| Parentトピック| category / folder | Parent Source |管理ファイル数主な仕様軸|
| --- | --- | --- | --- | --- |
| 2025 MINIアプリブラウザ| `mini-app-browser` | 「pageId = 3652544018」| 13 | 「Multi-tab」、「Action Sheet」、「Favorite」、「Navigation Bar」、「Minimize」、「Full-Flex / Floating」、「Consent subWindow close UI」
| MINI Tab - 仕様| `mini-pf-api` | 「pageId = 3172045214」| 19 | 「MINI Tab Phase1」、「Internal API」、「Featured MINI」、「Sally」、「History Redirect」、「OA-LIFF dedup」
| Universal search 2025 | `mini-universal-search` | 「pageId = 3670527038」| 5 | 「Universal Search Phase1」、「PRD」、「Search Entry / Result」、「MINI Home Search」|
| Channel Verification Screen | `channel_verification_screen` | pageId = 192550064 / pageId = 4281703616 2 | Channel consent simplification、Comprehensive agreement、Splash、Incremental agreement、Close button UI

## 読み順- categoryを知っていれば該当フォルダ `README.md`から見る。
- 機能単位にすぐに入れたい場合は、各フォルダの `Feature Files`セクションまたは同じフォルダの個々の `.md`ファイルを開きます。
- `mini-app-browser`にはRunning MINI関連の `minimize`詳細文書 `05~07`とlegacy minimizeの運営履歴をまとめた `minimize-browser-reopen.md`がある。
- `mini-app-browser`のリリースノートには、Gameカテゴリ `Full-Flex/Floating View` pilot、カテゴリ別セッションベースライン、consent subWindow close UI変更も含まれる。
- `mini-pf-api`は名前とは異なり、MINI Tab全体の仕様の束であるため、tab/featured/history/sallyシリーズはここにあります。
- `mini-pf-api`のOA-LIFF history dedup削除基準は `support-for-oa-liff-dedup-removal-in-mymini.md` を先に見る。
- `mini-pf-api`の特徴フラグ基準が気になったら、 `mini-home-liff-features.md`で `MINI_HISTORY_PAGE / MINI_FAVORITE / MINI_RANKING / DISABLE_MULTI_TAB`を最初に見てください。
- `channel_verification_screen`は権限同意画面、チャンネル同意の簡素化、包括同意、追加同意、閉じるボタンUIの変更を一緒に探すcategoryである。
- `channel_verification_screen`で既存の同意構造は`01-skip-channel-verification-screen.md`、`26.11.0` 閉じるUI変更は`02-close-button-ui-improvement.md`を先に見る。
- done で backfill された完了プロジェクト note は通常 source basename 基準ファイル名として追加される。
- ポリシー、例外、XLT、運用条件が気になる場合は、各ファイルの「詳細仕様の概要」セクションを参照してください。
- 会議、分析、QA、リリース履歴などの補助ページは、各ファイルの下部に「Descendant Index」に残した。
- キーワードが先に浮かんだら[KEYWORD-INDEX.md](KEYWORD-INDEX.md)で検索語でファイルを探す。
