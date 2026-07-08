# 貢献ガイド

---

## 基本原則

- **自分のフォルダは自由に**: 各チームは担当フォルダ内であれば main に直接 push 可能
- **Cross-cutting な変更は PR で**: 複数チームに影響するドキュメントや他チームのフォルダを修正する場合は、PR を作成して該当担当者にレビューを依頼
- **確定した内容のみ**: 草案・未確定のドキュメントは Confluence で作成し、承認完了後にこのリポジトリに上げる

---

## リポジトリ構成

```
mini-pf-commons/
├── ko/              韓国語ドキュメント
│   ├── product/
│   ├── design/
│   ├── engineering/
│   └── data/
└── ja/              日本語ドキュメント（MINI PF Repo Manager による自動翻訳）
    ├── product/
    ├── design/
    ├── engineering/
    └── data/
```

---

## 言語ポリシー

**単一言語で作成してください。韓日併記（韓国語＋日本語を 1 つのファイルに併記する方式）は行いません。**

- 韓国語ドキュメント → `ko/` フォルダに作成して push
- 日本語ドキュメント → `ja/` フォルダに作成して push
- MINI PF Repo Manager が push を検知し、もう一方の言語へ自動翻訳・生成（push 後数分以内）
- 翻訳結果は Slack 通知で確認でき、誤訳があれば該当ファイルを直接修正可能

**翻訳自動化に関する補足**:
- 自動翻訳されたファイルの先頭には `<!-- auto-translated: YYYY-MM-DD -->` タグが挿入される
- 固有名詞（ACA、DAR、GAIA、ERB、LIFF、MINI など）は翻訳しない
- 自動翻訳ファイルを直接修正しても問題ない（次に原文が変更された際に再翻訳される）

---

## ファイル作成ルール

**ファイル名**: `kebab-case.md`（例: `mini-tab-prd-v2.md`）

**ドキュメント先頭のメタデータ**（必須）:

```yaml
---
title: ドキュメントタイトル
owner: 担当者の GitLab ID
last_updated: YYYY-MM-DD
---
```

- このリポジトリに上げるドキュメントは承認完了済みのもののみ
- `last_updated` は内容変更時に必ず更新する

---

## フォルダ別の担当

| フォルダ（`ko/` 基準） | 担当 | 更新方式 |
|-----------------|------|------------|
| `product/` | PM チーム | MINI PF Repo Manager が自動生成（mini-pm-docs ベース） |
| `design/` | MUX チーム | MUX の判断で直接作成 |
| `engineering/` | 開発チーム | MINI PF Repo Manager が週 1 回自動トラッキング |
| `data/` | Data PM | 自主参加 |
| `qa/` | QA チーム | 自主参加 |

---

## PR が必要な場合

- 他チームのフォルダ内容の修正または削除
- `status: approved` ドキュメントの内容変更
- 最上位の README.md、CONTRIBUTING.md の変更
- 新しいフォルダ（セクション）の追加

---

## ドキュメントのリクエスト

ドキュメントが必要なのに担当チームがまだ上げていない場合は、GitLab Issue でリクエストしてください。
