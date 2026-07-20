---
title: My MINI Favorite Feature Phase 2 (Rearrange)
owner: kyungmin-chune
last_updated: 2026-07-20
status: IN PROGRESS
domain: PLATFORM
target: "26.15.0"
---

> 실무 PM: 유지현 (MINI Tab팀) — 기획 전반 리딩, 스펙 위키 작성
> MINI PF PM: 천경민 — MINI PF 개발 리소스 팔로업
> MINI PF 개발 담당: 나카노 슈헤이 (shuhei.nakano)
> 슬랙 채널: pj-minipf_minitab (C08P8RNNJLE)

MyMINI 2nd depth page의 Favorites 탭에서 즐겨찾기 순서를 변경하는 기능. My MINI Phase 3 = Favorite feature Phase 2 (명칭 정리 완료).

## 기능 요구사항

- 즐겨찾기 2개 이상일 경우 edit 버튼 노출
- edit 버튼 클릭 시 편집 페이지 진입
- 편집 결과 save 후 API에 전달 → 변경된 순서로 리스트 업데이트
- 대상: JP (v26.15.0)

## MINI PF 작업 범위

- **즐겨찾기 순서 편집 API** 개발
- MINI Tab server 경유 기존 방식 적용
- API spec은 MINI Tab native ↔ MINI Tab server 간 UI 사양 검토 후 MINI Tab에서 MINI PF 측에 제안 예정

## 현황 및 이슈 (2026-07-20)

- Kickoff MTG yamamichi가 이번 주 중 초대 예정
- **API spec 미확정**: Kickoff MTG 후 확정 예정
- MINI PF 개발 담당자 나카노 슈헤이로 확정 (초기 요시다상에서 변경)

## 참고 링크

- Wiki: https://wiki.workers-hub.com/display/walletdiv/2026_JP_Mini+Tab_MyMINI+-+Favorite+feature+Phase+2+%28Rearrange%29_v26.15.0
- Jira (MINIPF-195): https://jira.workers-hub.com/browse/MINIPF-195
- Jira (LIFF-1547): https://jira.workers-hub.com/browse/LIFF-1547
