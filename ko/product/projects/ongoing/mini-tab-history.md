---
name: MINI Tab History
status: ONGOING
domain: PLATFORM
target: "26.11.0"
startDate: "2026-06-15"
endDate: "2026-07-18"
milestones:
  devStart: "2026-06-15"
  devEnd: "2026-06-26"
  qaStart: "2026-06-29"
  qaEnd: "2026-07-14"
releaseSchedule:
  "26.11.0": "2026-07-18"
lastUpdated: "2026-06-16T10:00"
owner: kyungmin-chune
last_updated: 2026-07-15
---

# MINI Tab History

## 개요
MINI Tab 내 방문 이력 기능. 사용자가 최근 이용한 MINI 앱 목록을 탭 내에서 바로 확인할 수 있도록 한다.

## 주요 정책
- 노출 기준: 최근 30일 이내 실행 이력
- 표시 개수: 최대 10개
- 정렬: 최근 실행 순
- 삭제: 개별 삭제 가능, 전체 삭제는 LINE 설정 > 이용 이력 초기화와 연동

## 현재 상태
- Dev: 진행 중 (branch cut 6/26 예정)
- 디자인: 확정 완료
- QA: 6/29 시작 예정

## 개발팀 참고사항
- 이력 데이터는 기존 LINE 앱 이용 이력 인프라 재사용
- MINI Tab 서버 API 신규 endpoint 1개 필요: `GET /v1/history`
- 응답 필드: `liffId`, `name`, `iconUrl`, `lastAccessedAt`
- 에러 시 빈 배열 반환 (graceful degradation)

## 엣지케이스
- 비로그인 상태 처리 방침 및 이력 저장 기간 서버 측 정책 확인 필요
