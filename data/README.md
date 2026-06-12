# data

MINI PF와 Data팀이 함께 MINI 서비스의 공식 분석 데이터를 축적하는 폴더입니다.
Data팀이 분석한 릴리즈 효과, 테이블 정보, 참고 쿼리 등을 한 곳에서 관리하고,
이를 기반으로 [MINI PF Dashboard](https://mini-pf-dashboard.website.line-apps-dev.com/#release-impact)를 함께 만들어나갑니다.

> **주의:** Raw Data는 PIA/DD 이슈가 있으므로, **분석 결과 및 통계성 데이터만** 업로드합니다.

## 폴더 구조

```
data/
├── release-impact.json   ← 릴리즈별 효과 분석 수치
├── kpi/                  ← 데이터 분석을 위한 테이블 정보
└── queries/              ← 데이터 분석 활용 정보 및 참고 쿼리
```

## 담당자별 역할

| 담당 | 내용 |
|------|------|
| Data팀 | `release-impact.json` — 릴리즈 효과 분석 결과 업로드 |
| Data팀 | `kpi/` — 데이터 분석을 위한 테이블 정보 |
| Data팀 | `queries/` — 데이터 분석 활용 정보 및 참고 쿼리 |
| 프로젝트 담당 PM | Slack 알림 확인 후 dashboard 업데이트 요청 |

## 운영 Flow

```
Data팀 분석 완료 (→ wiki 업데이트, optional)
       ↓
Data팀이 담당 폴더에 직접 push (main)
       ↓
GitHub Actions → Slack 자동 알림 (변경 내용 포함)
       ↓
프로젝트 담당 PM 확인
       ↓
프로젝트 담당 PM이 Claude에게 요청 → pm2-dashboard 업데이트
```

> 각자 담당 폴더는 본인이 직접 push합니다. PM merge 대기 없이 독립적으로 운영합니다.

## release-impact.json 데이터 구조

| 필드 | 설명 |
|------|------|
| `version` | 배포 버전 (예: v26.4.0) |
| `title` | 기능명 |
| `releaseDate` | 배포일 |
| `ctrDelta` | CTR 변화량 (예: +1.2%p) |
| `miniAuDelta` | MINI AU 변화량 |
| `dauDelta` | DAU 변화량 |
| `sessionDelta` | Session 변화량 |
| `impact` | 판정 결과 (Major Impact / Limited Impact / Needs Further Analysis / TBU / N/A) |
| `effectAnalysisUrl` | 효과 분석 Wiki 링크 |
| `etc` | 분석 기준 영역 및 비고 |
