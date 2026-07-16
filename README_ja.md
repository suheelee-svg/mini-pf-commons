# MINI PF Commons

MINI Platform PMチームが管理する、**確定済みの機能仕様・ポリシー・プロジェクト状況**の公開ナレッジリポジトリです。

開発者・QA・関連部署など誰でも、MINI PFのプロダクト意思決定の背景を素早く把握できるように設計しています。

> 韓国語のオリジナル文書は [ko/](./ko/) フォルダを参照してください。このリポジトリの一次言語は韓国語です。

---

## このリポジトリを作った理由

MINI PFはServer・iOS・Android・FE・QA・Dataなど複数のチームが同時に関わるプラットフォームです。  
企画の意思決定がConfluence・Slack・議事録に分散し、「どの仕様が最新か」「このポリシーがなぜこうなったか」を調べるコストが高い状況でした。

このリポジトリは以下の目的で運営しています。

- **確定済みの内容のみ** — 議論中の草稿はアップロードしません。ここにあれば決定済みの内容です。
- **背景を含める** — 仕様の数値だけでなく、「なぜこの決定をしたか」の意思決定背景も一緒に記載します。
- **Gitベースの履歴** — 変更理由がコミットメッセージとファイル履歴に残ります。
- **開発者フレンドリーなアクセス** — Confluenceへのログインなしに、GitLabから直接読んで検索できます。

---

## どんな資料があるか

### `ja/product/policy/` — 機能ポリシーアーカイブ (51ドキュメント)

リリース済み機能の確定仕様です。カテゴリ別にフォルダを分けています。

| フォルダ | 対象トピック | ドキュメント例 |
|---------|------------|--------------|
| `mini-app-browser/` | MINI Appブラウザの動作ポリシー | Multi-tab、Favorite、Navigation Bar、Minimize、Full-Flex View、Dark Mode |
| `mini-pf-api/` | MINI Tab全体のサーバーAPI仕様 | MINI Tab Phase1、Featured MINI、Sally、History Redirect、OA-LIFF dedup |
| `mini-universal-search/` | MINI検索仕様 | Universal Search Phase1、検索エントリー/結果UI、MINI Home Search |
| `channel_verification_screen/` | チャンネル同意画面ポリシー | 包括同意→増分同意への移行、閉じるボタンUI変更 |
| `LIFF Spec 가이드/` | LIFF開発ガイド | Feature Flagクエリ、UTMパラメータ、Jiraチケットガイド |

> キーワードで素早く探す場合は [`policy/KEYWORD-INDEX.md`](./ja/product/policy/KEYWORD-INDEX.md) を活用してください。

---

### `ja/product/projects/` — プロジェクト状況 (28件進行中)

現在開発・企画中のプロジェクトの最新状態と仕様です。PMチームの内部文書から自動的に同期されます。

```
projects/
├── ongoing/   進行中のプロジェクト (開発・企画・QA段階)
└── done/      完了済みプロジェクト (リリース後に移動)
```

各ファイルには以下が含まれます。
- 現在の状態 (`status: DESIGN / DEV / QA / RELEASE`)
- ターゲットバージョンおよびスケジュール
- 確定仕様と非対象範囲
- 意思決定履歴 (なぜその方向に決定したか)
- 関連するJira・Confluence・Slackリンク

進行中プロジェクト例: `metadata-enrichment.md`、`universal-search-phase-2.md`、`favorite-nudge.md`、`dar-api.md`

---

### `ja/product/dev-overview/` — 開発リポジトリ分析 (6ドキュメント)

Server(Kotlin)・iOS(Swift)・Android(Kotlin)・LIFF SDK(TypeScript)リポジトリの MINI PF 関連コードを PM 視点で分析したドキュメントです。週1回自動更新されます。

- APIカタログ (エンドポイント・パラメータ)
- 主要なビジネスロジックの流れ
- PMが知っておくべき制約事項・Feature Flag

> 企画のfeasibilityを素早く確認したい場合や、「この機能が現在のコードのどこにあるか」を調べる際に活用してください。

---

### `ja/product/data/` — データ・リリース記録 (13ドキュメント)

KPI基準の指標定義と主要リリースごとのデータ分析結果です。

---

## 役割別活用ガイド

### Server / クライアント開発者

| 目的 | どこで探すか |
|------|------------|
| この機能のサーバーAPI仕様は？ | `policy/mini-pf-api/` |
| MINI Appブラウザの動作ポリシーは？ | `policy/mini-app-browser/` |
| Feature Flagの一覧と設定値は？ | `policy/LIFF Spec 가이드/liff-feature flag 설정값 확인 쿼리.md` |
| 現在進行中のプロジェクト仕様は？ | `projects/ongoing/{プロジェクト名}.md` |
| 企画決定の背景が知りたい | 各ファイルの「意思決定履歴」セクション |
| MINI PFコードでこの機能はどこに？ | `dev-overview/{liff-server\|line-ios\|line-android}-overview.md` |

### QA

| 目的 | どこで探すか |
|------|------------|
| この機能のテスト基準は？ | `projects/ongoing/{プロジェクト名}.md` の「サポート範囲 / ロールアウト条件」セクション |
| 非対象のケースは？ | 各ファイルの「適用範囲 / 非対象」セクション |
| 確定ポリシーにおける例外ケースは？ | `policy/{カテゴリ}/` フォルダ内のファイル |

### 関連部署 (CBD・Data・MUXなど)

| 目的 | どこで探すか |
|------|------------|
| 現在MINI PFは何を開発中か | `projects/ongoing/` のファイル一覧 |
| このポリシーのPM決定根拠は？ | 各ファイルの「意思決定履歴」+「Communication Channels」セクション |
| データ分析の基準指標は？ | `data/kpi/` |

---

## 資料リクエストの方法

探しているドキュメントがない場合や、特定機能の仕様ドキュメント化をリクエストしたい場合は **GitLab Issue** で登録してください。

> [GitLab Issuesへ →](https://git.linecorp.com/kyungmin-chune/mini-pf-commons/-/issues)

Issueに書いてあると助かる内容:
- どの機能・ポリシーに関するドキュメントか
- なぜ必要か (参照したい目的)
- 関連するConfluenceページやJiraチケット (あれば)

担当者(@kyungmin-chune)が確認後、アップロードのスケジュールをご案内します。

---

## 資料を自分でアップロードする方法

このリポジトリへの貢献権限がある場合は、まず [CONTRIBUTING_ja.md](./CONTRIBUTING_ja.md) をお読みください。

**核心原則を要約すると:**

1. **確定済みの内容のみ**アップロードします。草稿・議論中の文書はConfluenceで作成し、承認完了後にアップロードします。
2. **単一言語**で作成します。韓日混在記載はしません。反対言語は自動翻訳されます。
3. **YAMLフロントマター**必須: `title`、`owner`、`last_updated`
4. **ファイル名**は `kebab-case.md`
5. **自チームのフォルダはmainへ直接push**可能。他チームのフォルダ修正・最上位ファイルの変更はPR+レビュー必要。

---

## 自動化の仕組み

このリポジトリは2つの自動化で運営されています。

### ko↔ja 自動翻訳
- `ko/`に韓国語ドキュメントをpushすると → 数分以内に`ja/`に日本語翻訳が自動生成されます
- 逆に`ja/`に日本語ドキュメントをpushすると → `ko/`に韓国語翻訳が自動生成されます
- 自動翻訳されたファイルの先頭に `<!-- auto-translated: YYYY-MM-DD -->` タグが付きます
- 誤訳を発見した場合は該当ファイルを直接修正してください (原文変更時に再翻訳されます)

### PMプロジェクトの自動同期
- PMチームの内部プロジェクトファイルが更新されると `projects/ongoing/` に自動反映されます
- リリース完了と判定されると `projects/done/` に自動移動されます

---

## 担当

| 役割 | 担当 |
|------|------|
| リポジトリ管理 · Product | @kyungmin-chune (MINI PF PMチーム) |
| Design | MUXチーム |
| Engineering | MINI PF 開発チーム |
| Data | Data PM |
