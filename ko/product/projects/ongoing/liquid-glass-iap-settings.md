---
title: "Liquid Glass - IAP Settings Theme Support"
owner: yongmin-kim
last_updated: 2026-07-20
name: Liquid Glass - IAP Settings Theme Support
status: QA
domain: IAP
target: "26.12.0"
startDate: "2026-06-16"
endDate: "2026-07-29"
pic: 김용민
expectedImpact: "Liquid Glass 환경에서 IAP Settings 2nd depth 화면 top navigation 테마 제거로 UI 깨짐 방지"
wikiUrl: "https://jira.workers-hub.com/browse/LINEPLAN-83197"
milestones:
  devStart: "2026-06-16"
  devEnd: "2026-07-13"
  qaStart: "2026-07-14"
  qaEnd: "2026-07-29"
---

# Liquid Glass - IAP Settings Theme Support

## 목적

v26.12.0에서 LINE 앱 전체에 Liquid Glass가 적용됩니다. Liquid Glass 환경에서 콘텐츠 영역이 흰 배경인 화면은 top navigation의 테마 적용을 제거해야 합니다. IAP 2nd depth 화면이 해당 조건에 해당하므로 대응합니다.

## 대응 범위

**화면**: IAP Settings 2nd depth (IAP history 등)

**제거 항목**:
- Header background 테마
- Title text 테마
- Search button 테마

**제외 항목**: Back / Close 버튼 (LG 공통팀 처리)

**처리 방식**: Liquid Glass 적용 시에만 분기 처리 (non-LG 환경은 기존 테마 유지)

## 현황

_마지막 확인: 2026-06-16_

- **Jira**: LINEPLAN-83197 (Open)
- **개발 담당**: Mighty (Nguyễn Mạnh Hùng, U05UMRYK37B), Kevin / Vinh Pham (U05SJRBJ8PR)
- **26.12.0 대응 가능** 확인 완료 (Mighty 회신, 2026-06-16)
- PLAN 티켓 개발팀 공유 완료 (2026-06-16)

## 일정

| 마일스톤 | 일정 |
|---------|------|
| 개발 시작 | 2026-06-16 |
| 개발 완료 | 2026-07-13 |
| QA 시작 | 2026-07-14 |
| QA 완료 | 2026-07-29 |
| 릴리즈 | 26.12.0 |

## 참고

- [LG Dev Guideline](https://wiki.workers-hub.com/display/CommunicationCompany/Liquid+Glass+Development+Guideline)
- [테마 적용 방침](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4243482696)
- [LINE Settings LG 검증 현황 (180번 항목)](https://wiki.workers-hub.com/display/CommunicationCompany/Liquid+Glass+-+LINE+Settings+%3E+Request+for+verification+of+each+service)
- [LINEPLAN-83197](https://jira.workers-hub.com/browse/LINEPLAN-83197)

## 관련 Slack 논의

| 날짜 | 내용 | 링크 |
|------|------|------|
| 2026-06-16 | Theme팀 ito san의 LG 2nd depth 테마 대응 요청 확인. IAP 담당으로 개발팀(Mighty/Kevin)에 확인 요청 발송 | [스레드](https://group-all-workers-hub.slack.com/archives/C07S5RLGXLL/p1781574003490489) |
| 2026-06-16 | Mighty 회신 — 26.12.0 대응 가능, PLAN 티켓 요청 | [스레드](https://group-all-workers-hub.slack.com/archives/C07S5RLGXLL/p1781574003490489) |
| 2026-06-16 | LINEPLAN-83197 생성 후 개발팀 공유 완료 | — |
