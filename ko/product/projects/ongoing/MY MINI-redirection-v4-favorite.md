---
name: MY MINI Redirection Ver.4 — Favorite Redirection
status: TBD
target: "TBD"
startDate: ""
endDate: ""
pic: 박보경
domain: PLATFORM
expectedImpact: ""
wikiUrl: "https://wiki.workers-hub.com/display/CommunicationCompany/MY+MINI+Redirection+Logic_Follow-Up+Actions"
prdUrl: ""
jiraUrl: ""
milestones:
  devStart: ""
  devEnd: ""
  qaStart: ""
  qaEnd: ""
owner: bokyung-park
last_updated: 2026-07-15
---

## 관련 문서

- Follow-Up Actions Wiki: https://wiki.workers-hub.com/display/CommunicationCompany/MY+MINI+Redirection+Logic_Follow-Up+Actions
- Spec Wiki (Known Limitations Appendix): https://wiki.workers-hub.com/pages/viewpage.action?pageId=3365002101#:~:text=Appendix%20%2D%20Known%20Limitations
- Favorite Redirection MINI Tab 의견 확인: https://group-workers-hub.slack.com/archives/C08P8RNNJLE/p1781754555.645359
- Favorite Redirection Feasibility 확인: https://group-workers-hub.slack.com/archives/C08P8RNNJLE/p1781761043.701919

---

## 1. 배경 및 목적

[Refine Redirection Logic for MINI App History](../done/MY MINI-redirection-v1-history.md) (26.9.0) 이후 Favorite 영역으로의 Redirection 확대를 검토. Feasibility 확인 완료 후 진행 여부 및 타겟 버전을 결정할 예정.

진행 여부: **TBD** — MINI Tab JP 측(Takahashi-san) 카테고리별 우려사항 정리 대기 중.

## 2. 기능 요구사항

### 2.1 Favorite 영역 Redirection 확대

**개요**

현재 MY MINI History 영역에만 적용된 Redirection 로직(세션 유지 시 마지막 페이지 복원)을 **MY MINI Favorite 영역에도 동일 적용**.

- CBD 의견: Favorite에도 적용되면 유저 편의성 확장
- 1st depth / 2nd depth 모두 동일 API로 서빙 → Favorite된 MINI App이고 세션이 살아있으면(Max 약 12시간) MY MINI 1st/2nd depth 표시 이상 redirection 대상

**MINI Tab 측 확인 (2026-06-19)**

- 소정님: 이견 없음 ✓
- jennifer(지현)님: 이견 없음, 1st/2nd depth 범위 확인 ✓
- 경민님(경진님 통해): Takahashi-san도 문제없다는 의견 ✓

**MINI Tab JP 측 우려 (2026-06-19, Takahashi-san)**

카테고리별로 리다이렉션 적합 여부가 다르다는 의견 제기:

| 구분 | 카테고리 |
|---|---|
| 리다이렉션 OK | 게임, 회원증 |
| 세션 시간 조정 필요 | 모바일 오더(1h), 테이블 오더(3h), 처방전(12h 의문) |
| 리다이렉션 NG | 캠페인/경품, 신청/접수 |

제안 해결 방향: ① 장르별 세션 유지 시간 변경, ② 장르별 경과시간에 따른 복귀 동의 팝업

→ **이 우려사항은 MINI Tab 측 운영 정책 판단 사항으로, 현재 MINI Tab 측 정리 대기 중**

소정님: "특정 페이지에서 홈으로 이동하는 스펙도 추가 예정이니 이 시기에 맞춰 기능을 넣는 방안도 고려 가능"

**Feasibility 확인 결과 (2026-06-19, onoue-san)**

서버에서 URL query parameter 추가만으로 구현 가능. Native 수정 불필요. **1 sprint(2주) 내 개발 가능**

**Takahashi-san 추가 의견 (2026-07-03)**

Dev. Feasibility 요청 후 재언급:
- 장르별 Redirection 적합 여부 차이 우려 재언급
- 추가 제안: "전체 Redirect 사양 유지 시에도, 클릭 후 이전 페이지 복귀 동의 팝업을 표시하여 유저가 선택하게 하는 방안도 고려 가능"

---

## 체크리스트

- [x] Feasibility 확인 완료 (1 sprint 내 구현 가능, onoue-san)
- [x] MINI Tab KR 측 동의 확인 완료
- [ ] MINI Tab JP 측(Takahashi-san) 카테고리별 우려사항 정리 수신
- [ ] 진행 여부 확정
- [ ] 타겟 버전 확정

---

## 진행 로그

- **6/19** Feasibility 확인 완료 (onoue-san). MINI Tab KR 측 동의 완료. MINI Tab JP 측(Takahashi-san) 카테고리별 우려 제기 — 정리 대기 중
- **7/3** Takahashi-san 장르별 우려 재언급 및 복귀 동의 팝업 제안 수신

---

## 관련 Slack 논의

- Favorite Redirection MINI Tab 의견 확인: https://group-workers-hub.slack.com/archives/C08P8RNNJLE/p1781754555.645359
- Favorite Redirection Feasibility 확인: https://group-workers-hub.slack.com/archives/C08P8RNNJLE/p1781761043.701919
- Dev. Feasibility 요청 + CBD/UX 논의 스레드 (Takahashi-san 재언급): https://group-workers-hub.slack.com/archives/C08P8RNNJLE/p1783061193230329
