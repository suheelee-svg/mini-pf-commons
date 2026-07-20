---
title: "Android IAP PENDING Status Handling"
owner: yongmin-kim
last_updated: 2026-07-20
name: Android IAP PENDING Status Handling
status: IN PROGRESS
domain: IAP
target: "26.13.0"
startDate: "2026-06-29"
endDate: "2026-08-13"
pic: 김용민
expectedImpact: "편의점 결제(コンビニ決済) 이용 유저에게 잘못된 결제 실패 팝업 노출 해소, CP 불필요한 오류 대응 제거"
wikiUrl: "https://jira.workers-hub.com/browse/LINEPLAN-83295"
milestones:
  devStart: "2026-07-13"
  devEnd: "2026-07-24"
  qaStart: "2026-07-30"
  qaEnd: "2026-08-13"
---

## 목적

Android IAP module이 Google Play 편의점 결제(コンビニ決済) PENDING 상태를 INTERNAL_ERROR로 잘못 매핑하는 버그 수정. CP(게임 등)에 올바른 PENDING 상태를 전달해 유저 혼란 방지.

## 배경 / 이슈 원인

- **편의점 결제 플로우**: 앱 내 결제 선택 → QR 코드 발급 → 유저가 QR 화면 닫음 → 편의점에서 현금 수납(지연 완료)
- **현재 Android 문제**:
  - `LineBillingResponseStatus.PENDING` → `IapPlatformBillingError.INTERNAL_ERROR` ❌ (잘못된 매핑)
  - LIFF bridge → `IAP_MODULE_ERROR` 로 CP에 전달
  - CP(Playco)는 결제 실패로 인식 → 유저에게 실패 팝업 표시
- **iOS는 정상**: `AppStoreError.pending` → `IAPPlatformPurchaseError.deferredState` → `PENDING` ✅
- **Jira**: [LINEPLAN-83295](https://jira.workers-hub.com/browse/LINEPLAN-83295)
- **이슈 발견 스레드**: [pj-line-iap-platform](https://group-all-workers-hub.slack.com/archives/C07S5RLGXLL/p1782741659233989?thread_ts=1782106375.779479)

## 현황

_마지막 확인: 2026-06-29_

- **이슈 확인**: Android IAP module 매핑 버그 확인 완료
- **개발 일정**: 미확정 (Kyle/Khánh 일정 확인 필요)
- **CP 워크어라운드**: 미전달 (Playco에 가이드 필요)

## 대응 작업

### ① Android IAP Module (Owner: Kyle/Khánh)
- `LineBillingResponseStatus.PENDING` → `IAPPlatformPurchaseError.deferredState` 로 매핑 수정
- iOS 처리 방식과 동일하게 맞추기

### ② LIFF Android Bridge (Owner: takuya.ogawa)
- IAP module 수정 완료 후 연동 확인
- `deferredState` → LIFF에 `PENDING` 에러 코드로 정상 전달 검증
- ① 릴리즈 타이밍에 맞춰 배포 조율

### ③ CP (Playco) 가이드
**워크어라운드 (개발 픽스 전)**:
- 편의점 결제 QR 닫혔을 때 "결제 실패" 팝업 미표시 처리
- Webhook으로 결제 완료 감지 → LINE OA 메시지로 유저에게 완료 알림

**픽스 이후**:
- `IAP_MODULE_ERROR` 중 `PENDING` 케이스 별도 핸들링
- "편의점에서 수납 완료 후 아이템 지급됩니다" UI로 전환

### ④ 추가 작업
- [ ] 편의점 결제 사용 타 CP 영향 확인 (사업팀 협조)
- [ ] LIFF SDK 문서 업데이트 — PENDING 상태 정의 및 CP 핸들링 가이드 (LIFF팀/DevRel 소관)
- [ ] QA 테스트 설계 — 실제 편의점 수납 환경 재현 어려우므로 CP beta 환경 활용 검토
- [ ] Jira subtask 또는 linked issue 연결 (① ② 개발 작업 별도 티켓화)

## PM 액션 포인트

- [ ] Kyle/Khánh에게 ① 개발 일정 확인
- [ ] takuya.ogawa에게 ② 릴리즈 조율 논의
- [ ] Playco에 워크어라운드 가이드 전달
- [ ] 사업팀에 타 CP 편의점 결제 사용 여부 확인 요청
- [ ] 개발 일정 확정 후 QA 일정 수립

## 의존성

- ① Android IAP module 완료 → ② LIFF bridge 순서 의존성. 동시 배포 불가
- CP 가이드는 ①② 완료와 무관하게 즉시 전달 가능

## 참고 링크

- 🎫 Jira: https://jira.workers-hub.com/browse/LINEPLAN-83295
- 💬 이슈 발견 스레드: https://group-all-workers-hub.slack.com/archives/C07S5RLGXLL/p1782741659233989?thread_ts=1782106375.779479
