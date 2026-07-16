# MINI PF Commons

MINI Platform PM팀이 관리하는 **확정된 기능 사양·정책·프로젝트 현황**의 공개 지식 창고입니다.  
개발자, QA, 유관부서 누구든 MINI PF의 제품 결정 맥락을 빠르게 파악할 수 있도록 설계했습니다.

MINI Platform PMチームが管理する、**確定済みの機能仕様・ポリシー・プロジェクト状況**の公開ナレッジリポジトリです。  
開発者・QA・関連部署など誰でも、MINI PFのプロダクト意思決定の背景を素早く把握できるように設計しています。

---

## 이 레포를 만든 이유 / このリポジトリを作った理由

MINI PFは Server・iOS・Android・FE・QA・Data など複数のチームが関わるプラットフォームです。  
기획 결정이 Confluence, Slack, 회의록에 분산되어 "어느 사양이 최신인지", "이 정책이 왜 이렇게 됐는지"를 찾는 비용이 높았습니다。

このリポジトリは以下の目的で運営しています / 이 레포는 다음 목적으로 운영합니다.

- **확정된 내용만 / 確定済みの内容のみ** — 논의 중인 초안은 올리지 않습니다。ここにあれば決定済みの内容です。
- **맥락 포함 / 背景を含める** — 스펙 숫자만이 아니라 "왜 이 결정을 했는지"의 배경을 함께 담습니다。
- **Git 기반 이력 / Gitベースの履歴** — 변경 이유가 커밋 메시지와 파일 히스토리에 남습니다。
- **개발자 친화적 접근 / 開発者フレンドリーなアクセス** — Confluence 로그인 없이 GitLab에서 바로 읽고 검색할 수 있습니다。

---

## 어떤 자료가 있나 / どんな資料があるか

### `product/policy/` — 기능 정책 아카이브 / 機能ポリシーアーカイブ (51개 문서)

출시 완료된 기능의 확정 사양입니다. 카테고리별로 폴더를 구분합니다.  
リリース済み機能の確定仕様です。カテゴリ別にフォルダを分けています。

| 폴더 / フォルダ | 주제 / トピック | 예시 / 例 |
|----------------|--------------|----------|
| `mini-app-browser/` | MINI App 브라우저 동작 정책 / ブラウザ動作ポリシー | Multi-tab, Favorite, Navigation Bar, Minimize, Full-Flex View, Dark Mode |
| `mini-pf-api/` | MINI Tab 서버 API 사양 / サーバーAPI仕様 | Featured MINI, Sally, History Redirect, OA-LIFF dedup |
| `mini-universal-search/` | MINI 검색 사양 / MINI検索仕様 | Universal Search Phase1, 검색 진입/결과 UI |
| `channel_verification_screen/` | 채널 동의 화면 정책 / チャンネル同意画面ポリシー | 포괄 동의→증분 동의 전환, 닫기 버튼 UI |
| `LIFF Spec 가이드/` | LIFF 개발 가이드 / LIFF開発ガイド | Feature Flag 확인 쿼리, UTM 파라미터 |

> 키워드로 빠르게 찾으려면 [`policy/KEYWORD-INDEX.md`](./ko/product/policy/KEYWORD-INDEX.md) 를 활용하세요.  
> キーワードで素早く探す場合は [`policy/KEYWORD-INDEX.md`](./ja/product/policy/KEYWORD-INDEX.md) を活用してください。

---

### `product/projects/` — 프로젝트 현황 / プロジェクト状況 (28개 진행 중)

현재 개발·기획 중인 프로젝트의 최신 상태와 사양입니다. PM팀 내부 문서에서 자동으로 동기화됩니다.  
現在開発・企画中のプロジェクトの最新状態と仕様です。PMチームの内部文書から自動同期されます。

```
projects/
├── ongoing/   진행 중 / 進行中 (DESIGN · DEV · QA 단계)
└── done/      완료 / 完了 (릴리즈 후 자동 이동 / リリース後に自動移動)
```

각 파일에 포함된 내용 / 各ファイルの内容:
- 현재 상태(`status`) 및 타겟 버전·일정 / 現在の状態とターゲットバージョン・スケジュール
- 확정 사양 및 비대상 범위 / 確定仕様と非対象範囲
- 의사결정 히스토리 (왜 이 방향으로 결정했는지) / 意思決定履歴
- 관련 Jira·Confluence·Slack 링크 / 関連Jira・Confluence・Slackリンク

진행 중 예시: `metadata-enrichment.md`, `universal-search-phase-2.md`, `favorite-nudge.md`, `dar-api.md`

---

### `product/dev-overview/` — 개발 레포 분석 / 開発リポジトリ分析 (6개 문서, 주 1회 자동 갱신)

Server(Kotlin)·iOS(Swift)·Android(Kotlin)·LIFF SDK(TypeScript) 레포의 MINI PF 관련 코드를 PM 관점에서 분석한 문서입니다.  
각 레포의 API 카탈로그, 주요 비즈니스 로직 흐름, PM이 알아야 할 Feature Flag·제약사항을 담고 있습니다.

> 기획 feasibility 확인이나 "이 기능이 코드에서 어디에 있는지" 찾을 때 활용하세요.  
> APIカタログ、ビジネスロジック、Feature Flag・制約事項を PM 視点でまとめています。

---

### `product/data/` — 데이터·릴리즈 기록 / データ・リリース記録 (13개 문서)

KPI 기준 지표 정의와 주요 릴리즈별 데이터 분석 결과입니다.  
KPI基準の指標定義と主要リリースごとのデータ分析結果です。

---

## 역할별 활용 가이드 / 役割別活用ガイド

### 서버 / 클라이언트 개발자 / Server・クライアント開発者

| 목적 / 目的 | 찾는 곳 / 場所 |
|------------|--------------|
| 이 기능의 서버 API 사양 / サーバーAPI仕様 | `policy/mini-pf-api/` |
| MINI App 브라우저 동작 정책 / ブラウザ動作ポリシー | `policy/mini-app-browser/` |
| Feature Flag 목록·설정값 / Feature Flag一覧 | `policy/LIFF Spec 가이드/liff-feature flag 설정값 확인 쿼리.md` |
| 진행 중인 프로젝트 사양 / 進行中プロジェクト仕様 | `projects/ongoing/{프로젝트명}.md` |
| 기획 결정의 배경 / 意思決定の背景 | 각 파일의 `의사결정 히스토리` 섹션 |
| 코드에서 이 기능의 위치 / コードの場所 | `dev-overview/{liff-server\|line-ios\|line-android}-overview.md` |

### QA

| 목적 / 目的 | 찾는 곳 / 場所 |
|------------|--------------|
| 테스트 기준·지원 범위 / テスト基準・サポート範囲 | 각 `projects/ongoing/` 파일의 `지원 범위 / 롤아웃 조건` 섹션 |
| 비대상 케이스 / 非対象ケース | 각 파일의 `적용 범위 / 비대상` 섹션 |
| 확정 정책의 예외 케이스 / 例外ケース | `policy/{카테고리}/` 폴더 내 파일 |

### 유관부서 (CBD·Data·MUX 등) / 関連部署 (CBD・Data・MUXなど)

| 목적 / 目的 | 찾는 곳 / 場所 |
|------------|--------------|
| 현재 MINI PF 개발 중인 것 / 現在の開発状況 | `projects/ongoing/` 목록 |
| PM 의사결정 근거 / PM意思決定根拠 | 각 파일의 `의사결정 히스토리` + `Communication Channels` |
| 데이터 기준 지표 / データ基準指標 | `data/kpi/` |

---

## 자료 요청 방법 / 資料リクエストの方法

찾는 문서가 없거나 특정 기능의 사양 문서화를 요청하고 싶다면 **GitLab Issue**로 등록해주세요.  
探しているドキュメントがない場合や、仕様ドキュメント化をリクエストしたい場合は **GitLab Issue** で登録してください。

> **[GitLab Issues →](https://git.linecorp.com/kyungmin-chune/mini-pf-commons/-/issues)**

Issue에 포함하면 좋은 내용 / Issueに書いてあると助かる内容:
- 어떤 기능/정책에 관한 문서인지 / どの機能・ポリシーに関するドキュメントか
- 왜 필요한지 (참조 목적) / なぜ必要か（参照したい目的）
- 관련 Confluence 페이지나 Jira 티켓 (있다면) / 関連するConfluenceページやJiraチケット（あれば）

담당자(@kyungmin-chune)가 확인 후 업로드 일정을 안내드립니다。  
担当者(@kyungmin-chune)が確認後、アップロードのスケジュールをご案内します。

---

## 자료 직접 올리는 방법 / 資料を自分でアップロードする方法

기여 권한이 있는 경우 [CONTRIBUTING.md](./CONTRIBUTING.md) / [CONTRIBUTING_ja.md](./CONTRIBUTING_ja.md) 를 먼저 읽어주세요.

**핵심 원칙 / 核心原則:**

1. **확정된 내용만 / 確定済みの内容のみ** — 초안은 Confluence에서 작성하고 승인 완료 후 올립니다
2. **단일 언어로 작성 / 単一言語で作成** — 한/일 병기 금지. 반대 언어는 자동 번역됩니다
3. **YAML 프론트매터 필수 / YAMLフロントマター必須** — `title`, `owner`, `last_updated`
4. **파일명은 kebab-case.md**
5. **자기 팀 폴더는 main 직접 push** 가능. 타 팀 폴더 수정·최상위 파일 변경은 PR+리뷰 필요

---

## 자동화 체계 / 自動化の仕組み

### ko↔ja 자동 번역 / ko↔ja 自動翻訳

`ko/`에 한국어 문서를 push하면 수 분 내 `ja/`에 일본어 번역이 자동 생성됩니다. 반대도 마찬가지입니다.  
`ko/`に韓国語ドキュメントをpushすると、数分以内に`ja/`に日本語翻訳が自動生成されます。逆も同様です。

- 자동 번역 파일 상단에 `<!-- auto-translated: YYYY-MM-DD -->` 태그가 붙습니다
- 오역 발견 시 직접 수정해도 됩니다 (원본 변경 시 재번역됩니다)

### PM 프로젝트 자동 동기화 / PMプロジェクトの自動同期

PM팀 내부 프로젝트 파일 업데이트 → `projects/ongoing/` 자동 반영  
릴리즈 완료 판정 → `projects/done/` 자동 이동

---

## 담당 / 担当

| 역할 / 役割 | 담당 / 担当 |
|------------|------------|
| 레포 관리 · Product / リポジトリ管理 | @kyungmin-chune (MINI PF PM팀) |
| Design | MUX팀 / MUXチーム |
| Engineering | MINI PF 개발팀 / MINI PF 開発チーム |
| Data | Data PM |
