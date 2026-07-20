<!-- auto-translated: 2026-07-20 -->
---
name: Android 17+ バックグラウンド音声再生対応
status: IN PROGRESS
priority: P1
track: A
target: ""
startDate: "2026-06-22"
endDate: ""
pic: 박보경
domain: PLATFORM
expectedImpact: "Android 17 端末でポッドキャスト・音声学習などバックグラウンド音声に依存する MINI アプリの再生停止を防止"
wikiUrl: "https://wiki.workers-hub.com/pages/viewpage.action?pageId=3946577078"
jira: ""
milestones:
  devStart: ""
  devEnd: ""
  qaStart: ""
  qaEnd: ""
owner: bokyung-park
last_updated: 2026-07-20
---

## 目的

Android 17 Background Audio Hardening ポリシーへの対応を通じ、Minimize 後も MINI App の音声が継続再生される既存 Spec（26.2.0 確立）を Android 17 端末でも維持する

## 背景

- Android 17 からアプリが background 状態（ホームボタンで minimize、他アプリへの切り替え）の場合、有効な Foreground Service なしには音声 API の使用がブロックされる
- MINI App は WebView（LIFF）ベースであり、ネイティブ Android API に直接アクセスできない
- 26.2.0 基準 iOS/Android 共通 Spec：Minimize 時に音声を継続再生
- Android 17 正式リリース予定（2026 年 6〜7 月）前の先行対応が必要
- TW Engineering チームが先に問題を提起し、MINI PF 主導で進行

## 影響範囲

- ポッドキャスト、音声学習などバックグラウンド音声に依存する MINI App
- Android 17 端末対象（iOS は対応済み）

## 解決方向

`FOREGROUND_SERVICE_MEDIA_PLAYBACK` 権限宣言 + MediaPlayback Foreground Service 実装 + JS Bridge API 提供

| 主体 | 役割 |
|---|---|
| **MINI PF（主導）** | JS Bridge API 設計・実装、MediaPlayback Foreground Service 実装 |
| **LINE コアチーム（協力）** | Android Manifest 権限宣言、ビルドへの組み込み |

## 進行状況

### 2026-06-22

- バックログ内容の把握および担当チームの確認中
- LINE Android Client Dev チーム側の依頼窓口確認が必要 → 担当者に問い合わせ予定
- LINE Android Client Dev 担当者と議論開始 → **26.14.0 で実装可能**を確認（[Slack](https://group-workers-hub.slack.com/archives/C060TV67WBB/p1782107266948259)）
- MINI PF AOS Dev（ogawa-san）に技術要件の整理を依頼 → 「対応が難しいかもしれないがとりあえず Android 17 の動作を確認してみる」との回答（[Slack](https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1782190319038449?thread_ts=1782189880.248369)）
- ogawa-san テスト結果：OS 設定画面を開いた場合（= 他のアプリに切り替え）、しばらくすると音が止まることを確認 → **問題の実在が確認され、対応が必要**（[Slack](https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1782194287135539?thread_ts=1782189880.248369)）
- Suwa-san（MINI PF Dev）が技術的検討意見を共有（[Slack](https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1782287621121129?thread_ts=1782189880.248369)）
  - Foreground Service で音声再生自体は可能
  - ただし、WebView で音声再生中かクライアントが検知する方法がなく、以下の 3 つのオプションを提示
    - **Option i** LIFF API を新設 → MINI App（CP）が直接呼び出す：最も正確だが CP 全体の開発修正が必要 → 現実的に困難
    - **Option ii** 音声再生 LIFF として登録されたものだけ background 時に通知表示：音声未再生中にも通知が表示される UX 問題あり
    - **Option iii** 全 MINI App に background 時に常に通知表示：UX 的に不適切
  - Chromium（WebView エンジン）側に公式サポート可否を問い合わせ予定 → サポートある場合 LINE 側の別途開発は不要
  - Chromium 非サポートの場合は drop も検討対象

### 2026-06-24

- lewis.tran に MINI PF Dev の技術検討完了および Chromium への問い合わせ中であることを共有（[Slack](https://group-workers-hub.slack.com/archives/C060TV67WBB/p1782294239850599?thread_ts=1782107266.948259&cid=C060TV67WBB)）
  - 実装範囲が膨大であることを共有
  - Chromium が公式サポートする場合 LINE クライアント側の追加実装が不要であることを説明
  - 結果確認後に内部調整を経て再連絡予定
- TW MINI チーム TC から現状の共有依頼を受信（[Slack](https://group-workers-hub.slack.com/archives/C0761H8T62J/p1782436542743289?thread_ts=1780982135.816389&cid=C0761H8T62J)）
  - TW ENGR の元スレッドで U08Q934LEEM が보경님と TC を連結
  - 보경님が TC に直接現状を共有（[Slack](https://group-workers-hub.slack.com/archives/C0761H8T62J/p1782453557013319?thread_ts=1780982135.816389&cid=C0761H8T62J)）
    - 問題の実在確認（ogawa-san テスト結果）
    - WebView での音声再生検知不可の問題およびオプション検討中であることを説明
    - Chromium 公式サポートありの場合 LINE クライアントの追加実装不要、なしの場合は UX 制約のある代替案を検討 + 実際の影響規模を把握後に優先順位の再検討が必要な可能性を言及
    - Chromium 結果待ち後に最終方向を共有予定

### 2026-07-14（JP 出張後の更新）

- AOS Client 担当者と出張中に口頭で議論
  - Chromium 側からの回答がない状態が続く → Google 側の修正なしでは LINE 側の対応自体が不可能な状況
  - 企画観点でも現在検討されたオプション（ii、iii）は UX 問題で採用困難を確認
- **現在の方向**：技術的・UX 的に当面の対応策がない状態
  - TW 担当者（TC）にデータ基準での緊急度および影響ユーザー規模の確認を依頼 → 結果に応じて優先順位を再検討（drop 含む）
- TC（TW MINI チーム）へのフォローアップメッセージ送付完了（[Slack](https://group-workers-hub.slack.com/archives/C0761H8T62J/p1783999217331349?thread_ts=1780982135.816389&cid=C0761H8T62J)）
  - Chromium 無応答 + 全オプションの UX 問題で現在進行不可の状況を伝達
  - 問題の緊急度と影響ユーザー数データを依頼
  - TC の回答待ち

### 2026-07-16

- TC（TW MINI チーム）から影響規模データを受信（[Slack](https://group-workers-hub.slack.com/archives/C0761H8T62J/p1784077208079389?thread_ts=1780982135.816389&cid=C0761H8T62J)）
  - TW ENGR 推算：**月間約 35K ユーザーへ影響、利用拡大時は最大 45K**
- IU データで比率を検証（2026-06 実績基準）
  - TW Android MINI App 月間ユーザー：**約 462K**
  - 全体 Android MINI App 月間ユーザー：**約 725K**
  - **TW Android MINI ユーザー対比：35K → 約 7.6% / 45K → 約 9.7%**
  - 全体 Android MINI ユーザー対比：約 0.5%
  - TW 基準で約 8〜10% と無視しがたい水準。Android 17 端末の普及が進むにつれ比率は上昇見込み

## 検討状況（2026-07-16）

| 項目 | 状態 | 担当 |
|---|---|---|
| Android 17 問題の実在確認 | ✅ 確認完了 | MINI PF AOS Dev（ogawa-san） |
| LINE Android Client Dev の実装可否 | ✅ 26.14.0 で可能を確認 | lewis.tran |
| MINI PF Dev の技術検討 | ✅ 3 つのオプションを導出（全て UX 問題あり） | Suwa-san |
| Chromium 公式サポート可否の問い合わせ | ❌ 回答なし → 技術的対応不可 | Suwa-san |
| AOS Client 担当者との口頭議論 | ✅ 出張中に完了 — Google 修正なしでは対応不可を確認 | 보경님 |
| TW TC 影響規模データ受信 | ✅ 月 35K〜45K（TW Android MINI ユーザー対比 約 8〜10%） | TC → 보경님 |
| 方向決定 | ⏸ 경민님と議論が必要 | 보경님 + 경민님 |

## 次のステップ

- 影響規模データ（TW 基準 約 8〜10%）をもとに 경민님と方向を議論
  - Chromium 無応答 ＋ 全オプションの UX 問題 → drop または長期モニタリングの要否を決定

## 参考リンク

- Research Wiki：https://wiki.workers-hub.com/pages/viewpage.action?pageId=3946577078
- Spec Wiki（音声再生ポリシー）：https://wiki.workers-hub.com/pages/viewpage.action?pageId=2951240411
- Android 17 公式ドキュメント：https://developer.android.com/about/versions/17/changes/bg-audio
- TW Engineering スタディ（dev 環境での実装完了）：https://wiki.workers-hub.com/x/h4Tj9g
- TW リクエストスレッド：https://group-workers-hub.slack.com/archives/C0761H8T62J/p1780982135816389

_最終確認：2026-07-16_
