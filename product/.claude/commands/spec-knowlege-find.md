# /spec-knowlege-find — product/policy에서 MINI 사양 찾기

`/Users/user/mini-pf-commons/product/policy/`를 직접 읽어 MINI 사양을 찾고, 실제로 참고한 file path를 함께 답한다.

> Command name은 기존 사용성을 위해 `/spec-knowlege-find`로 유지하지만, 조회 대상은 `product/policy`다.

## 고정 경로

- root: `/Users/user/mini-pf-commons/product/policy`
- root guide: `/Users/user/mini-pf-commons/product/policy/README.md`
- keyword index: `/Users/user/mini-pf-commons/product/policy/KEYWORD-INDEX.md`
- category folders:
  - `mini-app-browser`
  - `mini-pf-api`
  - `mini-universal-search`
  - `channel_verification_screen`

## 실행 의도

- 일반 지식 답변보다 `product/policy`의 실제 문서를 우선 근거로 사용한다.
- 사용자가 exact path, file name, category를 주면 그 입력을 우선 신뢰한다.
- exact target이 없으면 `KEYWORD-INDEX.md`에서 alias를 찾고 관련 문서를 1~3개만 읽는다.
- 답변에는 항상 `확인한 문서`를 남긴다.

## 조회 우선순위

### 1단계: exact path / exact file 입력 확인

아래 중 하나가 입력에 있으면 broad search 전에 바로 연다.

- 절대 경로
- `mini-app-browser/04-navigation-bar-abt.md` 같은 상대 경로
- 정확한 파일명
- 정확한 category 이름

exact file이 numbered core spec이면 그 문서를 우선 기준으로 삼는다.

### 2단계: root index 확인

exact target이 없거나 category만 주어진 경우 아래를 먼저 본다.

1. `/Users/user/mini-pf-commons/product/policy/README.md`
2. `/Users/user/mini-pf-commons/product/policy/KEYWORD-INDEX.md`
3. 해당 category `README.md`

여기서 category, feature 축, alias를 먼저 확정한다.

### 3단계: candidate file 선택

질문 유형에 따라 읽을 파일을 고른다.

- 기본 동작, 정책, 예외, XLT, user flow, surface 규칙:
  - numbered core spec 우선
- rollout, maintenance, version, feature flag, known issue, 실험 결과, 특정 완료 프로젝트 이력:
  - 관련 release note / generated backfill note 포함
- 여러 기능이 섞여 있으면:
  - 가장 관련 높은 1~3개 파일만 읽고 범위를 명시

추가 해석 규칙:

- `mini-tab` 관련 질문은 기본적으로 `mini-pf-api` category에서 찾는다.
- `featured`, `history`, `sally`, `ranking`, `wallet`도 기본적으로 `mini-pf-api`에서 찾는다.
- `browser`, `favorite`, `multi-tab`, `navigation`, `minimize`는 `mini-app-browser` 우선이다.
- `search`, `wallet search`, `MINI Home search`, `universal search`는 `mini-universal-search` 우선이다.
- `consent screen`, `channel verification`, `comprehensive agreement`, `incremental agreement`, `close button`, `Cancel`, `ESC`, `Feature Flag`는 `channel_verification_screen` 우선이다.

### 4단계: 답변 정리

답변은 아래 원칙을 따른다.

- 실제로 읽은 문서 기준으로만 답한다.
- core spec과 release note가 함께 있으면 `현재 기준 정책`과 `변경/운영 이력`을 구분해서 쓴다.
- 문서에 없는 내용은 추정하지 말고 `문서상 확인되지 않음`으로 남긴다.
- 후보가 여러 개면 어떤 이유로 그 파일을 골랐는지 짧게 적는다.

## 응답 형식

가능하면 아래 순서로 짧게 정리한다.

1. `결론`
2. `확인한 문서`
3. `보조 메모`

`확인한 문서`에는 실제 path를 그대로 적고, core spec인지 release note인지도 함께 구분한다.

예시:

```md
결론
- Navigation Bar ABT의 기본 실험 규칙은 ...
- rollout 이후 운영 규칙은 ... 로 바뀌었다.

확인한 문서
- core spec: `/Users/user/mini-pf-commons/product/policy/mini-app-browser/04-navigation-bar-abt.md`
- release note: `/Users/user/mini-pf-commons/product/policy/mini-app-browser/navigation-abt-implementation.md`

보조 메모
- ABT 기준과 rollout 기준이 달라서 둘을 분리해 읽어야 한다.
```

## 주의사항

- `product/policy` 바깥 문서는 사용자가 명시적으로 요청하지 않으면 기본 근거로 삼지 않는다.
- 긴 sweep보다 빠른 path 확정을 우선한다.
- numbered core spec을 release note보다 상위 기준으로 본다.
- release note는 변경 이력, rollout, version context를 보강하는 용도로 쓴다.
