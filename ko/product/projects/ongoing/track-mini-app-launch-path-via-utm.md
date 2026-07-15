---
name: "UTM 파라미터로 미니앱 실행 경로 추적"
status: IN PROGRESS
target: "TBD"
startDate: ""
endDate: ""
pic: 박보경
domain: PLATFORM
expectedImpact: ""
wikiUrl: "https://wiki.workers-hub.com/pages/viewpage.action?pageId=4310268051"
planEndDate: ""
devEndDate: ""
qaEndDate: ""
milestones:
  devStart: ""
  devEnd: ""
  qaStart: ""
  qaEnd: ""
owner: bokyung-park
last_updated: 2026-07-15
---

## 목적

유니버설 서치, 홈탭, 미니 브라우저 등에서 미니앱이 신규 기동되는 경우 UTM 로그가 남지 않아 실행 출처 불명 케이스 다수 발생. 미니앱 유입 경로 분석이 불가해 KPI 측정 및 서비스 개선 의사결정에 제약.

## 배경

- 유니버설 서치, 홈탭, 미니 브라우저 등 미기입 경로에서 미니앱 신규 기동 시 UTM 파라미터 로그가 남지 않음
- 실행 출처 불명 케이스 다수 발생 → 미니앱 유입 경로 분석 불가
- KPI 측정 및 서비스 개선 의사결정에 제약

## 참고 Wiki

- [MINI PF_(26/06) Adding UTM Parameter](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4310268051) — 이 과제 Wiki. HOME Tab / Universal Search UTM 구현 요청 내용 정리
- [ミニアプリ起動経路についての現状整理](https://wiki.workers-hub.com/pages/viewpage.action?pageId=4025872209) — CBD 작성. 진입 경로별 UTM 취득 현황 및 방침 정리

## 진입 경로별 UTM 현황

집계 기준 테이블: `liff_pro.liff_event_log_minimum_columns` (KPI/Session 산출 공식 테이블)

| # | 진입 경로 | UTM 취득 | 비고 |
|---|-----------|----------|------|
| 1 | MINI Tab | ✅ | `liff.utm_medium=wallet` / `liff.utm_medium=minitab` |
| 2 | OA | ✅ | `request.access_source` 로 취득 가능 |
| 3 | HOME Tab | ✖️ | UTM 미부여 — **MINI PF에서 담당 PM에게 구현 요청 필요** |
| 4 | Search (Universal Search) | ✖️ | UTM 미부여 — **MINI PF에서 담당 PM에게 구현 요청 필요** |
| 5 | LINE Touch | ▲ | `liff.utm_XXX` 방식으로 6월 개발 중 (CBD 요망) |
| 6 | QR Code | ✖️ | 시스템 구조상 자동 부여 어려움. URL 발행 시 클라이언트 측 수동 부여로 대응 (CBD에서 담당에게 주지 예정) |
| 7 | Ads | ✖️ | landing_url에 파라미터 수동 부여 이외 방법 없음. 난이도 높음 (CBD 요망) |
| 8 | Share Target Picker | ✖️ | LIFF 파라미터 자동 부여로 대응 가능성 있음 (CBD 요망) |

## Solution

**MINI PF 담당 대응**: HOME Tab·Search 진입 경로에서 미니앱 신규 기동 시 UTM 파라미터를 남기도록 각 담당 PM·Dev에 구현 요청.

- **HOME Tab**: 담당 PM 확인 후 구현 요청
- **Search (Universal Search)**: 담당 PM 확인 후 구현 요청 (관련 개선 프로젝트에 편입 예정)

> QR Code·Ads·Share Target Picker는 CBD 측에서 각 담당에게 주지 예정이므로 MINI PF 직접 대응 불필요.

## 진행 현황

### Universal Search
- **소정님 대응 완료** (2026-06-16 Slack 확인)

### HOME Tab
- UTM 파라미터 스펙 Wiki 정리 완료 → LIFF 룰 크로스체크 의뢰 중
- **Home Tab PM (mika.sasaki san)에게 구현 요청 완료** (2026-06-16)
- 대상 모듈 2개: `recently-used`, `services` → `liff.utm_content`로 구분
- **Slack (LIFF 크로스체크 의뢰)**: https://group-workers-hub.slack.com/archives/C08EQC9QZRD/p1781584884283249?thread_ts=1781583667.040679&cid=C08EQC9QZRD
- **Slack (Home Tab PM 구현 의뢰)**: https://group-workers-hub.slack.com/archives/C05UWBKEX0A/p1781595022665409?thread_ts=1781594126.824229&cid=C05UWBKEX0A

#### 구현 방식 검토 현황 (2026-06-18 업데이트)

**MINI PF Dev. 1차 검토 결과 → HomeTab PM에 공유 완료 (2026-06-18)**
- **결론: HomeTab Client 방식이 유일한 정확한 방식**
- 근거: UTM의 목적은 "실제로 어떤 UI에서 실행했는가"를 기록하는 것 → 실행 시점에 붙이는 HomeTab Client 방식만이 데이터 정확도를 보장
- SLM 방식은 URL 저장 시점에 `medium=home`이 고정되어 실제 실행 경로와 무관하게 기록됨 → 데이터 왜곡 발생
- Slack (MINI PF Dev. 검토 결과 공유): https://group-workers-hub.slack.com/archives/C05UWBKEX0A/p1781757970790109?thread_ts=1781594126.824229&cid=C05UWBKEX0A

**Family Service 추적 여부**
- HomeTab PM: LIFF 이외의 앱 및 외부 Web URL도 포함되어 있어 일괄 적용이 어렵다는 답변
- → **Family Service는 이번 스코프 외로 판단**

**현재 상태: HomeTab 내부 검토 결과 대기 중**
- HomeTab PM이 New Home 팀과도 협의 필요 → 6월 내 확정 어려울 수 있음
- 정기적으로 follow-up 예정

**구현 방식 비교 (결론)**

| 방식 | 평가 | 이유 |
|------|------|------|
| ① HomeTab Client에서 실행 시 파라미터 부여 | ✅ 채택 | 실제 실행 경로 기반 → 데이터 정확. 기존 3만 건도 코드 수정만으로 자동 적용 |
| ② SLM 등록 시 서버에서 URL에 포함 | ❌ 비채택 | 실행 경로 무관하게 `medium=home` 고정 기록 → 데이터 왜곡. Entry 구분 불가 |

#### HOME Tab 데이터 구조 참고

- Recently Used / Services 모두 **단말 Local DB 기반** — MINI PF 서버 개입 없음
- Home Tab Client가 Local DB 직접 읽어서 표시 (서버는 유저 이력 모름)
- MINI Tab MY MINI(`GET /internal/mini/app-suggestions`)와 구조가 완전히 다름
- 구현 주체: Home Tab Client Dev (MINI PF 서버 작업 불필요)
- 참고: [hometab-api-구조.md](../../../mini-pm-docs/팀공통/참고자료/가이드/hometab-api-구조.md) / [Services Section Wiki](https://wiki.workers-hub.com/pages/viewpage.action?pageId=2262540508)
