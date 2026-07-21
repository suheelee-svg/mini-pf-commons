---
title: MY MINI Redirection Ver.3 — Top Page UX
owner: bokyung-park
last_updated: 2026-07-21
status: IN PROGRESS
domain: PLATFORM
target: "TBD"
startDate: "2026-06-12"
endDate: ""
---

## 관련 문서

- Follow-Up Actions Wiki: https://wiki.workers-hub.com/display/CommunicationCompany/MY+MINI+Redirection+Logic_Follow-Up+Actions
- Spec Wiki (Known Limitations Appendix): https://wiki.workers-hub.com/pages/viewpage.action?pageId=3365002101#:~:text=Appendix%20%2D%20Known%20Limitations
- DISABLE_MULTI_TAB opt-out 문서: https://wiki.workers-hub.com/display/lppp/Opt+out+of+Multi-tab+feature
- Top Page 복귀 UX 안 Wiki: https://wiki.workers-hub.com/pages/viewpage.action?pageId=4347908235
- PM 검토 Wiki (항목 2): https://wiki.workers-hub.com/pages/viewpage.action?pageId=4385343276
- Add to Home 리서치 결과: https://wiki.workers-hub.com/display/productux/Research+Result+-+MINI+App+Browsing

---

## 1. 배경 및 목적

[Refine Redirection Logic for MINI App History](../done/MY MINI-redirection-v1-history.md) (26.9.0) 이후 추가 검토가 필요한 항목들. Known Limitation 1(히스토리 순위 갱신)은 26.11.0에서 별도 대응 중.

Feasibility 확인 완료 후 타겟 버전을 결정할 예정.

## 2. 기능 요구사항

### 2.1 Known Limitation 2 — DISABLE_MULTI_TAB=true 앱 미지원

**전략 (2026-06-16 확정)**: Verified MINI 중 `DISABLE_MULTI_TAB=true` 서비스가 3개뿐으로 유저 영향 극히 제한적 → 26.11.0 대응 제외. 향후 대상 확대 시 재대응.

### 2.2 Top으로 돌아갈 수 있는 UI/UX 추가 검토

**UX 안 내부 검토 (2026-06-23)**: C안(Action Menu에 "Return to Top Page" 항목 추가) 채택.
- 화면 복잡도 증가 없음, 다양한 상황에 범용적 활용 가능, 비침습적

**Tooltip 정책 내부 논의 결과 (2026-07-01)**:
- Flow 1(MY MINI Redirection 발생 시 Tooltip 노출)만 채택, Flow 2 제외
- 노출 횟수: 유저당 최초 1회
- 버전 범위: 릴리즈 버전 기준 2버전 후 비노출 (예: 26.11.0 → 26.14.0+ 비노출)
- Tooltip 종료: 화면 아무 곳 탭 시 사라짐 (LIFF Tooltip spec 준수)

**Dev. Feasibility 요청 발송 (2026-07-03)**: naoki.morikubo san, takuya.ogawa san에 Overlay UI + Action Menu 버튼 추가 요청

**UI 검토 결과 수신 (2026-07-20, 슬아님)**:
- Overlay 메뉴 수 5개 이하 조절 가능 여부 확인 요청 (PM 답변 필요)
- Top Page Icon: UXLT 메뉴명에 MINI 포함 시 Icon_A, 어렵다면 Icon_B 제안

### 2.3 제외 서비스 대상 Logic 추가

CP가 opt-out 가능한 전용 LIFF feature 신설 방향. Feasibility: 1 sprint 내 완료 가능 (onoue-san, 2026-06-19 확인).

## 진행 로그

- **6/16** 항목 1 (DISABLE_MULTI_TAB) 전략 확정 — 26.11.0 대응 제외
- **6/23** 항목 2 UX 안 내부 검토 완료. C안(Action Menu) 채택 결정
- **7/1** Tooltip 정책 내부 논의 완료 (Flow 1 / 최초 1회 결정)
- **7/3** Dev. Feasibility 요청 발송. takuya.ogawa san 버튼 동작 + Overlay UI 질문 수신 → 답변 방향 확정
- **7/20** UI 검토 결과 수신 (슬아님). Overlay 메뉴 수 축소 가능 여부 + Icon 확인 요청
