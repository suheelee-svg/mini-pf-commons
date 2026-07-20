---
title: Android 17+ 백그라운드 오디오 재생 지원
owner: bokyung-park
last_updated: 2026-07-20
status: IN PROGRESS
domain: PLATFORM
target: 
startDate: 2026-06-22
---


## 목적

Android 17 Background Audio Hardening 정책 대응을 통해, Minimize 후에도 MINI App 오디오가 계속 재생되는 기존 스펙(26.2.0 확립)을 Android 17 단말에서도 유지

## 배경

- Android 17부터 앱이 background 상태(홈버튼으로 minimize, 타 앱 전환)일 때 유효한 Foreground Service 없이는 오디오 API 사용이 차단됨
- MINI App은 WebView(LIFF) 기반으로, 네이티브 Android API에 직접 접근 불가
- 26.2.0 기준 iOS/Android 공통 스펙: Minimize 시 오디오 계속 재생
- Android 17 정식 출시 예정(2026년 6~7월) 전 선제 대응 필요
- TW Engineering팀이 먼저 이슈 제기, MINI PF 주도로 진행

## 영향 범위

- 팟캐스트, 오디오 학습 등 백그라운드 오디오에 의존하는 MINI App
- Android 17 단말 대상 (iOS는 이미 대응 완료)

## 해결 방향

`FOREGROUND_SERVICE_MEDIA_PLAYBACK` 권한 선언 + MediaPlayback Foreground Service 구현 + JS Bridge API 제공

| 주체 | 역할 |
|---|---|
| **MINI PF (주도)** | JS Bridge API 설계·구현, MediaPlayback Foreground Service 구현 |
| **LINE 코어팀 (협조)** | Android Manifest 권한 선언, 빌드 포함 |

## 진행 현황

### 2026-06-22

- 백로그 내용 파악 및 담당팀 확인 중
- LINE Android Client Dev팀 쪽 의뢰 창구 확인 필요 → 담당자에게 문의 예정
- LINE Android Client Dev 담당자와 논의 시작 → **26.14.0 구현 가능** 확인 ([Slack](https://group-workers-hub.slack.com/archives/C060TV67WBB/p1782107266948259))
- MINI PF AOS Dev(ogawa-san)에게 기술 요건 정리 요청 → "대처하기 어려울 것 같으나 일단 Android 17 동작 확인해보겠다"는 답변 ([Slack](https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1782190319038449?thread_ts=1782189880.248369))
- ogawa-san 테스트 결과: OS 설정 화면 띄우면(= 다른 앱으로 전환) 잠시 후 소리 멈춤 확인 → **이슈 실재, 대응 필요** ([Slack](https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1782194287135539?thread_ts=1782189880.248369))
- Suwa-san(MINI PF Dev)이 기술 검토 의견 공유 ([Slack](https://group-workers-hub.slack.com/archives/C08G6L1FFUJ/p1782287621121129?thread_ts=1782189880.248369))
  - Foreground Service로 오디오 재생 자체는 가능
  - 단, WebView에서 오디오 재생 중인지 클라이언트가 감지할 방법이 없어 아래 3가지 옵션 제시
    - **Option i** LIFF API 신설 → MINI App(CP)이 직접 호출: 가장 정확하나 CP 전체 개발 수정 필요 → 현실적으로 어려움
    - **Option ii** 오디오 재생 LIFF로 등록된 것만 background 시 알림 표시: 오디오 미재생 중에도 알림 뜨는 UX 문제
    - **Option iii** 모든 MINI App에 background 시 항상 알림 표시: UX적으로 부적절
  - Chromium(WebView 엔진) 측에 공식 지원 여부 문의 예정 → 지원 시 LINE 측 별도 개발 불필요
  - Chromium 미지원 시 drop도 고려 대상

### 2026-06-24

- lewis.tran에게 MINI PF Dev 기술 검토 완료 및 Chromium 문의 중임을 공유 ([Slack](https://group-workers-hub.slack.com/archives/C060TV67WBB/p1782294239850599?thread_ts=1782107266.948259&cid=C060TV67WBB))
  - 구현 범위가 방대함을 공유
  - Chromium이 공식 지원할 경우 LINE 클라이언트 측 추가 구현 불필요함을 설명
  - 결과 확인 후 내부 조율 뒤 재연락 예정
- TW MINI팀 TC에게 현황 공유 요청 받음 ([Slack](https://group-workers-hub.slack.com/archives/C0761H8T62J/p1782436542743289?thread_ts=1780982135.816389&cid=C0761H8T62J))
  - TW ENGR 원래 스레드에서 U08Q934LEEM이 보경님과 TC를 연결
  - 보경님이 TC에게 직접 현황 공유 ([Slack](https://group-workers-hub.slack.com/archives/C0761H8T62J/p1782453557013319?thread_ts=1780982135.816389&cid=C0761H8T62J))
    - 이슈 실재 확인 (ogawa-san 테스트 결과)
    - WebView에서 오디오 재생 감지 불가 문제 및 옵션 검토 중임을 설명
    - Chromium 공식 지원 시 LINE 클라이언트 추가 구현 불필요, 미지원 시 UX 제약 있는 대안 검토 + 실제 영향 규모 파악 후 우선순위 재검토 필요 가능성 언급
    - Chromium 결과 대기 후 최종 방향 공유 예정

### 2026-07-14 (JP 출장 후 업데이트)

- AOS Client 담당자와 출장 중 구두 논의 진행
  - Chromium 측 답변 없는 상태 지속 → Google 측 수정 없이는 LINE 측 대응 자체가 불가능한 상황
  - 기획 관점에서도 현재 검토된 옵션(ii, iii)은 UX 이슈로 채택 어려움 확인
- **현재 방향**: 기술적·UX적으로 당장 대응 방안이 없는 상태
  - TW 담당자(TC)에게 데이터 기준 시급도 및 영향 유저 규모 확인 요청 → 결과에 따라 우선순위 재검토 (drop 포함)
- TC(TW MINI팀)에게 follow-up 메시지 발송 완료 ([Slack](https://group-workers-hub.slack.com/archives/C0761H8T62J/p1783999217331349?thread_ts=1780982135.816389&cid=C0761H8T62J))
  - Chromium 무응답 + 전체 옵션 UX 이슈로 현재 진행 불가 상황 전달
  - 이슈 시급도와 영향 유저 수 데이터 요청
  - TC 답변 대기 중

### 2026-07-16

- TC(TW MINI팀) 영향 규모 데이터 수신 ([Slack](https://group-workers-hub.slack.com/archives/C0761H8T62J/p1784077208079389?thread_ts=1780982135.816389&cid=C0761H8T62J))
  - TW ENGR 추산: **월 약 35K 유저 영향, 사용량 증가 시 최대 45K**
- IU 데이터로 비율 검증 (2026-06 실적 기준)
  - TW Android MINI App 월간 유저: **약 462K**
  - 전체 Android MINI App 월간 유저: **약 725K**
  - **TW Android MINI 유저 대비: 35K → 약 7.6% / 45K → 약 9.7%**
  - 전체 Android MINI 유저 대비: 약 0.5%
  - TW 기준 약 8~10%로 무시하기 어려운 수준. Android 17 단말 보급 진행 중이므로 시간이 지날수록 비율 상승 예상

## 검토 현황 (2026-07-16)

| 항목 | 상태 | 담당 |
|---|---|---|
| Android 17 이슈 실재 여부 | ✅ 확인 완료 | MINI PF AOS Dev (ogawa-san) |
| LINE Android Client Dev 구현 가능 여부 | ✅ 26.14.0 가능 확인 | lewis.tran |
| MINI PF Dev 기술 검토 | ✅ 3가지 옵션 도출 (모두 UX 이슈 있음) | Suwa-san |
| Chromium 공식 지원 여부 문의 | ❌ 답변 없음 → 기술 대응 불가 | Suwa-san |
| AOS Client 담당자 구두 논의 | ✅ 출장 중 완료 — 구글 수정 없이 대응 불가 확인 | 보경님 |
| TW TC 영향 규모 데이터 수신 | ✅ 월 35K~45K (TW Android MINI 유저 대비 약 8~10%) | TC → 보경님 |
| 방향 결정 | ⏸ 경민님과 논의 필요 | 보경님 + 경민님 |

## 다음 스텝

- 영향 규모 데이터(TW 기준 약 8~10%) 바탕으로 경민님과 방향 논의
  - Chromium 미응답 + 전체 옵션 UX 이슈 → drop 또는 장기 모니터링 여부 결정

## 참고 링크

- Research Wiki: https://wiki.workers-hub.com/pages/viewpage.action?pageId=3946577078
- Spec Wiki (오디오 재생 정책): https://wiki.workers-hub.com/pages/viewpage.action?pageId=2951240411
- Android 17 공식 문서: https://developer.android.com/about/versions/17/changes/bg-audio
- TW ENGR 스터디 (dev 환경 구현 완료): https://wiki.workers-hub.com/x/h4Tj9g
- TW 요청 스레드: https://group-workers-hub.slack.com/archives/C0761H8T62J/p1780982135816389

_마지막 확인: 2026-07-16_
