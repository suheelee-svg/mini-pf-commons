---
title: AI Website Crawling for Metadata Expansion
owner: Jean.sjkim
last_updated: 2026-07-16
status: CANDIDATE
domain: PLATFORM
target: TBD
startDate: 2026-06-24
---

# AI Website Crawling for Metadata Expansion Spec & Status

- Local alias: `AI Website Crawling for Metadata Expansion`
- Year: `2026`
- PIC: `김소정`
- Document Category: `신규 안건 / 기획 초안 / 상태 추적`
- Target Reader: `기획 / 데이터 플랫폼 / CBD / DPP / DevCenter`
- Primary Source: [AI website crawling Slack thread](https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1782271785042749)
- Related Project: [Metadata Enrichment](/Users/user/aiwork/md/2026/Metadata%20Enrichment/spec_status.md)
- Source Updated At: `2026-07-15 Slack thread 최신 reply까지 재확인`

## 한눈에 보기

| 항목 | 내용 |
| --- | --- |
| 상태 | `CANDIDATE` |
| 타겟 버전 | `TBD` |
| 현재 단계 | AI crawling 요구사항 초안 수신 완료, Metadata Enrichment migration 우선 진행, 후속 검토 후보 |
| 관련 프로젝트 | `Metadata Enrichment` |
| 핵심 배경 | 기존 LINE 보유 데이터만으로는 description이 없거나 정보가 부족한 CP를 완전히 커버하기 어려울 수 있음 |
| 핵심 목적 | 공개 MINI App URL과 외부 웹 정보를 활용해 category / tag 후보를 추가 생성 |
| 기대효과 | MINI Tab 추천, 광고 학습, CBD 사업 활용에 쓸 수 있는 메타데이터 확장 |
| 주요 의존성 | CBD / DevCenter / DPP / MINI PF R&R, crawling 가능 범위, 저장 위치, governance 검토 |

## 현재 요약

- 현재 SPM의 `Metadata Enrichment`는 website crawling이 아니라 LINE이 이미 보유한 데이터를 사용해 description / category를 보완하는 프로젝트다.
- `AI Website Crawling`은 이 프로젝트를 대체하는 안이 아니라, 공개 MINI App URL을 활용해 category / tag를 추가 확보하는 후속 검토 후보로 관리한다.
- Slack thread의 최신 결론은 `요구사항 초안은 이해했고, 현재는 Metadata Enrichment migration을 우선 진행한 뒤 SPM 내부 우선순위와 함께 검토`다.

## 1. 문제 정의

기존 LINE 보유 데이터만으로는 description이 부족한 CP와 외부 웹 정보 기반 category / tag를 충분히 보완하기 어렵다. 이로 인해 추천과 광고 활용에 필요한 메타데이터 완전성 확보에 한계가 생길 수 있다.

## 2. 배경

| 항목 | 내용 |
| --- | --- |
| 현재 접근 방식 | Metadata Enrichment는 기존 서비스 데이터와 정의된 prompt / rule을 활용하는 migration 방식 |
| 추가 제안 배경 | description이 없거나 정보가 부족한 CP는 기존 metadata만으로 category 추정이 어려울 수 있음 |
| 조직 맥락 | CBD는 OA와 다른 solution까지 고려한 Connect One / 데이터 플랫폼 구상을 검토 중 |
| 왜 지금 정리하는가 | MINI PF, CBD, DevCenter, DPP가 별도로 개발하면 데이터 정책과 실행 책임이 분리될 수 있음 |

## 3. 목적

| 목적 | 설명 |
| --- | --- |
| 메타데이터 완전성 보완 | 기존 데이터로 보완하기 어려운 CP에 대해 공개 웹 정보를 활용해 category / tag 후보 추가 확보 |
| 추천 활용 데이터 확대 | MINI Tab 추천과 탐색 품질을 높일 수 있는 category / keyword 데이터 확보 |
| 광고 / 사업 활용 가능성 확인 | 광고 학습이나 CBD 사업 활용에 연결하기 쉬운 metadata 저장 구조 검토 |
| R&R 정리 | 필수 metadata 수집, crawling, 보관 위치, 사업 활용 주체를 나눠 실행 책임 명확화 |

## 4. 관찰 사실

| 구분 | 관찰 사실 | 출처 |
| --- | --- | --- |
| 기존 프로젝트 범위 | 현재 SPM 프로젝트는 website crawling이 아니라 기존 LINE 보유 데이터 기반 metadata 생성/보완 방식 | Slack thread 내 김소정 reply |
| coverage 우려 | description이 없는 CP가 있어 기존 metadata 기반 category 추정만으로는 coverage 한계 가능성 존재 | Slack thread 내 Okamoto proposal |
| crawling 구상 | 공개 MINI App URL 목록을 기반으로 crawler를 실행해 website source를 raw data로 수집 | Slack thread 내 Takahashi draft |
| 추출 방식 | raw data에 AI 또는 machine learning을 적용해 category와 tag 같은 keyword 정보 추출 | Slack thread 내 Takahashi draft |
| 저장 / 활용 방향 | category / tag를 MINI App에 부여하고 MINI Tab 추천 또는 광고 학습에 쓰기 쉬운 위치에 저장 | Slack thread 내 Takahashi draft |
| 한계 | 회원제 서비스는 진입점에서 이름 정도만 수집될 수 있어 AI 검색 기반 보완 가능성 검토 필요 | Slack thread 내 Takahashi draft |

## 5. 제안 솔루션

| 구분 | 설명 | 우선순위 |
| --- | --- | --- |
| 공개 URL 기반 raw data 수집 | 공개된 MINI App URL 목록을 기준으로 crawler를 실행해 website source 수집 | `P0` |
| category / tag 후보 생성 | 수집한 raw data에 AI 또는 machine learning을 적용해 category와 keyword tag 후보 생성 | `P0` |
| metadata 저장 구조 검토 | 생성된 category / tag를 MINI Tab 추천과 광고 학습에 쓰기 쉬운 위치에 저장 | `P0` |
| 정보 부족 site 보완 | 회원제 서비스 등 수집 정보가 적은 site는 AI 검색 기반 보완 가능성 검토 | `P1` |
| R&R 정리 | 필수 metadata 수집, crawling, storage, business usage의 owner를 CBD / DevCenter / DPP / MINI PF 기준으로 정리 | `P0` |

## 6. R&R 초안

| 영역 | 현재 논의 기준 |
| --- | --- |
| 필수 metadata 수집 체계 / 수집 구조 | `CBD & DevCenter` 중심 검토 |
| 신규 서비스 초기 노출 자동화 | `CBD & DevCenter` 중심 검토, 현재 SPM Metadata Enrichment scope 밖 |
| AI Website Crawling | `MINI PF 또는 DPP` 후보, DPP governance 관점 검토 필요 |
| metadata 보관 위치 | 단기적으로 `MINI PF` 유지 가능성, 장기적으로 CBD BM 연계 가능성 review 필요 |
| metadata 연계 / 사업 활용 | `CBD` 중심 검토 |

## 7. KPI / 기대효과

| 구분 | 지표 | 정의 | 성공 방향 |
| --- | --- | --- | --- |
| Primary | Crawling 기반 category / tag 생성률 | 공개 URL 기반으로 category / tag 후보를 생성할 수 있는 MINI App 비율 | 생성 가능률 증가 |
| Primary | metadata coverage 개선률 | 기존 migration 방식으로 보완되지 않은 앱 중 crawling으로 추가 보완 가능한 비율 | 누락 앱 감소 |
| Supporting | 추천 활용 가능 metadata 수 | MINI Tab 추천 또는 광고 학습에 연결 가능한 category / tag 건수 | 활용 가능한 데이터 증가 |
| Guardrail | 오분류 / 부정확 tag 비율 | AI 추출 category / tag 중 수동 검수에서 수정이 필요한 비율 | 낮을수록 좋음 |
| Guardrail | governance / privacy issue 수 | crawling과 외부 검색 기반 정보 보완 과정에서 발생하는 정책 확인 항목 수 | blocking issue 없음 |

## 8. 범위

| In Scope | Out of Scope |
| --- | --- |
| 공개 MINI App URL 기반 crawling 가능성 검토 | 현재 Metadata Enrichment migration 방식 대체 |
| AI / ML 기반 category 및 tag 후보 추출 검토 | 즉시 production 반영 확정 |
| metadata 저장 위치와 활용처 초안 정리 | 광고 추천 모델 실제 학습 구현 |
| CBD / DevCenter / DPP / MINI PF R&R 정리 | 전체 Connect One 데이터 플랫폼 설계 확정 |
| 정보 부족 site에 대한 AI 검색 보완 가능성 검토 | 비공개 / 로그인 후 정보 강제 수집 |

## 9. Open Points

| 항목 | 현재 상태 | 확인 주체 / 다음 액션 |
| --- | --- | --- |
| AI crawling 요구사항 | Takahashi-san draft 수신, 상세 요구사항 미정 | Friday weekly 또는 후속 sync에서 상세화 |
| 대상 URL 목록 | 공개된 MINI App URL 기준으로 언급, 실제 source list 미정 | MINI PF / CBD / DevCenter 확인 필요 |
| 수집 가능 범위 | 회원제 서비스는 정보 수집 제한 가능성 있음 | DPP / privacy / technical feasibility 확인 필요 |
| 저장 위치 | MINI PF 유지 또는 향후 CBD BM 연계 가능성 있음 | CBD / Nakamura-san review 필요 |
| metadata schema | category / tag 후보는 언급됐지만 schema 미정 | MINI PF / CBD / data platform 협의 필요 |
| 우선순위 | 현재는 Metadata Enrichment migration 우선 | SPM 내부 프로젝트 우선순위와 함께 검토 |

## 의사결정 히스토리

| 일자 | 내용 | 반영 위치 |
| --- | --- | --- |
| `2026-06-24` | Okamoto-san이 AI website crawling을 metadata 확장 수단으로 제안하고 R&R 정리 필요성 공유 | 배경 / R&R 초안 |
| `2026-06-24` | 김소정 reply에서 현재 Metadata Enrichment는 crawling이 아니라 기존 LINE 데이터 기반 migration임을 명확화 | 현재 요약 / 범위 |
| `2026-06-25` | Takahashi-san이 공개 URL crawling, AI category/tag 추출, 저장 구조 초안을 공유 | 제안 솔루션 / 관찰 사실 |
| `2026-06-25` | 김소정 reply에서 현재는 Metadata Enrichment migration 우선, crawling은 내부 우선순위 검토 후 보겠다고 정리 | 한눈에 보기 / 다음 액션 |
| `2026-07-15` | Slack thread 최신 reply까지 재확인하고 `CANDIDATE` 상태 유지 | Source Updated At / Communication Channels |

## 다음 액션

| 우선순위 | 액션 | 목적 |
| --- | --- | --- |
| `P0` | Metadata Enrichment migration 적용 논의 우선 진행 | 현재 우선순위 유지 |
| `P0` | AI crawling 요구사항을 한 장짜리 scope로 재정리 | 후보 안건의 범위와 비대상 명확화 |
| `P0` | CBD / DevCenter / DPP / MINI PF R&R 초안 작성 | 실행 책임 중복 방지 |
| `P1` | 공개 MINI App URL 목록과 수집 가능 범위 확인 | crawling feasibility 판단 |
| `P1` | category / tag 저장 위치와 활용처 후보 정리 | 추천/광고/사업 활용 연결 기준 마련 |
| `P1` | governance / privacy / GenAI review 필요 여부 확인 | 정책 리스크 사전 확인 |

## Source of Truth / Sync Basis

| 구분 | 링크 | 이 문서에 반영한 내용 |
| --- | --- | --- |
| Slack source | [AI website crawling Slack thread](https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1782271785042749) | 제안 배경, R&R 초안, crawling 요구사항, 최신 결론 |
| Related local project | [Metadata Enrichment spec_status.md](/Users/user/aiwork/md/2026/Metadata%20Enrichment/spec_status.md) | 현재 우선 진행 중인 metadata migration 기준 |
| Related wiki | [Metadata Enrichment wiki](https://wiki.workers-hub.com/display/CommunicationCompany/LINE+MINI+PF+-+Data+Platform+-+Metadata+Enrichment) | 기존 LINE 보유 데이터 기반 metadata 보완 프로젝트 |

## Related Documents

| 문서 | 핵심 내용 | 반영 위치 |
| --- | --- | --- |
| [Metadata Enrichment spec_status.md](/Users/user/aiwork/md/2026/Metadata%20Enrichment/spec_status.md) | AI crawling과 구분해야 하는 현재 진행 프로젝트 | 현재 요약 / 범위 |
| [Metadata Enrichment wiki](https://wiki.workers-hub.com/display/CommunicationCompany/LINE+MINI+PF+-+Data+Platform+-+Metadata+Enrichment) | migration 방식, prompt/rule, 기존 data 기반 보완 흐름 | 배경 / Open Points |
| [CBD Connect One related wiki](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4155676221) | CBD 데이터 플랫폼 구상과 사업 활용 맥락 | 배경 / R&R 초안 |

## Communication Channels

| 채널 / 링크 | 핵심 내용 | 결론 / 미정 | 반영 위치 |
| --- | --- | --- | --- |
| [AI website crawling Slack thread](https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1782271785042749) | AI crawling을 metadata 확장 수단으로 볼지, CBD / DevCenter / DPP / MINI PF R&R을 어떻게 나눌지 논의 | 요구사항 초안은 수신. 현재는 Metadata Enrichment migration 우선, crawling은 후속 검토 | 한눈에 보기 / R&R / 다음 액션 |

## 메모

- 이 문서는 `Metadata Enrichment`의 범위 변경 문서가 아니라 후속 후보 안건을 분리해 관리하기 위한 문서다.
- crawling은 기술적으로 가능하더라도 공개 URL, 회원제 서비스, 외부 검색 보완, 저장 위치에 따라 governance 확인이 필요하다.
- Slack 링크를 추가할 때는 링크만 남기지 않고 `무슨 논의였는지`, `결론 또는 미정`, `문서의 어느 섹션에 반영했는지`를 함께 적는다.
