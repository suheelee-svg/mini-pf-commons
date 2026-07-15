---
name: My MINI Improvement
owner: kyungmin-chune
last_updated: 2026-07-15
---

# My MINI Improvement

## 기능 개요
My MINI 개선 프로젝트는 MINI Tab 팀에서 리딩하며, MINI PF 서버 API 변경 작업을 포함하고 있습니다. 주요 목표는 UX 개선을 통한 재방문율 향상입니다.

## 주요 정책 및 제약
### Phase 1 — OA LIFF Dedup 제거 + 라벨 제공 (26.11.0)
- **API 변경**: `GET /internal/mini/app-suggestions` API에 OA LIFF 중복 제거 로직을 제어하는 플래그 추가.
- **라벨 표시**: OA LIFF (쿠폰/샵카드/멤버십)에 대해 다국어 라벨을 응답에 포함하는 `sourceDisplayName` 필드 추가.

### Phase 2 — Favorites 개선 (26.14.0)
- **Favorites ON/OFF 기능 구현**: 법무 검토 필요하며, 1.5개월 소요 예산.
- **Favorites API 변경**: Favorites 수 제한을 무제한으로 하기 위한 검토.

## 진행 상태
- **현 단계**: 개발 진행 중 (DEV)
- **다음 마일스톤**: QA 시작 일정 2026년 6월 29일

## 엣지 케이스
- `DISABLE_MULTI_TAB=true` 앱은 Redirection 제외 대상
- 캐시 기반 앱 재시작 시 MY MINI 기록 순위가 업데이트되지 않음 (다음 버전에서 개선 예정)

## 주요 일정
- **개발 시작**: 2026-06-15
- **QA 시작**: 2026-06-29
- **배포 목표**: 2026-07-13 (버전 26.11.0)

## 참고 자료
- [프로젝트 위키](https://wiki.workers-hub.com/x/8M-N5w)
- [Jira 티켓](https://jira.workers-hub.com/browse/LIFF-1423)

## R&R 현황
- **MINI Tab PM (유지현)**: 전체 기획 리딩 및 MINI PF Dev 소통.
- **MINI PF PM (천경민)**: MINI PF 제품 사양 파악 및 지원.
