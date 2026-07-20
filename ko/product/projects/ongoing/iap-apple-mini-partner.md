---
title: IAP Apple Mini Partner
owner: yongmin-kim
last_updated: 2026-07-20
status: DEV
domain: IAP
target: "26.14.0"
startDate: "2026-06-01"
endDate: "2026-08-28"
---

> 실무 PM: 김용민 (MINI PF)
> 슬랙 채널: pj-line-iap-platform (C07S5RLGXLL)

Apple Mini App Partner Program 자격조건 대응 및 인앱 구매 수수료 절감 (30% → 15%).

## 목적 및 임팩트

- IAP 수수료 30% → **15%** (개발자 수익 85%)
- 기존 IAP 매출(26.01 기준 70M JPY) 대비 15% 추가 확보
- 신규 IAP 도입 서비스 증가 예정 (18개 앱)

## 현황 (2026-07-20 기준)

- **스코프**: ACA만 (Refund 제외, MINI 비즈니스 측 합의 완료)
- **타겟**: 26.14.0 확정 (ACA+DAR 통합 릴리즈)
- **IAP ACA PIA 완료** (2026-07-20): 셀프 PIA 승인 완료. 제3자 제공 신청 불필요
- **Apple Q&A 종결**: Q7(Option B Dynamic DisplayName), Q8(현행 유지), Q9(CP사 단위 provider), Q10(IAP ToS 7.6조) 확정
- **Reserve API 명세 확정** (2026-07-03): `aca.partnerId` / `aca.partnerName` / `aca.displayProductName` 신규 추가. Callback pgId ACA=`40A0B`, Sandbox ACA=`40A0C`

## 릴리즈 일정 프레임

| 환경 | QA 기간 | 서버 배포 데드라인 |
|------|--------|-----------------|
| BETA | 8/6~8/13 | ~8/5 |
| RC | 8/14~8/24 | ~8/13 |
| REAL | 8/25~8/28 | 8/25 이전 |
| Release | Apple 제출 8/31 | — |

## 미결 이슈

- BETA 서버 배포 일정 파트 간 인터록 협의 필요
- Apple QA MINI 준비 방침 — Kudo-san↔Hayaishi-san 재확인 대기
- RC deploy 일정 확정 대기 (민태홍님)

## 참고 링크

- Kickoff Wiki: https://wiki.workers-hub.com/display/CommunicationCompany/Kickoff%3A+IAP+for+Apple+MINI+partner+Program
- Jira: https://jira.workers-hub.com/browse/LINEPLAN-82557
- 릴리즈 플랜 Wiki: https://wiki.workers-hub.com/pages/viewpage.action?pageId=4394818007
