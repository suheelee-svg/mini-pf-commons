<!-- auto-translated: 2026-06-24 -->

# LINE Mini App / LIFF 開発ガイド

> 作成: 2026-05-07
> 対象: ウェブアプリをLINEミニアプリまたはLIFFアプリとして配信したいPM/開発者

---

## Mini App vs LIFF — どちらを選択？

| | Mini App チャンネル | LINE Login チャンネル (LIFF) |
|---|---|---|
| **審査** | 必須 (数週間かかる) | なし、即時配信可能 |
| **アクセス経路** | MINIタブ、検索、最近のアプリなど公式に表示 | URL/QRのみでアクセス |
| **ユーザー** | 不特定多数 | リンクを知っている人のみ |
| **適した場合** | チームメンバー以外の一般ユーザーに公開 | 内部ツール、迅速なプロトタイプ |

**おすすめ: LINE Login チャンネルベースの LIFF** — 審査なしで迅速に作成可能で、内部ツール用途で十分。

---

## 全体開発プロセス（LIFF基準）

```
1. LINE Developers ConsoleでProvider作成（または既存の選択）
        ↓
2. LINE Login チャンネル作成 → LIFFアプリ追加 → LIFF ID発行
        ↓
3. ローカルでウェブアプリ開発（Vite + React/Vanilla JSの既存スタックのまま）
        ↓
4. LIFF SDK追加
           npm install @line/liff
        ↓
5. liff.init()呼び出し → LINEログイン連携
        ↓
6. LandPressに配信（既存のwebapp-配信-ガイド.mdと同じ）
        ↓
7. Developers ConsoleでLIFF URLを配信されたURLに登録
        ↓
8. URL共有またはQRコードでLINEアプリ内でアクセス
```

---

## LIFF SDK 最小連携コード

```javascript
import liff from '@line/liff';

// アプリ開始時に初期化
await liff.init({ liffId: 'YOUR_LIFF_ID' });

// ログイン状態を確認
if (!liff.isLoggedIn()) {
  liff.login();
}

// ユーザープロフィール取得
const profile = await liff.getProfile();
console.log(profile.userId);    // MID
console.log(profile.displayName);
```

---

## 主な LIFF API

| API | 用途 |
|-----|------|
| `liff.getProfile()` | ユーザーのMID、名前、プロフィール画像 |
| `liff.sendMessages()` | チャットルームにメッセージ送信 |
| `liff.shareTargetPicker()` | 友達/グループに共有 |
| `liff.closeWindow()` | LIFF ウィンドウを閉じる |
| `liff.isInClient()` | LINEアプリ内での実行状態を確認 |

---

## テスト方法

- **ローカル開発中**: `liff.isInClient()` がfalse → 一般ブラウザで動作確認（プロフィール取得などLINE依存機能は制限）
- **実際のLINE環境テスト**: LIFF URLをLINEチャットで開くかQRコードでアクセス
- **一部API制限**: `scanCodeV2()`などはLIFFブラウザでのみ動作

---

## 社内配信フロー

既存のLandPress配信と同じ。追加作業はDevelopers ConsoleでLIFF URL登録のみ。

```
コード完成（liff.init含む）
    ↓
git push → LandPress自動ビルド/配信
    ↓
配信URL (*.website.line-apps-dev.com)確認
    ↓
LINE Developers Console > LIFFアプリ > Endpoint URLに配信URL入力
    ↓
LINEアプリでLIFF URLアクセステスト
```

> LandPress配信方法: `ガイド/webapp-配信-ガイド.md`参照

---

## 参考リンク

- LINE Developers — LIFF 概要: https://developers.line.biz/en/docs/liff/overview/
- LINE Developers — LIFF 始め方: https://developers.line.biz/en/docs/liff/getting-started/
- LINE Developers — Mini App 紹介: https://developers.line.biz/en/docs/line-mini-app/discover/introduction/
- LIFF SDK npm: https://www.npmjs.com/package/@line/liff
