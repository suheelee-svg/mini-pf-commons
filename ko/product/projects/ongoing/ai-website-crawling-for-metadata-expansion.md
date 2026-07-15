---
name: "AI Website Crawling for Metadata Expansion"
status: "CANDIDATE"
target: "TBD"
startDate: "2026-06-25"
endDate: ""
pic: "김소정"
domain: "PLATFORM"
expectedImpact: "메타데이터 완전성 보완 및 추천/광고 활용 가능한 category/tag 데이터 확보"
wikiUrl: ""
milestones:
  devStart: ""
  devEnd: ""
  qaStart: ""
  qaEnd: ""
owner: Jean.sjkim
last_updated: 2026-07-15
---

# AI Website Crawling for Metadata Expansion Spec & Status

- Local alias: `AI Website Crawling for Metadata Expansion`
- Year: `2026`
- PIC: `김소정`
- Document Category: `신규 안건 / 기획 초안 / 상태 추적`
- Target Reader: `기획 / 데이터 플랫폼 / CBD / DPP / DevCenter`
- Primary Source: `Slack thread C08G6L1FFUJ / 1782271785.042749`
- Related Project: [Metadata Enrichment](/Users/user/aiwork/md/2026/Metadata%20Enrichment/spec_status.md)
- Source Updated At: `2026-06-25 Slack thread 기준 AI crawling 요구사항 draft 반영`

## 작성 시점 1줄 요약

- 기존 Metadata Enrichment는 LINE이 보유한 기존 데이터를 활용해 누락된 Description / Category를 보완하는 프로젝트이고, 본 안건은 공개 MINI App URL을 기반으로 웹사이트 정보를 수집해 category / tag를 추가 확보하는 별도 검토 안건이다.
- 현재는 Metadata Enrichment 프로젝트를 우선 진행하는 전제이며, AI Website Crawling은 메타데이터 완전성과 활용 범위를 넓히기 위한 추가 수단으로 등록한다.

## 한눈에 보기

| 항목 | 내용 |
| --- | --- |
| 상태 | `CANDIDATE` |
| 타겟 버전 | `TBD` |
| 현재 단계 | 신규 안건 등록 / 요구사항 검토 전 |
| 관련 프로젝트 | `Metadata Enrichment` |
| 핵심 배경 | 기존 데이터 기반 메타데이터 생성만으로는 description이 없거나 정보가 부족한 CP를 완전히 커버하기 어려움 |
| 핵심 목적 | 공개된 MINI App URL과 외부 웹 정보를 활용해 category / tag 후보를 추가 생성 |
| 기대효과 | MINI Tab 추천, 광고 학습, 사업 활용에 쓸 수 있는 메타데이터 확장 |
| 주요 의존성 | CBD / DevCenter / DPP / MINI PF R&R 정리, crawler 요구사항, 저장 위치, 개인정보·거버넌스 검토 |

## Source Anchor

| 항목 | 내용 |
| --- | --- |
| Reference Source | `Slack thread C08G6L1FFUJ / 1782271785.042749` |
| Draft Topic | `AI Website Crawling 기반 MINI App metadata 확장 검토` |
| Related Project | `Metadata Enrichment` |
| Audience | `SPM / CBD / DPP / DevCenter / MINI PF` |
| Draft Goal | 신규 안건 등록을 위한 배경, 목적, 기대효과, 초기 검토 범위 정리 |
| Known Constraints | 현재 우선순위는 Metadata Enrichment migration이며, AI crawling은 별도 추가 검토 안건 |

## 1. 한 줄 문제 정의

- 기존 LINE 보유 데이터만으로는 description이 부족한 CP와 외부 웹 정보 기반 category / tag를 충분히 보완하기 어려워, 추천과 광고 활용에 필요한 메타데이터 완전성 확보에 한계가 있음.

## 2. 배경

| 항목 | 내용 |
| --- | --- |
| 서비스 상황 | Metadata Enrichment 프로젝트는 기존 서비스에서 누락된 메타데이터를 AI로 보완·생성하는 방식으로 진행 중 |
| 현재 접근 방식 | 웹사이트 crawling이 아니라 LINE이 보유한 기존 데이터와 정의된 prompt / rule을 활용하는 migration 방식 |
| 추가 제안 배경 | 기존 metadata 기반 category 추정은 일정 효과가 있으나, description이 없는 CP도 있어 완전한 coverage에는 한계 우려 |
| 조직 맥락 | CBD는 OA를 포함한 Connect One / 데이터 플랫폼 구상을 검토 중이며, MINI 내 활용뿐 아니라 OA 및 다른 solution 활용까지 고려 중 |
| 왜 지금 중요한지 | MINI PF, CBD, DevCenter, DPP가 별도로 움직이면 데이터 정책과 개발이 분리될 수 있어 R&R 정리 필요 |

## 3. 목적

| 목적 | 설명 |
| --- | --- |
| 메타데이터 완전성 보완 | 기존 데이터로 보완하기 어려운 CP에 대해 공개 웹 정보를 활용해 category / tag 후보를 추가 확보 |
| 추천 활용 데이터 확대 | MINI Tab 추천과 탐색 품질을 높일 수 있는 category / keyword 데이터를 더 넓게 확보 |
| 광고 / 사업 활용 가능성 확보 | 광고 학습이나 CBD 사업 활용에 연결하기 쉬운 형태로 metadata 저장 구조 검토 |
| R&R 정리 | 필수 수집 체계, crawling, 보관 위치, 사업 활용 주체를 나눠 실행 책임 명확화 |

## 4. 관찰 사실 / 근거 데이터

| 구분 | 관찰 사실 | 근거 데이터 / 출처 |
| --- | --- | --- |
| 기존 프로젝트 범위 | 현재 SPM의 Metadata Enrichment는 website crawling이 아니라 기존 LINE 보유 데이터 기반 metadata 생성·보완 방식 | SoJeong reply in Slack thread |
| coverage 우려 | description이 없는 CP가 일정 수 존재해 기존 metadata 기반 category 추정만으로는 완전한 coverage가 어려울 수 있음 | Okamoto follow-up in Slack thread |
| crawling 구상 | 공개된 MINI App URL 목록을 기반으로 crawler를 실행해 website source를 Raw data로 수집 | Takahashi draft in Slack thread |
| 추출 방식 | Raw data에 AI 또는 machine learning을 적용해 category와 tag 같은 keyword 정보 추출 | Takahashi draft in Slack thread |
| 저장 / 활용 방향 | category / tag를 MINI App에 부여하고 MINI Tab 추천 또는 광고 학습에 쓰기 쉬운 위치에 저장 | Takahashi draft in Slack thread |
| 한계 | 회원제 서비스는 진입점에서 이름 정도만 수집될 가능성이 있어, AI 검색 기반 보완 가능성 검토 필요 | Takahashi draft in Slack thread |

## 5. 유저 / 비즈니스 영향 범위

| 항목 | 내용 |
| --- | --- |
| 대상 사용자 / 지면 | MINI Tab 추천 / 탐색 지면을 사용하는 유저, 향후 광고 또는 사업 활용 대상 지면 |
| 트래픽 / 영향 규모 | `TBD` - Metadata Enrichment 대상 Active MINI App 및 description 누락 CP 규모 확인 필요 |
| KPI / 비즈니스 영향 | 추천 후보군 확대, category / tag 기반 추천 품질 개선, 광고 학습용 metadata 확보 가능성 |
| 운영 / 의존성 영향 | CBD / DevCenter / DPP / MINI PF 간 R&R 정리 필요, crawler 실행·저장·거버넌스 검토 필요 |

## 6. 제안 솔루션

| 구분 | 설명 | 우선순위 |
| --- | --- | --- |
| 공개 URL 기반 raw data 수집 | 공개된 MINI App URL 목록을 기준으로 crawler를 실행해 website source를 수집 | `P0` |
| category / tag 후보 생성 | 수집한 raw data에 AI 또는 machine learning을 적용해 category와 keyword tag 후보 생성 | `P0` |
| metadata 저장 구조 검토 | 생성된 category / tag를 MINI Tab 추천과 광고 학습에 활용하기 쉬운 위치에 저장 | `P0` |
| 정보 부족 site 보완 | 회원제 서비스 등 수집 정보가 적은 site는 AI 검색 기반 자동 보완 가능성 검토 | `P1` |
| R&R 정리 | 필수 metadata 수집, crawling, storage, business usage의 owner를 CBD / DevCenter / DPP / MINI PF 기준으로 정리 | `P0` |

## 7. R&R 초안

| 영역 | 현재 논의 기준 |
| --- | --- |
| 필수 metadata 수집 체계 / 수집 구조 | `CBD & DevCenter` 중심 검토 |
| 신규 서비스 초기 노출 자동화 | `CBD & DevCenter` 중심 검토, 현재 SPM Metadata Enrichment scope 밖 |
| AI Website Crawling | `MINI PF 또는 DPP` 후보, DPP governance 관점 검토 필요 |
| metadata 보관 위치 | 단기적으로 `MINI PF` 유지 가능성, 장기적으로 CBD BM 연계 가능성 review 필요 |
| metadata 연계 / 사업 활용 | `CBD` 중심 검토 |

## 8. KPI / 기대효과

| 구분 | 지표 | 정의 | 성공 방향 | 비고 |
| --- | --- | --- | --- | --- |
| Primary KPI | Crawling 기반 category / tag 생성률 | 공개 URL 기반으로 category / tag 후보를 생성할 수 있는 MINI App 비율 | 생성 가능률 증가 | 대상 URL 목록 확정 후 산출 |
| Primary KPI | metadata coverage 개선률 | 기존 migration 방식으로 보완되지 않은 앱 중 crawling으로 추가 보완 가능한 비율 | 누락 앱 감소 | description 없는 CP 규모 확인 필요 |
| Supporting KPI | 추천 활용 가능 metadata 수 | MINI Tab 추천 또는 광고 학습에 연결 가능한 category / tag 건수 | 활용 가능한 데이터 증가 | 저장 위치와 데이터 schema 확정 필요 |
| Guardrail | 오분류 / 부정확 tag 비율 | AI 추출 category / tag 중 수동 검수에서 수정이 필요한 비율 | 낮을수록 좋음 | 검수 sample 기준 필요 |
| Guardrail | governance / privacy issue 수 | crawling과 외부 검색 기반 정보 보완 과정에서 발생하는 정책·법무 확인 항목 수 | blocking issue 없음 | DPP / privacy 확인 필요 |

### 기대효과

- Description이 없거나 기존 데이터만으로 분류가 어려운 CP의 metadata 보완 가능성 확대
- MINI Tab 추천과 탐색에서 사용할 수 있는 category / tag 데이터 확보
- 광고 학습 또는 CBD 사업 활용에 연결할 수 있는 구조화 metadata 기반 마련
- CBD / DevCenter / DPP / MINI PF 간 데이터 수집과 활용 역할을 정리해 중복 개발과 정책 분산 방지
- 기존 Metadata Enrichment migration 이후의 Phase 2 metadata 확장 후보로 활용 가능

## 9. 범위

| In Scope | Out of Scope |
| --- | --- |
| 공개 MINI App URL 기반 crawling 가능성 검토 | 현재 Metadata Enrichment migration 방식 대체 |
| AI / ML 기반 category 및 tag 후보 추출 검토 | 즉시 production 반영 확정 |
| metadata 저장 위치와 활용처 초안 정리 | 광고 추천 모델 실제 학습 구현 |
| CBD / DevCenter / DPP / MINI PF R&R 정리 | 전체 Connect One 데이터 플랫폼 설계 확정 |
| 정보 부족 site에 대한 AI 검색 보완 가능성 검토 | 비공개 / 로그인 후 정보 강제 수집 |

## 10. Open Points

| 항목 | 현재 상태 | 확인 주체 / 다음 액션 |
| --- | --- | --- |
| AI crawling 요구사항 | Takahashi-san draft 수신, 상세 요구사항 미정 | Friday weekly 또는 후속 sync에서 상세화 |
| 대상 URL 목록 | 공개된 MINI App URL 기준으로 언급, 실제 source list 미정 | MINI PF / CBD / DevCenter 확인 필요 |
| 수집 가능 범위 | 회원제 서비스는 정보 수집 제한 가능성 있음 | DPP / privacy / technical feasibility 확인 필요 |
| 저장 위치 | MINI PF 유지 또는 향후 CBD BM 연계 가능성 있음 | CBD / Nakamura-san review 필요 |
| metadata schema | category / tag 후보는 언급됐지만 schema 미정 | MINI PF / CBD / data platform 협의 필요 |
| 우선순위 | 현재는 Metadata Enrichment migration 우선 | SPM 내부 프로젝트 우선순위와 함께 검토 |

## 11. Next Action

1. Friday weekly 또는 별도 sync에서 AI crawling 요구사항 상세 확인
2. 기존 Metadata Enrichment migration과의 관계 정리
3. CBD / DevCenter / DPP / MINI PF 기준 R&R 초안 작성
4. 공개 MINI App URL 목록과 crawling 가능 범위 확인
5. category / tag 저장 위치와 활용처 후보 정리
6. governance / privacy / GenAI review 필요 여부 확인

## Related References

- Slack thread: `https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1782271785042749`
- Metadata Enrichment: [spec_status.md](/Users/user/aiwork/md/2026/Metadata%20Enrichment/spec_status.md)
- Metadata Enrichment wiki: `https://wiki.workers-hub.com/display/CommunicationCompany/LINE+MINI+PF+-+Data+Platform+-+Metadata+Enrichment`
