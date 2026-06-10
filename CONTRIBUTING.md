# 기여 가이드

## 기본 원칙

- **자기 폴더는 자유롭게**: 각 팀은 담당 폴더(`product/`, `design/` 등) 내에서 main 직접 push 가능
- **Cross-cutting 변경은 PR**: 여러 팀에 영향을 주는 문서나 타 팀 폴더 수정 시 PR 생성 후 해당 담당자 리뷰 요청
- **확정된 내용만**: 초안·미확정 문서는 Confluence에서 작성하고, 승인 완료 후 이 레포에 올림

## 파일 작성 규칙

**파일명**: `kebab-case.md` (예: `mini-tab-prd-v2.md`)

**문서 상단 메타데이터** (필수):

```yaml
---
title: 문서 제목
owner: 담당자 이메일 또는 GitLab ID
status: draft | review | approved
last_updated: YYYY-MM-DD
---
```

- `approved` 문서만 팀 전체 공유 기준으로 사용
- `last_updated`는 내용 변경 시 반드시 갱신

## 폴더별 담당

| 폴더 | 담당 | 내용 |
|------|------|------|
| `product/` | PM팀 | PRD, 기능 정책, 릴리즈 노트 |
| `design/` | MUX팀 | 디자인 가이드라인, 컴포넌트 정책 |
| `engineering/` | 개발팀 | 시스템 아키텍처, 기술 결정 기록 |
| `qa/` | QA팀 | 테스트 정책, 체크리스트 |

## PR을 열어야 하는 경우

- 다른 팀 폴더 내용 수정 또는 삭제
- `status: approved` 문서의 내용 변경
- 최상위 README.md, CONTRIBUTING.md 변경
- 새 폴더(섹션) 추가

## 문서 요청

문서가 필요한데 담당팀이 아직 올리지 않은 경우, GitLab Issue로 요청해주세요.
