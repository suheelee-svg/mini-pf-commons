# 기여 가이드

---

## 기본 원칙

- **자기 폴더는 자유롭게**: 각 팀은 담당 폴더 내에서 main 직접 push 가능
- **Cross-cutting 변경은 PR**: 여러 팀에 영향을 주는 문서나 타 팀 폴더 수정 시 PR 생성 후 해당 담당자 리뷰 요청
- **확정된 내용만**: 초안·미확정 문서는 Confluence에서 작성하고, 승인 완료 후 이 레포에 올림

---

## 레포 구조

```
mini-pf-commons/
├── ko/              한국어 문서
│   ├── product/
│   ├── design/
│   ├── engineering/
│   └── data/
└── ja/              일본어 문서 (MINI PF Repo Manager 자동 번역)
    ├── product/
    ├── design/
    ├── engineering/
    └── data/
```

---

## 언어 정책

**단일 언어로 작성하세요. 한/일 병기(한국어+일본어를 한 파일에 함께 쓰는 방식)는 하지 않습니다.**

- 한국어 문서 → `ko/` 폴더에 작성하고 push
- 일본어 문서 → `ja/` 폴더에 작성하고 push
- MINI PF Repo Manager가 push를 감지하여 반대 언어로 자동 번역·생성 (push 후 수 분 내)
- 번역 결과는 Slack 노티로 확인, 오역 시 해당 파일 직접 수정 가능

**번역 자동화 참고**:
- 자동 번역된 파일 상단에는 `<!-- auto-translated: YYYY-MM-DD -->` 태그가 삽입됨
- 고유명사(ACA, DAR, GAIA, ERB, LIFF, MINI 등)는 번역하지 않음
- 자동 번역 파일을 직접 수정해도 됨 (다음 원문 변경 시 재번역됨)

---

## 파일 작성 규칙

**파일명**: `kebab-case.md` (예: `mini-tab-prd-v2.md`)

**문서 상단 메타데이터** (필수):

```yaml
---
title: 문서 제목
owner: 담당자 GitLab ID
last_updated: YYYY-MM-DD
---
```

- 이 레포에 올리는 문서는 승인 완료된 것만
- `last_updated`는 내용 변경 시 반드시 갱신

---

## 폴더별 담당

| 폴더 (`ko/` 기준) | 담당 | 업데이트 방식 |
|-----------------|------|------------|
| `product/` | PM팀 | MINI PF Repo Manager 자동 생성 (mini-pm-docs 기반) |
| `design/` | MUX팀 | MUX 판단하여 직접 작성 |
| `engineering/` | 개발팀 | MINI PF Repo Manager 주 1회 자동 추적 |
| `data/` | Data PM | 자율 참여 |
| `qa/` | QA팀 | 자율 참여 |

---

## PR이 필요한 경우

- 다른 팀 폴더 내용 수정 또는 삭제
- `status: approved` 문서의 내용 변경
- 최상위 README.md, CONTRIBUTING.md 변경
- 새 폴더(섹션) 추가

---

## 문서 요청

문서가 필요한데 담당팀이 아직 올리지 않은 경우, GitLab Issue로 요청해주세요.
