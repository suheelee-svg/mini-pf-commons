---
title: LINE Touch Motion
owner: kyungmin-chune
last_updated: 2026-07-20
status: IN PROGRESS
domain: PLATFORM
target: "26.15.0"
---

> 실무 PM: 장소라 (MINI Tab팀) — 기획 전반 리딩, PRD 작성
> MINI PF PM: 천경민 — MINI PF 개발 리소스 팔로업
> 슬랙 채널: pj-minipf_minitab (C08P8RNNJLE)

LINE Touch(NFC 태그) 경유로 MINI App 실행 후 앱을 닫을 때, Mini Tab My MINI 섹션으로 전환하며 해당 앱에 하이라이트 애니메이션을 재생하여 재방문을 유도하는 기능.

## Scheme URL

```
https://line.me/nv/minitab/mymini2?[highlight=<UNIQUE_ID>]&[focus=<TYPE>]
```

| 파라미터 | 설명 |
|---------|------|
| `highlight` | My MINI 내 앱의 unique ID (`v1_{liff_id}_{basicSearchId}` 형식). 하이라이트 애니메이션 재생 |
| `focus` | 포커스할 카드 유형 (`history` / `favorite` / `recommendation`) |

## MINI PF 작업 범위

**LIFF 서버** — `MINI_HISTORY_PAGE` thrift 매핑 추가 (공수 소)
- `LiffFeature` enum에 `MINI_HISTORY_PAGE` 값 추가
- `LiffNativeFeature.kt`에 thriftValue 매핑 추가

Touch 유입 감지는 LIFF 브라우저(FE) 레이어에서 처리 — MINI PF 서버 관여 없음.

## 현황 및 이슈 (2026-07-20)

- Go 확정 (2026-07-08), 개발 세부 일정 TBD
- **param 사양 미정**: MINI 측이 Touch server로부터 받을 param 이름/값 정의 필요 (나카무라상 요청)
- **Touch 팀 설명 미팅 미진행**: LINE Touch PdM이 전체 사양 설명 자리 요청 중

## 참고 링크

- Wiki: https://wiki.workers-hub.com/pages/viewpage.action?pageId=4156460554
- Sequence 위키: https://wiki.workers-hub.com/pages/viewpage.action?pageId=4256501513
- Jira (WALLETPLAN-857): https://jira.workers-hub.com/browse/WALLETPLAN-857
