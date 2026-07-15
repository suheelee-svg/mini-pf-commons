---
name: OA 채널 동의 화면
status: PLAN
target: "TBD"
startDate: "TBD"
endDate: "TBD"
pic: 김용민
domain: PLATFORM
expectedImpact: "공식 OA 1,000만 TR 달성"
wikiUrl: "https://wiki.workers-hub.com/display/CommunicationCompany/LINE+MINI+PF+-+Add+MINI+OA+in+Channel+Consent"
milestones:
  devStart: "TBD"
  devEnd: "TBD"
  qaStart: "TBD"
  qaEnd: "TBD"
owner: yongmin-kim
last_updated: 2026-07-15
---

## 목적
미니앱 채널 동의 화면에 공식 OA를 추가하여 Target Reach 확대 및 MINI OA 친구 확보를 통한 DAU 증가

## Expected Impact
- 미니앱 공식 OA **1,000만 TR** 달성
- 순수 DAU 영향 > 0: OA 신규 친구 증가로 인한 DAU 증가 > 채널 동의율 하락으로 인한 DAU 감소

## 현황
_마지막 확인: 2026-05-06_

- **상태**: DESIGN / IN DEV REVIEW — 스펙 초안 완료, Dev Review 단계
- **스펙 요약**: 채널 동의 화면에 MINI App OA section 추가 (Toggle 기본 ON, 이미 친구인 경우 미노출)
- **Scope Out**: '포괄 동의' 프로세스는 본 프로젝트 범위 제외
- **A/B Test 계획**: Group A(현재 사양) vs Group B(1st View 내 토글 노출) / JP 대상 / 2주 테스트 + 1주 분석
  - ⚠️ 당초 2025년 12월 시작 예정 → 6개월 이상 지연. GW 이후 현재 일정 재확인 필요

## Success Metric
| 구분 | Metric | 기준 |
|------|--------|------|
| Success | 순수 DAU 영향 > 0 | DAU Gain > DAU Loss |
| Success | 채널 동의율 하락 | ≤ **5%p** (BEP 기준 4.8%p) |
| Guardrail | CP OA 친구 추가율 | 유의미한 하락 없을 것 (CBC와 별도 논의) |

## 미결 항목
- [ ] **A/B Test 일정 재확인** — 당초 2025년 12월 시작 예정이었으나 지연. 현재 일정 파악 필요
- [ ] CP OA 친구 추가율 허용 기준 — CBC와 별도 논의 필요
- [ ] DAU 기준 확정 (D0 vs D7)

## 참고 링크
- 📄 Wiki: https://wiki.workers-hub.com/display/CommunicationCompany/LINE+MINI+PF+-+Add+MINI+OA+in+Channel+Consent
- 🎫 Plan Ticket: https://jira.workers-hub.com/browse/LINEPLAN-82627
- 🎭 OPERA: https://opera.linecorp.com/projects/E0002115400
- 🎨 Figma: https://www.figma.com/design/GJlBsDYN87Q3lxo1x192jS/Design-guide_Login?node-id=547-1300
