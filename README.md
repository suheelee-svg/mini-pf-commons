# MINI PF Commons

MINI Platform PM팀이 관리하는 **확정된 기능 사양·정책·프로젝트 현황**의 공개 지식 창고입니다.

개발자, QA, 유관부서 누구든 MINI PF의 제품 결정 맥락을 빠르게 파악할 수 있도록 설계했습니다.

> 일본어 문서는 [ja/](./ja/) 폴더를 참조하세요. 한국어 원본을 기반으로 자동 번역·동기화됩니다.

---

## 이 레포를 만든 이유

MINI PF는 Server·iOS·Android·FE·QA·Data 등 여러 팀이 동시에 참여하는 플랫폼입니다.  
기획 결정이 Confluence, Slack, 회의록에 분산되어 "어느 사양이 최신인지", "이 정책이 왜 이렇게 됐는지"를 찾는 데 비용이 높았습니다.

이 레포는 다음 목적으로 운영합니다.

- **확정된 사양만** — 논의 중인 초안은 올리지 않습니다. 여기 있으면 결정된 내용입니다.
- **맥락 포함** — 스펙 숫자만이 아니라 "왜 이 결정을 했는지"의 의사결정 배경을 함께 담습니다.
- **Git 기반 이력** — 변경 이유가 커밋 메시지와 파일 히스토리에 남습니다.
- **개발자 친화적 접근** — Confluence 로그인 없이 GitLab에서 바로 읽고 검색할 수 있습니다.

---

## 어떤 자료가 있나

### `ko/product/policy/` — 기능 정책 아카이브 (51개 문서)

출시 완료된 기능의 확정 사양입니다. 카테고리별로 폴더를 구분합니다.

| 폴더 | 다루는 주제 | 예시 문서 |
|------|-----------|----------|
| `mini-app-browser/` | MINI App 브라우저 동작 정책 | Multi-tab, Favorite, Navigation Bar, Minimize, Full-Flex View, Dark Mode |
| `mini-pf-api/` | MINI Tab 전반 서버 API 사양 | MINI Tab Phase1, Featured MINI, Sally, History Redirect, OA-LIFF dedup |
| `mini-universal-search/` | MINI 검색 사양 | Universal Search Phase1, 검색 진입/결과 UI, MINI Home Search |
| `channel_verification_screen/` | 채널 동의 화면 정책 | 포괄 동의 → 증분 동의 전환, 닫기 버튼 UI 변경 |
| `LIFF Spec 가이드/` | LIFF 개발 가이드 | Feature Flag 확인 쿼리, UTM 파라미터, Jira 티켓 가이드 |

> 키워드로 빠르게 찾으려면 [`policy/KEYWORD-INDEX.md`](./ko/product/policy/KEYWORD-INDEX.md)를 활용하세요.

---

### `ko/product/projects/` — 프로젝트 현황 (28개 진행 중)

현재 개발·기획 중인 프로젝트의 최신 상태와 사양입니다. PM팀 내부 문서에서 자동으로 동기화됩니다.

```
projects/
├── ongoing/   진행 중인 프로젝트 (개발·기획·QA 단계)
└── done/      완료된 프로젝트 (릴리즈 후 이동)
```

각 파일에는 다음이 포함됩니다.
- 현재 상태 (`status: DESIGN / DEV / QA / RELEASE`)
- 타겟 버전 및 일정
- 확정 사양 및 비대상 범위
- 의사결정 히스토리 (왜 이 방향으로 결정했는지)
- 관련 Jira·Confluence·Slack 링크

진행 중인 프로젝트 예시: `metadata-enrichment.md`, `universal-search-phase-2.md`, `favorite-nudge.md`, `dar-api.md`

---

### `ko/product/dev-overview/` — 개발 레포 분석 (6개 문서)

Server(Kotlin)·iOS(Swift)·Android(Kotlin)·LIFF SDK(TypeScript) 레포의 MINI PF 관련 코드를 PM 관점에서 분석한 문서입니다. 주 1회 자동 갱신됩니다.

- API 카탈로그 (엔드포인트·파라미터)
- 주요 비즈니스 로직 흐름
- PM이 알아야 할 제약사항·Feature Flag

> 기획 feasibility를 빠르게 확인하거나, "이 기능이 현재 코드에서 어디에 있는지" 찾을 때 활용하세요.

---

### `ko/product/data/` — 데이터·릴리즈 기록 (13개 문서)

KPI 기준 지표 정의와 주요 릴리즈별 데이터 분석 결과입니다.

---

## 역할별 활용 가이드

### 서버 / 클라이언트 개발자

| 목적 | 어디서 찾나 |
|------|-----------|
| 이 기능의 서버 API 사양은? | `policy/mini-pf-api/` |
| MINI App 브라우저 동작 정책은? | `policy/mini-app-browser/` |
| Feature Flag 목록과 설정값은? | `policy/LIFF Spec 가이드/liff-feature flag 설정값 확인 쿼리.md` |
| 현재 진행 중인 프로젝트 사양은? | `projects/ongoing/{프로젝트명}.md` |
| 기획 결정의 배경이 궁금하다 | 각 파일의 `의사결정 히스토리` 섹션 |
| MINI PF 코드에서 이 기능이 어디에? | `dev-overview/{liff-server\|line-ios\|line-android}-overview.md` |

### QA

| 목적 | 어디서 찾나 |
|------|-----------|
| 이 기능의 테스트 기준은? | `projects/ongoing/{프로젝트명}.md`의 `지원 범위 / 롤아웃 조건` 섹션 |
| 비대상 케이스는? | 각 파일의 `적용 범위 / 비대상` 섹션 |
| 확정된 정책에서 예외 케이스는? | `policy/{카테고리}/` 폴더 내 파일 |

### 유관부서 (CBD·Data·MUX 등)

| 목적 | 어디서 찾나 |
|------|-----------|
| 현재 MINI PF가 무엇을 개발 중인가 | `projects/ongoing/` 목록 |
| 이 정책의 PM 결정 근거는? | 각 파일의 `의사결정 히스토리` + `Communication Channels` 섹션 |
| 데이터 분석 기준 지표는? | `data/kpi/` |

---

## 자료 요청 방법

찾는 문서가 없거나, 특정 기능의 사양 문서화를 요청하고 싶다면 **GitLab Issue**로 등록해주세요.

> [GitLab Issues 바로가기 →](https://git.linecorp.com/kyungmin-chune/mini-pf-commons/-/issues)

Issue 작성 시 포함하면 좋은 내용:
- 어떤 기능/정책에 관한 문서인지
- 왜 필요한지 (참조하려는 목적)
- 관련 Confluence 페이지나 Jira 티켓 (있다면)

담당자(@kyungmin-chune)가 확인 후 업로드 일정을 안내드립니다.

---

## 자료 직접 올리는 방법

이 레포에 기여할 권한이 있는 경우 [CONTRIBUTING.md](./CONTRIBUTING.md)를 먼저 읽어주세요.

**핵심 원칙만 요약하면:**

1. **확정된 내용만** 올립니다. 초안·논의 중인 문서는 Confluence에서 작성하고, 승인 완료 후 올립니다.
2. **단일 언어**로 작성합니다. 한/일 병기는 하지 않습니다. 반대 언어는 자동 번역됩니다.
3. **YAML 프론트매터** 필수: `title`, `owner`, `last_updated`
4. **파일명**은 `kebab-case.md`
5. **자기 팀 폴더는 main 직접 push** 가능. 타 팀 폴더 수정·최상위 파일 변경은 PR+리뷰 필요.

---

## 자동화 체계

이 레포는 두 가지 자동화로 운영됩니다.

### ko↔ja 자동 번역
- `ko/`에 한국어 문서를 push하면 → 수 분 내 `ja/`에 일본어 번역 자동 생성
- 반대로 `ja/`에 일본어 문서를 push해도 → `ko/`에 한국어 번역 자동 생성
- 자동 번역된 파일 상단에 `<!-- auto-translated: YYYY-MM-DD -->` 태그가 붙습니다
- 오역 발견 시 해당 파일을 직접 수정해도 됩니다 (원본 변경 시 재번역됩니다)

### PM 프로젝트 자동 동기화
- PM팀 내부 프로젝트 파일이 업데이트되면 `projects/ongoing/`에 자동 반영됩니다
- 릴리즈 완료 판정 시 `projects/done/`으로 자동 이동됩니다

---

## 담당

| 역할 | 담당 |
|------|------|
| 레포 관리 · Product | @kyungmin-chune (MINI PF PM팀) |
| Design | MUX팀 |
| Engineering | MINI PF 개발팀 |
| Data | Data PM |
