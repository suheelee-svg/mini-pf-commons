<!-- auto-translated: 2026-06-24 -->

# Home Tabデータ構造 — Recently Used vs MINI Tab MY MINI

> 最終確認: 2026-06-16  
> 参考Wiki: https://wiki.workers-hub.com/pages/viewpage.action?pageId=2262540508

---

## 主要な要約

Home TabのRecently UsedとMINI TabのMY MINIは**似ているように見えるがデータ構造は完全に異なります。**

| | Recently Used (Home Tab) | MY MINI (MINI Tab) |
|---|---|---|
| データ出所 | 端末Local DB | MINI PF BEサーバー |
| API | なし (Home Tab ClientがLocal DBを直接読み込み) | `GET /internal/mini/app-suggestions` |
| MINI PF介入 | ❌ なし | ✅ あり |
| 3rd party MINI表示 | ✅ (`liff.init()`実行履歴があれば) | ✅ |
| サーバーがユーザー履歴を知る | ❌ サーバーは知らない | ✅ サーバーに記録される |

---

## Recently Used構造

```
ユーザーがMINI Appを実行
    ↓
liff.init()実行
    ↓
端末Local DBにService ID + Timestamp保存
    ↓
Home Tab ClientがLocal DBを読み込みRecently Used表示
```

- **MINI PFサーバーは全く介入しない**
- 同じアカウントでも端末ごとに表示が異なることがある (Local DB基準)
- 有効期間: 最後の実行から**10日**
- 最大表示: **2個** (最近使用した順)
- 3rd party MINI Appも`liff.init()`実行履歴があれば表示される

### Services Section全体構造 (1st depth)

| 領域 | データ出所 | 対象 | 最大表示 |
|---|---|---|---|
| Recently Used | 端末Local DB | Family Service + MINI App (3rd party含む) | 2個 |
| Fixed Service List | CMS (HCS) | 1st partyのみ | 5個 |

### Services 2nd depth Mini Appセクション

| 領域 | データ出所 | 対象 | 最大表示 |
|---|---|---|---|
| Mini Appセクション | 端末Local DB | MINI App (3rd party含む) | 8個 (ESC設定値基準) |

---

## UTM作業観点適用

Recently Used / Services 2nd depthでMINI App起動時にUTMパラメータを追加する作業:
- **MINI PFサーバー作業なし** — データ自体がサーバー経由ではない
- **Home Tab ClientがLIFF URL生成時にパラメータを追加**する方式で実装
- 実装依頼対象: Home Tab Client Dev

| エントリーポイント | `liff.utm_content` |
|---|---|
| Recently Usedクリック | `recently-used` |
| Services 2nd depth > Mini Appセクションクリック | `services` |

---

## 関連文書

- [MINI PF UTM追加課題Wiki](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4310268051)
- [liff-utm-parameters.md](./liff-utm-parameters.md)
- Home Tab Services Section Wiki: https://wiki.workers-hub.com/pages/viewpage.action?pageId=2262540508
