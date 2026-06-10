# /spec-knowlege-sync — 완료된 MINI 프로젝트를 product/policy로 동기화

`팀공통/projects/done/`의 완료된 MINI 프로젝트 문서를 읽어, `/Users/user/mini-pf-commons/product/policy/`에 policy/spec `.md`를 생성하거나, 사용자가 명시적으로 refresh를 요청한 경우 기존 generated backfill note를 더 구체적인 spec 템플릿으로 갱신하고, 그 결과를 commit / push / Slack 공지까지 한 번에 처리한다.

> Command name은 기존 사용성을 위해 `/spec-knowlege-sync`로 유지하지만, 자산화 target은 `product/policy`다.

## 고정 경로

- source root: `/Users/user/mini-pm-docs/팀공통/projects/done`
- target root: `/Users/user/mini-pf-commons/product/policy`
- repo root: `/Users/user/mini-pf-commons/product`
- Slack channel: `C0AK2BBRAAD` (`team-lineplus_product_2_a`)

## 실행 의도

- `done` 문서는 그대로 유지한다.
- `product/policy`는 별도 policy/spec note를 생성해 누적한다.
- 첫 실행에서는 생성 파일 수가 많을 수 있고, 이후 실행에서는 새로 완료된 문서만 반영되므로 생성 수가 줄어드는 것이 정상이다.
- 기본 sync는 `새 파일 생성 only`다.
- 사용자가 `refresh`, `업데이트`, `기존 자산화 문서 다시 생성`처럼 명시적으로 요청하면, 기존 generated backfill note도 현재 템플릿으로 갱신할 수 있다.
- 생성/갱신할 파일이 없으면 no-op으로 종료하고, commit / push / Slack 공지는 하지 않는다.

## 0단계: 기준 문서 읽기

시작 전에 아래 문서를 먼저 읽는다.

1. `/Users/user/mini-pm-docs/팀공통/참고자료/가이드/프로젝트-관리-프로세스.md`
2. `/Users/user/mini-pf-commons/product/policy/README.md`
3. `/Users/user/mini-pf-commons/product/policy/KEYWORD-INDEX.md`
4. candidate가 있는 category의 `README.md`

이 문서들로 `category` 규칙, `policy` 구조, 루트 count를 먼저 확인한다.

## 1단계: source 후보 수집

`/Users/user/mini-pm-docs/팀공통/projects/done/*.md` 중 아래 조건을 모두 만족하는 파일만 candidate로 본다.

- YAML `status: RELEASE`
- YAML `category` 존재
- `category` 값이 아래 중 하나
  - `mini-app-browser`
  - `mini-pf-api`
  - `mini-universal-search`
  - `channel_verification_screen`

지원되지 않는 `category`이거나 `category`가 없는 RELEASE 문서는 건너뛰고, 결과 보고에 목록만 남긴다.

## 2단계: 생성/갱신 대상 판정

각 candidate마다 같은 category 폴더 안에서 아래 순서로 기존 커버 여부를 확인한다.

1. 정확한 target path 존재 여부
   - `/Users/user/mini-pf-commons/product/policy/<category>/<source-basename>.md`

기본 sync에서는 정확한 target path가 이미 있으면 새 파일을 만들지 않는다.

단, 사용자가 refresh를 명시적으로 요청한 경우에는 아래 조건을 모두 만족할 때만 기존 파일을 `갱신 대상`으로 본다.

1. exact target path가 존재한다.
2. 파일명이 `done` source basename과 정확히 같다.
3. 번호가 붙은 curated spec(`01-...`, `02-...`)가 아니다.
4. generated backfill note로 볼 수 있다.
   - 예: `Source Project File`에 같은 done basename이 들어 있음
   - 예: `Completed Project Notes`에서 연결된 release note 성격의 파일

번호가 붙은 curated spec과 수기 작성된 핵심 spec은 refresh 대상이 아니다.

같은 `wikiurl`, `wikiUrl`, `name`을 가진 기존 문서가 있더라도, source basename 기준 target file이 없으면 별도 완료 프로젝트 note로 생성한다.

겹치는 참고 링크가 있을 수 있으므로, 같은 wiki/name이 감지되면 skip하지 말고 결과 보고에 `potential overlap`으로만 남긴다.

## 3단계: 새 policy 파일 생성 또는 generated backfill note 갱신

- create mode: exact target path가 없는 candidate만 새 파일을 만든다.
- refresh mode: 위 2단계 조건을 만족한 existing generated backfill note를 현재 템플릿으로 덮어써 갱신한다.

### 3-1. 파일 경로 규칙

- 파일명은 source basename을 그대로 사용한다.
- target 경로:
  - `/Users/user/mini-pf-commons/product/policy/<category>/<source-basename>.md`

### 3-2. YAML 규칙

아래 front matter를 이 순서로 쓴다.

```yaml
---
name: "{source name}"
status: "release"
category: "{source category}"
wikiurl: "{source wikiUrl or source wikiurl or source releaseAnalysisUrl or ''}"
---
```

### 3-3. 본문 규칙

기존 `product/policy` 문서 스타일에 맞춰 `기능 사양 중심`으로 작성한다. release summary만 남기지 말고, 실제 동작 규칙과 운영 조건이 보이도록 정리한다.

기본 섹션 순서:

1. `# {짧은 feature 제목}`
2. `## 0. Quick Reference`
3. `## 1. Scenario Scope`
4. `## 2. Spec Index`
5. `## 3. Detailed Specs`
6. `## 4. Related Notes`
7. `## 日本語訳` 또는 `## 日本語要約`

작성 원칙:

- 프로젝트 추적용 노이즈보다 실제 사양 지식을 남긴다.
- source의 `사양`, `최종 Spec`, `핵심 범위`, `적용 범위`, `영향 범위`, `의존성`, `KPI / Expected Impact`, `현재 확인 포인트`, `릴리즈 효과 분석`, `Known Issue`를 우선 활용한다.
- 정책, 예외, 롤아웃 조건, XLT/message key, 관련 링크는 가능한 한 남긴다.
- source가 짧은 문서면 억지로 길게 만들지 않는다.
- source trace는 `Quick Reference`에 남긴다.
  - source basename
  - source category
  - source wiki / release-analysis link
- category 안의 기존 curated spec이나 category `README.md`를 같이 읽어, 해당 완료 문서가 어떤 핵심 spec 축에 붙는지 드러나게 한다.
- 같은 category의 핵심 spec과 직접 연결되면 `Related Core Spec` 또는 `Baseline Spec`을 남긴다.
- source body 전체를 무비판적으로 복사하지 말고, `Spec Index + Detailed Specs` 구조로 재배열한다.
- source에 `## 사양` 아래 `###`가 있으면 그 단위를 `Spec 001`, `Spec 002` 식으로 우선 사용한다.
- source가 짧은 release note라서 `개요 / 목적 / 결과` 정도만 있으면, 아래 단위로 spec item을 합성한다.
  - 문제와 해결 방향
  - 주요 정책/릴리즈 조건
  - 성과/기대 효과
  - 오픈 포인트/운영 메모
- 각 `Detailed Specs`에는 최소한 아래 축이 드러나게 쓴다.
  - 관련 페이지 / Surface
  - 유저 액션 / 트리거
  - 기본 동작
  - 정책
  - 예외 / 에러
  - XLT / Message
  - 비고 / History
- 다국적 팀이 볼 수 있도록 원문 Korean/English 내용은 유지하고, 하단에 Japanese `## 日本語訳` 또는 `## 日本語要約` 섹션을 추가한다.
- 필요한 경우 원문 표나 bullet을 `Source Highlights`로 일부 재사용해 구체성을 유지한다.
- 기본 sync에서는 기존 수기 작성된 target 파일을 덮어쓰지 않는다.
- refresh mode에서도 numbered curated spec은 덮어쓰지 않는다.

## 4단계: 루트 문서 보정

새 파일 생성이나 generated backfill note refresh가 있으면 아래를 함께 검토한다.

- `policy/README.md`의 `관리 파일 수` count 갱신
- `policy/KEYWORD-INDEX.md`의 검색 entry 갱신

`KEYWORD-INDEX.md` 규칙:

- 생성하거나 refresh한 generated backfill note는 stable alias가 보이면 인덱스에 함께 반영한다.
- core numbered spec과 release note를 구분해서 찾을 수 있도록 섹션을 나눈다.
- keyword는 해당 note의 `Quick Reference > Keywords`, file title, related core spec, release 특징 용어를 바탕으로 정리한다.
- 중복 keyword가 있어도 사용자 검색 맥락이 다르면 release note용 alias를 별도로 둘 수 있다.
- 인덱스 갱신을 생략하려면, 정말로 새로운 검색 가치가 전혀 없다는 근거가 있어야 한다.

## 5단계: git commit / push

새 파일 생성 또는 generated backfill note 갱신이 하나라도 생긴 경우에만 진행한다.

### 5-1. staging 범위

`git add`는 아래 파일만 포함한다.

- 새로 생성된 `policy` `.md`
- refresh한 generated backfill note
- 수정했다면 `policy/README.md`
- 의도적으로 수정했다면 `policy/KEYWORD-INDEX.md`

다른 변경사항은 절대 묶지 않는다.

### 5-2. commit message

```bash
[policy] sync done MINI projects (+N)
```

### 5-3. push 규칙

- 현재 브랜치 기준으로 push
- upstream이 없고 `origin`이 있으면 upstream 설정 후 push
- push 실패 시 Slack 공지는 하지 않는다

## 6단계: Slack 공지

push 성공 후에만 Slack 채널 `C0AK2BBRAAD`에 공지한다.

메시지 형식:

```text
[policy sync]

source: 팀공통/projects/done
target: /Users/user/mini-pf-commons/product/policy
created: {N} files
categories: mini-app-browser {a}, mini-pf-api {b}, mini-universal-search {c}, channel_verification_screen {d}
commit: {short_hash}

files:
- {category}/{filename1}
- {category}/{filename2}
```

규칙:

- plain text만 사용
- 생성 파일이 1개면 단수형으로 자연스럽게 작성
- Slack 공지 실패 시 repo는 이미 push됐다는 사실을 사용자에게 명시

## 7단계: 결과 보고

마지막에 아래를 요약한다.

- 생성 파일 수
- skip 파일 수와 사유
- 수정한 루트 문서 여부
- commit hash
- push 결과
- Slack 공지 결과

## 주의사항

- `done` source 파일은 수정하거나 삭제하지 않는다.
- numbered curated spec과 수기 작성된 핵심 spec은 덮어쓰지 않는다.
- generated backfill note refresh는 사용자가 명시적으로 요청한 경우에만 수행한다.
- uncategorized RELEASE 문서를 조용히 무시하지 말고 결과에 남긴다.
- unrelated change는 commit에 포함하지 않는다.
- source read scope는 `/Users/user/mini-pm-docs/팀공통/projects/done`, target write/git scope는 `/Users/user/mini-pf-commons/product`로 제한한다.
