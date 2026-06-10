# Engineering

개발팀이 관리하는 기술 문서 모음입니다.

PM이 기능 기획 시 시스템 제약이나 아키텍처를 파악하는 데 활용할 수 있습니다.

## 구조

```
engineering/
├── architecture/   # 시스템 구조도, 설계 문서
└── decisions/      # 기술 의사결정 기록 (ADR 형식)
```

## ADR 형식 (Architecture Decision Record)

기술 결정 기록 시 아래 형식을 권장합니다:

```markdown
---
title: 결정 제목
status: proposed | accepted | deprecated
date: YYYY-MM-DD
---

## 배경
왜 이 결정이 필요했는가

## 결정
무엇을 선택했는가

## 결과
이 결정으로 인해 생기는 영향 (장단점)
```

## 담당

개발팀
