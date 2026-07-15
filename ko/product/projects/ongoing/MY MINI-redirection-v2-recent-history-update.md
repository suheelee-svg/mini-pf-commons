---
name: MY MINI Redirection Ver.2 — Recent History Update
status: QA
target: "26.11.0"
startDate: "2026-06-12"
endDate: ""
pic: 박보경
domain: PLATFORM
expectedImpact: ""
wikiUrl: "https://wiki.workers-hub.com/pages/viewpage.action?pageId=3365002101#:~:text=Appendix%20%2D%20Known%20Limitations"
milestones:
  devStart: "2026-06-15"
  devEnd: "2026-06-26"
  qaStart: "2026-06-29"
  qaEnd: "2026-07-13"
owner: bokyung-park
last_updated: 2026-07-15
---

## 개요

[Refine Redirection Logic for MINI App History](../done/MY MINI-redirection-v1-history.md) (26.9.0) QA 과정에서 확인된 Known Limitation 2가지 중, **Known Limitation 1(히스토리 순위 미갱신)만 26.11.0에서 대응**. Known Limitation 2 및 Favorite Redirection 확대 등 추가 검토 사항은 [redirection-v2-additional-items.md](./redirection-v2-additional-items.md)에서 관리.

- Spec Wiki Appendix: https://wiki.workers-hub.com/pages/viewpage.action?pageId=3365002101#:~:text=Appendix%20%2D%20Known%20Limitations

---

## Known Limitation 1: 히스토리 순위 미갱신

### 현상

캐시가 남아 있는 MINI 앱을 이력 화면에서 열고 닫았을 때, 이력 리스트의 순위가 갱신되지 않음 (맨 위로 이동 안 됨)

### 원인

이력 순위 갱신은 LIFF Reload 시 BE 서버 요청으로 트리거되는 구조. 캐시 복원 시 Reload 없이 마지막 페이지 복원되므로 BE가 이용 사실을 인식하지 못함.

| 케이스 | 흐름 | 순위 갱신 |
|---|---|---|
| 캐시 없음 (기존) | 앱 기동 → LIFF Reload → 서버 요청 → BE 인식 → 순위 갱신 | ✓ |
| 캐시 있음 (26.9.0~) | 앱 기동 → 캐시 복원 (reload 없음) → 서버 요청 없음 → BE 미인식 → 순위 갱신 안 됨 | ✗ |

### 검토 중인 대응 방향

| 안 | 내용 | 필요 팀 |
|---|---|---|
| 안1 | LIFF Browser가 별도로 "이용됐다" 시그널을 BE에 송신 | LIFF팀 + MINI PF BE |
| 안2 | 이력 화면에서 앱 클릭 시 MINI Tab Client가 MINI PF BE에 직접 API 호출 | MINI Tab Client + MINI PF BE |

### 진행 현황 (2026-06-15)

- morikubo-san, ogawa-san에게 구현 가능 여부 재확인 → **ogawa-san 확인: 구현 가능** ✓
- **v26.11.0 대응 확정**

### 다음 액션

- [ ] 개발팀과 2안 중 채택 방향 확정
- [x] 타겟 버전 확정: **v26.11.0**

---

## 2026-07-10 진행 현황

- 서버 7/7 릴리즈 완료
- 현재 QA 진행 중

---

## Jira

- LINE PLAN: https://jira.workers-hub.com/browse/LINEPLAN-83267
- iOS: https://jira.workers-hub.com/browse/LINEIOS-219830
- Android: https://jira.workers-hub.com/browse/LINEAND-224380

---

## 논의 스레드

- MY MINI Redirection 추가 대응 공유 스레드: https://group-workers-hub.slack.com/archives/C0AK2BBRAAD/p1781242405381509?thread_ts=1781242072.837029&cid=C0AK2BBRAAD
- 6/15 대응 방향 확인 스레드: https://group-workers-hub.slack.com/archives/C08P8RNNJLE/p1781487458866109?thread_ts=1780898399.456399&cid=C08P8RNNJLE

## 참고 링크

- Follow-Up Actions Wiki: https://wiki.workers-hub.com/display/CommunicationCompany/MY+MINI+Redirection+Logic_Follow-Up+Actions
- Spec Wiki (Known Limitations Appendix): https://wiki.workers-hub.com/pages/viewpage.action?pageId=3365002101#:~:text=Appendix%20%2D%20Known%20Limitations
- 원본 프로젝트 파일: [refine-redirection-logic-for-mini-app-history.md](../done/MY MINI-redirection-v1-history.md)

_마지막 업데이트: 2026-07-10_
