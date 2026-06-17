---
title: "Multi-tab Phase1.5 품질 개선"
owner: Jean.sjkim
last_updated: 2026-06-17
name: "2025 MINI App browser"
status: "release"
category: "mini-app-browser"
wikiurl: "https://wiki.workers-hub.com/pages/viewpage.action?pageId=2953142445"
---

# Multi-tab Phase1.5 품질 개선

## 0. Quick Reference

| 항목 | 내용 |
| --- | --- |
| Parent Folder | `mini-app-browser` |
| Primary Source | `pageId=2953142445` |
| Related Support | `2872793855`, `3213871055`, `3612310526`, `2862786463` |
| Keywords | `phase1.5`, `screenshot`, `discovery CTA`, `header count`, `quality`, `15.20.0`, `15.21.0` |
| 목적 | 출시 후 멀티탭 품질 개선 항목을 빠르게 찾기 |

## 1. Scenario Scope

| 항목 | 내용 |
| --- | --- |
| 시나리오 / 기능 | 멀티탭 출시 후 품질 개선과 보조 UX 추가 |
| 목적 | 느린 전환, 숫자 오표시, screenshot 유실, discovery 부족을 개선 |
| 관련 페이지 | Header count / screenshot storage / CTA |
| 관련 플랫폼 / Surface | iOS / Android |
| 우선순위 | `P1` |

## 2. Spec Index

| Path | Page / Surface | Spec No | 항목 | 비고 |
| --- | --- | --- | --- | --- |
| Interaction | Multi-tab transition | `185401-1` | 인터랙션 속도 개선 | `15.20.0` |
| Header Count | Header icon | `185401-2` | 숫자 표시 안정화 | Android 중심 |
| Screenshot | Multi-tab card | `003` | screenshot 영속 저장 | `15.21.0` |
| Discovery | Multi-tab page | `004` | `Discover more services` CTA | JP only |

## 3. Detailed Specs

### Spec 185401-1. 전환 인터랙션 개선

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Multi-tab transition |
| 유저 액션 / 트리거 | 탭 목록 진입 / 탭 간 이동 |
| 기본 동작 | 느리고 끊기는 전환을 개선해 리스트 전환과 진입 체감을 부드럽게 조정 |
| 정책 | 기존 구조를 바꾸기보다 품질 보정 중심으로 반영 |
| 예외 / 에러 | 없음 |
| XLT / Message | 없음 |
| 비고 / History | 배포 후 체감 품질 이슈 대응 성격 |

### Spec 185401-2. Header count 안정화

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Header multi-tab badge |
| 유저 액션 / 트리거 | 사용자가 header badge를 확인 |
| 기본 동작 | Android에서 badge가 잠시 `1`로 보였다가 재계산되는 문제를 줄임 |
| 정책 | 숫자 신뢰도를 높이는 것이 목적 |
| 예외 / 에러 | 없음 |
| XLT / Message | 없음 |
| 비고 / History | phase1 release 후 대표적인 체감 버그 |

### Spec 003. Screenshot 영속 저장

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Multi-tab card thumbnail |
| 유저 액션 / 트리거 | 최근 탭 카드가 렌더링됨 |
| 기본 동작 | screenshot을 cache가 아닌 device의 삭제되지 않는 영역에 저장해 유실 가능성을 낮춤 |
| 정책 | 탭을 삭제하면 screenshot도 함께 삭제하고, orphan file은 LIFF browser 실행 시 정리 |
| 예외 / 에러 | cache 외 다른 원인이면 개선 효과가 제한될 수 있음 |
| XLT / Message | 없음 |
| 비고 / History | 서버 저장이 아니라 device local persistence |

### Spec 004. Discover more services CTA

| 구분 | 내용 |
| --- | --- |
| 관련 페이지 / Surface | Multi-tab page / empty state |
| 유저 액션 / 트리거 | 사용자가 멀티탭 페이지에 진입 |
| 기본 동작 | 최근 탭 유무와 무관하게 `Discover more services` CTA를 제공해 추천 MINI 페이지로 이동시킴 |
| 정책 | JP only, `DISABLE_MULTI_TAB=true`일 때는 비노출 |
| 예외 / 에러 | 추천 진입 후 돌아와도 기존 멀티탭 상태는 유지 |
| XLT / Message | `line.miniapptabscreen.desc.discovermoreservices` |
| 비고 / History | onboarding을 별도 스펙으로 밀지 않고 discovery CTA를 실질 보완책으로 채택 |

## 4. Related Notes

- `pageId=2872793855`: after release data analysis
- `pageId=3213871055`: success metric
- `pageId=3612310526`: after release effect
- `pageId=2862786463`: dashboard improvement
---

## 日本語訳

> 多国籍チームで参照しやすいように追加した日本語訳です。仕様判断では、上部の原文と最新の担当チーム確認を優先してください。

# Multi-tab Phase1.5 品質改善

## 0. Quick Reference

|アイテム|コンテンツ|
| --- | --- |
| Parent Folder | `mini-app-browser` |
| Primary Source | 「pageId = 2953142445」|
| Related Support | 「2872793855」、「3213871055」、「3612310526」、「2862786463」
|キーワード「phase1.5」、「screenshot」、「discovery CTA」、「header count」、「quality」、「15.20.0」、「15.21.0」
|目的|リリース後にマルチタップ品質改善アイテムをすばやく見つける

## 1. Scenario Scope

|アイテム|コンテンツ|
| --- | --- |
|シナリオ/機能|マルチタップリリース後の品質改善と補助UXの追加
|目的|スロートランジション、数字の誤表示、スクリーンショットの喪失、ディスカバリー不足を改善
|関連ページ|ヘッドカウント/スクリーンショットストレージ/ CTA |
|関連プラットフォーム/ Surface | iOS / Android |
|優先順位「P1」|

## 2. Spec Index

| Path | Page / Surface | Spec No |アイテム|備考
| --- | --- | --- | --- | --- |
| Interaction | Multi-tab transition | 「185401-1」|対話速度の向上「15.20.0」|
| Header Count | Header icon | 「185401-2」|数値表示の安定化Android中心|
|スクリーンショットマルチタブカード| `003` | screenshot永続保存| 「15.21.0」|
| Discovery |マルチタブページ| `004` | `Discover more services` CTA | JPのみ|

## 3. Detailed Specs

### Spec 185401-1.移行インタラクションの改善

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | Multi-tab transition |
|ユーザーアクション/トリガータブリストエントリ/タブ間移動|
|基本動作ゆっくりと途切れるトランジションを改善してリストトランジションと進入体感をスムーズに調整
|ポリシー|既存の構造を変えるよりも品質補正中心に反映
|例外/エラー|なし
| XLT /メッセージ|なし
|備考/歴史配布後の体感品質問題対応性格

### Spec 185401-2. Header count 安定化

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface |ヘッドマルチタブバッジ|
|ユーザーアクション/トリガーユーザーがヘッダーバッジを確認
|基本動作Androidでbadgeがしばらく `1`に見えて再計算される問題を減らす
|ポリシー|数値信頼性を高めることが目的
|例外/エラー|なし
| XLT /メッセージ|なし
|備考/歴史phase1 release後の代表的な体感バグ

### Spec 003. Screenshot 永続保存|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface |マルチタブカードサムネイル|
|ユーザーアクション/トリガー最近タブカードがレンダリングされました。
|基本動作スクリーンショットをキャッシュ以外のデバイスの削除されていない領域に保存して失われる可能性を減らす
|ポリシー|タブを削除すると、screenshotも一緒に削除され、orphan fileはLIFFブラウザ実行時にクリーンアップします。
|例外/エラー| cache以外の原因で改善効果が制限される可能性があります。
| XLT /メッセージ|なし
|備考/歴史サーバーの保存ではなく、device local persistence |

### Spec 004. Discover more services CTA

|区分コンテンツ|
| --- | --- |
|関連ページ/ Surface | Multi-tab page / empty state |
|ユーザーアクション/トリガーユーザーがマルチタブページに入る
|基本動作最近のタブの有無とは無関係に `Discover more services` CTAを提供して推奨MINIページに移動する
|ポリシー| JP only、 `DISABLE_MULTI_TAB = true`のときは非露出
|例外/エラー|推薦進入後に戻っても既存のマルチタップ状態は維持
| XLT /メッセージ| `line.miniapptabscreen.desc.discovermoreservices` |
|備考/歴史onboardingを別途スペックに押しずにdiscovery CTAを実質補完策として採用

## 4. Related Notes

- `pageId=2872793855`: after release data analysis
- `pageId=3213871055`: success metric
- `pageId=3612310526`: after release effect
- `pageId=2862786463`: dashboard improvement
