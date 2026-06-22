# 기여 가이드 / コントリビューションガイド

---

## 기본 원칙 / 基本原則

- **자기 폴더는 자유롭게 / 自分のフォルダは自由に**: 각 팀은 담당 폴더 내에서 main 직접 push 가능 / 各チームは担当フォルダ内でmainへの直接pushが可能
- **Cross-cutting 변경은 PR / クロスチームの変更はPR**: 여러 팀에 영향을 주는 문서나 타 팀 폴더 수정 시 PR 생성 후 해당 담당자 리뷰 요청 / 複数チームに影響するドキュメントや他チームのフォルダ変更はPRを作成し、担当者にレビューを依頼
- **확정된 내용만 / 確定した内容のみ**: 초안·미확정 문서는 Confluence에서 작성하고, 승인 완료 후 이 레포에 올림 / 草稿・未確定のドキュメントはConfluenceで作成し、承認後にこのリポジトリへ

---

## 레포 구조 / リポジトリ構造

```
mini-pf-commons/
├── ko/                  ← 원문 (한국어)
│   ├── product/
│   ├── design/
│   ├── engineering/
│   └── data/
└── ja/                  ← PF Commons Updater가 자동 생성 / PF Commons Updaterが自動生成
    ├── product/
    ├── design/
    ├── engineering/
    └── data/
```

---

## 언어 정책 / 言語ポリシー

본 레포는 **한국어 원문(`ko/`)에만 작성**하면 됩니다. PF Commons Updater가 push를 감지하여 자동으로 일본어 번역(`ja/`)을 생성·갱신합니다.  
このリポジトリは**韓国語原文（`ko/`）への記載のみ**で構いません。PF Commons Updaterがpushを検知し、自動的に日本語翻訳（`ja/`）を生成・更新します。

**작성 방법**:
- `ko/` 아래 해당 폴더에 한국어로 작성하고 push
- 번역은 Updater가 자동 처리 (push 후 수 분 내 `ja/` 파일 생성)
- 번역 결과 확인 및 수정 요청은 슬랙 노티 또는 PR로

**번역 자동화 참고**:
- 자동 번역된 파일 상단에는 `<!-- auto-translated: YYYY-MM-DD -->` 태그가 삽입됨
- 고유명사(ACA, DAR, GAIA, ERB, LIFF 등)는 번역하지 않음
- 번역 오류 발견 시 `ja/` 파일을 직접 수정해도 됨 (다음 원문 변경 시 재번역됨)

---

## 파일 작성 규칙 / ファイル作成規則

**파일명 / ファイル名**: `kebab-case.md` (예 / 例: `mini-tab-prd-v2.md`)

**문서 상단 메타데이터 / ドキュメントヘッダーメタデータ** (필수 / 必須):

```yaml
---
title: 문서 제목 / ドキュメントタイトル
owner: 담당자 GitLab ID / 担当者のGitLab ID
last_updated: YYYY-MM-DD
---
```

- 이 레포에 올리는 문서는 승인 완료된 것만 / このリポジトリに上げるドキュメントは承認済みのもののみ
- `last_updated`는 내용 변경 시 반드시 갱신 / `last_updated`は内容変更時に必ず更新

---

## 폴더별 담당 / フォルダ別担当

| 폴더 (`ko/` 기준) | 담당 | 업데이트 방식 |
|-----------------|------|------------|
| `product/` | PM팀 | PF Commons Updater 자동 생성 (mini-pm-docs 기반) |
| `design/` | MUX팀 | MUX 판단하여 직접 작성. 필요 시 Updater 확장 |
| `engineering/` | 개발팀 | PF Commons Updater 주 1회 자동 추적 (Phase 2) |
| `data/` | Data PM | 자율 참여 |
| `qa/` | QA팀 | 자율 참여 |

---

## PR이 필요한 경우 / PRが必要な場合

- 다른 팀 폴더 내용 수정 또는 삭제 / 他チームのフォルダ内容の変更または削除
- `status: approved` 문서의 내용 변경 / `status: approved`ドキュメントの内容変更
- 최상위 README.md, CONTRIBUTING.md 변경 / トップレベルのREADME.md、CONTRIBUTING.mdの変更
- 새 폴더(섹션) 추가 / 新しいフォルダ（セクション）の追加

---

## 문서 요청 / ドキュメントリクエスト

문서가 필요한데 담당팀이 아직 올리지 않은 경우, GitLab Issue로 요청해주세요.  
必要なドキュメントが担当チームからまだ公開されていない場合は、GitLab Issueでリクエストしてください。
