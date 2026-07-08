---
name: MINI Tab History
status: ONGOING
domain: PLATFORM
target: "26.11.0"
startDate: "2026-06-15"
endDate: "2026-07-18"
milestones:
  devStart: "2026-06-15"
  devEnd: "2026-06-26"
  qaStart: "2026-06-29"
  qaEnd: "2026-07-14"
releaseSchedule:
  "26.11.0": "2026-07-18"
lastUpdated: "2026-06-16T10:00"
---
<!-- auto-translated: 2026-06-24 -->


# MINI Tab History

## 概要
MINI Tab内の閲覧履歴機能。ユーザーが最近利用したMINIアプリの一覧をタブ内で直接確認できるようにします。

## 主なポリシー
- 表示基準: 最近30日以内の実行履歴
- 表示件数: 最大10件
- ソート順: 最近実行順
- 削除: 個別削除可能、全体削除はLINE設定 > 利用履歴の初期化と連動

## 現在の状況
- Dev: 進行中 (branch cut 6/26予定)
- デザイン: 確定完了
- QA: 6/29開始予定

## 開発チームの参考事項
- 履歴データは既存のLINEアプリ利用履歴インフラを再利用
- MINI TabサーバーAPIの新規エンドポイント1つ必要: `GET /v1/history`
- 応答フィールド: `liffId`, `name`, `iconUrl`, `lastAccessedAt`
- エラー時は空の配列を返す (graceful degradation)

## エッジケース
- 非ログイン状態の処理方針及び履歴保存期間サーバー側のポリシー確認が必要